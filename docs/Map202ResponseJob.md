
# Map202ResponseJob

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **id** | **kotlin.String** |  |  |
| **type** | [**inline**](#Type) |  |  |
| **status** | [**inline**](#Status) |  |  |
| **creditsReserved** | **kotlin.Int** |  |  |
| **creditsCharged** | **kotlin.Int** |  |  |
| **createdAt** | [**java.time.OffsetDateTime**](java.time.OffsetDateTime.md) |  |  |
| **updatedAt** | [**java.time.OffsetDateTime**](java.time.OffsetDateTime.md) |  |  |
| **result** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md) | Present after success. The result shape depends on job type. |  [optional] |
| **error** | **kotlin.String** | Present when the job has an error. |  [optional] |


<a id="Type"></a>
## Enum: type
| Name | Value |
| ---- | ----- |
| type | map, crawl, research, batch_extract |


<a id="Status"></a>
## Enum: status
| Name | Value |
| ---- | ----- |
| status | pending, running, succeeded, failed, cancelled |



