
# ExtractRequest

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **url** | [**java.net.URI**](java.net.URI.md) | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **formats** | [**inline**](#kotlin.collections.Set&lt;Formats&gt;) | Representations returned under content. HTML is sanitized main-content HTML, not the original page. |  [optional] |
| **includeRawHtml** | **kotlin.Boolean** | Also return the fetched, untrusted original HTML under raw_html. Never render it directly. |  [optional] |
| **schema** | [**kotlin.Any**](.md) | Optional bounded JSON Schema (object, arrays and primitive types; no external references). |  [optional] |
| **snapshotAsOf** | **kotlin.String** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. |  [optional] |
| **summary** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) | Request a summary with true or an object. Optional bounded JSON Schema for structured results. |  [optional] |
| **highlights** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) | Request excerpts with true or an object. Set semantic to use AI. |  [optional] |


<a id="kotlin.collections.Set<Formats>"></a>
## Enum: formats
| Name | Value |
| ---- | ----- |
| formats | markdown, text, html |



