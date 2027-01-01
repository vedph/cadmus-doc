---
title: "Sample: Simple TEI" 
layout: default
parent: "Rendering Configuration"
nav_order: 1
---

# Rendering Sample - Simple TEI

This example shows a TEI rendition of the simplest critical text scenario: just a text and its critical apparatus, with no additional layers. The purpose of this rendition is generating a text with embedded apparatus variants.

The configuration follows; it first defines a number of components with their settings (under `Options`) and an arbitrarily chosen key; and then references these configured components via their keys.

```json
{
  "ItemIdCollector": {
    "Id": "it.vedph.item-id-collector.mongo",
    "Options": {
      "FacetId": "text"
    }
  },
  "ContextSuppliers": [
    {
      "Keys": "flags",
      "Id": "it.vedph.renderer-context-supplier.flag",
      "Options": {
        "On": {
          "8": "block-type=poetry"
        },
        "Off": {
          "8": "block-type=prose"
        }
      }
    }
  ],
  "TextTreeFilters": [
    {
      "Keys": "block-linear",
      "Id": "it.vedph.text-tree-filter.block-linear"
    }
  ],
  "TextFilters": [
    {
      "Keys": "nl-appender",
      "Id": "it.vedph.text-filter.str.appender",
      "Options": {
        "Text": "\r\n"
      }
    },
    {
      "Keys": "ns-remover",
      "Id": "text-filter.str.replacer",
      "Options": {
        "Replacements": [
          {
            "Source": " xmlns=\"http://www.tei-c.org/ns/1.0\"",
            "Target": "",
            "Repetitions": 1
          }
        ]
      }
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
      "Keys": "tei",
      "Id": "it.vedph.text-tree-renderer.tei-app-linear",
      "Options": {
        "FilterKeys": ["nl-appender", "ns-remover"],
        "ZeroVariantType": "omissio",
        "BlockElements": {
          "default": "tei:p",
          "poetry": "tei:l",
          "prose": "tei:p"
        }
      }
    }
  ],
  "ItemComposers": [
    {
      "Keys": "default",
      "Id": "it.vedph.item-composer.tei.fs",
      "Options": {
        "ContextSupplierKeys": ["flags"],
        "TextPartFlattenerKey": "it.vedph.token-text",
        "TextTreeFilterKeys": ["block-linear"],
        "TextTreeRendererKey": "tei",
        "TextHead": "<?xml version=\"1.0\" encoding=\"utf-8\"?>\n<TEI xmlns=\"http://www.tei-c.org/ns/1.0\">\n  <teiHeader>\n    <fileDesc>\n      <titleStmt>\n        <title>Sidonius</title>\n      </titleStmt>\n      <publicationStmt>\n        <p>Not published.</p>\n      </publicationStmt>\n      <sourceDesc>\n        <p>Undisclosed.</p>\n      </sourceDesc>\n    </fileDesc>\n  </teiHeader>\n  <text>\n    <body>\n      <div>\n",
        "TextTail": "      </div>\n    </body>\n  </text>\n</TEI>",
        "OutputDirectory": "c:\\users\\dfusi\\Desktop\\sidon"
      }
    }
  ]
}
```

