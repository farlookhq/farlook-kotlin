# FarlookApi

All URIs are relative to *https://farlook.invalid*

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**authStatus**](FarlookApi.md#authStatus) | **GET** /v1/auth/status | Check your API key |
| [**batchExtract**](FarlookApi.md#batchExtract) | **POST** /v1/batch-extract | Extract a list of public pages |
| [**cancelJob**](FarlookApi.md#cancelJob) | **POST** /v1/jobs/{id}/cancel | Cancel a job |
| [**contents**](FarlookApi.md#contents) | **POST** /v1/contents | Read archived pages |
| [**crawl**](FarlookApi.md#crawl) | **POST** /v1/crawl | Read a bounded set of site pages |
| [**createMonitor**](FarlookApi.md#createMonitor) | **POST** /v1/monitors | Schedule page or site checks |
| [**dataCall**](FarlookApi.md#dataCall) | **POST** /v1/data/{platform}/{method} | Call a Farlook Data method |
| [**dataCategories**](FarlookApi.md#dataCategories) | **GET** /v1/data/categories | Read Data categories |
| [**dataMethod**](FarlookApi.md#dataMethod) | **GET** /v1/data/methods/{platform}/{method} | Read Data method |
| [**dataMethods**](FarlookApi.md#dataMethods) | **GET** /v1/data/methods | Read Data methods |
| [**dataPlatform**](FarlookApi.md#dataPlatform) | **GET** /v1/data/platforms/{platform} | Read Data platform |
| [**dataPlatforms**](FarlookApi.md#dataPlatforms) | **GET** /v1/data/platforms | Read Data platforms |
| [**extract**](FarlookApi.md#extract) | **POST** /v1/extract | Turn a page into readable content |
| [**getMonitor**](FarlookApi.md#getMonitor) | **GET** /v1/monitors/{id} | Inspect a monitor and its pages |
| [**job**](FarlookApi.md#job) | **GET** /v1/jobs/{id} | Get a job and its result |
| [**jobs**](FarlookApi.md#jobs) | **GET** /v1/jobs | List background jobs |
| [**logs**](FarlookApi.md#logs) | **GET** /v1/logs | List request logs |
| [**map**](FarlookApi.md#map) | **POST** /v1/map | Discover page and sitemap URLs |
| [**monitorHistory**](FarlookApi.md#monitorHistory) | **GET** /v1/monitors/{id}/history | Read change history and alert status |
| [**monitors**](FarlookApi.md#monitors) | **GET** /v1/monitors | List workspace monitors |
| [**registerWebhook**](FarlookApi.md#registerWebhook) | **POST** /v1/jobs/{id}/webhook | Register a completion webhook |
| [**research**](FarlookApi.md#research) | **POST** /v1/research | Generate a source-linked report |
| [**rewind**](FarlookApi.md#rewind) | **POST** /v1/rewind | Inspect page history |
| [**search**](FarlookApi.md#search) | **POST** /v1/search | Find pages across the web |
| [**stopMonitor**](FarlookApi.md#stopMonitor) | **DELETE** /v1/monitors/{id} | Stop a monitor and delete its history |
| [**usage**](FarlookApi.md#usage) | **GET** /v1/usage | Read your workspace balance |
| [**webhookStatus**](FarlookApi.md#webhookStatus) | **GET** /v1/jobs/{id}/webhook | Read webhook delivery status |


<a id="authStatus"></a>
# **authStatus**
> AuthStatus200Response authStatus()

Check your API key

Verify an active workspace API key and list its permissions. Credits are null without the usage scope.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
try {
    val result : AuthStatus200Response = apiInstance.authStatus()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#authStatus")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#authStatus")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**AuthStatus200Response**](AuthStatus200Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="batchExtract"></a>
# **batchExtract**
> Map202Response batchExtract(batchExtractRequest, idempotencyKey)

Extract a list of public pages

Creates a background job for up to 20 unique public URLs. Returns successful pages and individual failures; poll the job for results.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val batchExtractRequest : BatchExtractRequest = {"urls":["https://www.postgresql.org/about/","https://www.postgresql.org/docs/"]} // BatchExtractRequest |
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | Use a unique key per logical operation and reuse it for retries with identical input.
try {
    val result : Map202Response = apiInstance.batchExtract(batchExtractRequest, idempotencyKey)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#batchExtract")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#batchExtract")
    e.printStackTrace()
}
```

### Parameters
| **batchExtractRequest** | [**BatchExtractRequest**](BatchExtractRequest.md)|  | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey** | **kotlin.String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a id="cancelJob"></a>
# **cancelJob**
> CancelJob200Response cancelJob(id)

Cancel a job

Cancels a pending or running job and refunds its reservation when the transition succeeds. An in-flight upstream call may finish, but its result is discarded. Terminal jobs cannot be cancelled.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val id : kotlin.String = id_example // kotlin.String | Job ID returned by map, crawl, batch extract or research.
try {
    val result : CancelJob200Response = apiInstance.cancelJob(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#cancelJob")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#cancelJob")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **kotlin.String**| Job ID returned by map, crawl, batch extract or research. | |

### Return type

[**CancelJob200Response**](CancelJob200Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="contents"></a>
# **contents**
> Contents200Response contents(contentsRequest, idempotencyKey)

Read archived pages

Read up to ten known URLs by a UTC cutoff. Normalized duplicates count once. Check statuses for missing pages. Never contacts the live site. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val contentsRequest : ContentsRequest = {"ids":["https://farlook.example/"],"snapshotAsOf":"2025-01-01"} // ContentsRequest |
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | Use a unique key per logical operation and reuse it for retries with identical input.
try {
    val result : Contents200Response = apiInstance.contents(contentsRequest, idempotencyKey)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#contents")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#contents")
    e.printStackTrace()
}
```

### Parameters
| **contentsRequest** | [**ContentsRequest**](ContentsRequest.md)|  | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey** | **kotlin.String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Contents200Response**](Contents200Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a id="crawl"></a>
# **crawl**
> Map202Response crawl(crawlRequest, idempotencyKey)

Read a bounded set of site pages

Follows same-origin links, deduplicates URLs and keeps successful pages when others fail. max_pages limits attempted pages, not guaranteed successes. Stops starting pages after 120 seconds; an in-flight fetch can finish later. Cancellation is checked between pages.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val crawlRequest : CrawlRequest = {"url":"https://www.postgresql.org/","max_pages":3} // CrawlRequest |
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | Use a unique key per logical operation and reuse it for retries with identical input.
try {
    val result : Map202Response = apiInstance.crawl(crawlRequest, idempotencyKey)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#crawl")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#crawl")
    e.printStackTrace()
}
```

### Parameters
| **crawlRequest** | [**CrawlRequest**](CrawlRequest.md)|  | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey** | **kotlin.String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a id="createMonitor"></a>
# **createMonitor**
> CreateMonitor201Response createMonitor(createMonitorRequest)

Schedule page or site checks

Create up to 10 schedules per workspace. Identical settings return the existing monitor. Failed checks are free.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val createMonitorRequest : CreateMonitorRequest = {"url":"https://www.postgresql.org/docs/","interval_seconds":3600} // CreateMonitorRequest |
try {
    val result : CreateMonitor201Response = apiInstance.createMonitor(createMonitorRequest)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#createMonitor")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#createMonitor")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **createMonitorRequest** | [**CreateMonitorRequest**](CreateMonitorRequest.md)|  | |

### Return type

[**CreateMonitor201Response**](CreateMonitor201Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a id="dataCall"></a>
# **dataCall**
> kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt; dataCall(platform, method, requestBody, idempotencyKey)

Call a Farlook Data method

Check the scope and availability in GET /v1/data/methods/{platform}/{method}. Only methods marked Available accept live requests. Start allows 50 successful Social requests per workspace per UTC month, including pages. Reuse cursors with the same input. Replays outside the permitted retention period return 409.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val platform : kotlin.String = platform_example // kotlin.String | Platform identifier, e.g. twitter.
val method : kotlin.String = method_example // kotlin.String | Method identifier, e.g. profile.
val requestBody : kotlin.collections.Map<kotlin.String, kotlin.Any> = {"username":"example"} // kotlin.collections.Map<kotlin.String, kotlin.Any> |
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | Use a unique key per logical operation and reuse it for retries with identical input.
try {
    val result : kotlin.collections.Map<kotlin.String, kotlin.Any> = apiInstance.dataCall(platform, method, requestBody, idempotencyKey)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#dataCall")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#dataCall")
    e.printStackTrace()
}
```

### Parameters
| **platform** | **kotlin.String**| Platform identifier, e.g. twitter. | |
| **method** | **kotlin.String**| Method identifier, e.g. profile. | |
| **requestBody** | [**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md)|  | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey** | **kotlin.String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a id="dataCategories"></a>
# **dataCategories**
> kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt; dataCategories(category, platform, q, limit, cursor)

Read Data categories

List the categories visible to this key. Filter by category, platform or search text.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val category : kotlin.String = category_example // kotlin.String | Catalog category.
val platform : kotlin.String = platform_example // kotlin.String | Catalog platform.
val q : kotlin.String = q_example // kotlin.String | Catalog q.
val limit : kotlin.Int = 56 // kotlin.Int | Catalog limit.
val cursor : kotlin.String = cursor_example // kotlin.String | Catalog cursor.
try {
    val result : kotlin.collections.Map<kotlin.String, kotlin.Any> = apiInstance.dataCategories(category, platform, q, limit, cursor)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#dataCategories")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#dataCategories")
    e.printStackTrace()
}
```

### Parameters
| **category** | **kotlin.String**| Catalog category. | [optional] |
| **platform** | **kotlin.String**| Catalog platform. | [optional] |
| **q** | **kotlin.String**| Catalog q. | [optional] |
| **limit** | **kotlin.Int**| Catalog limit. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **cursor** | **kotlin.String**| Catalog cursor. | [optional] |

### Return type

[**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="dataMethod"></a>
# **dataMethod**
> kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt; dataMethod(platform, method)

Read Data method

Inspect the input and output schemas, page price, limits and examples for one method.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val platform : kotlin.String = platform_example // kotlin.String | Platform identifier.
val method : kotlin.String = method_example // kotlin.String | Method identifier.
try {
    val result : kotlin.collections.Map<kotlin.String, kotlin.Any> = apiInstance.dataMethod(platform, method)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#dataMethod")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#dataMethod")
    e.printStackTrace()
}
```

### Parameters
| **platform** | **kotlin.String**| Platform identifier. | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **method** | **kotlin.String**| Method identifier. | |

### Return type

[**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="dataMethods"></a>
# **dataMethods**
> kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt; dataMethods(category, platform, q, limit, cursor)

Read Data methods

Browse method IDs, prices and delivery status. Planned Social schemas may change before release and have no published price. Only verified entries are available.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val category : kotlin.String = category_example // kotlin.String | Catalog category.
val platform : kotlin.String = platform_example // kotlin.String | Catalog platform.
val q : kotlin.String = q_example // kotlin.String | Catalog q.
val limit : kotlin.Int = 56 // kotlin.Int | Catalog limit.
val cursor : kotlin.String = cursor_example // kotlin.String | Catalog cursor.
try {
    val result : kotlin.collections.Map<kotlin.String, kotlin.Any> = apiInstance.dataMethods(category, platform, q, limit, cursor)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#dataMethods")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#dataMethods")
    e.printStackTrace()
}
```

### Parameters
| **category** | **kotlin.String**| Catalog category. | [optional] |
| **platform** | **kotlin.String**| Catalog platform. | [optional] |
| **q** | **kotlin.String**| Catalog q. | [optional] |
| **limit** | **kotlin.Int**| Catalog limit. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **cursor** | **kotlin.String**| Catalog cursor. | [optional] |

### Return type

[**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="dataPlatform"></a>
# **dataPlatform**
> kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt; dataPlatform(platform)

Read Data platform

Look up a platform and its category identifiers. Use the platform filter to list its methods.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val platform : kotlin.String = platform_example // kotlin.String | Platform identifier.
try {
    val result : kotlin.collections.Map<kotlin.String, kotlin.Any> = apiInstance.dataPlatform(platform)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#dataPlatform")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#dataPlatform")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **platform** | **kotlin.String**| Platform identifier. | |

### Return type

[**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="dataPlatforms"></a>
# **dataPlatforms**
> kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt; dataPlatforms(category, platform, q, limit, cursor)

Read Data platforms

Find platforms by name or identifier.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val category : kotlin.String = category_example // kotlin.String | Catalog category.
val platform : kotlin.String = platform_example // kotlin.String | Catalog platform.
val q : kotlin.String = q_example // kotlin.String | Catalog q.
val limit : kotlin.Int = 56 // kotlin.Int | Catalog limit.
val cursor : kotlin.String = cursor_example // kotlin.String | Catalog cursor.
try {
    val result : kotlin.collections.Map<kotlin.String, kotlin.Any> = apiInstance.dataPlatforms(category, platform, q, limit, cursor)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#dataPlatforms")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#dataPlatforms")
    e.printStackTrace()
}
```

### Parameters
| **category** | **kotlin.String**| Catalog category. | [optional] |
| **platform** | **kotlin.String**| Catalog platform. | [optional] |
| **q** | **kotlin.String**| Catalog q. | [optional] |
| **limit** | **kotlin.Int**| Catalog limit. | [optional] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **cursor** | **kotlin.String**| Catalog cursor. | [optional] |

### Return type

[**kotlin.collections.Map&lt;kotlin.String, kotlin.Any&gt;**](kotlin.Any.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="extract"></a>
# **extract**
> Extract200Response extract(extractRequest, idempotencyKey)

Turn a page into readable content

Extracts a public page or supported document, including PDFs with a text layer. A configured renderer can retry dynamic pages. Optional schema requests structured JSON after extraction. Browser actions and OCR are unavailable. Set snapshotAsOf for archive-only extraction with optional summary and highlights. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val extractRequest : ExtractRequest = {"url":"https://www.postgresql.org/about/","formats":["markdown","text"]} // ExtractRequest |
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | Use a unique key per logical operation and reuse it for retries with identical input.
try {
    val result : Extract200Response = apiInstance.extract(extractRequest, idempotencyKey)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#extract")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#extract")
    e.printStackTrace()
}
```

### Parameters
| **extractRequest** | [**ExtractRequest**](ExtractRequest.md)|  | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey** | **kotlin.String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Extract200Response**](Extract200Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a id="getMonitor"></a>
# **getMonitor**
> GetMonitor200Response getMonitor(id)

Inspect a monitor and its pages

Read the latest status, alert channels and discovered page schedules for a workspace monitor.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val id : kotlin.String = id_example // kotlin.String | Monitor ID returned by creation or listing.
try {
    val result : GetMonitor200Response = apiInstance.getMonitor(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#getMonitor")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#getMonitor")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **kotlin.String**| Monitor ID returned by creation or listing. | |

### Return type

[**GetMonitor200Response**](GetMonitor200Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="job"></a>
# **job**
> Map202Response job(id)

Get a job and its result

Poll this endpoint until status is succeeded, failed or cancelled. The result field appears after success.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val id : kotlin.String = id_example // kotlin.String | Job ID returned by map, crawl, batch extract or research.
try {
    val result : Map202Response = apiInstance.job(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#job")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#job")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **kotlin.String**| Job ID returned by map, crawl, batch extract or research. | |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="jobs"></a>
# **jobs**
> Jobs200Response jobs(limit, cursor, type, status)

List background jobs

Lists jobs belonging to the API key’s workspace, newest first.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val limit : kotlin.Int = 56 // kotlin.Int | Page size.
val cursor : kotlin.String = cursor_example // kotlin.String | Use next_cursor from the previous response. Newest records first.
val type : kotlin.String = type_example // kotlin.String | Filter by operation.
val status : kotlin.String = status_example // kotlin.String | Filter by job status.
try {
    val result : Jobs200Response = apiInstance.jobs(limit, cursor, type, status)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#jobs")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#jobs")
    e.printStackTrace()
}
```

### Parameters
| **limit** | **kotlin.Int**| Page size. | [optional] [default to 50] |
| **cursor** | **kotlin.String**| Use next_cursor from the previous response. Newest records first. | [optional] |
| **type** | **kotlin.String**| Filter by operation. | [optional] [enum: map, crawl, research, batch_extract] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **status** | **kotlin.String**| Filter by job status. | [optional] [enum: pending, running, succeeded, failed, cancelled] |

### Return type

[**Jobs200Response**](Jobs200Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="logs"></a>
# **logs**
> Logs200Response logs(limit, cursor, operation, statusCode)

List request logs

Returns workspace request records, newest first. Paginate using next_cursor.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val limit : kotlin.Int = 56 // kotlin.Int | Page size.
val cursor : kotlin.String = cursor_example // kotlin.String | Use next_cursor from the previous response. Newest records first.
val operation : kotlin.String = operation_example // kotlin.String | Filter by billed operation.
val statusCode : kotlin.Int = 56 // kotlin.Int | Filter by HTTP status.
try {
    val result : Logs200Response = apiInstance.logs(limit, cursor, operation, statusCode)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#logs")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#logs")
    e.printStackTrace()
}
```

### Parameters
| **limit** | **kotlin.Int**| Page size. | [optional] [default to 50] |
| **cursor** | **kotlin.String**| Use next_cursor from the previous response. Newest records first. | [optional] |
| **operation** | **kotlin.String**| Filter by billed operation. | [optional] [enum: search_basic, search_advanced, extract, map, crawl, research, batch_extract, website_to_markdown, ai_readiness, social, data, rewind, contents] |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **statusCode** | **kotlin.Int**| Filter by HTTP status. | [optional] |

### Return type

[**Logs200Response**](Logs200Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="map"></a>
# **map**
> Map202Response map(mapRequest, idempotencyKey)

Discover page and sitemap URLs

Discovers page links and same-origin sitemap URLs, including robots.txt directives and nested sitemaps. Accepts a page or sitemap URL. Returns at most 500 URLs; processes at most 5 sitemap documents and 8 total fetches within 45 seconds. Page links can include external URLs; sitemap fetches stay on the exact origin. Results are bounded, not a guaranteed complete site inventory.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val mapRequest : MapRequest = {"url":"https://www.postgresql.org/"} // MapRequest |
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | Use a unique key per logical operation and reuse it for retries with identical input.
try {
    val result : Map202Response = apiInstance.map(mapRequest, idempotencyKey)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#map")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#map")
    e.printStackTrace()
}
```

### Parameters
| **mapRequest** | [**MapRequest**](MapRequest.md)|  | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey** | **kotlin.String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a id="monitorHistory"></a>
# **monitorHistory**
> MonitorHistory200Response monitorHistory(id, before)

Read change history and alert status

Read up to 50 changes per page from the last 365 days, newest first. Use next_before for older changes.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val id : kotlin.String = id_example // kotlin.String | Monitor ID returned by creation or listing.
val before : kotlin.Int = 56 // kotlin.Int | Exclusive cursor from next_before.
try {
    val result : MonitorHistory200Response = apiInstance.monitorHistory(id, before)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#monitorHistory")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#monitorHistory")
    e.printStackTrace()
}
```

### Parameters
| **id** | **kotlin.String**| Monitor ID returned by creation or listing. | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **before** | **kotlin.Int**| Exclusive cursor from next_before. | [optional] |

### Return type

[**MonitorHistory200Response**](MonitorHistory200Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="monitors"></a>
# **monitors**
> Monitors200Response monitors()

List workspace monitors

Read schedules and their latest check status, ordered by URL.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
try {
    val result : Monitors200Response = apiInstance.monitors()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#monitors")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#monitors")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**Monitors200Response**](Monitors200Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="registerWebhook"></a>
# **registerWebhook**
> WebhookStatus200Response registerWebhook(id, registerWebhookRequest, idempotencyKey)

Register a completion webhook

Register one public HTTPS callback per job. A terminal job is delivered with a signed status notification, with up to five attempts.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val id : kotlin.String = id_example // kotlin.String | Job ID returned by map, crawl, batch extract or research.
val registerWebhookRequest : RegisterWebhookRequest = {"url":"https://example.com/farlook-webhook","secret":"replace-with-your-own-random-signing-secret"} // RegisterWebhookRequest |
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | Use a unique key per logical operation and reuse it for retries with identical input.
try {
    val result : WebhookStatus200Response = apiInstance.registerWebhook(id, registerWebhookRequest, idempotencyKey)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#registerWebhook")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#registerWebhook")
    e.printStackTrace()
}
```

### Parameters
| **id** | **kotlin.String**| Job ID returned by map, crawl, batch extract or research. | |
| **registerWebhookRequest** | [**RegisterWebhookRequest**](RegisterWebhookRequest.md)|  | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey** | **kotlin.String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**WebhookStatus200Response**](WebhookStatus200Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a id="research"></a>
# **research**
> Map202Response research(researchRequest, idempotencyKey)

Generate a source-linked report

Searches for up to 10 source URLs in either mode, then extracts their main text before report generation. The maximum is reserved upfront; unused credits are returned after settlement. Up to four extractions run concurrently within a 120-second source budget. Failed sources are excluded and listed in source_errors; if none succeed, the job fails and its reservation is refunded. The model receives at most 6,000 characters per successful page. evidence_type is extracted_pages. Citation identifiers are checked; this is not independent fact verification or iterative research.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val researchRequest : ResearchRequest = {"query":"Compare PostgreSQL indexing strategies","mode":"mini"} // ResearchRequest |
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | Use a unique key per logical operation and reuse it for retries with identical input.
try {
    val result : Map202Response = apiInstance.research(researchRequest, idempotencyKey)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#research")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#research")
    e.printStackTrace()
}
```

### Parameters
| **researchRequest** | [**ResearchRequest**](ResearchRequest.md)|  | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey** | **kotlin.String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Map202Response**](Map202Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a id="rewind"></a>
# **rewind**
> Rewind200Response rewind(rewindRequest, idempotencyKey)

Inspect page history

Read one archived URL with snapshotAsOf. For diff add compareAsOf and formats [\&quot;diff\&quot;]. For recent capture dates use formats [\&quot;timeline\&quot;] alone. Coverage is limited to the three latest eligible collections per cutoff. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val rewindRequest : RewindRequest = {"url":"https://farlook.example/","snapshotAsOf":"2025-01-01"} // RewindRequest |
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | Use a unique key per logical operation and reuse it for retries with identical input.
try {
    val result : Rewind200Response = apiInstance.rewind(rewindRequest, idempotencyKey)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#rewind")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#rewind")
    e.printStackTrace()
}
```

### Parameters
| **rewindRequest** | [**RewindRequest**](RewindRequest.md)|  | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey** | **kotlin.String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Rewind200Response**](Rewind200Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a id="search"></a>
# **search**
> Search200Response search(searchRequest, idempotencyKey)

Find pages across the web

Returns up to 10 ranked search results and formatted excerpts. Basic and advanced use the same backend and price.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val searchRequest : SearchRequest = {"query":"PostgreSQL documentation","max_results":5} // SearchRequest |
val idempotencyKey : kotlin.String = idempotencyKey_example // kotlin.String | Use a unique key per logical operation and reuse it for retries with identical input.
try {
    val result : Search200Response = apiInstance.search(searchRequest, idempotencyKey)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#search")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#search")
    e.printStackTrace()
}
```

### Parameters
| **searchRequest** | [**SearchRequest**](SearchRequest.md)|  | |
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **idempotencyKey** | **kotlin.String**| Use a unique key per logical operation and reuse it for retries with identical input. | [optional] |

### Return type

[**Search200Response**](Search200Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

<a id="stopMonitor"></a>
# **stopMonitor**
> StopMonitor200Response stopMonitor(id)

Stop a monitor and delete its history

Permanently delete the schedule, snapshots, history and pending notifications.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val id : kotlin.String = id_example // kotlin.String | Monitor ID returned by creation or listing.
try {
    val result : StopMonitor200Response = apiInstance.stopMonitor(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#stopMonitor")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#stopMonitor")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **kotlin.String**| Monitor ID returned by creation or listing. | |

### Return type

[**StopMonitor200Response**](StopMonitor200Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="usage"></a>
# **usage**
> Usage200Response usage()

Read your workspace balance

Returns the current credit balance, plan and USD balance in integer cents. The workspace is determined by the API key.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
try {
    val result : Usage200Response = apiInstance.usage()
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#usage")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#usage")
    e.printStackTrace()
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**Usage200Response**](Usage200Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

<a id="webhookStatus"></a>
# **webhookStatus**
> WebhookStatus200Response webhookStatus(id)

Read webhook delivery status

Read attempts and delivery status for a job in your workspace.

### Example
```kotlin
// Import classes:
//import io.farlook.sdk.infrastructure.*
//import io.farlook.sdk.models.*

val apiInstance = FarlookApi()
val id : kotlin.String = id_example // kotlin.String | Job ID returned by map, crawl, batch extract or research.
try {
    val result : WebhookStatus200Response = apiInstance.webhookStatus(id)
    println(result)
} catch (e: ClientException) {
    println("4xx response calling FarlookApi#webhookStatus")
    e.printStackTrace()
} catch (e: ServerException) {
    println("5xx response calling FarlookApi#webhookStatus")
    e.printStackTrace()
}
```

### Parameters
| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **id** | **kotlin.String**| Job ID returned by map, crawl, batch extract or research. | |

### Return type

[**WebhookStatus200Response**](WebhookStatus200Response.md)

### Authorization


Configure bearerAuth:
    ApiClient.accessToken = ""

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json
