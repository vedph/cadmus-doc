---
title: "Text Filters" 
layout: default
parent: "Rendition Architecture"
nav_order: 8
---

# Text Filters

- [Text Filters](#text-filters)
  - [Appender](#appender)
  - [BCP 47](#bcp-47)
  - [ISO 639](#iso-639)
  - [Markdown](#markdown)
  - [Mongo Token Extractor](#mongo-token-extractor)
  - [Replace](#replace)
  - [Sentence Split](#sentence-split)
  - [Source ID](#source-id)
  - [Thesaurus](#thesaurus)
  - [Other Proteus Filters](#other-proteus-filters)

Text filters (also named renderer filters) are applied to the output of a text tree renderer or a JSON renderer, in the order of the keys listed in its `FilterKeys` option (up to version 18.2.1, in the order of their definitions).

All the filters listed here work on strings, and are found in `Cadmus.Export`, except for the [replace](#replace) filter, which belongs to Proteus.

>⚠️ The filters getting data from the database ([token extractor](#mongo-token-extractor) and [thesaurus](#thesaurus)) use the repository in the rendering context, whatever their `ConnectionString`. This is set by the `render` command of the CLI tool and when building [previews](../cadmus-ui). If you run an export from [your own code](../develop#running-the-process-from-code), you must set it, or these filters will have no effect.

## Appender

👉 Append the specified text to the input.

- 🔑 `it.vedph.text-filter.str.appender`
- options:
  - `Text`: the text to append.

## BCP 47

👉 Replace [BCP 47](https://www.rfc-editor.org/info/bcp47) language tags, like `en-US`, with their names. This is similar to the [ISO 639](#iso-639) filter, but it can deal with languages including region, script, etc.

- 🔑 `it.vedph.text-filter.str.bcp47`
- options:
  - `Pattern`: the pattern used to identify language tags. It is assumed that the tag is the first captured group in a match. Default is `^^` followed by the tag.
  - `CustomTagNames`: an optional object where each property is a language tag, and its value is the name to use for it. Use this to add tags which are not known to the system, or to change their name.

## ISO 639

👉 Replace ISO639-3 or ISO639-2 codes with the corresponding English language names, e.g. `eng` with `English`. Often, when dealing with such codes they rather belong to a thesaurus (e.g. the list of languages used in a manuscript); in this case, you will rather use a thesaurus filter to resolve the codes, as this ensures that you get the desired name and locale. This filter instead is used as a quick way of resolving language codes when you just deal with ISO639 without recurring to a thesaurus, nor requiring localization.

- 🔑 `it.vedph.text-filter.str.iso639`
- options:
  - `Pattern`: the pattern used to identify ISO codes. It is assumed that the code is the first captured group in a match. Default is `^^` followed by 3 lowercase letters for ISO 639-3. For all the matches, the filter will extract the code, lookup it, and replace the matched expression with either the result or the code itself, when it was not found.
  - `TwoLetters`: true to use 2-letters codes instead of 3-letters codes.

## Markdown

👉 Render any Markdown region or the whole text, as specified in configuration.

- 🔑 `it.vedph.text-filter.str.markdown`
- options:
  - `MarkdownOpen`: the markdown region opening tag. When not set, it is assumed that the whole text is Markdown.
  - `MarkdownClose`: the markdown region closing tag. When not set, it is assumed that the whole text is Markdown.
  - `Format`: the Markdown regions target format: if not specified, nothing is done; if `txt`, any Markdown region is converted into plain text; if `html`, any Markdown region is converted into HTML.

## Mongo Token Extractor

👉 Replace all the text locations matched via a specified regular expression pattern with the corresponding text from the base text part.

- 🔑 `it.vedph.text-filter.str.mongo-token-extractor`
- options:
  - `ConnectionString`: connection string to the Mongo DB. This is usually omitted and supplied by the client code from its own application settings.
  - `LocationPattern`: the regular expression pattern representing a text location expression. It is assumed that the first capture group in it is the text location. Default is a location between `@{` and `}`, e.g. `@{1.2}`.
  - `TextTemplate`: the template used to render the text extracted, where `{text}` is the placeholder for it. When not set, the text is used as it is.
  - `WholeToken`: a value indicating whether to extract the whole token from the base text, even when the coordinates refer to a portion of it.
  - `StartMarker` (when `WholeToken` is true): the start marker to insert at the beginning of the token portion when extracting the whole token. Default is `[`.
  - `EndMarker` (when `WholeToken` is true): the end marker to insert at the end of the token portion when extracting the whole token. Default is `]`.
  - `TextCutting`: true to enable text cutting.

When text cutting is enabled, you can specify these additional options:

- `Mode`: the operational mode for the cutter: 0=cut tail (like `ABC...`); 1=cut head (like `...ABC`); 2=cut both tail and head (like `...ABC...`); 3=cut body (like `ABC...DEF`).
- `Limit`:  the limit to the resulting text extent. This is either the maximum desired text length, or the maximum desired text extent expressed as a percentage of the total text's length. Default=100.
- `MinusLimit`: the limit by which the maximum length can be reduced. Default=10.
- `PlusLimit`: the limit by which the maximum length can be increased. Default=10.
- `LimitAsPercents`: true if limits are expressed as percentages.
- `Ellipsis`: the text to append as ellipsis indicator when text is cut. Default=`...`.
- `StopChars`: characters marking a stop, in descending order of importance. Default=`.?!;:,/ -`. These are used to locate the preferred locations for a cut.
- `LineFlattening`: true to replace line ends with spaces before cutting the text.

## Replace

👉 Perform any text replacements, either literals or based on regular expressions.

- 🔑 `text-filter.str.replacer`
- options:
  - `Replacements`: an array of objects with these properties:
    - `Source`: the text or pattern to find.
    - `Target`: the replacement.
    - `Repetitions`: the max repetitions count, or 0 for no limit (=keep replacing until no more changes).
    - `IsPattern`: `true` if `Source` is a regular expression pattern rather than a literal.

>⚠️ Unless you need to effectively repeat the replacement, always set the `Repetitions` property to 1 to optimize the performance. Otherwise, the default value being 0 (=no limit), all the replacements which need to be executed just once will be repeated a second time just to discover that no repetition is required.

## Sentence Split

👉 Essential split text at sentences. Sentence splitting is performed on the basis of a list of end-of-sentence markers.

- 🔑 `it.vedph.text-filter.str.sentence-split`
- options:
  - `EndMarkers`: the end-of-sentence marker characters. Each character in this string is treated as a sentence end marker. Any sequence of such end marker characters is treated as a single end. Default characters are `.`, `?`, `!`, Greek question mark (U+037E), and ellipsis (U+2026).
  - `BlackOpeners`: the "black" section openers characters. Each character in this string has a corresponding closing character in `BlackClosers`, and marks the beginning of a section which may contain end markers which will not count as sentence separators. This is typically used for parentheses, e.g. "hoc tibi dico (cui enim?) ut sapias", where we do not want the sentence to stop after the question mark. These sections cannot be nested, so you are free to use the same character both as an opener and as a closer, e.g. an EM dash. The default value is `(`. If no such sections must be detected, just leave this empty.
  - `BlackClosers`: the "black" section closers. Each character in this string has a corresponding opening character in `BlackOpeners`. The default value is `)`. If no such sections must be detected, just leave this null.
  - `NewLine`: the newline marker to use. The default value is the newline sequence of the host OS.
  - `Trimming`: a value indicating whether trimming spaces/tabs at both sides of any inserted newline is enabled.
  - `CrLfRemoval`: a value indicating whether CR/LF should be removed when filtering. When this is true, any CR or CR+LF or LF is replaced with a space.

## Source ID

👉 Replace all the source identifiers delimited between a specified pair of opening and closing tags with the corresponding mapped identifiers got from the rendering context. For instance, a segment source ID with form `seg/itemId/nodeId` is mapped to a target ID like `seg123`. This assumes that the source ID is prefixed by the map name (e.g. `seg`) followed by a slash. See [identifiers](../tei#identifiers) for more. You do not need this filter for the builtin stand-off output, where layers already get their [pointers](../tei#linking-layers-to-text).

- 🔑 `it.vedph.text-filter.str.source-id`
- options:
  - `TagOpen`: the tag opening the fragment key to be mapped (default `#[`).
  - `TagClose`: the tag closing the fragment key to be mapped (default `]#`).
  - `OmitUnresolved`: true to omit unresolved keys rather than passing them through.

## Thesaurus

👉 Lookup any thesaurus entry by its ID, replacing it with its value when found, or with the entry ID when not found.

- 🔑 `it.vedph.text-filter.str.mongo-thesaurus`
- options:
  - `ConnectionString`: connection string to the Mongo DB. This is usually omitted and supplied by the client code from its own application settings.
  - `Pattern`: the regular expression pattern representing a thesaurus ID to lookup: it is assumed that this expression has two named captures, `t` for the thesaurus ID, and `e` for its entry ID. The default pattern is a `$` followed by the thesaurus ID, `:`, and the entry ID.

## Other Proteus Filters

Any Proteus text filter in `Proteus.Text` and `Proteus.Text.Xml` can be used here. Among them:

- `text-filter.str.transform`: string transformations.
- `text-filter.xml.element-wrapper`, `text-filter.xml.node-unwrapper`, `text-filter.xml.scoped-replacer`, `text-filter.xml.transform`: filters working on XML elements.
- `text-filter.xml.serializer`: convert an XML element into a string.

See the [Proteus documentation](https://github.com/vedph/proteus) for their options. When a filter requires a type of object different from the one received, an adapter converts it; at the end, the result is always converted into a string.
