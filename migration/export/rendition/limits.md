---
title: "Current Limits" 
layout: default
parent: Rendition
nav_order: 9
---

# Current Limits

- [Current Limits](#current-limits)
  - [Configuration](#configuration)
  - [Text Tree](#text-tree)
  - [Embedded Apparatus](#embedded-apparatus)
  - [Stand-off](#stand-off)
  - [Other](#other)

This page lists the known differences between the concepts described in this documentation and their implementation in version 18.2.1. All of these were checked by running the code, except for those marked with 📖, which result from reading it only.

## Configuration

- **composite filter**: it cannot be used from JSON, because there is no way of specifying its inner component. 📖

## Text Tree

- the [apparatus parallel](components/text-tree-filters#apparatus-parallel) filter:
  - after a branching point, some nodes get version tags which do not belong to them (see the [example](samples/tei-simple-ps-binary#differences-in-the-actual-output)). So, the text of a version got from its tags can be wrong. This has no effect on the builtin TEI renderers.
  - an entry spanning more segments (e.g. because it crosses the end of a line) is repeated for each of them. 📖
- after splitting lines, the resulting nodes keep the ID of the original node, which is no longer unique.

## Embedded Apparatus

- entries of the same layer are not expected to overlap: adding a fragment to a layer part (`AddFragment`) removes any other fragment overlapping it. If data from other sources have overlapping entries, the shared text is repeated. 📖

## Stand-off

- **apparatus**: `GroupId` of apparatus entries is not rendered, whatever the strategy. 📖
- **apparatus subranges**, whatever the strategy:
  - when the entries of a witness cannot be [combined](tei#combined-readings), e.g. because of different notes, the witness is listed in more readings, and each of them has only one of its variants.
  - the `app-parallel` filter does not combine entries: for each witness, it uses the first one only. This has no effect on the builtin TEI renderers.
  - a subrange which is not valid (e.g. `x` or `3-2`) or exceeds the annotated text is ignored without warnings, and the entry is treated as referring to the whole text.
  - the subrange of an entry which is just a note is not rendered.
- text and layers are always in separate documents.

## Other

- the apparatus renderers and filters work only with token-based layers. 📖
