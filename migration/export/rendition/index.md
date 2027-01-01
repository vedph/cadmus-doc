---
title: "Rendition" 
layout: default
parent: Export
nav_order: 6
---

# Rendition

Data rendition in Cadmus is used for:

- exporting a subset of data into text-based formats, like XML (mostly TEI), HTML, plain text, etc.
- building data preview in the editor UI.

Both are applications of a single rendition process: data objects are selected, recombined into a tree, and the tree is materialized into some text-based format. All the components in this process can be replaced, and most of them are chosen and configured in a JSON document.

## Pages

- [architecture](architecture): the concepts, the stages of the process, and the data passed from each stage to the next one. Start here.
- [configuration](config): the JSON document which selects and configures components, and how it is consumed.
- [TEI strategies](tei): how to choose between stand-off, embedded apparatus and parallel segmentation.
- [components](components/index): reference of all the builtin components with their options.
- [extending rendition](develop): how to run the process from code and write your own components.
- [Cadmus UI](cadmus-ui): how the editor uses rendition for its previews.
- [current limits](limits): known gaps between the concepts described here and their implementation.
- samples:
  - [TEI with embedded apparatus](samples/tei-simple)
  - [stand-off TEI](samples/tei-standoff)
  - [TEI with parallel segmentation](samples/tei-simple-ps), and its [step by step merge](samples/tei-simple-ps-binary)
  - [plain text](samples/plain-text)
  - [note preview](samples/ui-note)
  - [apparatus preview](samples/ui-apparatus)

## Code

This documentation refers to version 18.2.1 of these libraries, all found in the [Cadmus](https://github.com/vedph/cadmus) solution:

| library | content |
| --- | --- |
| `Proteus.Rendering` | generic models and logic, independent from Cadmus: segments, trees, generic filters, base renderers, rendering context. Also used by [GVE](https://vedph.github.io/gve-doc/). |
| `Cadmus.Export` | Cadmus-specific logic: factory, item composers, flatteners, JSON renderers, text filters, previewer. |
| `Cadmus.Export.ML` | components targeting markup languages, mostly TEI. |

Text filters are based on [Proteus](https://github.com/vedph/proteus) (`Proteus.Core`, `Proteus.Text`, `Proteus.Text.Xml`), a more general conversion framework.
