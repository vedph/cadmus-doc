---
title: "Sample: Parallel Segmentation" 
layout: default
parent: "Rendering Configuration"
nav_order: 2
---

# Rendering Sample - Simple TEI with Parallel Segmentation

- [Rendering Sample - Simple TEI with Parallel Segmentation](#rendering-sample---simple-tei-with-parallel-segmentation)
  - [Flattening](#flattening)
  - [Rendering](#rendering)
  - [Configuration](#configuration)
  - [Sample Output](#sample-output)
  - [Merging Versions into a Tree](#merging-versions-into-a-tree)

In this rendering example, we want to output a TEI document with just the apparatus layer; but this time we want to represent all the versions of a text, as defined by the apparatus, while avoiding overlap, adopting the so-called _parallel segmentation method_.

In this method, the texts compared are split into matching segments in synch with one another. Whenever there is a branching, we wrap variants in an `app` element, including each one in `rdg` (or in `lem` when this is a preferred variant). This makes it easy to compare different readings side by side, and also to extract the full text of any witness (or version, in our scenario).

Of course, its drawback is that this encoding may quickly become highly nested and redundant; and there might be issues when trying to adopt different levels of granularity in segmenting text, because we need to keep the branches in synch.

While high nesting and redundancy can be mitigated by generating XML encoding via software, like we are doing here, segmentation issues are effectively resolved by the flattening process.

Consider a text like this, where I underline the portion corresponding to a first apparatus fragment with A, and that corresponding to a second apparatus fragment with B:

```txt
illuc unde negant redire quemquam
AAAAA                    BBBBBBBB
```

The fragments linked to the apparatus layer are:

- fragment 0:
  - entry 0 (note to `illuc`): witnesses=`O1`;
  - entry 1 (replacement): value=`illud`, witnesses=`O`, `G`, `R`;
  - entry 2 (replacement): value=`illic`, authors=`Fruterius`.
- fragment 1:
  - entry 0 (note to `quemquam`): witnesses=`O`, `G`;
  - entry 1 (replacement): value=`umquam`, witnesses=`R`.

So here (assuming that we have fully provided all the variants in the apparatus) we are encoding these versions of the text:

- `O1`: illuc unde negant redire quemquam.
- `O`: illud unde negant redire quemquam.
- `G`: illud unde negant redire quemquam.
- `R`: illud unde negant redire umquam.
- `Fruterius`: illic unde negant redire quemquam.

## Flattening

As we are selecting only the apparatus layer fragment, our flattened tree will just reflect the segmentation derived from it (I mark with `FR0` and `FR1` the nodes linked to those fragments):

```mermaid
graph TB;

root --> 1[illuc FR0]
1 --> 2[ unde negant redire ]
2 --> 3[quemquam FR1]
```

## Rendering

The renderer walks the linear tree, and outputs the text of each node not linked to any fragment, and an `app` element for the others. This works like in the [embedded apparatus](../tei#embedded-apparatus), but here each `app` must have all the witnesses. So:

1. all the witnesses found in the apparatus of the item are collected: `O1`, `O`, `G`, `R`.
2. for each fragment, the witnesses not found in any of its readings are added to `lem`. This happens for `O1` in fragment 1, where the apparatus tells nothing about it; so, we assume that it has the same text of the edition.

Instead `Fruterius` is an author, and thus is found only in the fragment having that conjecture.

## Configuration

The configuration is similar to that used for the [embedded apparatus](tei-simple); what changes is just the tree renderer (and the head, which declares the encoding method):

```json
{
  "ItemIdCollector": {
    "Id": "it.vedph.item-id-collector.mongo",
    "Options": {
      "FacetId": "text"
    }
  },
  "TextPartFlatteners": [
    {
      "Keys": "it.vedph.token-text",
      "Id": "it.vedph.text-flattener.token"
    }
  ],
  "TextTreeFilters": [
    {
      "Keys": "block-linear",
      "Id": "it.vedph.text-tree-filter.block-linear"
    }
  ],
  "TextTreeRenderers": [
    {
      "Keys": "tei",
      "Id": "it.vedph.text-tree-renderer.tei-app-parallel",
      "Options": {
        "BlockElements": {
          "default": "tei:p"
        }
      }
    }
  ],
  "ItemComposers": [
    {
      "Keys": "default",
      "Id": "it.vedph.item-composer.tei.fs",
      "Options": {
        "TextPartFlattenerKey": "it.vedph.token-text",
        "TextTreeFilterKeys": ["block-linear"],
        "TextTreeRendererKey": "tei",
        "TextHead": "<TEI xmlns=\"http://www.tei-c.org/ns/1.0\"><teiHeader><fileDesc><titleStmt><title>Sample</title></titleStmt><publicationStmt><p>Not published.</p></publicationStmt><sourceDesc><p>Undisclosed.</p></sourceDesc></fileDesc><encodingDesc><variantEncoding method=\"parallel-segmentation\" location=\"internal\"/></encodingDesc></teiHeader><text><body>",
        "TextTail": "</body></text></TEI>"
      }
    }
  ]
}
```

In this sample `Fruterius`, `O`, `G`, etc. should be defined in the header, as they are the targets of `wit` and `resp`. Add their definitions to `TextHead`.

If an older configuration also has the `app-parallel` filter, it still works, but you can remove it.

## Sample Output

This is the output for the above text (I reformatted it to make it more readable; `ITEMID` is the GUID of the item):

```xml
<p source="^ITEMID" n="1" xmlns="http://www.tei-c.org/ns/1.0">
  <app n="1">
    <lem n="1" wit="#O1">illuc</lem>
    <rdg n="2" wit="#O #G #R">illud</rdg>
    <rdg n="3" resp="#Fruterius">illic</rdg>
  </app>
  unde negant redire
  <app n="2">
    <lem n="1" wit="#O #G #O1">quemquam</lem>
    <rdg n="2" wit="#R">umquam</rdg>
  </app>
</p>
```

To get the text of a witness, just pick from each `app` the reading having it in `wit`.

## Merging Versions into a Tree

The approach above is fine for TEI, where all what matters is which sources have which reading at each point. Other outputs might rather need the full text of each version, as a whole. For them, the export pipeline can also merge all the versions into a single tree, which is then consumed by your own renderer.

This is done by a version merging filter ([apparatus parallel](../components/text-tree-filters#apparatus-parallel)) which builds a new tree starting from a blank root node, and then adding one version of the text at a time, deducing it from combining the base text with the apparatus. Whenever it adds a version, it walks across the existing nodes until there is a variant; at that point, the last matching node will get a new child node with that variant.

Of course, given that in a tree each node can have only 1 parent, this means that whenever we branch we must duplicate all the successive nodes for that branch.

The result is (see [this page](tei-simple-ps-binary) for a step by step example of merging, using a binary tree):

```mermaid
graph TB;

root --> illuc[illuc FR0]
root --> illud[illud FR0]
root --> illic[illic FR0]
illuc --> ue1[ unde negant redire ]
illud --> ue2[ unde negant redire ]
illic --> ue3[ unde negant redire ]
ue1 --> quemquam1[quemquam FR1]
ue2 --> quemquam2[quemquam FR1]
ue2 --> umquam[umquam FR1]
ue3 --> quemquam3[quemquam FR1]
```

Each node is also tagged with the versions it belongs to. Tags are stored in the node's features, all named `tag`; their value is the source identifier, prefixed by `w:` for witnesses and `a:` for authors, or an empty string for the base text. For instance, the node for `illud` has tags `w:O`, `w:G`, `w:R`. So, you can get the text of any version by walking down the tree and picking only the nodes with its tag.

Here we have projected the variants from apparatus fragments to each node: whenever some text is followed by more than a single variant, it branches into many children, one per variant.

So, we may multiply the number of children at each level: for instance, from the root node at level 1 we have 3 children for 3 variants (illuc, illud, illic). Yet, it's important to note that the tree's depth remains the same as the original linear tree, where each depth level corresponds to a segment, linked to 0 or 1 apparatus fragments.

We can thus say that (skipping the root level 1 and counting downwards):

- level 2 corresponds to the segment linked to fragment 0.
- level 3 corresponds to the segment not linked to any fragments.
- level 4 corresponds to the segment linked to fragment 1.

This way, the texts which can be constructed by walking across all the branches from top to bottom are all parallel, segment by segment (=level by level). This is the same logic of the parallel segmentation method.

⚠️ Currently, some nodes get additional tags which do not belong to them (see the [limits](../limits#text-tree)).

This filter was designed for integration and flexibility:

- the filtering process implies an explicit generation of each text version, implicitly defined by the apparatus. Detaching this logic from a hypothetical direct renderer (which directly generates XML from the flattened tree, bypassing filters) and isolating it in a filter allows us to reuse it in other contexts.

- the export pipeline used here is not limited to sources like Cadmus layered texts. In these texts, we start from a base text whose portions are variously linked to layers of annotations. In other projects, like [GVE](https://vedph.github.io/gve-doc/), we start from a graph-like structure representing multiple versions of a text at the same time. There, each text version is built dynamically by walking the graph according to version metadata set in the edges. So, there is no base text linked to annotations to start with; rather, there is an unordered set of text nodes, variously linked to build different sequences. Yet, this structure can be conveyed into this pipeline using the merge logic shared by merge filters like the one cited above: the merger will just start with a blank root node, and build it branch by branch whenever a new version is added. So, the graph there will be the source of versions, and adding them one after another to the merger will get us our tree. Once this is done, the pipeline will continue with all the components we need to build our desired output.
