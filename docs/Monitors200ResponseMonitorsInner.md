
# Monitors200ResponseMonitorsInner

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


<a id="kotlin.collections.List<Channels>"></a>
## Enum: channels
| Name | Value |
| ---- | ----- |
| channels | email, slack, webhook |
