---
title: "Renderer Components" 
layout: default
parent: "Rendition Architecture"
nav_order: 1
---

# Renderer Components

Many families of components can be plugged into Cadmus rendition pipeline to get the desired output. Here we list the builtin components, but you are free to [add your own](../develop).

For each component you will find its identifier (🔑), to be used as the value of `Id` in the [configuration](../config), and its options. Not all of them are [available by default](../config#available-components). Families are listed in the order of their usage:

- [item ID collectors](collectors)
- [renderer context suppliers](suppliers)
- [text part flatteners](flatteners)
- [text tree filters](text-tree-filters)
- [text tree renderers](text-tree-renderers)
- [JSON renderers](json-renderers)
- [text filters](renderer-filters)
- [item composers](composers)
