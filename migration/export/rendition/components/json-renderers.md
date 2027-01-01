---
title: "JSON Renderers" 
layout: default
parent: "Rendition Architecture"
nav_order: 7
---

# JSON Renderers

- [JSON Renderers](#json-renderers)
  - [Null Json Renderer](#null-json-renderer)
  - [XSLT Json Renderer](#xslt-json-renderer)
    - [JSON to XML](#json-to-xml)
  - [TEI Stand-off Apparatus Json Renderer](#tei-stand-off-apparatus-json-renderer)

>💡 Under its `Options`, any renderer can have a `FilterKeys` property which is an array of filter keys, representing the filters used by that renderer, to be applied in the specified order. These filters are defined in the `TextFilters` section of the [configuration](../config).

## Null Json Renderer

👉 A pass-through filter, which just returns the received JSON. It can be used for diagnostic purposes, or to apply some filters to the received text.

- 🔑 `it.vedph.json-renderer.null`

## XSLT Json Renderer

👉 XSLT-based JSON renderer. This can transform JSON, convert it into XML, transform XML with XSLT, and apply filters to the result.

These steps are executed in this order:

1. if there are JSON expressions, the JSON code is wrapped in a `root` property, so that expressions can refer to it (e.g. `root.fragments`).
2. fragments are decorated (`FrDecoration`).
3. JSON expressions are applied, each to the output of the previous one.
4. wrapping quotes are removed (`QuoteStripping`).
5. if there is an XSLT script, JSON is [converted to XML](#json-to-xml), and XML is transformed. If not, the result is the JSON code from the previous steps.
6. text filters are applied.

If there are no decoration, no expressions, and no script, the result is an empty string.

- 🔑 `it.vedph.json-renderer.xslt`
- options:
  - `FrDecoration`: a boolean value indicating whether fragment decoration is enabled. When true, the JSON corresponding to a layer part gets an additional `_key` property in each of its `fragments` array items. This key is built from the layer type ID optionally followed by `:` plus the role ID, followed by `@` and the fragment's index, e.g. `it.vedph.token-text-layer:fr.it.vedph.comment@0`. In stand-off output this is not required, as the composer already adds `_key` and [other properties](../tei#linking-layers-to-text). Up to version 18.2.1, this worked only with at least one JSON expression.
  - `JsonExpressions`: the optional array of JSON transform expressions using [JMESPath](https://jmespath.org/).
  - `QuoteStripping`: a boolean value indicating whether quotes wrapping a string result should be removed once JSON transforms have completed. This is done only when there are JSON expressions.
  - `Xslt`: the XSLT script.
  - `WrappedEntryNames`: the names of the XML elements representing entries derived from the conversion of a JSON array, when the [default names](#json-to-xml) are not fine. The key is the name of the array, and the value is the name of each entry element (e.g. key=`guys`, value=`guy`, essentially plural=singular). If you need to set a namespace, add its prefix before colon, like `tei:div`. These prefixes are optionally defined in `Namespaces`.
  - `RootElementName`: the name of the root element in the XML code. Default is `root`.
  - `ArrayItemNumbering`: true to add to each element representing an array entry an `n` attribute with its ordinal number.
  - `NoNullValues`: true to avoid generating elements for properties equal to null.
  - `NoFalseValues`: true to avoid generating elements for boolean properties equal to false.
  - `NoZeroValues`: true to avoid generating elements for numeric properties equal to 0.
  - `Namespaces`: an optional list of namespace prefixes and values in the form `prefix=namespace`, like e.g.`tei=http://www.tei-c.org/ns/1.0`.
  - `DefaultNsPrefix`: the prefix to use for the default namespace. When a document has a default namespace, and thus an empty prefix, we may still require a prefix, e.g. to query it via XPath. So if you are going to use XPath and you have a document with default namespace, set its prefix via this option.

### JSON to XML

Before applying XSLT, JSON is converted into XML with these rules:

- the whole object is a `root` element.
- each property is an element with the same name. Scalar values are its text; `null` is an empty element.
- each array is an element with the same name, which wraps an element for each of its entries. The name of the entry element is:
  1. the name specified for that array in `WrappedEntryNames`, if any;
  2. else, the English singular form of the array's name, when it can be deduced: e.g. `fragments` and `fragment`, `categories` and `category`;
  3. else, the array's name.

Consider for instance the `entries` JSON array in these layer fragments (other properties of the layer part have been omitted for brevity):

```json
{
  "fragments": [
    {
      "lemma": "pulsosque",
      "location": "1.2",
      "tag": "marginal",
      "entries": [
        {
          "type": 0,
          "subrange": null,
          "tag": null,
          "value": "pulsisque",
          "normValue": "pulsisque",
          "isAccepted": true,
          "groupId": null,
          "witnesses": [
            {
              "value": "B",
              "note": "manus altera"
            },
            {
              "value": "O"
            }
          ],
          "authors": [
            {
              "value": "Cursius",
              "note": "(dubitanter)"
            }
          ]
        },
        {
          "type": 0,
          "value": "",
          "witnesses": [
            {
              "value": "Q"
            },
            {
              "value": "Z"
            }
          ]
        },
        {
          "type": 0,
          "value": "pulsosque",
          "normValue": "pulsosque",
          "witnesses": [
            {
              "value": "P"
            },
            {
              "value": "r"
            }
          ],
          "authors": [
            {
              "value": "Serv. ad Aen. 1,2",
              "note": "(de ablativo casu)"
            }
          ]
        },
        {
          "type": 3,
          "note": "non liquet an lacuna postulanda sit."
        }
      ]
    }
  ]
}
```

The resulting XML is:

```xml
<root>
    <fragments>
        <fragment>
            <lemma>pulsosque</lemma>
            <location>1.2</location>
            <tag>marginal</tag>
            <entries>
                <entry>
                    <type>0</type>
                    <subrange />
                    <tag />
                    <value>pulsisque</value>
                    <normValue>pulsisque</normValue>
                    <isAccepted>true</isAccepted>
                    <groupId />
                    <witnesses>
                        <witness>
                            <value>B</value>
                            <note>manus altera</note>
                        </witness>
                        <witness>
                            <value>O</value>
                        </witness>
                    </witnesses>
                    <authors>
                        <author>
                            <value>Cursius</value>
                            <note>(dubitanter)</note>
                        </author>
                    </authors>
                </entry>
                <entry>
                    <type>0</type>
                    <value></value>
                    <witnesses>
                        <witness>
                            <value>Q</value>
                        </witness>
                        <witness>
                            <value>Z</value>
                        </witness>
                    </witnesses>
                </entry>
                <entry>
                    <type>0</type>
                    <value>pulsosque</value>
                    <normValue>pulsosque</normValue>
                    <witnesses>
                        <witness>
                            <value>P</value>
                        </witness>
                        <witness>
                            <value>r</value>
                        </witness>
                    </witnesses>
                    <authors>
                        <author>
                            <value>Serv. ad Aen. 1,2</value>
                            <note>(de ablativo casu)</note>
                        </author>
                    </authors>
                </entry>
                <entry>
                    <type>3</type>
                    <note>non liquet an lacuna postulanda sit.</note>
                </entry>
            </entries>
        </fragment>
    </fragments>
</root>
```

Having both a wrapper and its entries is useful in XSLT. For instance, imagine a list of categories, where you want to wrap the list inside a HTML unordered list. In this case you would match the wrapper to open and close the unordered list (`ul` element); and then each child entry to generate the list item (`li`) elements.

If you want a different name for the entries, set it in the options. For instance, with this configuration:

```json
{
    "WrappedEntryNames": {
        "entries": "item"
    }
}
```

you will rather get a structure like this:

```xml
<entries>
    <item>...</item>
    <item>...</item>
    <item>...</item>
</entries>
```

>⚠️ In older versions, arrays not listed in `WrappedEntryNames` had no wrapper, and each of their entries was an element with the name of the array (e.g. many `entries` elements). XSLT scripts written for that structure must be updated: templates matching entries must use the singular name (`entry`, `witness`, `author`...), and the wrappers must be matched too when your script drops any unmatched element. See the [apparatus sample](../samples/ui-apparatus).

## TEI Stand-off Apparatus Json Renderer

👉 Render an apparatus layer part into TEI, linking each fragment to the text rendered by the [TEI stand-off](text-tree-renderers#tei-stand-off-linear) text tree renderer.

- 🔑 `it.vedph.json-renderer.tei-off.apparatus`
- options: the same of the [linear apparatus renderer](text-tree-renderers#tei-apparatus-linear). The default `RootElement` is `tei:listApp`.

The output has a `listApp` for the item, whose `source` is the item's ID prefixed by `^` (unless `NoItemSource` is true); and an `app` in it for each fragment, with the fragment's tag as its `type`. The link to the text is a `from` attribute, plus a `to` attribute when the fragment has more than one [segment](../tei#linking-layers-to-text). Entries are rendered like in the [linear apparatus renderer](../tei#embedded-apparatus). The only difference is that here there is no `lem` when no entry is accepted or equal to the text, as the text is anyway found by following the link.

This renderer requires the text tree, so it can be used only in composers and not for previews. See the [sample](../samples/tei-standoff).

>Up to version 18.2.1, the output had a `div` for each item and fragment, a repeated `app` for each entry, and links not matching the identifiers in the text.
