---
title: "TEI Strategies"
layout: default
parent: Rendition
nav_order: 3
---

# TEI Strategies

- [TEI Strategies](#tei-strategies)
  - [Choosing a Strategy](#choosing-a-strategy)
  - [Stand-off Notation](#stand-off-notation)
  - [Cadmus Approach to TEI Generation](#cadmus-approach-to-tei-generation)
    - [Flattening Layers](#flattening-layers)
    - [Identifiers](#identifiers)
    - [Linking Layers to Text](#linking-layers-to-text)
  - [Embedded Apparatus](#embedded-apparatus)
    - [Combined Readings](#combined-readings)
    - [Entries Crossing Lines](#entries-crossing-lines)
  - [Parallel Segmentation](#parallel-segmentation)

The components used to export Cadmus data into some markup language (typically XML) are grouped under the `Cadmus.Export.ML` assembly. These rely on the general purpose export components, and add logic targeted to build a full-fledged output for third parties (e.g. TEI).

This page explains the strategies available for TEI, and the concepts behind them. For the process itself, see the [architecture](architecture).

## Choosing a Strategy

The same source data can be projected into different TEI flavors. The stages up to the flattened text tree are always the same: what changes is how we filter the tree, and how we render it.

| strategy                                        | layers         | tree filters | tree renderer                                                                                                                             | composer                                                       |
| ----------------------------------------------- | -------------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| [stand-off](#stand-off-notation)                | any number     | block linear | [`tei-off-linear`](components/text-tree-renderers#tei-stand-off-linear), plus a [JSON renderer](components/json-renderers) for each layer | [`tei-standoff.fs`](components/composers#fsteioffitemcomposer) |
| [embedded apparatus](#embedded-apparatus)       | apparatus only | block linear | [`tei-app-linear`](components/text-tree-renderers#tei-apparatus-linear)                                                                   | [`tei.fs`](components/composers#fsteiitemcomposer)             |
| [parallel segmentation](#parallel-segmentation) | apparatus only | block linear | [`tei-app-parallel`](components/text-tree-renderers#tei-apparatus-parallel)                                                               | [`tei.fs`](components/composers#fsteiitemcomposer)             |

- use stand-off when you have many layers, whose annotations may overlap. It's the only strategy preserving all of them.
- use embedded apparatus when all what you need is a text with its critical apparatus, and you want the output to be compact and easy to read.
- use parallel segmentation when the focus is on the different versions of the text, rather than on the annotations.

These are just the builtin strategies: you can add your own by [writing](develop) a new renderer, and a new filter if the tree requires a different shape.

## Stand-off Notation

In general, the simplest approach to building TEI from Cadmus objects is via some form of stand-off notation (see e.g. [E. Spadini, M. Turska, XML-TEI Stand-off Markup: One Step Beyond, Digital Philology 2019 225-239](https://serval.unil.ch/resource/serval:BIB_F671BA825955.P001/REF.pdf)). In fact, stand-off practically is the only solution to solve serious overlap issues in TEI, typically arising when a lot of different structures are to be encoded in the same text.

In stand-off, annotations are no more embedded in the text, but rather stand side by side to it, and refer to it in various ways. The simplest and probably most popular linking method is just wrapping each portion of text to be annotated with an identifier. For instance, you can wrap each word in the text in a `seg` element with an `xml:id`, and then refer to it from annotations.

Thus, stand-off implies that you have separated "layers" for:

- the text.
- every layer of annotations referring to the text.

This structure is most compatible with the Cadmus architecture, which is object-based. There, a text is just a set of text items, each representing a portion of it (just like several `div`'s encode the portions of a text in TEI). Every text item has a text part, with the text only, and any number of layer parts, each with its own model. Layer parts are linked to the text part via a coordinates system, so that, differently from TEI, adding layers does not require touching the text part in any way. Of course, this loose coupling is part of the Cadmus strategy for isolating and reusing content.

So, in Cadmus we start from a set of text items, having one text part and many text layer parts. In TEI this gets translated into a TEI document with the text only, and one TEI document for each layer type. These "layer" documents are linked to the text document via IDs annotated in the text document itself.

In this approach, we are not required to split the text document into a predefined level of granularity. This is usually required in TEI stand-off, as you have to provide a text before annotating it. For instance, if you are going to annotate graphical words, and nothing below this level, you will just mechanically wrap each sequence of characters delimited by whitespace into a `seg` or other similar element, assigning to each a unique ID, like a progressive number, like this (Catull. 2,1):

```xml
<l><w xml:id="w1">passer</w>, <w xml:id="w2">deliciae</w> <w xml:id="w3">meae</w> <w xml:id="w4">puellae</w></l>
```

This is of course _redundant_, as not all the `w` elements (and their IDs) will be effectively used as target of linked annotations; but you need to systematically wrap all the words, as you can't know in advance which words will be annotated.

Also, and more important, this limits the annotation to a _single granularity level_ (here the graphical word). Should you want to annotate a single syllable, or a single letter, you would be in trouble.

## Cadmus Approach to TEI Generation

In Cadmus, TEI is just one of the many outputs which can be generated from the objects in the database. So, not only this means that we can regenerate the full TEI documents whenever we want; but also that, when generating it, we can rely on a sort of "snapshot", where we know in advance which portion of text will get which annotations.

We can thus wrap portions of text of variable granularity, without having to stick to a predefined unit. Just like in Cadmus you annotate text by selecting any portion of it, from a single character to several lines, in TEI we will wrap different spans of text corresponding to such selections.

### Flattening Layers

Of course, the main practical issue here is provided by the fact that Cadmus has a _multi-layer_ architecture, where several annotations freely _overlap_ at _variable_ granularity levels. It may well happen that one layer selects a single character of a word, while another selects three words including that same word. We thus need to "flatten" these layers into a single sequence of characters, corresponding to the base text to be annotated.

The key to this flattening process is _merging_ all the layers selections into one. The result is a sequence of text segments. A segment is an arbitrary span of text, linked to any number of annotation layers.

For instance, say you have this line of text from an inscription, where different portions of it are annotated at different levels (each represented by a letter):

```txt
que bixit annos XX
..O...............
....O.............
..PPP.............
....CCCCCCCCCCC...
```

Here, `O` represents an orthographic annotation (`que` for `quae`; `bixit` for `vixit`), which happens at the maximum level of granularity (the character); `P` represents a paleographic annotation (e.g. a graphical connection between `E` and `B`); and `C` a generic comment annotation (`bixit annos` to note the usage of accusative rather than the more usual ablative). As you can see, each annotation has its own extent: the two orthographic annotations rest on single letters (`e`, `b`); the paleographic annotation links two letters (final `e` and initial `b`), including the space between them; and the comment annotation spans for a couple of words. Most of these spans overlap, but this is not an issue as each rests on its own layer.

In Cadmus terms, here you have 1 item (the inscription, Figure 1) including 5 parts: the base text (T), 3 text layers (L) for comment, paleography, and orthography, and the material description of the support (the X-labeled object among those extracted from the item's box). Of course, the same item might have any other number and type of parts, even totally independent from the text, as this last one.

Now, when flattening these layers into a single sequence, the text gets split into segments defined as the maximum extent of characters linked to exactly the same layers. So, the resulting segments will be:

- `qu` linked to none.
- `e` linked to `O`, `P`.
- space linked to `P`.
- `b` linked to `O`, `P`, `C`.
- `ixit annos` linked to `C`.
- space and `XX` linked to none.

Thus, the text segmentation is `qu|e| |b|ixit annos| XX`, defining 6 segments, variously linked to different layers. Each of them becomes a node of the text tree.

![Flattening layers](img/flattening.png)

- Figure 1 - _Flattening layers_

The only component here depending on the type of text part is the one converting the coordinates of each layer into positions in the text: the text part flattener (`ITextPartFlattener`). As you may recall, in Cadmus there is no single text part; currently there are two, one for token-based texts, and another for tile-based texts; but, as for any other part, types are open. So, for each text part type you can have a corresponding flattener. Currently the builtin [flattener](components/flatteners) is for token-based texts; for tile-based texts you should provide your own.

> See the [architecture](architecture#building-trees) page for a detailed description of how ranges are collected, merged, and converted into a tree. In older versions segments were named "text blocks", and were grouped into rows rather than being the nodes of a tree.

### Identifiers

By convention, the link to a fragment in its layer part (the _fragment ID_) is encoded with the layer part type ID, followed by `:` and its role ID, followed by `@` and the fragment's index in the layer part's fragments array. This is enough to uniquely identify each layer part's fragment in the context of an item. As data is processed item by item, this fits the renderers architecture. For instance, consider this fragment ID:

```txt
it.vedph.token-text-layer:fr.it.vedph.comment@0
```

this identifies:

- the layer part with type ID = `it.vedph.token-text-layer` and role ID = `fr.it.vedph.comment`.
- the fragment with index = 0, i.e. the first fragment in the layer part.

Such identifiers are unique in the context of each _item_; but when rendering a TEI document, we must ensure that identifiers are globally unique in the context of all the generated TEI files. So, two different types of identifiers are required: those of the source, and those of the target.

To this end, source IDs are mapped into target IDs by the [rendering context](architecture#rendering-context) (`IdMaps`). The source ID of a segment is built from the item's ID and the node's ID, separated by a slash. This is mapped to a number in the map named `seg`, whence the target ID. For instance, if `db66b931-d468-4478-a6ae-d9e56e9431b9` is the item's ID, and `2` the ID of the node:

- source ID: `db66b931-d468-4478-a6ae-d9e56e9431b9/2`
- target ID: `seg1`

Here the number is just the next available number in the map, and is thus unique in the whole export session. When a filter splits a node, e.g. at the end of a line, each of the resulting nodes gets its own source ID (the second one has suffix `.2`, etc.), and thus its own target ID.

### Linking Layers to Text

The text and all its layers must use the same identifiers. So, these are assigned in a single place: the **fragment link table** (`FragmentLinkTable`). Once the text tree has been built and filtered, the table is built by walking it once:

- each segment linked to at least one fragment gets its target ID;
- each fragment ID gets the ordered list of its segments. A fragment crossing the end of a line, or partially overlapping others, just has more segments.

Any renderer can get this table from the context, via `GetFragmentLinks(tree)`. The text renderer uses it to add a `seg` with its `xml:id`, and the composer uses it to provide each layer with pointers to the text. For our sample text:

| fragment         | segments               | text          |
| ---------------- | ---------------------- | ------------- |
| orthography `@0` | `seg1`                 | `e`           |
| orthography `@1` | `seg3`                 | `b`           |
| paleography `@0` | `seg1`, `seg2`, `seg3` | `e b`         |
| comment `@0`     | `seg3`, `seg4`, `seg5` | `bixit annos` |

Here `ixit annos` has two segments because it crosses the end of a line.

The layer parts are then rendered via a set of JSON renderers, one for each layer type. Layers without a renderer are ignored, and do not even produce segments in the text: so, you choose the layers to export by configuring their renderers. Before passing the layer part's JSON code to its renderer, the composer adds these properties to each of its fragments:

| property  | value                                                         | example                                                    |
| --------- | ------------------------------------------------------------- | ---------------------------------------------------------- |
| `_key`    | the fragment ID                                               | `it.vedph.token-text-layer:fr.it.vedph.comment@0`          |
| `_target` | pointers to all the segments                                  | `base-text.xml#seg3 base-text.xml#seg4 base-text.xml#seg5` |
| `_from`   | pointer to the first (or unique) segment                      | `base-text.xml#seg3`                                       |
| `_to`     | pointer to the last segment, only when there is more than one | `base-text.xml#seg5`                                       |

Pointers include the name of the text file, because each layer is in its own file. You can change this part with the `TextUri` option of the [composer](components/composers#fsteioffitemcomposer).

In the rare case of a fragment without any segment (e.g. because a custom filter removed them), only `_key` is added, and a warning is logged.

So, there are two ways of rendering a layer:

1. **via configuration only**: use the generic [XSLT-based renderer](components/json-renderers#xslt-json-renderer) for any type of annotation, like comments. The script just has to copy the pointers into its output, e.g. `<note target="{_target}">`.
2. **via code**: use a specialized renderer. This is the case of the [TEI stand-off apparatus](components/json-renderers#tei-stand-off-apparatus-json-renderer), which is the core layer of a critical text, and has the most complex structure. It produces an `app` for each fragment, using `from` and `to` to link it to the text. In TEI this is known as the _double end-point_ method, with an external apparatus.

See the [sample](samples/tei-standoff) for a full example with its configuration.

All this processing happens in the context of an item composer component (`IItemComposer` interface), which handles one item at a time, orchestrating the rendition of its parts. Like all the other components, these components are configured specifying their text flattener and renderer, and their layer parts renderers. A file-based version of these components can then write into parallel streams the different flows of TEI code produced by the renderers: one for text, and one for each of the layers.

## Embedded Apparatus

When the only layer to render is a critical apparatus, we can embed it in the text. In this case the text tree has a node for each segment of the text, which is linked either to a single apparatus fragment or to none. So, the renderer just walks the linear tree from top to bottom: for each node linked to no fragment, it outputs its text; else, it outputs an `app` element with all the entries of the fragment. A fragment might be linked to more nodes, when it crosses the end of a line or other layers split its text: in this case, all its nodes are rendered by a single `app`. Entries are mapped like this:

- an accepted entry (`isAccepted`) is rendered with `lem`, whose content is the text of the segment. When there is no accepted entry, `lem` is the first entry whose reading is exactly equal to the text, if any, with its own witnesses; else, a `lem` with just the text is added, or the base text would be lost. As TEI allows a single `lem`, which must come first, the first accepted entry always precedes the others, and any further accepted entry is a `rdg`. The `n` attribute always is the original position of the entry.
- any other entry is rendered with `rdg`, whose content is the variant. When the entry is an addition before or after the text, the content is the full reading, i.e. both the text and its addition: e.g. adding `et` before `deliciae` gives `et deliciae`. The same happens when the entry has a _subrange_ (`subrange`), i.e. it refers only to some of the words of the annotated text: these are specified by their ordinal number (`2`), or by the first and last numbers (`2-3`), where words are separated by spaces. So, for the text `de nominibus dubiis`, an entry with subrange `1`:
  - replacing the word with `a` gives `a nominibus dubiis`;
  - adding `incipit` before it gives `incipit de nominibus dubiis`;
  - omitting it gives `nominibus dubiis`. This is not an empty reading, so it does not get the type for omissions (`ZeroVariantType`).
- the tag of an entry is rendered with `type`. For omissions, when `ZeroVariantType` is set, this is the `type` and the tag is the `subtype`.
- when a witness has variants for different words in more entries of the same fragment, they are [combined](#combined-readings) in a single `rdg`.
- witnesses are rendered with attribute `wit`, and authors with attribute `resp`. In both cases each value is prefixed by `#`, so that the output refers to identifiers defined elsewhere (typically in the TEI header, which you can add to the template for the document's head).
- annotations about each witness are rendered with `witDetail`, and those about each author with `note`, as in TEI `witDetail` is only for witnesses. Both use `target` to point to their `lem` or `rdg`.
- an entry which is just a note (its type is note, and it is not accepted) is rendered with `note`, or with `witDetail` when it has witnesses. It's not an empty `rdg`, because this would mean an omission.
- notes are rendered with `note` inside `lem` or `rdg`.

For instance, the text `illuc unde negant redire quemquam` might be rendered like this (`ITEMID` is the GUID of the item):

```xml
<p source="^ITEMID" n="1" xmlns="http://www.tei-c.org/ns/1.0">
  <app n="1">
    <lem n="1" wit="#O1">illuc</lem>
    <rdg n="2" wit="#O #G #R">illud</rdg>
    <rdg n="3" resp="#Fruterius">illic</rdg>
  </app>
  unde negant redire
  <app n="2">
    <lem n="1" wit="#O #G">quemquam</lem>
    <rdg n="2" wit="#R">umquam</rdg>
  </app>
</p>
```

### Combined Readings

An entry with a subrange tells the variant for some words only. So, when a witness has more of these entries in the same fragment, its text is got only by combining them. For instance, say that the text is `de nominibus dubiis`, and we have these entries:

- entry 1: subrange `1`, value `a`, witnesses A and B;
- entry 2: subrange `3`, value `dubii`, witnesses A and C.

The output is:

```xml
<app n="1">
  <lem>de nominibus dubiis</lem>
  <rdg n="1" wit="#B">a nominibus dubiis</rdg>
  <rdg n="1 2" wit="#A">a nominibus dubii</rdg>
  <rdg n="2" wit="#C">de nominibus dubii</rdg>
</app>
```

The combined reading has the numbers of all its entries in `n`, and all their notes. An entry whose witnesses are all in combined readings is not rendered on its own. Entries equal to the base text (or accepted) add nothing to the reading, so the witness is not both in `lem` and in a `rdg`.

The entries of a witness are combined only when:

- all of them have a valid subrange;
- no word is in more than one subrange. Else, they are alternatives, like the text before and after a correction;
- they have the same tag, and the same note about the witness (usually none). A different note might tell that one of the variants was corrected, so that they never were together in the text.

In any other case, the witness is listed in each of its readings. Authors are never combined, because conjectures about different words might be independent proposals.

This logic is in `ApparatusVariantBuilder`, which gets the list of variants from a fragment, and is shared by all the TEI strategies. You can use it in your own components.

### Entries Crossing Lines

When an entry crosses the end of a line, there is a single `app`, placed in the line where the entry starts, whose `lem` has an `lb` for each line end. The next block has what remains of the last line, if any. For instance, this is the output for an entry from `b` to `c` in a text with lines `a b` and `c d`:

```xml
<p n="1">a <app n="1"><lem>b<lb n="2"/>c</lem><rdg n="1" wit="#O">x</rdg></app></p>
<p n="2"> d</p>
```

See the [sample](samples/tei-simple) for a full example with its configuration.

## Parallel Segmentation

In parallel segmentation the focus is on the versions of the text: in each point where they differ, all of them are found side by side, so that you can get the full text of any version from the output.

Usually, an apparatus does not provide this information explicitly. Its base text is the established critical text, and its entries record either the variants which were discarded, found in some witnesses or conjectured by scholars, or any sort of comment. So, if a witness is not mentioned at some point, this typically means that it has the same text of the edition.

Thus, the output is an [embedded apparatus](#embedded-apparatus) where each `app` lists all the witnesses: those without a variant are added to its `lem`. These are the _implicit_ witnesses:

- by default, they are all those found in the apparatus of the item. You can provide the full list when some witness might have no variant at all in an item, or a different list for each item when some witnesses lack a portion of the text.
- a witness having just a note is implicit too, because a note is not a variant.
- authors are never implicit: a conjecture about a passage tells nothing about all the others.
- you can turn this off when you can't assume that the witnesses not mentioned agree with the text. In this case, only what is explicitly found in the apparatus is output.

If a witness is found in more variants of the same passage (e.g. before and after correction), it is listed in each of them, usually with its `witDetail`.

See the [renderer](components/text-tree-renderers#tei-apparatus-parallel) for its options. This renderer uses the base text only. Should you need a tree having a branch for each version, e.g. for a custom renderer, there is a [tree filter](components/text-tree-filters#apparatus-parallel) which merges all the versions into it.

Such a tree is not limited to apparatus: any source of multiple versions can be merged into it, and then rendered. This is the connection with [GVE](https://vedph.github.io/gve-doc/), which uses the same models for a totally different source.

See the [sample](samples/tei-simple-ps) for a full description of this process.