The pipeline defined by this configuration works as follows (see the [pipeline overview](../architecture#building-trees) for more):

1. the **item ID collector** (`it.vedph.item-id-collector.mongo`) draws data from a Mongo database (the default for Cadmus), and filters items to select only those representing text items (whose facet is `text`). In this case, each item corresponds to a self-contained portion of the text, like a `div` or a `p` in a TEI document.

2. a flag-based **context supplier** (`it.vedph.renderer-context-supplier.flag`) is used to supply the context type for the text item: in the editor, a flag (whose value here happens to be 8) is used to mark those text items written in poetry. This supplies more metadata to the rendering context: when the flag is on, the block type is set to poetry; when it is off, it is set to prose. This is true also for items without any flag.

3. a **text part flattener** (`it.vedph.text-flattener.token`, whose key here is the type ID of the text part, `it.vedph.token-text`) is used to flatten the annotated text from token-based text parts with their apparatus layers. Each text is thus fragmented into segments, which can be linked or not to an apparatus entry. Each segment has the maximum allowed length so to minimize output complexity.

4. after the text is flattened into segments possibly linked to apparatus annotations, a **tree text filter** (`it.vedph.text-tree-filter.block-linear`) is used to split nodes containing newlines in their text, so we can be sure that newlines do not appear in text and each node before newline is marked as such.

5. a **text tree renderer** (`it.vedph.text-tree-renderer.tei-app-linear`) is used to render a token-based text with a single apparatus layer into a simple TEI text with embedded apparatus. In this context, two **text filters** are applied:
   - `it.vedph.text-filter.str.appender` is used to append a CR-LF pair after each item rendition. This just provides a tidier TEI code.
   - `text-filter.str.replacer` is used to remove the redundant namespace in the TEI output by the tree renderer. There, the namespace is required because the rendered output is a standalone TEI fragment which requires a namespace at its first-level element(s); but once in the context of a full document, this namespace would be redundant.

The **item composer** orchestrates all these components storing results into files. It uses:

- the above defined context supplier (nr.2) for detecting poetry.
- the above defined flattener (nr.3) to flatten layers of annotations on a single linear sequence of text segments. In this example we just have a single layer, so the segmentation will just result from combining the base text with the apparatus annotations on its top.
- the above defined tree filter (nr.4) to properly handle newlines in text.
- the above defined tree renderer (nr.5) to render text and apparatus into TEI.
- a preset text head with all the markup before the text body.
- a preset text tail with all the markup after the text body.
- an output directory.

The essential component here is the tree renderer, which has the logic for connecting data from the Cadmus database with the rendered output. Essentially, it walks the linear tree built in the previous stages node by node, and whenever a node is linked to an annotation fragment, it reads it and outputs the corresponding TEI code.

To export data with the CLI tool, assuming that this configuration is in file `tei.json` under the current directory:

```ps1
./cadmus-tool render cadmus-sidon tei.json
```

where `cadmus-sidon` is the name of the database.

## Sample TEI

This is the output for the first 4 items (I reformatted it to make it more readable here):

```xml
<?xml version="1.0" encoding="utf-8"?>
<TEI xmlns="http://www.tei-c.org/ns/1.0">
    <teiHeader>
        <fileDesc>
            <titleStmt>
                <title>Sidonius</title>
            </titleStmt>
            <publicationStmt>
                <p>Not published.</p>
            </publicationStmt>
            <sourceDesc>
                <p>Undisclosed.</p>
            </sourceDesc>
        </fileDesc>
    </teiHeader>
    <text>
        <body>
            <div>
                <p source="^db66b931-d468-4478-a6ae-d9e56e9431b9" n="1">1. SIDONIUS
                    PETRONIO SUO SALUTEM</p>
                <p source="^0ac3a272-f1bd-4e9f-b5f5-7c1f76f19eea" n="1">Tu quidem pulchre
                    (mos hic tuus, et persevera), vir omnium bonorum, qui uspiam degunt,
                    laude dignissime, quod amicorum gloriae, sicubi locus, lenocinaris.
                    Hinc est quod etiam scrinia Arverna petis eventilari, cui sufficere
                    suspicabamur, si quid superiore vulgatu protulissemus. Itaque morem
                    geremus iniunctis, actionem tamen stili eatenus prorogaturi, ut
                    epistularum seriem nimirum a primordio voluminis inchoatarum in extimo
                    fine parvi adhuc numeri summa protendat, opus videlicet explicitum
                    quodam quasi marginis sui limbo coronatura.</p>
                <p source="^7080b0e1-f5ba-434b-a28d-a176afc10c0c" n="1">Sed plus cavendum
                    est, ne sera propter iam propalati augmenta voluminis in aliquos
                    forsitan incidamus <app n="3"><lem n="1" xml:id="lem1"
                    wit="#a #b #f1 #f2 #f3 #h #l #lon #m #o #p1 #p2 #p3 #p4 #pr #r #s #v1 #v2 #v3 #v4">vituperones</lem><witDetail
                    target="#lem1" wit="#l">p.c.</witDetail><witDetail target="#lem1"
                    wit="#p4">p.c.</witDetail><rdg n="2" xml:id="rdg1"
                    wit="#l #p4">vituperationes</rdg><witDetail target="#rdg1"
                    wit="#l">a.c.</witDetail><witDetail target="#rdg1"
                    wit="#p4">a.c.</witDetail></app>, quorum fugere linguas cote livoris
                    naturalitus acuminatas ne Demosthenis quidem Ciceronisque sententiae
                    artifices et eloquia fabra potuere, quorum anterior <app n="1"><lem
                    n="1"
                    wit="#f1 #f2 #f3 #l #m #p2 #p3 #pr #r #s #v1 #v2 #v3 #v4">orator</lem><rdg
                    type="omissio" n="2" wit="#a #b #h #lon #p4" /><rdg n="3"
                    wit="#o">oratus</rdg><rdg n="4" wit="#p1">oratur</rdg></app> Demaden,
                    citerior Antonium <app n="4"><lem n="1" xml:id="lem2"
                    wit="#a #b #f1 #f2 #f3 #h #l #lon #m #o #p1 #p2 #p3 #p4 #pr #r #s #v1 #v2 #v3 #v4">toleravere</lem><witDetail
                    target="#lem2" wit="#r">p.c.</witDetail><witDetail target="#lem2"
                    wit="#v1">p.c.</witDetail><rdg n="2" xml:id="rdg2"
                    wit="#r #v1">tolerare</rdg><witDetail target="#rdg2"
                    wit="#r">a.c.</witDetail><witDetail target="#rdg2"
                    wit="#v1">a.c.</witDetail></app> derogatores; qui lividi cum fuerint
                    malitiae clarae, dictionis obscurae, tamen ad notitiam posterorum per
                    odia virtutum <app n="2"><lem n="1" xml:id="lem3"
                    wit="#f1 #o #p1 #r #v1">decucurrerunt</lem><witDetail target="#lem3"
                    wit="#f1">a.c.</witDetail><witDetail target="#lem3"
                    wit="#p1">a.c.</witDetail><rdg n="2" xml:id="rdg3"
                    wit="#a #b #f1 #f2 #f3 #h #l #lon #m #p1 #p2 #p3 #p4 #pr #s #v2 #v3 #v4">decurrerunt</rdg><witDetail
                    target="#rdg3" wit="#f1">p.c.</witDetail><witDetail target="#rdg3"
                    wit="#p1">p.c.</witDetail></app>.</p>
                <p source="^1bf00c75-f2c8-4d17-ada9-cbfa4fc9e83b" n="1">Sed quia hortaris,
                    repetitis <app n="1"><lem n="1"
                    wit="#a #b #f1 #f3 #h #l #lon #m #o #p2 #p3 #p4 #pr #r #s #v1 #v2 #v3 #v4">laxemus</lem><rdg
                    n="2" wit="#f2 #p1">laxamus</rdg></app> vela <app n="2"><lem n="1"
                    xml:id="lem4"
                    wit="#a #b #f1 #f2 #f3 #h #l #lon #m #p1 #p2 #p3 #p4 #pr #r #s #v1 #v2 #v3 #v4">turbinibus</lem><witDetail
                    target="#lem4" wit="#p1">p.c.</witDetail><rdg n="2" xml:id="rdg4"
                    wit="#o #p1">turbidinis</rdg><witDetail target="#rdg4"
                    wit="#p1">a.c.</witDetail></app> et qui veluti maria transmisimus, hoc
                    quasi stagnum pernavigemus. Nam satis habeo deliberatum, sicut <app
                    n="3"><lem n="1" xml:id="lem5"
                    wit="#a #b #f1 #f2 #f3 #l #lon #m #o #p1 #p2 #pr #r #s #v1 #v2 #v3 #v4">adhibendam</lem><witDetail
                    target="#lem5" wit="#lon">p.c.</witDetail><rdg n="2" xml:id="rdg5"
                    wit="#h #lon #p4">adhibendum</rdg><witDetail target="#rdg5"
                    wit="#lon">a.c.</witDetail><rdg n="3" wit="#p3">adibendum</rdg></app>
                    in conscriptione diligentiam, ita tenendam in editione constantiam.
                    Demum vero medium nihil est: namque aut minimum ex hisce metuendum est
                    aut per omnia omnino <app n="4"><lem n="1" xml:id="lem6"
                    wit="#a #b #f1 #f2 #f3 #h #l #lon #p1 #p2 #p3 #p4 #pr #r #s #v1 #v3 #v4">conticescendum</lem><witDetail
                    target="#lem6" wit="#p1">p.c.</witDetail><rdg n="2" xml:id="rdg6"
                    wit="#m #o #p1 #v2">conticiscendum</rdg><witDetail target="#rdg6"
                    wit="#p1">a.c.</witDetail></app>. Vale.</p>
            </div>
        </body>
    </text>
</TEI>
```

Here you can see that:

- each item has a single line, and thus a single `p`.
- the numbers in `app` are those of the fragments in the layer, which are not necessarily in the order of the text.
- the `lem` is always first, with its witnesses. It is the accepted reading or, when no entry is accepted, the one which is equal to the base text.
- witnesses can be found in more than one reading of the same `app`, when they were corrected: their notes (`a.c.`, `p.c.`) are in `witDetail`.
- an entry without a text is an omission, and gets the type set in `ZeroVariantType` (here `omissio`).
