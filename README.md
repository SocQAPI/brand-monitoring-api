<!-- Generated from the SocQ API catalog and docs. Do not edit by hand. -->
# Brand Monitoring API

[![SocQ Brand Monitoring API](https://img.shields.io/badge/API-SocQ%20Brand%20Monitoring%20API-F64C31)](https://socq.ai/apis/brand-monitoring?utm_source=github&utm_medium=readme&utm_campaign=socq-brand-monitoring-api)
[![API documentation](https://img.shields.io/badge/Docs-docs.socq.ai-111827)](https://docs.socq.ai/api-manual/brand-monitoring/overview)
[![License: MIT](https://img.shields.io/badge/License-MIT-2563EB)](LICENSE)
[![Check examples](https://github.com/SocQAPI/brand-monitoring-api/actions/workflows/check.yml/badge.svg)](https://github.com/SocQAPI/brand-monitoring-api/actions/workflows/check.yml)

2 endpoints for public Brand Monitoring data through one SocQ API key, with runnable cURL, Node.js and Python examples and a valid request body for every endpoint.

[Browse Brand Monitoring APIs](https://socq.ai/apis/brand-monitoring?utm_source=github&utm_medium=readme&utm_campaign=socq-brand-monitoring-api) · [Get an API key](https://socq.ai/dashboard/api-key?utm_source=github&utm_medium=readme&utm_campaign=socq-brand-monitoring-api) · [Documentation](https://docs.socq.ai/api-manual/brand-monitoring/overview) · [All SocQ examples](https://github.com/SocQAPI/socq-examples)

> **Need a ready-made app?** [Open Social Listening](https://github.com/SocQAPI/open-social-listening) is a free, open-source social listening tool you host yourself, built on SocQ search endpoints. It tracks brand, competitor and topic mentions on Reddit, X, YouTube, TikTok, news and the web.

## Endpoints

Prices are in SocQ credits; 1 credit = $0.005.

| Endpoint | publicId | What it returns | Price | Launched |
| --- | --- | --- | --- | --- |
| [Brand Mentions API](#brand-mentions-api) | `brand-monitoring/mentions` | Collect web pages that mention a brand with sentiment and emotion scores, author, date, site type and authority. | 10 credits ($0.05) per call + 0.02 credits ($0.0001) per result | 2026-11-17 |
| [Brand Sentiment Analysis API](#brand-sentiment-analysis-api) | `brand-monitoring/sentiment` | Split the web pages that mention a brand into positive, negative and neutral and by emotion, with leading sites and countries. | 10 credits ($0.05) per call | 2026-11-17 |

## Quick start

1. Create an API key at [socq.ai/dashboard/api-key](https://socq.ai/dashboard/api-key?utm_source=github&utm_medium=readme&utm_campaign=socq-brand-monitoring-api).
2. Export it. The examples read only `SOCQ_API_KEY`.

```bash
git clone https://github.com/SocQAPI/brand-monitoring-api.git
cd brand-monitoring-api
export SOCQ_API_KEY="your-api-key"
```

3. Run any endpoint by its publicId. Without a second argument the script sends `payloads/<slug>.json`; pass a JSON file or an inline JSON object to change the input.

```bash
# Node.js 20+
node examples/node/socq.mjs brand-monitoring/mentions

# Python 3.8+ (standard library only)
python3 examples/python/socq.py brand-monitoring/mentions payloads/mentions.json

# cURL + jq
bash examples/curl/socq.sh brand-monitoring/mentions '{"query":"notion","results_limit":100}'
```

Each script submits the task, polls it until it succeeds or fails, follows every result page, and writes the records to `output/<slug>-<task_id>.json`. Run `npm run check` to validate the payloads and scripts offline.

Never expose `SOCQ_API_KEY` in browser code, mobile apps, public repositories, screenshots, fixtures or logs.

## How the API works

Base URL `https://api.socq.ai`. Every request sends the API key as a bearer token:

```http
Authorization: Bearer <SOCQ_API_KEY>
Content-Type: application/json
```

All endpoints are asynchronous:

```text
POST /v1/<publicId>  ->  data.task_id  ->  GET /v1/tasks/{task_id}  ->  queued | running | succeeded | failed
```

1. **Submit** the JSON body to `POST https://api.socq.ai/v1/<publicId>`. The response returns `data.task_id` immediately; it means the task was created, not that data is ready.
2. **Poll** `GET https://api.socq.ai/v1/tasks/{task_id}` until `data.status` is `succeeded` or `failed` (a failed task carries `data.error_message`).
3. **Read results.** A succeeded task returns normalized records in `data.results.items`. Use `limit` (default 50, max 500) and pass `data.results.next_cursor` as `cursor` while `data.results.has_more` is true. `fields` selects up to 50 comma-separated fields or dot paths.
4. **Raw files (optional).** `GET https://api.socq.ai/v1/tasks/{task_id}/files` lists raw JSONL exports.

```bash
curl "https://api.socq.ai/v1/tasks/$TASK_ID?limit=100" \
  -H "Authorization: Bearer $SOCQ_API_KEY"

curl "https://api.socq.ai/v1/tasks/$TASK_ID?limit=100&cursor=$NEXT_CURSOR" \
  -H "Authorization: Bearer $SOCQ_API_KEY"
```

`callback_url` (where an endpoint accepts it) makes SocQ POST to your URL when the task reaches a terminal state; keep polling as a fallback.

**Billing.** A submit may reserve credits from `results_limit` or the number of submitted inputs; when the task finishes SocQ settles the charge from the actual result count and returns unused reserved credits. `402` means insufficient credits.

**Errors.** `400` invalid body or unsupported field, `401` missing or invalid key, `402` insufficient credits, `403` IP allowlist or task owned by another account, `404` endpoint or task not found, `422` input validation failed, `429` rate or credit-window limit (respect `Retry-After`), `500` submission failed. A client-side timeout does not cancel a task: resume polling the same `task_id` instead of submitting again.

Reference: [Authentication](https://docs.socq.ai/api-manual/agent-api/authentication) · [Task status and results](https://docs.socq.ai/api-manual/agent-api/status) · [Task files](https://docs.socq.ai/api-manual/agent-api/files) · [Callbacks](https://docs.socq.ai/api-manual/agent-api/callbacks) · [Errors](https://docs.socq.ai/api-manual/agent-api/errors)

## Endpoint reference

### Brand Mentions API

Collect web pages that mention a brand with sentiment and emotion scores, author, date, site type and authority.

- **Request:** `POST https://api.socq.ai/v1/brand-monitoring/mentions`
- **publicId:** `brand-monitoring/mentions`
- **Price:** 10 credits ($0.05) per call + 0.02 credits ($0.0001) per result
- **Launched:** 2026-11-17
- **Example body:** [`payloads/mentions.json`](payloads/mentions.json)

Each row is a page somewhere on the web that mentions your query: blog reviews, news coverage, forum threads, product listings. Next to the URL and title you get the passage around the mention, the author when given, the page's language and country, its site type, a positive/negative/neutral sentiment split for the passage, six emotion scores, and authority and spam scores for the page and its domain. Filter to news or forums only with content_type, and wrap a phrase in double quotes to match it exactly.

Provide a brand, product or topic in query (up to 100 characters). content_type limits results to news, blogs, message-boards, ecommerce or organization sites. results_limit defaults to 100 and accepts integers from 1 to 1000. Each request costs 10 credits plus 0.02 credits per page; the 10 credits also apply when no page is found.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `callback_url` | string (uri) | No | - |
| `content_type` | string | No | Kind of site to take mentions from: news, blogs, message-boards, ecommerce or organization. (one of `blogs`, `ecommerce`, `message-boards`, `news`, `organization`) |
| `query` | string | Yes | Brand, product or topic to look for. Wrap a phrase in double quotes to match it exactly. |
| `results_limit` | integer | No | (value 1 to 1000; default `100`) |

```bash
curl -X POST "https://api.socq.ai/v1/brand-monitoring/mentions" \
  -H "Authorization: Bearer $SOCQ_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "query": "notion",
  "results_limit": 100
}'
```

Full docs: [https://docs.socq.ai/api-manual/brand-monitoring/mentions](https://docs.socq.ai/api-manual/brand-monitoring/mentions) · Landing page: [socq.ai/apis/brand-monitoring/mentions](https://socq.ai/apis/brand-monitoring/mentions?utm_source=github&utm_medium=readme&utm_campaign=socq-brand-monitoring-api)

### Brand Sentiment Analysis API

Split the web pages that mention a brand into positive, negative and neutral and by emotion, with leading sites and countries.

- **Request:** `POST https://api.socq.ai/v1/brand-monitoring/sentiment`
- **publicId:** `brand-monitoring/sentiment`
- **Price:** 10 credits ($0.05) per call
- **Launched:** 2026-11-17
- **Example body:** [`payloads/sentiment.json`](payloads/sentiment.json)

One number answers "how does the web feel about us", and this endpoint gives you the breakdown behind it. Pages mentioning your query are grouped by their main sentiment and, separately, by their strongest emotion: happiness, love, fun, share, sadness and anger. Each group reports how many pages it holds and the sites, countries, languages and site types that contribute most, so you can tell whether criticism comes from news outlets or from a single forum.

Provide a brand, product or topic in query (up to 100 characters). Each request costs 10 credits and returns one row. Very broad terms with millions of mentions take longer to analyze, up to a few minutes.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `callback_url` | string (uri) | No | - |
| `query` | string | Yes | Brand, product or topic to look for. Wrap a phrase in double quotes to match it exactly. |

```bash
curl -X POST "https://api.socq.ai/v1/brand-monitoring/sentiment" \
  -H "Authorization: Bearer $SOCQ_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "query": "notion"
}'
```

Full docs: [https://docs.socq.ai/api-manual/brand-monitoring/sentiment](https://docs.socq.ai/api-manual/brand-monitoring/sentiment) · Landing page: [socq.ai/apis/brand-monitoring/sentiment](https://socq.ai/apis/brand-monitoring/sentiment?utm_source=github&utm_medium=readme&utm_campaign=socq-brand-monitoring-api)

## Repository contents

| Path | Purpose |
| --- | --- |
| [`examples/curl/socq.sh`](examples/curl/socq.sh) | Submit, poll and paginate with cURL and jq |
| [`examples/node/socq.mjs`](examples/node/socq.mjs) | Same workflow in Node.js 20+ (no dependencies) |
| [`examples/python/socq.py`](examples/python/socq.py) | Same workflow in Python 3.8+ (standard library) |
| [`payloads/`](payloads) | One documented request body per endpoint |
| [`endpoints.json`](endpoints.json) | Endpoint list, prices and request schemas used by the scripts and checks |
| [`fixtures/`](fixtures) | Synthetic submit and task response shapes |
| [`docs/production-notes.md`](docs/production-notes.md) | Retries, timeouts, pagination and data handling |
| [`scripts/check.mjs`](scripts/check.mjs) | Offline check: payloads, syntax and secrets |

## Responsible use and platform scope

- Use only publicly accessible Brand Monitoring data and the fields supported by each endpoint.
- Do not use the examples to access restricted content, login-only surfaces, authentication controls or non-public personal information.
- SocQ is not an official API of the represented platform and is not affiliated with or endorsed by it. Platform names and trademarks belong to their respective owners.
- Before production use, assess the laws, platform terms, privacy obligations and retention requirements that apply to your organization and use case.
- Collect only the fields needed for a defined purpose, restrict access, set retention periods, and support correction or deletion workflows where required.

This section describes the public-data boundary; it is not legal advice.

## License

[MIT](LICENSE)
