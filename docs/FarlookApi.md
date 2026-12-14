# FarlookApi

All URIs are relative to *https://farlook.invalid*

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**batchExtract**](FarlookApi.md#batchExtract) | **POST** /v1/batch-extract | Extract a list of public pages |
| [**cancelJob**](FarlookApi.md#cancelJob) | **POST** /v1/jobs/{id}/cancel | Cancel a job |
| [**crawl**](FarlookApi.md#crawl) | **POST** /v1/crawl | Read a bounded set of site pages |
| [**extract**](FarlookApi.md#extract) | **POST** /v1/extract | Turn a page into readable content |
| [**job**](FarlookApi.md#job) | **GET** /v1/jobs/{id} | Get a job and its result |
| [**jobs**](FarlookApi.md#jobs) | **GET** /v1/jobs | List background jobs |
| [**logs**](FarlookApi.md#logs) | **GET** /v1/logs | List request logs |
| [**map**](FarlookApi.md#map) | **POST** /v1/map | Discover page and sitemap URLs |
| [**registerWebhook**](FarlookApi.md#registerWebhook) | **POST** /v1/jobs/{id}/webhook | Register a completion webhook |
| [**research**](FarlookApi.md#research) | **POST** /v1/research | Generate a source-linked report |
| [**search**](FarlookApi.md#search) | **POST** /v1/search | Find pages across the web |
| [**usage**](FarlookApi.md#usage) | **GET** /v1/usage | Read your workspace balance |
| [**webhookStatus**](FarlookApi.md#webhookStatus) | **GET** /v1/jobs/{id}/webhook | Read webhook delivery status |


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
val batchExtractRequest : BatchExtractRequest = {"urls":["https://www.postgresql.org/about/"]} // BatchExtractRequest | 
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

<a id="extract"></a>
# **extract**
> Extract200Response extract(extractRequest, idempotencyKey)

Turn a page into readable content

Fetches one public HTML page and extracts its main content. Optional schema requests structured JSON from the configured model. No JavaScript rendering, browser interactions, PDF/OCR or external-provider fallback.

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
| **operation** | **kotlin.String**| Filter by billed operation. | [optional] [enum: search_basic, search_advanced, extract, map, crawl, research, batch_extract] |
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

Searches for up to 10 source URLs for mini or 20 for pro, then extracts their main text before report generation. The maximum is reserved upfront; unused credits are returned after settlement. Up to four extractions run concurrently within a 120-second source budget. Failed sources are excluded and listed in source_errors; if none succeed, the job fails and its reservation is refunded. The model receives at most 6,000 characters per successful page. evidence_type is extracted_pages. Citation identifiers are checked; this is not independent fact verification or iterative research.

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

<a id="search"></a>
# **search**
> Search200Response search(searchRequest, idempotencyKey)

Find pages across the web

Returns ranked search results and formatted search excerpts. Basic and advanced use the same backend. Requested results are billed in blocks of ten.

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

