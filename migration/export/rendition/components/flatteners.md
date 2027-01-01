---
title: "Text Part Flatteners" 
layout: default
parent: "Rendition Architecture"
nav_order: 4
---

# Text Part Flatteners

A text part flattener (`ITextPartFlattener`) receives a base text part and its layer parts, and returns:

- the whole text, where lines are separated by a LF character.
- the list of ranges corresponding to each fragment in the layers. These can freely overlap. The [tree builder](../architecture#building-trees) later merges them into a single sequence.

The flattener depends on the type of text part, because it must convert the coordinates of its layers into positions in the text.

## Token-Based Text Flattener

👉 Flatten a token-based text part (`it.vedph.token-text`) with any of its layers (`it.vedph.token-text-layer`). Each fragment location is a token-based coordinate like `1.2` (second token of the first line), `1.2@1` (its first character), or a range like `1.2-2.1`.

- 🔑 `it.vedph.text-flattener.token`

This component has no options.
