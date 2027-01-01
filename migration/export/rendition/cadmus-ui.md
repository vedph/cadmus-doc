---
title: "Cadmus UI" 
layout: default
parent: Rendition
nav_order: 8
---

# Cadmus UI

- [Cadmus UI](#cadmus-ui)
  - [Generic Part](#generic-part)
  - [Layered Text Part](#layered-text-part)

The purpose of this section is showing how a UI client can use the migration capabilities provided by this Cadmus subsystem.

The standard [Cadmus UI](https://github.com/vedph/cadmus-shell) leverages a set of API endpoints related to preview to provide a visualization of each single part.

![API preview endpoints](img/ui-preview-api.png)

- `api/preview/keys` is an infrastructural endpoint. It is used to get the list of all the registered components, according to their category specified in query parameter `type`: text flatteners (`F`), item composers (`C`), or JSON renderers (any other value). This can be used to let users select among several previews for the same data, or to know if a preview is available.
- `api/preview/items/{itemId}/parts/{partId}` gets the rendition for the part with the specified ID. This uses a generic renderer, where any part, whatever its type, is handled in the same way: the renderer just gets its JSON, and transforms it.
- `api/preview/items/{itemId}/parts/{partId}/{frIndex}` gets the rendition of a single fragment at index `frIndex` in the layer part with the specified ID.
- `api/preview/text-parts/{id}` gets the text segments built by flattening the text part with the specified ID with all the layers specified in the query parameter `layerPartId` (an array of layer part IDs: repeat the parameter for each layer).

>The image shows an older version of these endpoints, where the item's ID was not required.

Previews are available only when the setting `Preview:IsEnabled` is true in the API. Their [configuration](config) is loaded from file `preview-profile.json` under the `wwwroot` folder. All these endpoints use the `CadmusPreviewer` component (see [entry points](architecture#entry-points)).

## Generic Part

For a generic part, the UI just requests a rendition, which fetches the part's content in JSON, and transforms it into HTML.

For instance, say we have a note part with an available rendition:

![list of parts with preview available for note](img/ui-preview4.png)

The preview button next to the note part shows that a previewer is available. So, when the user clicks it, the UI requests the generic rendition of the part:

```txt
GET http://localhost:60380/api/preview/items/130bbf4a-7a22-401a-83cd-69abb8f5285a/parts/08ec1b04-4bff-40a1-824e-f4fac0e90e80
```

The request just contains the IDs of the item and of its part. The response is:

```json
{
  "result": "<p class=\"muted\" xmlns:tei=\"http://www.tei-c.org/ns/1.0\">history</p><div xmlns:tei=\"http://www.tei-c.org/ns/1.0\"><p>Quae ipsum debitis veniam impedit repudiandae et qui modi.\nMaiores possimus iusto ipsam possimus et iure dignissimos id.\nAut vel qui et.\nDolorem et et sit laudantium assumenda sequi omnis doloremque.\nVoluptas commodi soluta eveniet quod et delectus optio sed.</p>\n</div>"
}
```

The note renderer here generated some HTML code representing the note's text: its tag at the top, and its text at the bottom. Note that the original Markdown text has been rendered in HTML (`note` is bold):

![rendition of the note part](img/ui-preview5.png)

In the API backend, preview capabilities are configured in a dedicated JSON document, which in the case of this demo is:

```json
{
  "TextFilters": [
    {
      "Keys": "markdown",
      "Id": "it.vedph.text-filter.str.markdown",
      "Options": {
        "MarkdownOpen": "<_md>",
        "MarkdownClose": "</_md>",
        "Format": "html"
      }
    }
  ],
  "JsonRenderers": [
    {
      "Keys": "it.vedph.note",
      "Id": "it.vedph.json-renderer.xslt",
      "Options": {
        "QuoteStripping": true,
        "Xslt": "<?xml version=\"1.0\" encoding=\"UTF-8\"?><xsl:stylesheet xmlns:xsl=\"http://www.w3.org/1999/XSL/Transform\" xmlns:tei=\"http://www.tei-c.org/ns/1.0\" version=\"1.0\"><xsl:output method=\"html\" encoding=\"UTF-8\" omit-xml-declaration=\"yes\"/><xsl:template match=\"tag\"><p class=\"muted\"><xsl:value-of select=\".\"/></p></xsl:template><xsl:template match=\"text\"><div><_md><xsl:value-of select=\".\"/></_md></div></xsl:template><xsl:template match=\"root\"><xsl:apply-templates/></xsl:template><xsl:template match=\"*\"/></xsl:stylesheet>",
        "FilterKeys": ["markdown"]
      }
    },
    {
      "Keys": "it.vedph.token-text",
      "Id": "it.vedph.json-renderer.null"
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
  ]
}
```

Here, we first define a text filter to handle Markdown after the renderer has completed: it renders it into HTML (cf. `Format`), and uses a mock escape `<_md>...</_md>` to signal which parts of the string being processed require this rendition.

Then, we define 4 generic renderers (`JsonRenderers`):

- a renderer for the _note_ part. This is the only true renderer; all the others are just mock renderers, added for testing purposes, and using a null renderer which just returns the JSON code it received.
- a mock renderer for the _base text_ part.
- a mock renderer for the _comment layer_ part.
- a mock renderer for the _orthography layer_ part.

The renderer for the note part is configured as follows:

- it uses an XSLT-based renderer.
- it trims the wrapper quotes (`"..."`) once JSON transforms have completed. This has no effect here, as there are no JSON transforms.
- it uses the markdown filter defined above for rendering Markdown text regions into HTML.
- it uses the following XSLT script for rendering the JSON code representing the part once automatically transformed into XML. The note model just includes an optional `tag` property (string) with some classification for the note, and a `text` property (Markdown string) with the note's content. The transform just renders the tag with some specific style in its own `div`, and the text included in a mock `<_md>` element used to signal to the Markdown filter where it should be applied.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" xmlns:tei="http://www.tei-c.org/ns/1.0" version="1.0">
    <xsl:output method="html" encoding="UTF-8" omit-xml-declaration="yes" />
    <xsl:template match="tag">
        <p class="muted">
            <xsl:value-of select="." />
        </p>
    </xsl:template>
    <xsl:template match="text">
        <div>
            <_md>
                <xsl:value-of select="." />
            </_md>
        </div>
    </xsl:template>
    <xsl:template match="root">
        <xsl:apply-templates />
    </xsl:template>
    <xsl:template match="*" />
</xsl:stylesheet>
```

## Layered Text Part

For a text part (or a text layer part), the text with the available layers will be visualized in an interactive viewer.

When editing an item, in the list of its parts a preview button is displayed whenever the UI detects that the backend has preview capabilities for that part's type:

![list of parts with preview buttons](img/ui-preview1.png)

In this figure, you can see that the base text and one of its layers have preview capabilities, and thus get an additional button to open their preview.

When the user clicks on this button, e.g. for the base text, the UI first requests a list of all the item's layer parts, with their fragments count, like this:

```txt
GET http://localhost:60380/api/items/130bbf4a-7a22-401a-83cd-69abb8f5285a/layers
```

where the GUID after `items` is the item's ID. The result is an array like this:

```json
[
  {
    "fragmentCount": 2,
    "isAbsent": false,
    "id": "bf50d803-707a-47f4-bdfe-2e82c2d7147f",
    "itemId": "130bbf4a-7a22-401a-83cd-69abb8f5285a",
    "typeId": "it.vedph.token-text-layer",
    "roleId": "fr.it.vedph.apparatus",
    "thesaurusScope": null,
    "timeCreated": "2022-08-07T20:27:14.018Z",
    "creatorId": "zeus",
    "timeModified": "2022-08-07T20:27:14.212Z",
    "userId": "zeus"
  },
  {
    "fragmentCount": 1,
    "isAbsent": false,
    "id": "ced23012-088f-4820-a58f-c2936b97fedc",
    "itemId": "130bbf4a-7a22-401a-83cd-69abb8f5285a",
    "typeId": "it.vedph.token-text-layer",
    "roleId": "fr.it.vedph.chronology",
    "thesaurusScope": null,
    "timeCreated": "2022-08-07T20:27:13.969Z",
    "creatorId": "zeus",
    "timeModified": "2022-08-07T20:27:14.206Z",
    "userId": "zeus"
  },
  {
    "fragmentCount": 2,
    "isAbsent": false,
    "id": "b7af6eed-77d9-4af0-9867-755e8950b141",
    "itemId": "130bbf4a-7a22-401a-83cd-69abb8f5285a",
    "typeId": "it.vedph.token-text-layer",
    "roleId": "fr.it.vedph.comment",
    "thesaurusScope": null,
    "timeCreated": "2022-08-07T20:27:13.944Z",
    "creatorId": "zeus",
    "timeModified": "2022-08-07T20:27:14.2Z",
    "userId": "zeus"
  },
  {
    "fragmentCount": 2,
    "isAbsent": false,
    "id": "3d53a540-61e3-4f16-a30b-8e3c55e0e56e",
    "itemId": "130bbf4a-7a22-401a-83cd-69abb8f5285a",
    "typeId": "it.vedph.token-text-layer",
    "roleId": "fr.it.vedph.quotations",
    "thesaurusScope": null,
    "timeCreated": "2022-08-07T20:27:14.026Z",
    "creatorId": "zeus",
    "timeModified": "2022-08-07T20:27:14.23Z",
    "userId": "zeus"
  },
  {
    "fragmentCount": 1,
    "isAbsent": false,
    "id": "f3d0a446-1c3e-4dc7-9b2c-2fa36021bbc3",
    "itemId": "130bbf4a-7a22-401a-83cd-69abb8f5285a",
    "typeId": "it.vedph.token-text-layer",
    "roleId": "fr.it.vedph.witnesses",
    "thesaurusScope": null,
    "timeCreated": "2022-08-07T20:27:14.033Z",
    "creatorId": "zeus",
    "timeModified": "2022-08-07T20:27:14.235Z",
    "userId": "zeus"
  }
]
```

The result contains information about all the layer parts in the item. Each of the entries refers to a layer, and contains also the count of fragments in the layer.

These data are used to build a visualization changing according to the selected layer. For instance, when we select the apparatus layer, the UI fetches the corresponding text spans from the server:

```txt
GET http://localhost:60380/api/preview/text-parts/bc0e08e2-499d-4240-aa53-60b6200f8ded?layerPartId=bf50d803-707a-47f4-bdfe-2e82c2d7147f
```

The result is an array of text segments. Each has its text and a payload, whose `fragmentIds` property is an array of zero or more fragment IDs, like `it.vedph.token-text-layer:fr.it.vedph.apparatus@0`. From this ID the UI can get both the type of layer, used to pick a color, and the index of the fragment, used to request its preview. The last segment of each line has a feature named `eol-tail`; this tells the UI where lines end, as the array is flat.

The corresponding visualization is like:

![layered text preview - apparatus](img/ui-preview3.png)

As shown by the highlights, here we have 2 fragments, one on `molestias`, and another on `ut`.

If now the user clicks on one of the fragments, e.g. `molestias`, the UI asks for the preview of that specific fragment:

```txt
GET http://localhost:60380/api/preview/items/130bbf4a-7a22-401a-83cd-69abb8f5285a/parts/bf50d803-707a-47f4-bdfe-2e82c2d7147f/0
```

In this request, the part ID is followed by the fragment's index (`0`). The result is a JSON response with the rendition. In this sample, there is no renderer for the apparatus layer; so the result is an empty string:

```json
{"result":""}
```

If we select all the layers, the resulting visualization is the text with different color highlights:

![layered text preview](img/ui-preview2.png)

Colors are assigned to layers according to their backend configuration.
