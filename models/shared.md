---
title: "Models - List" 
layout: default
parent: Models
nav_order: 1
---

# Shared Models

This list contains the general-purpose models used by many Cadmus-based projects. The models specific to a project are described in the corresponding repository.

>The `models.json` files listed here contain the definitions of the models found in each group of parts. These can be used to enable facet editing within the Cadmus editor, by adding a `models` key under the backend profile's `settings` property. They provide the facet editor with the list of the available parts/fragments (which is determined by the modules included in the API backend of each project), their thesauri IDs, and their base-text role.

## Bricks

Bricks are reusable UI components mostly used in part or fragment editors. Many of them are related to specific models in the backend, while others are just UI widgets which make it easier to build specific UI functionality. You can play with bricks at the bricks demo website:

- 🚀 [V3 bricks demo](https://cadmus-bricks-v3.fusi-soft.com)
- [legacy V2 bricks demo](https://cadmus-bricks.fusi-soft.com)

### Reference Bricks

- [asserted chronotope](https://github.com/vedph/cadmus-bricks/blob/master/docs/asserted-chronotope.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-asserted-chronotope/README.md))
- [asserted composite ID](https://github.com/vedph/cadmus-bricks/blob/master/docs/asserted-composite-id.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-asserted-ids/README.md))
- [asserted date](https://github.com/vedph/cadmus-bricks/blob/master/docs/asserted-date.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-historical-date/README.md))
- [asserted ID](https://github.com/vedph/cadmus-bricks/blob/master/docs/asserted-id.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-asserted-ids/README.md))
- [asserted place](https://github.com/vedph/cadmus-bricks/blob/master/docs/asserted-place.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-asserted-chronotope/README.md))
- [assertion](https://github.com/vedph/cadmus-bricks/blob/master/docs/assertion.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-assertion/README.md))
- [chronotope](https://github.com/vedph/cadmus-bricks/blob/master/docs/chronotope.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-chronotope/README.md))
- [citation](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-citation/README.md): structured literary citations.
- [datation](https://github.com/vedph/cadmus-bricks/blob/master/docs/datation.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-historical-date/README.md))
- [decorated count](https://github.com/vedph/cadmus-bricks/blob/master/docs/decorated-count.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-decorated-counts/README.md))
- [decorated IDs](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-decorated-ids/README.md): identifiers with optional rank, tag, and documental sources.
- [document reference](https://github.com/vedph/cadmus-bricks/blob/master/docs/doc-reference.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-doc-references/README.md))
- [external ID](https://github.com/vedph/cadmus-bricks/blob/master/docs/external-id.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-external-ids/README.md), no longer in use)
- [historical date](https://github.com/vedph/cadmus-bricks/blob/master/docs/historical-date.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-historical-date/README.md))
- [proper name piece](https://github.com/vedph/cadmus-bricks/blob/master/docs/proper-name-piece.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-proper-name/README.md))
- [proper name](https://github.com/vedph/cadmus-bricks/blob/master/docs/proper-name.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-proper-name/README.md))
- [ranked external ID](https://github.com/vedph/cadmus-bricks/blob/master/docs/ranked-external-id.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-external-ids/README.md), no longer in use)

### Physical Bricks

- [physical dimension](https://github.com/vedph/cadmus-bricks/blob/master/docs/physical-dimension.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-mat-physical-size/README.md))
- [physical grid](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-mat-physical-grid/README.md): a location on a grid ideally overlaid on a 2D physical surface.
- [physical measurement](https://github.com/vedph/cadmus-bricks/blob/master/docs/physical-measurement.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-mat-physical-size/README.md))
- [physical size](https://github.com/vedph/cadmus-bricks/blob/master/docs/physical-size.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-mat-physical-size/README.md))
- [physical state](https://github.com/vedph/cadmus-bricks/blob/master/docs/physical-state.md) ([V3 code](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-mat-physical-state/README.md))

### Location Bricks

- [codicological location](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-cod-location/README.md): locations in a manuscript.
- [geographical location](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-geo-location/README.md): geographical locations on a map.

### Lookup Bricks

- [lookup](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-lookup/README.md): the generic lookup components used by all the lookup services.
- [Biblissima+ lookup](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-biblissima-lookup/README.md): lookup via the Biblissima+ Reconciliation API.
- [DBPedia lookup](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-dbpedia-lookup/README.md): lookup in DBPedia.
- [GeoNames lookup](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-geonames-lookup/README.md): lookup in GeoNames.
- [Iconclass lookup](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-iconclass-lookup/README.md): lookup and builder for ICONCLASS notations.
- [MOL lookup](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-mol-lookup/README.md): lookup of Manus Online authority entries.
- [MUFI lookup](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-mufi-lookup/README.md): lookup of Medieval Unicode Font Initiative characters.
- [Pleiades lookup](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-pleiades-lookup/README.md): lookup and search in the Pleiades gazetteer of ancient places.
- [SPARQL](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-sparql/README.md): a generic client for SPARQL endpoints.
- [VIAF lookup](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-viaf-lookup/README.md): lookup in VIAF.
- [WHG lookup](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-whg-lookup/README.md): lookup in the World Historical Gazetteer.
- [Zotero lookup](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-zotero-lookup/README.md): lookup in Zotero libraries.

### Text Bricks

- [text block view](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-text-block-view/README.md): a view of text blocks.
- [text editing](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-text-ed/README.md): a plugin-based text editing service, typically used with Monaco editors.
- [text editing: Markdown plugins](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-text-ed-md/README.md): Markdown plugins for the text editing service.
- [text editing: text plugins](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-text-ed-txt/README.md): plain text plugins (e.g. emoji) for the text editing service.
- [text segment](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-text-segment/README.md): a viewer for segmented text, with selection of its segments.

### UI Bricks

- [custom action bar](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-ui-custom-action-bar/README.md): a bar of custom actions.
- [flag set](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-ui-flag-set/README.md): a set of checkable flags.
- [named value](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-named-value/README.md): editors for name/value pairs.
- [note set](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-ui-note-set/README.md): a set of notes.
- [object view](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-ui-object-view/README.md): a read-only view of an object's properties.

## General Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/models.json)

- parts:
  - [asserted historical dates](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/asserted-historical-dates-part.md)
  - [bibliography](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/bibliography-part.md)
  - [categories](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/categories-part.md)
  - [chronotopes](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/chronotopes-part.md)
  - [comment](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/comment-part.md)
  - [decorated counts](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/decorated-counts-part.md)
  - [district location](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/district-location-part.md)
  - [document references](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/doc-references-part.md)
  - [external bibliography](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/ext-bibliography-part.md)
  - [external IDs](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/external-ids-part.md)
  - [flags](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/flags-part.md)
  - [hierarchy](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/hierarchy-part.md)
  - [historical date](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/historical-date-part.md)
  - [historical events](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/historical-events-part.md)
  - [index keywords](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/index-keywords-part.md)
  - [keywords](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/keywords-part.md)
  - [metadata](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/metadata-part.md)
  - [names](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/names-part.md)
  - [note](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/note-part.md)
  - [numbering](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/numbering-part.md)
  - [physical measurements](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/physical-measurements-part.md)
  - [physical states](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/physical-states-part.md)
  - [pin-links](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/pin-links-part.md)
  - [tiled text](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/tiled-text-part.md)
  - [tiled text layer](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/tiled-text-layer-part.md)
  - [token text](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/token-text-part.md)
  - [token text layer](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/token-text-layer-part.md)
- fragments:
  - [chronology](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/chronology-layer-fragment.md)
  - [comment](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/comment-layer-fragment.md)
  - [pin-links](https://github.com/vedph/cadmus-core/tree/master/docs/models/general/pin-links-layer-fragment.md)

- [taxonomies subsystem](../linking/taxonomies.md):
  - [taxonomies store tree nodes part](https://github.com/vedph/taxo-store/blob/master/docs/taxo-store-nodes.md)

## Codicology Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-codicology/blob/master/docs/models.json)

- parts:
  - [bindings](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-bindings-part.md)
  - [contents](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-contents-part.md)
  - [decorations](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-decorations-part.md)
  - [edits](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-edits-part.md)
  - [hands](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-hands-part.md)
  - [layouts](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-layouts-part.md)
  - [location ranges](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-location-ranges-part.md)
  - [material description](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-material-dsc-part.md)
  - [sheet labels](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-sheet-labels-part.md)
  - [shelfmarks](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-shelfmarks-part.md)
  - [watermarks](https://github.com/vedph/cadmus-codicology/blob/master/docs/cod-watermarks-part.md)

>This project is connected to the [codicological layout view](https://github.com/vedph/cod-layout-view) web component library, which contains services and models representing manuscript layout formulas, and is a generalization inspired by Cadmus codicology layout formulas.

## Epigraphy Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-epigraphy/blob/master/docs/models.json)

- parts:
  - [scripts](https://github.com/vedph/cadmus-epigraphy/blob/master/docs/epi-scripts-part.md)
  - [signs](https://github.com/vedph/cadmus-epigraphy/blob/master/docs/epi-signs-part.md)
  - [support](https://github.com/vedph/cadmus-epigraphy/blob/master/docs/epi-support-part.md)
  - [technique](https://github.com/vedph/cadmus-epigraphy/blob/master/docs/epi-technique-part.md)
  - [support fragments](https://github.com/vedph/cadmus-epigraphy/blob/master/docs/epi-support-frr-part.md)
  - [formula patterns](https://github.com/vedph/cadmus-epigraphy/blob/master/docs/epi-formula-patterns-part.md)
- fragments:
  - [ligatures](https://github.com/vedph/cadmus-epigraphy/blob/master/docs/epi-ligatures-layer-fragment.md)

## Geography Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-geo/blob/master/docs/models.json)

- parts:
  - [asserted locations](https://github.com/vedph/cadmus-geo/blob/master/docs/asserted-locations-part.md)
  - [asserted toponyms](https://github.com/vedph/cadmus-geo/blob/master/docs/asserted-toponyms-part.md)

## Iconography Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-iconography/blob/master/docs/models.json)

- parts:
  - [iconography instructions](https://github.com/vedph/cadmus-iconography/blob/master/docs/ico-instructions-part.md)

## Imaging Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-img/blob/master/docs/models.json)

- parts:
  - [W3C gallery image annotations](https://github.com/vedph/cadmus-img/blob/master/docs/w3c-gallery-image-annotations-part.md)

## Lexicography Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-lexicography/blob/master/docs/models.json)

- parts:
  - [lemma](https://github.com/vedph/cadmus-lexicography/blob/master/docs/lemma-part.md)
  - [word forms](https://github.com/vedph/cadmus-lexicography/blob/master/docs/word-forms-part.md)
  - [word senses](https://github.com/vedph/cadmus-lexicography/blob/master/docs/word-senses-part.md)
  - [word collocations](https://github.com/vedph/cadmus-lexicography/blob/master/docs/word-collocations-part.md)

## Philology Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-core/blob/master/docs/models/philology/models.json)

- fragments:
  - [apparatus](https://github.com/vedph/cadmus-core/blob/master/docs/models/philology/apparatus-layer-fragment.md)
  - [metrics](https://github.com/vedph/cadmus-core/blob/master/docs/models/philology/metrics-layer-fragment.md)
  - [orthography](https://github.com/vedph/cadmus-core/blob/master/docs/models/philology/orthography-layer-fragment.md)
  - †[quotations](https://github.com/vedph/cadmus-core/blob/master/docs/models/philology/quotations-layer-fragment.md)
  - †[witnesses](https://github.com/vedph/cadmus-core/blob/master/docs/models/philology/witnesses-layer-fragment.md)

>`†` marks obsoleted parts.

## Project-Specific Models

These models were created for specific projects, but can be reused in others.

### Archive Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-archive-parts/blob/master/docs/models.json)

- parts:
  - [archive attachments](https://github.com/vedph/cadmus-archive-parts/blob/master/docs/archive-attachments-part.md)
  - [archive counts](https://github.com/vedph/cadmus-archive-parts/blob/master/docs/archive-counts-part.md)
  - [archive date](https://github.com/vedph/cadmus-archive-parts/blob/master/docs/archive-date-part.md)
  - [archive envelope](https://github.com/vedph/cadmus-archive-parts/blob/master/docs/archive-envelope-part.md)
  - [archive marks](https://github.com/vedph/cadmus-archive-parts/blob/master/docs/archive-marks-part.md)

### CHGC Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-chgc/blob/master/docs/models.json)

- parts:
  - [CHGC image annotations](https://github.com/vedph/cadmus-chgc/blob/master/docs/chgc-image-annotations-part.md)

### GVE Parts

- ⚙️ [models.json](https://github.com/vedph/gve-core/blob/master/docs/models.json)

- parts:
  - [GVE hands](https://github.com/vedph/gve-core/blob/master/docs/gve-hands-part.md)
  - [GVE snapshot](https://github.com/vedph/gve-core/blob/master/docs/gve-snapshot-part.md)

### Ingra Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus_ingra/blob/master/docs/models.json)

- parts:
  - [drawing info](https://github.com/vedph/cadmus_ingra/blob/master/docs/drawing-info-part.md)
  - [graffiti info](https://github.com/vedph/cadmus_ingra/blob/master/docs/graffiti-info-part.md)
  - [prison info](https://github.com/vedph/cadmus_ingra/blob/master/docs/prison-info-part.md)
  - [prison location](https://github.com/vedph/cadmus_ingra/blob/master/docs/prison-location-part.md)
  - [prisoner info](https://github.com/vedph/cadmus_ingra/blob/master/docs/prisoner-info-part.md)

### Itinera Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-itinera/blob/master/docs/models.json)

- parts:
  - [chronotopics](https://github.com/vedph/cadmus-itinera/blob/master/docs/chronotopics-part.md)
  - [manuscript loci critici](https://github.com/vedph/cadmus-itinera/blob/master/docs/cod-loci-part.md)
  - [manuscript poem ranges](https://github.com/vedph/cadmus-itinera/blob/master/docs/cod-poem-ranges-part.md)
  - [letter info](https://github.com/vedph/cadmus-itinera/blob/master/docs/letter-info-part.md)
  - [literary work info](https://github.com/vedph/cadmus-itinera/blob/master/docs/literary-work-info-part.md)
  - [person info](https://github.com/vedph/cadmus-itinera/blob/master/docs/person-info-part.md)
  - [person works](https://github.com/vedph/cadmus-itinera/blob/master/docs/person-works-part.md)
  - [referenced texts](https://github.com/vedph/cadmus-itinera/blob/master/docs/referenced-texts-part.md)
  - [related persons](https://github.com/vedph/cadmus-itinera/blob/master/docs/related-persons-part.md)
  - [witnesses](https://github.com/vedph/cadmus-itinera/blob/master/docs/witnesses-part.md)

### Lon Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-lon/blob/master/docs/models.json)

- parts:
  - [letter attachments](https://github.com/vedph/cadmus-lon/blob/master/docs/letter-attachments-part.md)
  - [letter info](https://github.com/vedph/cadmus-lon/blob/master/docs/letter-info-part.md)
  - [quoted works](https://github.com/vedph/cadmus-lon/blob/master/docs/quoted-works-part.md)

### NDP Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-ndp-v2/blob/master/docs/models.json)

- parts:
  - [codicological fragment layout](https://github.com/vedph/cadmus-ndp-v2/blob/master/docs/cod-fr-layout-part.md)
  - [codicological fragment quire labels](https://github.com/vedph/cadmus-ndp-v2/blob/master/docs/cod-fr-quire-labels-part.md)
  - [codicological fragment rulings](https://github.com/vedph/cadmus-ndp-v2/blob/master/docs/cod-fr-rulings-part.md)
  - [codicological fragment support](https://github.com/vedph/cadmus-ndp-v2/blob/master/docs/cod-fr-support-part.md)
  - [drawing technique](https://github.com/vedph/cadmus-ndp-v2/blob/master/docs/drawing-tech-part.md)
  - [figurative plan implementation](https://github.com/vedph/cadmus-ndp-v2/blob/master/docs/figurative-plan-impl-part.md)
  - [figurative plan](https://github.com/vedph/cadmus-ndp-v2/blob/master/docs/figurative-plan-part.md)
  - [notable word forms](https://github.com/vedph/cadmus-ndp-v2/blob/master/docs/notable-word-forms-part.md)
  - [print fonts](https://github.com/vedph/cadmus-ndp-v2/blob/master/docs/print-fonts-part.md)
  - [text passages](https://github.com/vedph/cadmus-ndp-v2/blob/master/docs/text-passages-part.md)

### Pura Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-pura/blob/master/docs/models.json)

- parts:
  - [word forms](https://github.com/vedph/cadmus-pura/blob/master/docs/word-forms-part.md)
- fragments:
  - [lemma tag](https://github.com/vedph/cadmus-pura/blob/master/docs/lemma-tag-layer-fragment.md)

### Renovella Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-renovella/blob/master/docs/models.json)

- parts:
  - [available witnesses](https://github.com/vedph/cadmus-renovella/blob/master/docs/available-witnesses-part.md)
  - [poems info](https://github.com/vedph/cadmus-renovella/blob/master/docs/poems-info-part.md)
  - [poetic texts](https://github.com/vedph/cadmus-renovella/blob/master/docs/poetic-texts-part.md)
  - [tale info](https://github.com/vedph/cadmus-renovella/blob/master/docs/tale-info-part.md)
  - [tale story](https://github.com/vedph/cadmus-renovella/blob/master/docs/tale-story-part.md)

### TES Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus-tes/blob/master/docs/models.json)

- parts:
  - [site resources](https://github.com/vedph/cadmus-tes/blob/master/docs/site-resources-part.md)

### TGR Parts

- ⚙️ [models.json](https://github.com/vedph/cadmus_tgr/blob/master/docs/models.json)

- parts:
  - [available witnesses](https://github.com/vedph/cadmus_tgr/blob/master/docs/available-witnesses-part.md)
  - [manuscript contents](https://github.com/vedph/cadmus_tgr/blob/master/docs/ms-contents-part.md)
  - [manuscript formal features](https://github.com/vedph/cadmus_tgr/blob/master/docs/ms-formal-features-part.md)
  - [manuscript history](https://github.com/vedph/cadmus_tgr/blob/master/docs/ms-history-part.md)
  - [manuscript ornaments](https://github.com/vedph/cadmus_tgr/blob/master/docs/ms-ornaments-part.md)
  - [manuscript places](https://github.com/vedph/cadmus_tgr/blob/master/docs/ms-places-part.md)
  - [manuscript scripts](https://github.com/vedph/cadmus_tgr/blob/master/docs/ms-scripts-part.md)
  - [manuscript signatures](https://github.com/vedph/cadmus_tgr/blob/master/docs/ms-signatures-part.md)
  - [manuscript units](https://github.com/vedph/cadmus_tgr/blob/master/docs/ms-units-part.md)
- fragments:
  - [available witnesses](https://github.com/vedph/cadmus_tgr/blob/master/docs/available-witnesses-layer-fragment.md)
  - [interpolations](https://github.com/vedph/cadmus_tgr/blob/master/docs/interpolations-layer-fragment.md)
  - [linguistic tags](https://github.com/vedph/cadmus_tgr/blob/master/docs/ling-tags-layer-fragment.md)
  - [quotations with variants](https://github.com/vedph/cadmus_tgr/blob/master/docs/var-quotations-layer-fragment.md)
