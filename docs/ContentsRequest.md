
# ContentsRequest

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **ids** | [**kotlin.collections.List&lt;java.net.URI&gt;**](java.net.URI.md) |  |  |
| **snapshotAsOf** | **kotlin.String** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. |  |
| **text** | **kotlin.Boolean** |  |  [optional] |
| **summary** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) | Request a summary with true or an object. Optional bounded JSON Schema for structured results. |  [optional] |
| **highlights** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) | Request excerpts with true or an object. Set semantic to use AI. |  [optional] |
