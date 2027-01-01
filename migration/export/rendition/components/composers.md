---
title: "Item Composers" 
layout: default
parent: "Rendition Architecture"
nav_order: 9
---

# Item Composers

- [Item Composers](#item-composers)
  - [Common Options](#common-options)
  - [FSPlainTextItemComposer](#fsplaintextitemcomposer)
  - [FSTeiItemComposer](#fsteiitemcomposer)
  - [FSTeiOffItemComposer](#fsteioffitemcomposer)

An item composer orchestrates all the other components to render each item, and writes their output. All the builtin composers write to files: the `FS` prefix in their name means "file system".

## Common Options

These options connect the composer to the other components in the [configuration](../config#keys-and-references):

- `ContextSupplierKeys`: an array with the keys of context suppliers.
- `TextPartFlattenerKey`: the key of the text part flattener.
- `TextTreeFilterKeys`: an array with the keys of text tree filters, in the order they must be applied.
- `TextTreeRendererKey`: the key of the text tree renderer. This is required.
- `JsonRendererKeys`: an array with the keys of JSON renderers.
- `LayerKeys`: an array with the layers to include in the output. If not specified, all the layers are included; an empty array includes none. Each layer is identified by the role ID of its part (e.g. `fr.it.vedph.apparatus`), or by its type ID and role ID, separated by a colon (e.g. `it.vedph.token-text-layer:fr.it.vedph.apparatus`). The match is exact: so, for a layer having its own role, like `fr.it.vedph.comment:scholarly`, you must specify it in full.

Layers which are not included have no effect on the text either: their annotations do not split it into segments. In the [stand-off composer](#fsteioffitemcomposer), a layer also requires its renderer in `JsonRendererKeys`. A key which is not the ID of a layer is an error, while a key which does not match any layer in the exported items is logged as a warning, if the host application sets the `Logger` of the composer. The CLI tool shows it in the console, and writes it to its log file.

All the heads and tails in the options of the composers are templates, where placeholders between curly braces refer to the [context metadata](../architecture#rendering-context), e.g. `{item-title}`. A head is written when its file is created, so it has access to the metadata of the first item written to that file. Tails are written when closing the composer, when there are no item metadata, except for those of the [plain text composer](#fsplaintextitemcomposer).

If `OutputDirectory` is not specified, the plain text composer uses the desktop, and the TEI composers use the current directory.

## FSPlainTextItemComposer

- 🔑 `it.vedph.item-composer.txt.fs`
- format: `txt`
- output: file system
- options:
  - `TextHead`, `TextTail`: start and end of each file. Placeholders in the head refer to the first item of the file, and those in the tail to the last one.
  - `ItemHead`, `ItemTail`: text to add before and after each item.
  - `ItemGrouping`: true to create a new file whenever the item's group changes. The file is named after the group ID. When false, there is a single file.
  - `OutputDirectory`

Plain text item composer, exporting plain text from a text item into a single file, or one file per items group.

It is usually combined with the [plain text renderer](text-tree-renderers#plain-text). Some details:

- without grouping, the file is named after the title of the first item.
- with grouping, items without a group are written to a file named after the title of the first of them.
- characters not allowed in file names are replaced by `_` in group IDs, and removed from titles.
- items should be sorted by group. If a group is found again after another one, or if two groups would have the same file name, a numeric suffix is added to the name (e.g. `1-002_2.txt`), so that no file is overwritten, and a warning is logged.
- a group whose items have no text has no file.

## FSTeiItemComposer

- 🔑 `it.vedph.item-composer.tei.fs`
- format: `TEI`
- output: file system
- options:
  - `TextHead`, `TextTail`: start and end of the file.
  - `OutputDirectory`

TEI text item composer, exporting TEI from a text item into one file, named `base-text.xml`.

## FSTeiOffItemComposer

- 🔑 `it.vedph.item-composer.tei-standoff.fs`
- format: `TEI`
- output: file system
- options:
  - `TextHead`, `TextTail`: start and end of the text file. By default they provide a whole TEI document with a minimal header.
  - `LayerHead`, `LayerTail`: start and end of each layer file. By default they provide a whole TEI document with a minimal header (including the declaration of the `variantEncoding` method), and a `standOff` element. You can use `{flow-key}` for the role ID of the layer.
  - `TextUri`: the URI of the text, prepended to all the pointers from layers to text. Default is the name of the text file (`base-text.xml`). Use an empty string if you are going to merge all the files into a single document.
  - `OutputDirectory`

TEI stand-off text item composer, exporting TEI from a text item with layers into a set of files: `base-text.xml` for the text, and one file for each layer type, named after its role ID (e.g. `fr.it.vedph.comment.xml`; characters not allowed in a file name, and `:`, become `_`). Each layer part is rendered by the JSON renderer whose key is equal to its type ID and role ID; layers without a renderer are ignored, both in the text and in the output files.

The composer also adds to each fragment the [pointers to its text](../tei#linking-layers-to-text). See the [sample](../samples/tei-standoff).

>Up to version 18.2.1, layer files were not created, and the default heads were not valid TEI.
