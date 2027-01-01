---
title: "Text Tree Filters" 
layout: default
parent: "Rendition Architecture"
nav_order: 5
---

# Text Tree Filters

- [Text Tree Filters](#text-tree-filters)
  - [Block (Linear)](#block-linear)
  - [Merge (Linear)](#merge-linear)
  - [Apparatus (Parallel)](#apparatus-parallel)
  - [Composite](#composite)

>Linear filters are those filters working on "linear" trees, i.e. those trees having a single branch.

The block, merge and composite filters are generic: they are found in `Proteus.Rendering`.

## Block (Linear)

👉 Split nodes at every occurrence of a LF character. Whenever a node is split, the resulting nodes have the same payload except for the text; the original node text is copied only up to the LF excluded; a new node with text past LF is added if this text is not empty, and this new right-half node becomes the child of the left-half node and the parent of what was the child of the original node.

- 🔑 `it.vedph.text-tree-filter.block-linear`

All the nodes before a LF get a feature named `eol-tail`, and no LF is left in the text. This is the feature used by renderers to start a new block; so, this filter is practically always required.

A blank line becomes a node with an empty text and the `eol-tail` feature, even when it is the first line. So, there is always one `eol-tail` for each LF, and by counting them renderers get the original line numbers.

## Merge (Linear)

👉 Merge adjacent nodes when they have the same values for a specified set of features. The merged node gets the text of all the merged nodes and the features of all of them.

- 🔑 `it.vedph.text-tree-filter.merge-linear`
- options:
  - `Features`: an array with the names of the features to compare. If not specified, all the features are compared.
  - `ValueFilters`: an array of replacements applied to the values of features before comparing them. This is used to ignore a part of these values. Replacements have no effect on the values in the output. Each has these properties:
    - `IsRegex`: true if `Find` is a regular expression.
    - `Find`: the text or expression to find.
    - `Replace`: the replacement.
  - `BreakAtLF`: true (default) to always stop merging after a node ending with LF.

This is used when the source tree has smaller nodes than required. In Cadmus text segments already have their maximum extent, so that usually you do not need it; it is essential in [GVE](https://vedph.github.io/gve-doc/), where the source tree has a node for each character.

## Apparatus (Parallel)

👉 Convert a linear tree into a tree with a branch for each version of the text, as deduced from its apparatus layer. See the [sample](../samples/tei-simple-ps#merging-versions-into-a-tree) for its logic.

>The builtin [TEI renderer](text-tree-renderers#tei-apparatus-parallel) for parallel segmentation does not need this filter. Use it for custom components requiring a tree of versions, but see its [limits](../limits#text-tree).

- 🔑 `it.vedph.text-tree-filter.app-parallel`
- options:
  - `WitReplacements`: an object used to rename or remove witnesses. Each property is a witness, and its value is its replacement; if this is empty, the witness is ignored. For instance, you can treat `O1` as `O`.
  - `AuthReplacements`: the same for authors.
  - `SortSources`: true to sort sources alphabetically before merging their versions. By default, versions are merged in the order their sources are found in the text.
  - `AdditionSeparator`: the separator between the text and an addition before or after it, as the text of a version with an addition includes both (e.g. `et deliciae`). Default is a space; set it to an empty string when additions are parts of words. It is never added when there is already a space.
  - `IsBinary`: true to limit the children of each node to two, by adding blank fork nodes ([sample](../samples/tei-simple-ps-binary)).

Each node in the resulting tree has one or more `tag` features, one for each version it belongs to. The value of the tag is:

- an empty string for the base text.
- `w:` followed by the ID of a witness.
- `a:` followed by the name of an author.

When a source is not mentioned in a fragment, its version has the base text for the corresponding segment. So, the output is fully reliable only when the apparatus is positive, i.e. lists all the sources for each variant.

If the item has no apparatus layer the tree is not changed.

## Composite

👉 Apply another filter to each of the children of the root node, when each of them is the root of a distinct tree. This allows linear filters to work on a set of linear trees, collected under the same root.

- 🔑 `it.vedph.text-tree-filter.composite`

Each subtree root has a feature named `sub-id` with its identifier. The inner filter is another filter of the configuration:

- ⚙️ options:
  - `InnerKey`: the key of the filter to apply to each subtree, among those in `TextTreeFilters`. This is required. If that filter is disabled, the composite filter has no effect.

For instance, here the composer uses filter `versions`, which splits the lines of each subtree:

```json
{
  "TextTreeFilters": [
    {
      "Keys": "block-linear",
      "Id": "it.vedph.text-tree-filter.block-linear"
    },
    {
      "Keys": "versions",
      "Id": "it.vedph.text-tree-filter.composite",
      "Options": {
        "InnerKey": "block-linear"
      }
    }
  ]
}
```

To apply more filters, define a composite for each of them, and list their keys in the composer.

In Cadmus no builtin component outputs more trees under the same root, so this filter is useful only with your own components. In the same way, you can create a composite renderer, which renders each subtree with its inner renderer and arranges the results: derive it from `CompositeTextTreeRenderer<string>`, implement `ICadmusTextTreeRenderer`, and set its `InnerKey` in the configuration.

The composite filter is used by [GVE](https://vedph.github.io/gve-doc/), where each subtree is a version of the text.
