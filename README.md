![Farlook](https://raw.githubusercontent.com/farlookhq/farlook-kotlin/main/banner.png)

# Farlook for Kotlin

Search the web, turn pages into Markdown, and build reports with source links from Kotlin.

**Gradle 8.14.3** · [API reference](https://farlook.dev/docs/search) · [Client methods](docs/FarlookApi.md) · [Releases](https://github.com/farlookhq/farlook-kotlin/releases) · [Other SDKs](https://farlook.dev/docs/sdks)

## Connect your workspace

Create a [workspace key](https://farlook.dev/dashboard/keys) with the `usage` scope.
The first example reads your remaining credits without spending any.

```bash
export FARLOOK_BASE_URL="https://farlook.dev"
export FARLOOK_API_KEY="your-workspace-key"
```

Keep the key on your server. The client adds `/v1` to the base URL.

## Install

```bash
git clone --depth 1 --branch v0.1.0 https://github.com/farlookhq/farlook-kotlin.git
gradle -p farlook-kotlin assemble
```

Include `farlook-kotlin` as a Gradle subproject and add `implementation(project(":farlook-kotlin"))`.

## Read your balance

The access token is process-wide. Use one workspace credential per process.

```kotlin
import io.farlook.sdk.apis.FarlookApi
import io.farlook.sdk.infrastructure.ApiClient

fun main() {
    ApiClient.accessToken = requireNotNull(System.getenv("FARLOOK_API_KEY"))
    val api = FarlookApi(requireNotNull(System.getenv("FARLOOK_BASE_URL")))
    println(api.usage().credits)
}
```

## What you can build

| Task | Kotlin methods | Returns |
| :--- | :--- | :--- |
| [Find relevant pages](https://farlook.dev/docs/search) | `search` | Ranked results and excerpts |
| [Read one page](https://farlook.dev/docs/extract) | `extract` | Markdown, text, HTML or structured JSON |
| [Discover URLs](https://farlook.dev/docs/map) | `map` | Background job |
| [Read multiple pages](https://farlook.dev/docs/crawl) | `crawl` · `batchExtract` | Background job |
| [Write a sourced report](https://farlook.dev/docs/research) | `research` | Background job |
| [Manage jobs](https://farlook.dev/docs/async-jobs) | `jobs` · `job` · `cancelJob` | Status, results or cancellation |
| [Track delivery](https://farlook.dev/docs/register-webhook) | `registerWebhook` · `webhookStatus` | Webhook delivery status |
| [Check usage](https://farlook.dev/docs/usage) | `usage` · `logs` | Balance and request history |

## Working with jobs

Save `job.id` from the submission. Poll `job` with that ID and a delay between requests,
or register a webhook. Read `job.result` on `succeeded`. Stop polling on `failed` or `cancelled`.
The key needs the `jobs` scope to read a job.

## Troubleshooting

| HTTP | What to check |
| --- | --- |
| `401` / `403` | Verify the key is active and has the [required scope](https://farlook.dev/docs/authentication). |
| `402` | Check the workspace balance and [credit costs](https://farlook.dev/docs/credits). |
| `429` | Wait for `Retry-After` before retrying. |

For retries of the same submission, reuse its `Idempotency-Key` and keep the payload identical.
Use a fresh key for a new submission. [Error reference](https://farlook.dev/docs/errors)
