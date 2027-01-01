---
title: "Rendering Configuration"
layout: default
parent: Rendition
nav_order: 2
---

# Rendering Configuration

- [Rendering Configuration](#rendering-configuration)
  - [Sections](#sections)
  - [Entries](#entries)
  - [Keys and References](#keys-and-references)
  - [Available Components](#available-components)
  - [Sample](#sample)
  - [Upgrading Old Configurations](#upgrading-old-configurations)
    - [Upgrading Preview Scripts](#upgrading-preview-scripts)

Both export and preview rely on a JSON configuration consumed by a factory (`CadmusRenderingFactory`), which instantiates and configures the components listed in it.

## Sections

All the sections are optional, and are modeled as arrays of objects, except for the last one:

- `ContextSuppliers`: list of [context suppliers](components/suppliers), used to add metadata to the context of each item.
- `TextTreeFilters`: list of [text tree filters](components/text-tree-filters), used to transform the text tree.
- `TextFilters`: list of [text filters](components/renderer-filters), used to refine the output of renderers.
- `JsonRenderers`: list of [JSON renderers](components/json-renderers), used to render any part or fragment.
- `TextPartFlatteners`: list of [text part flatteners](components/flatteners). These are in charge of flattening a base text part with its layers, which is the first stage in building its text tree.
- `TextTreeRenderers`: list of [text tree renderers](components/text-tree-renderers). These are used to produce some text output starting from the text tree, typically when exporting a layered text into some other format, e.g. XML TEI.
- `ItemComposers`: list of [item composers](components/composers). Item composers are used to produce any type of output starting from an item with its parts.
- `ItemIdCollector`: a single [item ID collector](components/collectors). Item ID collectors are used to collect the IDs of all the items to be processed, in the desired order.

## Entries

Each object in these sections has:

- `Keys`: the key(s) used to refer to the component from other sections. This is a string property, but several keys could be added by separating them with space. There is usually no need for more than a single key. The `ItemIdCollector` does not need it.
- `Id`: the component's identifier, as listed in the [components](components/index) section.
- `Options`: an optional object to configure the component. The properties depend on the component.

The connection string to the database is never specified in the configuration: any component having a `ConnectionString` option gets it from the host application.

## Keys and References

For most of the sections, the key is an arbitrary string, whose scope is the configuration itself. In these cases instead the key has a specific meaning:

- `JsonRenderers`: the key is the part type ID, followed by `:` and its role ID in the case of a layer part (e.g. `it.vedph.token-text-layer:fr.it.vedph.comment`). This maps each part type to its renderer.
- `TextPartFlatteners`: for previews, the key must be the type ID of the text part (e.g. `it.vedph.token-text`). For exports it can be any string, but using the same convention allows you to share the configuration.
- `ItemComposers`: the key is used by the host application to select a composer. In the CLI tool, this is the value of option `-c`, by default `default`.

These options are not defined by components, but are handled by the factory to connect components to each other:

| section             | option                        | refers to            |
| ------------------- | ----------------------------- | -------------------- |
| `JsonRenderers`     | `FilterKeys` (array)          | `TextFilters`        |
| `TextTreeRenderers` | `FilterKeys` (array)          | `TextFilters`        |
| `TextTreeRenderers` | `InnerKey` (composites only)  | `TextTreeRenderers`  |
| `TextTreeFilters`   | `InnerKey` (composites only)  | `TextTreeFilters`    |
| `ItemComposers`     | `ContextSupplierKeys` (array) | `ContextSuppliers`   |
| `ItemComposers`     | `TextPartFlattenerKey`        | `TextPartFlatteners` |
| `ItemComposers`     | `TextTreeFilterKeys` (array)  | `TextTreeFilters`    |
| `ItemComposers`     | `TextTreeRendererKey`         | `TextTreeRenderers`  |
| `ItemComposers`     | `JsonRendererKeys` (array)    | `JsonRenderers`      |

Also, the `LayerKeys` option of `ItemComposers` [selects the layers](components/composers#common-options) to include in the output. Its keys do not refer to other sections, but to the layers of the items.

A _composite_ filter or renderer wraps another component of the same section, whose key is in its `InnerKey` option: see the [composite filter](components/text-tree-filters#composite). The inner component can be a composite too, but it cannot directly or indirectly include itself.

Filters are applied in the order of their keys: text tree filters in that of `TextTreeFilterKeys`, and text filters in that of `FilterKeys`. The order of their definitions is not relevant. ⚠️ Up to version 18.2.1, text filters were instead applied in the order of their definitions in `TextFilters`. So, the configuration is a graph of components:

```mermaid
graph LR;

composer[item composer] --> suppliers[context suppliers]
composer --> flattener[text part flattener]
composer --> tfilters[text tree filters]
composer --> trenderer[text tree renderer]
composer --> jrenderers[JSON renderers]
trenderer --> filters[text filters]
jrenderers --> filters
tfilters -. composite .-> tfilters
trenderer -. composite .-> trenderer
collector[item ID collector]
```

A wrong reference is an error, raised when a component is requested from the factory (e.g. when starting an export):

- **unknown key**: a component refers to a key which is not defined in the corresponding section;
- **unknown ID**: the `Id` of a component is missing, or it does not belong to any of the [available components](#available-components);
- **wrong composite**: a composite component has no `InnerKey`, or it includes itself.

The message tells which key or ID was not found, and where. Two cases are not errors:

- a component with `"IsDisabled": true` among its properties (next to `Keys` and `Id`) is ignored by those referring to it, when it is a filter, a context supplier, or a flattener. So, you can temporarily turn it off without removing its key everywhere.
- a part type without a JSON renderer or a flattener just has no preview.

> Up to version 18.2.1, a component which could not be found was just ignored, except for text filters. So, an old configuration which seemed to work might now raise an error: this means that one of its components had no effect. Fix its key or ID, add its [assembly](develop#adding-assemblies), or remove it.

## Available Components

The factory can only find the components in the assemblies registered by its host application:

| assembly                           | components                                            | CLI tool | API (previews) |
| ---------------------------------- | ----------------------------------------------------- | -------- | -------------- |
| `Cadmus.Export`                    | all those without `tei`, unless listed below          | ✅       | ✅             |
| `Cadmus.Export.ML`                 | TEI composers and renderers                           | ✅       | ❌             |
| `Proteus.Rendering`                | tree filters: block linear, merge linear, composite   | ✅       | ✅             |
| `Proteus.Text`, `Proteus.Text.Xml` | text filters: replacer and other Proteus text filters | ✅       | ✅             |

All of these, except for `Cadmus.Export.ML`, are always registered by the factory (up to version 18.2.1, this was true only for `Cadmus.Export`). To use other components, like your own, you need a custom factory provider, which is a small plugin: see [adding assemblies](develop#adding-assemblies). In the CLI tool, its tag is the value of option `-p`.

## Sample

As a sample, consider this configuration:

- 3 text filters are defined with their keys: `thes-filter`, `rep-filter`, `md-filter`.
- 1 text tree filter is defined to split nodes at newlines.
- 3 JSON renderers are defined for 3 different part types (a base text part, and two layer parts). The JSON renderer here is just a "null" renderer which passes back the received JSON, for diagnostic purposes; but any other renderer can be used and configured via its `Options` property.
- 1 text part flattener is defined for the token-based text part type.
- 1 text tree renderer is defined to produce the text for a stand-off TEI from a layered text.
- 1 item composer is defined for a file-based TEI stand-off output, using a specific text part flattener and text tree renderer, plus a number of JSON renderers, one for each layer part type.
- 1 item ID collector is defined, directly accessing a MongoDB database.

```json
{
  "TextFilters": [
    {
      "Keys": "thes-filter",
      "Id": "it.vedph.text-filter.str.mongo-thesaurus"
    },
    {
      "Keys": "rep-filter",
      "Id": "text-filter.str.replacer",
      "Options": {
        "Replacements": [
          {
            "Source": "hello",
            "Target": "HELLO",
            "Repetitions": 1
          }
        ]
      }
    },
    {
      "Keys": "md-filter",
      "Id": "it.vedph.text-filter.str.markdown",
      "Options": {
        "MarkdownOpen": "<_md>",
        "MarkdownClose": "</_md>",
        "Format": "txt"
      }
    }
  ],
  "TextTreeFilters": [
    {
      "Keys": "block-linear",
      "Id": "it.vedph.text-tree-filter.block-linear"
    }
  ],
  "JsonRenderers": [
    {
      "Keys": "it.vedph.token-text",
      "Id": "it.vedph.json-renderer.null",
      "Options": {
        "FilterKeys": ["thes-filter", "rep-filter", "md-filter"]
      }
    },
    {
      "Keys": "it.vedph.token-text-layer:fr.it.vedph.comment",
      "Id": "it.vedph.json-renderer.null"
    },
    {
      "Keys": "it.vedph.token-text-layer:fr.it.vedph.orthography",
      "Id": "it.vedph.json-renderer.null"
    }
  ],
  "TextPartFlatteners": [
    {
      "Keys": "it.vedph.token-text",
      "Id": "it.vedph.text-flattener.token"
    }
  ],
  "TextTreeRenderers": [
    {
      "Keys": "tei-standoff",
      "Id": "it.vedph.text-tree-renderer.tei-off-linear",
      "Options": {
        "BlockElements": {
          "default": "tei:p"
        }
      }
    }
  ],
  "ItemComposers": [
    {
      "Keys": "text-item",
      "Id": "it.vedph.item-composer.tei-standoff.fs",
      "Options": {
        "TextPartFlattenerKey": "it.vedph.token-text",
        "TextTreeFilterKeys": ["block-linear"],
        "TextTreeRendererKey": "tei-standoff",
        "JsonRendererKeys": [
          "it.vedph.token-text-layer:fr.it.vedph.comment",
          "it.vedph.token-text-layer:fr.it.vedph.orthography"
        ]
      }
    }
  ],
  "ItemIdCollector": {
    "Id": "it.vedph.item-id-collector.mongo",
    "Options": {
      "FacetId": "text"
    }
  }
}
```

## Upgrading Old Configurations

The names used in the configuration changed over time. When upgrading an old document, or reading an old sample, apply these changes:

| old                                                                                                       | current                                                           |
| --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| section `RendererFilters`                                                                                 | `TextFilters`                                                     |
| section `TextBlockRenderers`                                                                              | `TextTreeRenderers`                                               |
| option `TextBlockRendererKey`                                                                             | `TextTreeRendererKey`                                             |
| separator <code>&#124;</code> in the keys of JSON renderers                                               | `:`                                                               |
| `it.vedph.renderer-filter.replace`                                                                        | `text-filter.str.replacer`                                        |
| other IDs starting with `it.vedph.renderer-filter.`                                                       | `it.vedph.text-filter.str.`                                       |
| `it.vedph.text-block-renderer.tei-standoff` with options `RowOpen`, `RowClose`, `BlockOpen`, `BlockClose` | `it.vedph.text-tree-renderer.tei-off-linear` with `BlockElements` |
| fragment ID `TYPE`<code>&#124;</code>`ROLE` + index                                                       | `TYPE:ROLE@INDEX`                                                 |

### Upgrading Preview Scripts

The XSLT scripts of the [XSLT JSON renderer](components/json-renderers#xslt-json-renderer) depend on two things which changed over time. A script which is not up to date gives no error: it just drops what it does not find, so that the preview is incomplete.

**Arrays.** In the [XML got from JSON](components/json-renderers#json-to-xml), an array is now a wrapper element with an element for each entry. In older versions, this happened only for the arrays listed in `WrappedEntryNames`; the others had no wrapper, and each entry had the name of the array:

| JSON                                  | old XML                                            | current XML                                                       |
| ------------------------------------- | -------------------------------------------------- | ----------------------------------------------------------------- |
| `"entries": [{"value":"a"}, {"value":"b"}]` | `<entries><value>a</value></entries><entries><value>b</value></entries>` | `<entries><entry><value>a</value></entry><entry><value>b</value></entry></entries>` |

So, for each array not listed in `WrappedEntryNames`:

1. in templates and paths referring to an entry, use the singular name: `match="entries"` becomes `match="entry"`, and `select="witnesses/value"` becomes `select="witnesses/witness/value"`.
2. ensure that the wrapper is not dropped: scripts often end with a template like `<xsl:template match="*"/>`, which ignores any unmatched element. Add e.g. `<xsl:template match="entries|witnesses|authors"><xsl:apply-templates select="*"/></xsl:template>`.

**Models.** The properties of a part might change too. For instance, comments no longer have `externalIds`, but `links`, where each link has a `target` with its `gid` and `label`.

Also, remember that a null property is an empty element (unless `NoNullValues` is true): so, to test if a note is present use `test="note[normalize-space(.)]"` rather than `test="note"`.

If you use the scripts for notes, apparatus and comments which come with the Cadmus API, just replace them with those of its current preview profile (`Cadmus.Api/wwwroot/preview-profile.json` in the [Cadmus](https://github.com/vedph/cadmus) solution).

To check a script, convert the JSON code of a part into XML with command `json-to-xml` of the CLI tool, or render it with the preview builder app.
