---
title: "Rendition Architecture"
layout: default
parent: Rendition
nav_order: 1
---

# Rendition Architecture

- [Rendition Architecture](#rendition-architecture)
  - [Flow](#flow)
    - [Stages and Data](#stages-and-data)
    - [Rendering Context](#rendering-context)
    - [Non-Textual](#non-textual)
    - [Textual](#textual)
      - [Building Trees](#building-trees)
        - [Collecting Annotated Segments](#collecting-annotated-segments)
        - [Flattening Segments](#flattening-segments)
        - [Building Text Tree](#building-text-tree)
        - [Filtering Text Tree](#filtering-text-tree)
        - [Rendering Text Tree](#rendering-text-tree)
        - [Filtering Output](#filtering-output)
    - [Composing Output](#composing-output)
  - [Entry Points](#entry-points)

The easiest form of data export in Cadmus is based on **rendering data**, for:

- exporting data into files, e.g. stand-off TEI documents from text items with layers.
- providing a frontend interface with "previews", i.e. views which summarize structured data for human readers within the editor itself.

This export has different levels of **granularity**:

- all the _items_, or a subset of them;
- a subset of _parts_ of each item;
- a single _text part_, with all its related _layer parts_, or a subset of them;
- a single _part_.

The export process is driven by a JSON-based configuration, which assembles and configures its components. In most cases, it relies on a set of **transformations**.

As Cadmus data is based on objects (items, parts, and fragments), each of them can be serialized with an object notation, like JSON. This is what effectively happens when these objects are stored in the Cadmus database (which relies on MongoDB, even though via an intermediate layer which allows you to change the underlying store engine).

This means that any object, and thus any data, can be represented as a JSON document. So, the builtin export tools assume JSON documents as their input, while allowing you to produce any desired output.

In this context, producing output essentially means **transforming JSON** documents. This may be done with a mix of different technologies, chosen according to data structure and export purposes:

- as for the _architecture_, you can use builtin components, which are either generic components with a high level of customization, allowing you to get your output by just providing a configuration file; or specialized components, which, though still configurable, have a more specific logic (like the component used to generate a TEI apparatus). In most cases you can combine generic and specialized builtin components to generate your desired output. It is always possible to build your own components and use them as plugins.
- as for _transformation technologies_, given that we start with JSON and we usually end with a text-based format, you can mix a number of approaches, using what best fits your scenario:
  - [JMESPath](https://jmespath.org/tutorial.html), a powerful selection and transformation language for JSON.
  - [XSLT](https://developer.mozilla.org/en-US/docs/Web/XSLT), by using a [component](components/json-renderers#xslt-json-renderer) which automatically [converts JSON](components/json-renderers#json-to-xml) into an XML dialect.
  - [text filters](components/renderer-filters), a set of components used to post-process the transformation results by further changing it according to some logic, ranging from simple text replacements to database lookups.

## Flow

The data flow and the main components of the Cadmus export architecture are summarized in Figure 1:

![overview](img/rendering.png)

- _Figure 1: Cadmus export architecture_

It all starts from the Cadmus **database**, including items with their parts. Some of these parts may represent text (including a base text part) or layered text (including a base text part and any number of text layer parts). Many other parts may well represent non-textual data (e.g. the codicological description of a manuscript).

When exporting into files, usually the entry point is represented by an **item ID collector**, which collects the IDs of all the matching items in their order. This is used to filter and order the items for export; currently, we just have a single [builtin collector](components/collectors). The collector only provides IDs: loading each item is a task of the code driving the process.

Data is thus processed one item after another. Each item is handled by an **item composer**, which orchestrates all the components used in the rendering pipelines. Additionally, a simple data model, the [rendering context](#rendering-context), is shared across most of the components. The general flow is thus:

1. the item collector provides item IDs filtered and sorted as required.
2. for each ID, the corresponding item is loaded.
3. optionally, one or more context suppliers are used to inject from the item additional metadata into the rendering context.
4. if the item's group differs from the previous item's group, the composer is notified, so that it can e.g. change its output file.
5. according to the rendering type, textual or non-textual, two different branches are followed. Layered texts require a more complex pipeline, because additional logic is required to flatten multiple layers of structured annotations into some target format, like TEI, HTML, etc.

> ⚙️ Technically, the item composer (`IItemComposer`) is a very flexible component as rendition requirements vary a lot across projects. One or more composers are created by a rendering factory (`CadmusRenderingFactory`), which can instantiate and configure context suppliers, text tree filters, text filters, JSON renderers for each part, text part flatteners, text tree renderers, and item composers themselves. All these components are configured in an external JSON document. The logic in each composer can be totally custom: the composer receives an item with its parts, and writes one or more text-based outputs representing its rendition. The standard Cadmus API contains this JSON configuration document in its `wwwroot/preview-profile.json` file, but it does not include a composer because it is used only to preview parts in the UI; anyway, it can be extended per-project to provide full export functionality based on item composers, whether they write to file system, RAM, etc.

### Stages and Data

Each stage has a well-defined input and output. This is what allows replacing a single component without touching the others:

| #   | stage          | component                              | input                        | output                                 |
| --- | -------------- | -------------------------------------- | ---------------------------- | -------------------------------------- |
| 1   | collect        | `IItemIdCollector`                     | filters                      | item IDs                               |
| 2   | supply context | `ICadmusRendererContextSupplier`       | context with item            | more metadata in context               |
| 3   | flatten        | `ITextPartFlattener`                   | text part, layer parts       | text and ranges (`AnnotatedTextRange`) |
| 4   | build tree     | `CadmusTextTreeBuilder`                | text and ranges              | linear tree of `ExportedSegment`       |
| 5   | filter tree    | `ITextTreeFilter` (0-N)                | tree                         | tree                                   |
| 6   | render tree    | `ICadmusTextTreeRenderer`              | tree, context                | string                                 |
| 7   | render JSON    | `IJsonRenderer`                        | JSON, context, optional tree | string                                 |
| 8   | filter output  | `ITextFilter` (0-N, for each renderer) | any text object, context     | any text object                        |
| 9   | compose        | `IItemComposer`                        | item                         | one or more text flows                 |

Stages 3-6 are used for texts only; stage 7 is used for any other data, and for the layers of a text in [stand-off](tei#stand-off-notation) output. The composer (9) is not really the last stage: rather, it runs stages 2-8 for each item, and writes their results.

All the components are _pluggable_, except for the tree builder (4), which is a fixed part of the process.

### Rendering Context

The rendering context (`CadmusRendererContext`, implementing `IRendererContext`) is the state shared by all the components while rendering. It includes:

- `Source`: the source object being rendered. In Cadmus this is always the item.
- `Data`: a dictionary of metadata with string keys, used for two purposes: filling the placeholders in the templates used by composers (e.g. `{item-title}`), and passing information to other components (e.g. the type of block to use in output). For each item, composers supply:
  - `item-nr`: the ordinal number of the item in the current session (1-N).
  - `item-id`
  - `item-title`
  - `item-facet`
  - `item-group` (only if the item has a group)
  - `item-flags`
- `IdMaps`: a set of named maps, each connecting any string-based source identifier to a unique number. Maps are used to generate short and unique identifiers for the target document. For instance, when rendering a stand-off text the map named `seg` connects source IDs like `ITEMID/NODEID` to numbers, which become `xml:id` values like `seg1`. The same source ID always gets the same number.
- `GetFragmentLinks`: this method gets the [links](tei#linking-layers-to-text) between the fragments of layers and the segments of a text tree. All the renderers of a stand-off output use it, so that layers can target the text.
- `TextUri`: the URI of the text, used in the pointers from layers to text when these are in different files.
- `Repository`: the optional repository, used by filters which need to lookup data from the database. It is set by the host application on the context of the composer, and kept when opening it.
- `LayerPartTypeIds`: the type IDs of the layer parts to include in the text tree. When empty, all the layers are included. This can be set only by code, after opening the composer; to select layers in the configuration, use the [`LayerKeys`](components/composers#common-options) option.

📅 The **lifetime** of these data is different: `Data` is cleared after composing each item; `IdMaps` are kept until the end of the session, because identifiers must be unique in the whole output and not only in a single item; everything gets cleared when a new session is opened.

Among the metadata, a special key is `block-type`. Tree renderers use it to pick the element to use for each block of text from their `BlockElements` option. For instance, a [context supplier](components/suppliers) can set it to `poetry` according to a flag in the item, and the renderer will output `l` rather than `p`. When it's missing, the block type is `default`.

### Non-Textual

This rendering uses a single part as its source, and renders some of its data using a **JSON renderer** component.

A JSON renderer component gets some JSON code representing any Cadmus data object (part, fragment, or item), and renders it into some text-based format, like HTML, XML, etc. In Figure 1, you can see that a JSON renderer picked from a set of available renderers can be used to produce some text-based output from a Cadmus part, whatever its type.

The JSON renderer or the text tree renderer may also use a set of **text filters** (also named renderer filters). Such filters are executed in the order they are defined for each renderer, just after its rendition completes. Each filter has a specific task, often general enough to be reused in other renderers.

For instance, some [prebuilt filters](components/renderer-filters) allow you to lookup thesauri (resolving their IDs into values), convert Markdown text into HTML or plain text, perform text replacements (either based on literals, and on regular expressions), resolve ISO639 language codes, or the mapping between layer IDs and target IDs in text.

### Textual

As you can see from Figure 1, this pipeline uses:

1. a **text part flattener** (`ITextPartFlattener`), used to flatten a layered text (i.e. one text part, plus any number of text layer parts) into a set of _text segments_. Each segment is a text linked to zero or more annotations from layers. Text is split into segments according to the annotation layer(s) selected for rendering. With no layer, we will have a single segment; with 1 layer only, the segmentation will reflect the distribution of its annotations; with multiple layers, the segmentation is the result of flattening the segments from annotations from all the layers. Once segments are defined, they get projected into a linear tree, where each segment is the child node of the node representing the previous segment.

2. zero or more **text tree filters** are applied to the tree to add metadata to its nodes or even reshape the tree as desired. Here we could also have branching, e.g. with binary trees to provide parallel segmentation strategies in TEI rendition.

3. a **text tree renderer** is then used to generate a text-based output from these nodes. A renderer can also just serialize the nodes data of a linear tree into a JSON array containing arrays of nodes, each representing a line in the original text; this is fit to frontend components. (The editor's own preview does not use this renderer: it gets the same data directly as a flat array, where a feature marks the end of each line; see [Cadmus UI](cadmus-ui#layered-text-part)). Other outputs depend on the desired format and encoding strategies, which may vary even dramatically, especially when dealing with TEI and XML.

4. zero or more **text filters** refine the output.

#### Building Trees

Trees are used as a middleware-like data structure which is particularly fit to most of the rendering output formats, like XML and HTML.

When there is no branching, we have a _linear tree_, which has a single branch starting from the root node and going down, child by child, until the end of the text. So for instance, say that our text has three segments named A, B, and C; its tree would be:

```mermaid
graph LR;

root --> A
A --> B
B --> C
```

After the tree is first created from text segments, it always has this linear structure. Later, branching can be introduced by tree filters, which thus transform its shape at will. For instance, this tree starts with the same segments A, B; but then continues on the first branch with C and D; and on the second one with E and F:

```mermaid
graph LR;

root --> A
A --> B
B --> C
C --> D
B --> E
E --> F
```

Transforming the tree is done both to include new data about the text (e.g. variants from an apparatus layer), and to prepare an underlying structure which best fits the desired output. So, a lot of factors come into play in processing data for export; and this among others is a good reason for splitting its complex logic into a set of smaller, more agile components, each having only a specific task, and chaining them into a pipeline.

Thus, export is not a monolithic process, but a composable chain of components, working together to produce multiple output stages, each serving as the input of the next one, until we get to the end. To show an overview of this multi-stage process, let us start with a very simple example: a two-lines, token-based text like this mock Latin inscription fragment:

```txt
que bixit
annos XX
```

> Assume that this is a funerary inscription, with the deceased person's name at the beginning, following by this relative clause about the age. We are focusing on just 4 words to keep the example very simple. Also, note the forms `que`=`quae`, and `bixit`=`vixit`, reflecting the evolution of the language at that time.

Let us say that there are 3 annotation layers on top of this base text:

- **orthography** layer part:
  - fragment 0 on `qu[e]` (`1.1@3`), about the historical orthography QVE for our normalized QVAE.
  - fragment 1 on `[b]ixit` (`1.2@1`), about BIXIT for VIXIT.
- **paleography** layer part:
  - fragment 0 on `qu[e b]ixit` (a ligature: `1.1@3-1.2@1`), assuming there is a ligature between the final E and the initial B.
- **comment** layer part:
  - fragment 0 on `bixit annos` (`1.2-2.1`), about the rarer usage of accusative ("annos") instead of the more common ablative ("annis") in this expression.

> 💡 Remember that in the Cadmus model a _layer part_ is a collection of specialized annotation models named _fragments_. Each fragment is linked to any specific segment of the base text. For instance, in a critical apparatus you might have two variants for the word `illud` chosen in the reconstructed critical text: `illuc` and `illic`. In the apparatus model, this would be a single fragment linked to `illud`, with 2 entries representing variants.

In this example we are going to render all these layers. We thus need to segment the base text so that we can link to each segment one or more fragments, whatever the layer they come from. Starting from this stage, we have 7 steps to get to our desired rendition, whatever its target format.

##### Collecting Annotated Segments

▶️ (1) **flatten text with fragments from layers**: use a text part flattener (`ITextPartFlattener.Flatten`) to get the whole text into a multiline string, plus one range for the fragments in each of the picked layer parts.

The resulting text is (I add a ruler with index numbers at its bottom for better readability):

```txt
012345678901234567
que bixit|annos XX
```

Here `|` stands for a LF character, used as the line delimiter.

The resulting **segments** collected from all the layers are:

1. indexes 2-2 for `qu[e]`: fragment ID=`it.vedph.token-text-layer:fr.it.vedph.orthography@0`;
2. indexes 4-4 for `[b]ixit`: fragment ID=`it.vedph.token-text-layer:fr.it.vedph.orthography@1`;
3. indexes 2-4 for `qu[e b]ixit`: fragment ID=`it.vedph.token-text-layer:fr.it.vedph.epi-ligatures@0`;
4. indexes 4-14 for `[bixit|annos]`: fragment ID=`it.vedph.token-text-layer:fr.it.vedph.comment@0`.

> Links to each layer's fragment are made via these fragment identifiers, built by concatenating the layer part type ID (`it.vedph.token-text-layer`) with its role ID (e.g. `fr.it.vedph.orthography`), separated by a colon, followed by `@` and the index of the fragment in the layer's fragments array.

Each of these segments is a text **range** (`AnnotatedTextRange`), with this model:

- the _start_ and _end_ indexes referred to the whole text, both included.
- _fragment IDs_: the global ID of the corresponding fragment(s). After flattening, each range has just a single fragment ID, because by definition one fragment produces one range. Later, when segments are merged, they may carry more than a single fragment ID.
- the _text_ corresponding to the range. This is assigned after flattening and merging, for performance reasons (it would be pointless to assign text to all the segments when many of them are going to be merged into new ones in the next step).

At this stage we have a string with the text on one side, and a bunch of freely overlapping segments referring to it on the other side. We are just saying that for that text, various portions of it are linked to various annotations, whatever their type, and without caring if the portions overlap.

> Each type of text part requires its own flattener, because each has its own coordinates system. Out of the box there is a flattener for token-based texts only.

We have thus collected all the annotations from their layers into one set; now we must find a way for representing all of them in a linear way, as an annotated text, even if they refer to many different and often overlapping portions of it.

So, the next step is merging these segments into a single linear, contiguous sequence.

##### Flattening Segments

▶️ (2) **flatten and merge segments** (via `AnnotatedTextRange.GetConsecutiveRanges`) into a sequence of non-overlapping, contiguous segments, covering the whole text, from start to end. In our example, we are starting with this stage, where each line below the text represents a range with its fragment ID (Figure 2):

![flattening](img/flattening.png)

- Figure 2 - Flattening layer segments into merged segments

In Figure 2 we represent the data item (our inscription) as a box containing 5 objects: the green ones are text and text layer parts, each with a specific type and model annotations: orthography, paleography, comment. The base text itself is another object in the box, the one labelled with `T`. The blue object is another part which is not linked to specific portions of the text, just to show that the box might include any type of data, whether it is directly related text or not. For instance, this blue object might be a datation, or a description of the material support, or of its archaeological context, etc.

More schematically, these are our layers:

```txt
012345678901234567
que bixit|annos XX
..O............... fr1
....O............. fr2
..PPP............. fr3
....CCCCCCCCCCC... fr4
```

From here we get these segments (I am numbering the segments to make it easier to refer to them in this documentation):

1. 0-1 for `qu` = no fragments;
2. 2-2 for `e` = fr1 (O), fr3 (P);
3. 3-3 for space = fr3 (P);
4. 4-4 for `b` = fr2 (O), fr3 (P), fr4 (C);
5. 5-14 for `ixit|annos` = fr4 (C);
6. 15-17 for space + `XX` = no fragments.

Here we have the text with indexes above, and range numbers below:

```txt
012345678901234567 indexes
que bixit|annos XX
112345555555555666 ranges
```

Each range is linked to 0 or more fragments.

▶️ (3) **assign text values** to each merged range (via `AnnotatedTextRange.AssignText`). This is trivial as it just means getting substrings from the whole text, as delimited by each range. As anticipated above, we defer this processing to this stage to avoid useless processing in previous stages.

##### Building Text Tree

▶️ (4) **build a text tree**: this tree is built (via `CadmusTextTreeBuilder`, which runs all the steps from 1 to 4) starting with a blank root node, from which a single branch stems, with descendant nodes corresponding to the merged segments. The first range is child of the blank root node; each following range is child of the previous range.

Each **node** (`TreeNode<ExportedSegment>`) has an ID (here the ordinal number of the range), a human-readable label, and a **payload** (`ExportedSegment`) with this model:

- _text_ (`Text`): the text corresponding to this node. Initially this is equal to the source range's text, but it might be changed by filters.
- _features_ (`Features`): a list of generic name=value pairs, where both are strings. Duplicate names are allowed and represent arrays, while pairs with the same name and value are not. Features are the main way for components to annotate a node. At this stage the only feature is the end of line marker, described below.
- _payloads_ (`Payloads`): a list of objects of any type. Here this has a single object: the source merged range with its fragment ID(s). This is how renderers can get from a node to its annotations.
- _type_ (`Type`): an optional string representing a node type when required.
- _source ID_ (`SourceId`): an optional numeric identifier for the source of the segment. This is not used in Cadmus; in GVE it's the ID of the chain's node.
- _tags_ (`Tags`): an optional set of strings, available to components which need to classify nodes. This too is not used by the Cadmus components.

🏁 The **end of line** is marked by a feature named `eol-tail`: its presence means that the node's text was followed by a line end (LF) in the original text. Only the presence of the feature matters, not its value.

> A payload does not include the data of its annotations, but only the identifiers of their fragments. The component which needs these data parses the fragment ID, and gets the fragment from the item, which is found in the rendering context (or, for tree filters, is received as their source argument). This keeps the tree light and independent from the models of each layer.

So the tree is:

```mermaid
graph LR;

root --> 1[qu]
1 --> 2[e]
2 --> 3[_]
3 --> 4[b]
4 --> 5[ixit/annos]
5 --> 6[_XX]
```

> The tree structure may seem an overcomplication when dealing with a single linear branch, but it is useful when rendering more complex data. For instance, we might be able to transform a linear tree into a binary branching tree, and adopt a parallel segmentation strategy, like in [this example](samples/tei-simple-ps).

Note that here a node contains text with a LF character, which is used to mark the end of the original line. Typically this is adjusted in the next step so that such nodes are split.

##### Filtering Text Tree

▶️ (5) **apply text tree filters** (`ITextTreeFilter.Apply`): optionally, apply filters to the tree nodes. Each of the filters takes the output of the previous one and generates a new tree (or changes the one it received). Among these filters, you will almost always use the [_block linear_ filter](components/text-tree-filters#block-linear), which splits nodes wherever they include newlines (=at text blocks). Newlines are removed from the text and replaced by the `eol-tail` feature in the node before them. This is required to ensure that text blocks will be correctly rendered, as renderers only look at this feature, and not at the text. For our example, the result of this filter is:

```mermaid
graph LR;

root --> 1[qu]
1 --> 2[e]
2 --> 3[_]
3 --> 4[b]
4 --> 5[ixit]
5 --> 6[annos]
6 --> 7[_XX]
```

Note that here the `ixit/annos` node has been split into two nodes, `ixit` and `annos`; the first of them has also been marked as terminated by an end-of-line (`eol-tail`).

> ⚠️ Both the nodes resulting from the split keep the ID and the payload of the source node. So, after this filter node IDs are no longer unique.

At this stage filters can also introduce branching. See the [reference](components/text-tree-filters) for all the builtin filters, and [parallel segmentation](samples/tei-simple-ps) for an example.

##### Rendering Text Tree

▶️ (6) **render the text tree** (via an `ICadmusTextTreeRenderer`). A text tree renderer traverses the tree and renders it into a specific format. This can be anything: plain text (by just concatenating text from each node), HTML, TEI, etc.

The renderer is where the logical model meets its target format; so, it must know:

- the _shape_ of the tree: a renderer is designed either for linear or for branching trees. By convention, its identifier ends with `linear` in the former case.
- the _annotations_ it can render: for instance, the renderer for TEI with embedded apparatus knows about the model of the critical apparatus fragments.

Instead, it does not need to know how the tree was built.

For our example, the [stand-off renderer](components/text-tree-renderers#tei-stand-off-linear) wraps in a `seg` each node linked to at least a fragment, and opens a new block after each node with `eol-tail`. The result is (indented here for more readability):

```xml
<p source="^ITEMID" n="1" xmlns="http://www.tei-c.org/ns/1.0">qu<seg xml:id="seg1">e</seg
  ><seg xml:id="seg2"> </seg><seg xml:id="seg3">b</seg><seg xml:id="seg4">ixit</seg></p>
<p source="^ITEMID" n="2" xmlns="http://www.tei-c.org/ns/1.0"><seg xml:id="seg5">annos</seg
  > XX</p>
```

Here `ITEMID` is the GUID of the item. Note that `ixit` and `annos` have different identifiers, because their source node was split at the end of the line. See [TEI strategies](tei) for more about the available options for TEI.

##### Filtering Output

▶️ (7) **apply text filters** (`ITextFilter`): optionally, the result of the renderer passes through the filters attached to it in the configuration, in their order. Despite their name, these filters can work on any type of object representing a text: a string, a string builder, an XML element, etc. When a filter requires a type different from the one it receives, an _adapter_ converts it. In Cadmus the final result is always a string.

> Filters are applied by the renderer itself to its own result, i.e. to the rendition of a single item or part, and never to the whole output document.

### Composing Output

Once the item has been rendered, its composer writes the result into one or more named **flows**. Each flow is a text writer identified by a key, created the first time something is written to it. For instance, the stand-off composer has a flow for the text (named `base-text`), and one for each type of layer, named after the role ID of its parts (e.g. `fr.it.vedph.comment`).

All the output is collected in an `ItemComposition` object, having a set of writers and a dictionary for any other data. Composers writing to the file system create a file for each flow.

The life of a composer is:

1. `Open`: start a session, resetting the context and the items counter, and creating the output.
2. `Compose`: called once for each item. This:
   1. sets the item metadata in the context;
   2. calls all the context suppliers;
   3. calls `OnGroupChanged` if the group changed, and notifies the text tree renderer, which can thus add the [tail and head](components/text-tree-renderers#xml-options) of groups;
   4. calls the specific composition logic (`DoCompose`), which builds the tree, applies tree filters, renders it, and writes the result to flows;
   5. clears the context metadata.
3. `Close`: end the session, closing the last group if any, adding the tail to each flow and closing it.

Document heads and tails are added by the composer, as templates whose placeholders refer to context metadata. A head is written when its flow is created; so, in it you can use the metadata of the _first_ item written there. Tails instead are usually written at the end of the session, when no item metadata are available.

## Entry Points

The same components are used in two ways:

- ⬇️ **export**: the `render` command of the [CLI tool](../../../tools/index) opens a composer, gets item IDs from the collector, loads each item and passes it to the composer. In this case, stages 1-9 are all used.

```ps1
./cadmus-tool render <DatabaseName> <ConfigPath> [-c ComposerKey] [-m MaxItems] [-p FactoryProviderTag] [-r RepositoryProviderTag]
```

- 👁️ **preview**: the `CadmusPreviewer` component, used by the Cadmus API for the [editor](cadmus-ui). This has no collectors and composers: it just renders a single part or fragment from its JSON code (stages 7-8), or flattens a text with the requested layers and returns its segments (stages 3-5, where the only filter is the block linear one).
