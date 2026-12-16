<p align="center">
  <a href="https://farlook.dev"><img src="https://raw.githubusercontent.com/farlookhq/farlook-kotlin/main/banner.png" width="100%" alt="Farlook"></a>
</p>

<h1 align="center">Farlook for Kotlin</h1>

<p align="center">Search the web, extract clean Markdown and generate reports with cited sources.</p>

<p align="center">
  <img alt="Farlook: SDK" src="https://img.shields.io/badge/Farlook-SDK-315bff?style=flat-square&amp;labelColor=101830">
  <img alt="Requires: Gradle 8.14.3" src="https://img.shields.io/badge/Requires-Gradle%208.14.3-273663?style=flat-square&amp;labelColor=101830">
  <a href="https://farlook.dev/dashboard/keys"><img alt="Get an API key" src="https://img.shields.io/badge/Get_an_API_key-315bff?style=flat-square"></a>
</p>

<p align="center"><a href="#install">Quickstart</a> &nbsp;·&nbsp; <a href="docs/FarlookApi.md">Client reference</a> &nbsp;·&nbsp; <a href="https://farlook.dev/docs/search">API docs</a> &nbsp;·&nbsp; <a href="https://github.com/farlookhq/farlook-kotlin/releases">Releases</a> &nbsp;·&nbsp; <a href="https://farlook.dev/docs/sdks">All SDKs</a></p>

---

## Install

```bash
git clone --depth 1 --branch v0.1.0 https://github.com/farlookhq/farlook-kotlin.git
gradle -p farlook-kotlin assemble
```

Include `farlook-kotlin` as a Gradle subproject and add `implementation(project(":farlook-kotlin"))`.

## Connect your workspace

Create a [workspace key](https://farlook.dev/dashboard/keys) with the `usage` scope, then set these variables in your server environment:

```bash
export FARLOOK_BASE_URL="https://farlook.dev"
export FARLOOK_API_KEY="your-workspace-key"
```

> [!TIP]
> Use the origin without `/v1`. Keep the key out of browser bundles, mobile apps and source control.

## Read your balance

Run this first to verify authentication. **Cost: 0 credits.**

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

## From request to report

```mermaid
flowchart LR
    A["research"] --> B["job.id"]
    B --> C["job"]
    C -->|pending| C
    C -->|succeeded| D["job.result"]
    C -->|failed or cancelled| E["Stop"]
```

Save the job ID and use a key with the `jobs` scope. Wait between checks or
[register a webhook](https://farlook.dev/docs/register-webhook) to receive the result.
The same pattern applies to map, crawl and batch extraction.

<details>
<summary><strong>Troubleshooting and safe retries</strong></summary>

| HTTP | What to check |
| --- | --- |
| `401` / `403` | Verify the key is active and has the [required scope](https://farlook.dev/docs/authentication). |
| `402` | Check the workspace balance and [credit costs](https://farlook.dev/docs/credits). |
| `429` | Wait for `Retry-After` before retrying. |

For retries of the same submission, reuse its `Idempotency-Key` and keep the payload identical.
Use a fresh key for a new submission. [Error reference](https://farlook.dev/docs/errors)

</details>

---

<p align="center">
  <a href="https://farlook.dev">Farlook</a> · <a href="https://farlook.dev/pricing">Pricing</a> · <a href="https://github.com/farlookhq/farlook-kotlin/issues">Report an issue</a> · <a href="https://github.com/farlookhq">More integrations</a>
</p>
