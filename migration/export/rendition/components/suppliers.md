---
title: "Context Suppliers" 
layout: default
parent: "Rendition Architecture"
nav_order: 3
---

# Renderer Context Suppliers

## Flag

👉 Inspect the item's flags from the received context, and for each flag bitvalue on/off and mapped in its configuration it supplies a name=value pair to the context data.

- 🔑 `it.vedph.renderer-context-supplier.flag`
- options:
  - `On`: the flag to pair mappings for "on" states of flags. Keys are flags (decimal values, or hexadecimal values prefixed by H or h), values are the corresponding name=value pair as a string with `=` as separator. If the value is only the name (without = and the value), the pair is removed from the context data when present.
  - `Off`: the flag to pair mappings for "off" states of flags. Keys are flags (decimal values, or hexadecimal values prefixed by H or h), values are the corresponding name=value pair as a string with `=` as separator. If the value is only the name (without = and the value), the pair is removed from the context data when present.

For instance, this sets the block type to `poetry` for all the items with flag 8, and to `prose` for all the others:

```json
{
  "On": { "8": "block-type=poetry" },
  "Off": { "8": "block-type=prose" }
}
```

Items without any flag (=0) have all their flags off; so, in this example their block type is `prose`.
