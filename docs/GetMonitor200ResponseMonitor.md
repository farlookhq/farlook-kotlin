
# GetMonitor200ResponseMonitor

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **id** | **kotlin.String** |  |  |
| **url** | [**java.net.URI**](java.net.URI.md) | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **intervalSeconds** | **kotlin.Int** |  |  |
| **maxPages** | **kotlin.Int** | Include the starting URL. Set above 1 to discover same-origin links. |  |
| **channels** | [**inline**](#kotlin.collections.List&lt;Channels&gt;) |  |  |
| **status** | **kotlin.String** |  |  |
| **checkedAt** | **kotlin.String** |  |  |
| **nextCheckAt** | **kotlin.String** |  |  |
| **failures** | **kotlin.Int** |  |  |
| **lastChange** | [**kotlin.Any**](.md) |  |  |
| **pages** | [**kotlin.collections.List&lt;GetMonitor200ResponseMonitorPagesInner&gt;**](GetMonitor200ResponseMonitorPagesInner.md) | Included for site monitors. |  [optional] |


<a id="kotlin.collections.List<Channels>"></a>
## Enum: channels
| Name | Value |
| ---- | ----- |
| channels | email, slack, webhook |
