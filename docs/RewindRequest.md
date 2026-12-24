
# RewindRequest

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **url** | [**java.net.URI**](java.net.URI.md) | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **compareAsOf** | **kotlin.String** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. |  [optional] |
| **formats** | [**inline**](#kotlin.collections.List&lt;Formats&gt;) |  |  [optional] |
| **snapshotAsOf** | **kotlin.String** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. |  [optional] |
| **summary** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) | Request a summary with true or an object. Optional bounded JSON Schema for structured results. |  [optional] |
| **highlights** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) | Request excerpts with true or an object. Set semantic to use AI. |  [optional] |


<a id="kotlin.collections.List<Formats>"></a>
## Enum: formats
| Name | Value |
| ---- | ----- |
| formats | markdown, html, timeline, diff |
