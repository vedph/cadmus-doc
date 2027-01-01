---
title: "Item ID Collectors" 
layout: default
parent: "Rendition Architecture"
nav_order: 2
---

# Item ID Collectors

Currently there is a single builtin item ID collector, based on Cadmus standard item filters.

## MongoDB Item ID Collector

- 🔑 `it.vedph.item-id-collector.mongo`
- options:
  - `ConnectionString`: connection string to the MongoDB database. This is usually omitted and supplied by the client code.
  - `PageNumber` (default=1): the number of the first page to read.
  - `PageSize` (default=20): the number of items read at a time.
  - `Title`
  - `Description`
  - `FacetId`
  - `GroupId`
  - `Flags`
  - `FlagMatching`: 0=all bits set, 1=any bits set, 2=all bits clear, 3=any bits clear. This is used only when `Flags` is set.
  - `UserId`
  - `MinModified`
  - `MaxModified`

Items are read page by page from the first page specified up to the last one. So, page number and size do not limit the results to a single page.
