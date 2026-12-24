
# CreateMonitorRequest

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **url** | [**java.net.URI**](java.net.URI.md) | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |  |
| **intervalSeconds** | **kotlin.Int** |  |  [optional] |
| **maxPages** | **kotlin.Int** | Include the starting URL. Set above 1 to discover same-origin links. |  [optional] |
| **alerts** | [**CreateMonitorRequestAlerts**](CreateMonitorRequestAlerts.md) |  |  [optional] |
