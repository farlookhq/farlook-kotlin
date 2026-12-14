
# CrawlRequest

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **url** | [**java.net.URI**](java.net.URI.md) | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **maxPages** | **kotlin.Int** |  |  [optional] |
| **formats** | [**inline**](#kotlin.collections.Set&lt;Formats&gt;) | Representations returned under content. HTML is sanitized main-content HTML, not the original page. |  [optional] |
| **includeRawHtml** | **kotlin.Boolean** | Also return the fetched, untrusted original HTML under raw_html. Never render it directly. |  [optional] |


<a id="kotlin.collections.Set<Formats>"></a>
## Enum: formats
| Name | Value |
| ---- | ----- |
| formats | markdown, text, html |



