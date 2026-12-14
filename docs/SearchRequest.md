
# SearchRequest

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **query** | **kotlin.String** | Nonempty search query. |  |
| **searchDepth** | [**inline**](#SearchDepth) |  |  [optional] |
| **maxResults** | **kotlin.Int** | Maximum number of results. |  [optional] |
| **formats** | [**inline**](#kotlin.collections.Set&lt;Formats&gt;) | Representations returned under content. HTML is sanitized main-content HTML, not the original page. |  [optional] |


<a id="SearchDepth"></a>
## Enum: search_depth
| Name | Value |
| ---- | ----- |
| searchDepth | basic, advanced |


<a id="kotlin.collections.Set<Formats>"></a>
## Enum: formats
| Name | Value |
| ---- | ----- |
| formats | markdown, text, html |



