---
title: "Text Tree Renderers" 
layout: default
parent: "Rendition Architecture"
nav_order: 6
---

# Text Tree Renderers

- [Text Tree Renderers](#text-tree-renderers)
  - [Payload (Linear)](#payload-linear)
  - [XML Options](#xml-options)
  - [TEI Apparatus (Linear)](#tei-apparatus-linear)
  - [TEI Apparatus (Parallel)](#tei-apparatus-parallel)
  - [TEI Stand-off (Linear)](#tei-stand-off-linear)
  - [Plain Text](#plain-text)

>💡 Under its `Options`, any renderer can have a `FilterKeys` property which is an array of filter keys, representing the [text filters](renderer-filters) used by that renderer, to be applied in the specified order.

## Payload (Linear)

👉 Render a string representing a JSON array, using as items the nodes payloads from a linear tree. The array may directly include payloads as items, or (default) arrays which in turn include payloads, where each inner array represents a line of the original text. This can be used for single branch trees and the output is typically targeted to frontend UI components which should render rows of blocks (or just blocks) of text with links to fragments.

- 🔑 `it.vedph.text-tree-renderer.payload-linear`
- options:
  - `FlattenLines`: true to flatten the original lines, i.e. do not render an array of arrays, where each node is inside the inner array up to the end of the line, but rather an array of nodes, discarding line breaks.

For instance, this is the output for the two lines `a b` and `c`, without any annotation:

```json
[
  [
    {
      "SourceId": 0,
      "Text": "a b",
      "Features": [{ "Name": "eol-tail", "Value": "1" }],
      "Payloads": [{ "Start": 0, "End": 4, "FragmentIds": [], "Text": "a b\nc" }]
    }
  ],
  [
    {
      "SourceId": 0,
      "Text": "c",
      "Payloads": [{ "Start": 0, "End": 4, "FragmentIds": [], "Text": "a b\nc" }]
    }
  ]
]
```

## XML Options

All the TEI renderers share these options:

- `BlockElements`: an object where each key is a block type, and its value is the name of the element used for it. The block type comes from the `block-type` metadatum in the [context](../architecture#rendering-context), and is `default` when not specified. The default value of this option has a single key `default` with value `tei:p`. If the block type is not found among the keys, an error is raised.
- `RootElement`: the name of the root element used to build the output. Default is `tei:div`.
- `IsRootIncluded`: true to include the root element in the output. By default it's false, and only its content is included.
- `IsIndented`: true to indent the output. Use it only for diagnostic purposes, because it adds whitespace.
- `DefaultNsPrefix`: the prefix to use for the default namespace. Default is `tei`.
- `Namespaces`: an optional list of namespace prefixes and values in the form `prefix=namespace`, like e.g. `tei=http://www.tei-c.org/ns/1.0`.
- `GroupHeadTemplate`, `GroupTailTemplate`: templates for the code to add at the start and end of each group of items. Placeholders in curly braces refer to the [context metadata](../architecture#rendering-context), e.g. `<div n="{item-group}">` and `</div>`. The rules are:
  - the head is added before the first rendered item of the group, and the tail after the last one, both in the text flow. A group without any rendered item has neither of them.
  - the head uses the metadata of the first rendered item of the group; the tail, those of the last one.
  - items without a group are not wrapped.
  - a group ends when the next item has a different one; so, items must be sorted by group, or the same group will be opened more than once.
  - text filters of the renderer are not applied to heads and tails.

In their output, each block element has:

- `source`: the ID of the item, prefixed by `^`.
- `n`: the ordinal number of the block in the item.

As each item is rendered as a standalone XML fragment, its first-level elements declare the TEI namespace. When these fragments are included in a document which already declares it, you can remove it with a [replace](renderer-filters#replace) filter as shown in the [sample](../samples/tei-simple).

## TEI Apparatus (Linear)

👉 Render TEI with a single apparatus layer, embedded in the text. See [embedded apparatus](../tei#embedded-apparatus).

- 🔑 `it.vedph.text-tree-renderer.tei-app-linear`
- options: the [XML options](#xml-options), and:
  - `NoItemSource`: true to omit the `source` attribute with the item's ID. This is useful for diagnostic purposes or for resolving links in a filter; if you don't need it, omitting it produces a smaller output.
  - `NoNAttribute`: true to omit the `n` attribute in `app`, `lem`, and `rdg`.
  - `WitDetailAsChild`: true to render `witDetail` (or `note` for authors) as a child of `lem` or `rdg`, rather than as a sibling (which is the recommended option).
  - `ZeroVariantType`: the value of the `type` attribute to add to `rdg` when its full reading has no text, meaning an omission. If the entry has a tag, which usually is the `type`, in this case it becomes the `subtype`, because in TEI `type` is a single word: e.g. `<rdg type="omissio" subtype="margin"/>`. If not set, nothing is added for omissions.
  - `AdditionSeparator`: the separator between the text and an [addition](../tei#embedded-apparatus) before or after it. Default is a space; set it to an empty string when additions are parts of words. It is never added when there is already a space.
  - `WitReplacements`: an object used to rename or remove witnesses. Each property is a witness, and its value is its replacement; if this is empty, the witness is ignored. For instance, you can treat `O1` as `O`.
  - `AuthReplacements`: the same for authors.

This must be used with a linear tree, including an apparatus layer on a token-based text. Other layers are ignored.

## TEI Apparatus (Parallel)

👉 Render TEI with parallel segmentation, i.e. an embedded apparatus where each `app` has all the witnesses. See [parallel segmentation](../tei#parallel-segmentation).

- 🔑 `it.vedph.text-tree-renderer.tei-app-parallel`
- options: all those of the [linear](#tei-apparatus-linear) renderer, and:
  - `Witnesses`: an array with the identifiers of all the witnesses. If not set, these are collected from the apparatus of each item.
  - `NoImplicitWitnesses`: true to output only the witnesses found in the apparatus entries, without adding the others to `lem`.

When witnesses vary among items, their list can be set by a [context supplier](suppliers) with key `witnesses`, and the identifiers separated by spaces. This has precedence over the `Witnesses` option. For instance, if flag 16 marks the items missing from witness `R`, you can configure the flag supplier like this (again, this is fine when items have at least one flag):

```json
{
  "Keys": "witnesses",
  "Id": "it.vedph.renderer-context-supplier.flag",
  "Options": {
    "On": {
      "16": "witnesses=O G"
    },
    "Off": {
      "16": "witnesses=O G R"
    }
  }
}
```

The renderer uses the base text, from a linear tree. If the tree has branches, because it was built by the [apparatus parallel](text-tree-filters#apparatus-parallel) filter, its first branch is used, as this is the base text. So, this filter is not required; and its `WitReplacements` and `AuthReplacements` have no effect here: set them in the renderer.

>Up to version 18.2.1, this renderer required the filter, and its output had no witnesses and no lines.

Both the apparatus renderers derive from `TeiAppTextTreeRenderer`, which you can use to [create your own](../develop#text-tree-renderer): override `GetApparatusPart` to get the apparatus from another part, `GetTextNodes` to pick the nodes with the text, and `OnAppBuilt` to change each `app` element.

## TEI Stand-off (Linear)

👉 Render the base text from a linear tree into a TEI segmented text using `seg`, each with its [unique ID](../tei#linking-layers-to-text), so that it can be targeted by annotations. Only the nodes linked to at least one fragment are wrapped in `seg`. See [stand-off notation](../tei#stand-off-notation).

- 🔑 `it.vedph.text-tree-renderer.tei-off-linear`
- options: the [XML options](#xml-options).

## Plain Text

👉 Render the base text as plain text, one line after another, ignoring all its annotations.

- 🔑 `it.vedph.text-tree-renderer.txt-linear`
- options:
  - `LineEnd`: the text to add at the end of each line, except for the last one. Default is a newline. Use e.g. a space to join all the lines.
  - `ItemEnd`: the text to add at the end of each item. Default is a newline.
  - `GroupHeadTemplate`, `GroupTailTemplate`: see [XML options](#xml-options).

This is typically used with the [plain text composer](composers#fsplaintextitemcomposer): see the [sample](../samples/plain-text). If you need something more complex, you can [write your own renderer](../develop#text-tree-renderer).
