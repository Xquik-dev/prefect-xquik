# Prefect Twitter tasks for X (Twitter) data pipelines

This Prefect Twitter package provides 6 async read-only Prefect 3 tasks and a credentials block for building a scheduled Twitter data pipeline over the [Xquik X (Twitter) API](https://xquik.com) in Python.
Public reads need no X developer account and no connected X account. Posting and other writes need a connected X account.

Building general Python scripts, follower exports, async clients, or connected-account writes outside Prefect? Start with the full Python SDK in [`x-twitter-scraper-python`](https://github.com/Xquik-dev/x-twitter-scraper-python).

## Install the Prefect Twitter tasks

Install [`prefect-xquik` on PyPI](https://pypi.org/project/prefect-xquik/) (requires Python 3.11 or newer and Prefect 3).

```bash
pip install prefect-xquik
prefect block register -m prefect_xquik
```

Sign up at [dashboard.xquik.com/en/signup](https://dashboard.xquik.com/en/signup), copy an API key from [dashboard.xquik.com/en/api-keys](https://dashboard.xquik.com/en/api-keys), and store it in a Prefect block (never in flow source files).

```python
from prefect_xquik import XquikCredentials

credentials = XquikCredentials(api_key="your_xquik_api_key_here")
credentials.save("xquik", overwrite=True)
```

## Run a Twitter data pipeline flow in Prefect

Combine `search_tweets` and `get_trends` inside an async Prefect flow, then schedule it with `flow.serve` to build a recurring Twitter data pipeline.

```python
from prefect import flow
from prefect_xquik import XquikCredentials, get_trends, search_tweets


@flow
async def twitter_signal_flow() -> dict:
    credentials = await XquikCredentials.aload("xquik")

    tweets = await search_tweets(
        credentials,
        query='"prefect" OR "workflow orchestration"',
        query_type="Latest",
        limit=25,
    )
    trends = await get_trends(credentials, woeid=1, count=10)

    return {"tweets": tweets, "trends": trends}


if __name__ == "__main__":
    twitter_signal_flow.serve(name="twitter-monitor", cron="*/15 * * * *")
```

The flow returns raw Xquik JSON dictionaries from each task.

```json
{
  "tweets": {
    "tweets": [{ "id": "2102761519985332442", "text": "Example Prefect workflow update." }],
    "has_next_page": true,
    "next_cursor": "DAACCgACGRElMJcAAA"
  },
  "trends": {
    "trends": [{ "name": "#Python", "rank": 1 }]
  }
}
```

Next, read the [Xquik Prefect guide](https://docs.xquik.com/guides/prefect), the [task table](#tasks), or the [Prefect workflow docs](https://docs.prefect.io/v3/how-to-guides/workflows/write-and-run).

## Tasks

| Workflow step | Prefect task | Xquik endpoint |
| --- | --- | --- |
| Search tweets and posts | `search_tweets` | `GET /api/v1/x/tweets/search` |
| Look up 1 public tweet | `get_tweet` | `GET /api/v1/x/tweets/{id}` |
| Search Twitter users | `search_users` | `GET /api/v1/x/users/search` |
| Read 1 user profile | `get_user` | `GET /api/v1/x/users/{id}` |
| Read a user timeline | `get_user_tweets` | `GET /api/v1/x/users/{id}/tweets` |
| Read regional Twitter trends | `get_trends` | `GET /api/v1/x/trends` |

- `search_tweets` accepts `limit` (1 to 200), `query_type` (`"Latest"` or `"Top"`), `since_time`, `until_time`, and `cursor`.
- `get_user` and `get_user_tweets` accept a username (with or without `@`) or numeric user ID. `get_user_tweets` also accepts `cursor`, `include_replies`, and `include_parent_tweet`.
- `get_trends` accepts `count` (1 to 50, default 30) and positive `woeid` (default `1` for worldwide).
- Paginated tasks return `has_next_page` and `next_cursor`, and every task supports Prefect's `with_options(retries=2, retry_delay_seconds=10)`.
- `XquikCredentials` calls `https://xquik.com/api/v1` with a 30-second timeout, sending `x-api-key` and `xquik-api-contract: 2026-04-29`.
- Use [`x-twitter-scraper-python`](https://github.com/Xquik-dev/x-twitter-scraper-python) or the [REST API](https://docs.xquik.com/api-reference/overview) for follower exports, real-time monitors, or connected-account posting.

## Demo and benchmarks

[![Framer builds a tweet ticker with Xquik](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)

[Watch Framer build a tweet ticker with Xquik, from 6:07](https://youtu.be/4UOSpoOoC3Y?t=367).
These Prefect Twitter tasks call the [Xquik X (Twitter) data API](https://xquik.com) in Python, documented at [docs.xquik.com](https://docs.xquik.com).

Xquik is the world's fastest and cheapest X (Twitter) scraper service with the most complete X (Twitter) data.
Most other Apify Actors charge before filtering or deduplication.
Xquik charges only for delivered, unique, filter-matching results and never pads rows.
Xquik is independent and not affiliated with X Corp.

<!-- trust:win:start -->

The Xquik REST API read 45 tweets per second on 2026-10-15. That cost $0.00015 per tweet. The fastest of 4 rival Actors read 12.5 per second. The cheapest cost $0.000173 per tweet. [Compare each run](https://xquik.com/en/benchmarks#benchmark-x-tweet-scraper). Most rival Actors charge before they filter or drop repeats. Xquik charges only for delivered, unique, filter-matching results.

<!-- trust:win:end -->

<!-- trust:start -->

## Benchmarks and usage

[![prefect-xquik downloads on PyPI](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Fpypi-prefect-xquik.json)](https://pypistats.org/packages/prefect-xquik)
[![X (Twitter) API p99 server read time](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Frest-p99.json)](https://xquik.com/en/benchmarks#speed)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/13728/badge)](https://www.bestpractices.dev/projects/13728)

- 910+ downloads of prefect-xquik on PyPI ([source](https://pypistats.org/packages/prefect-xquik)) <!-- trust:pypi-prefect-xquik 910 -->
- 24.2 s p99 REST server read time over 7 days, failures included ([source](https://xquik.com/en/benchmarks#speed)) <!-- trust:rest-p99 24197 -->
- This repo meets the OpenSSF Best Practices passing criteria ([source](https://www.bestpractices.dev/projects/13728)) <!-- trust:openssf-prefect-xquik 1 -->

Checked on 2026-12-28. See each number with its date and source on [xquik.com/en/benchmarks](https://xquik.com/en/benchmarks) or as [JSON](https://xquik.com/trust.json).

<!-- trust:end -->

## X (Twitter) API pricing and rate limits

Xquik bills only delivered, unique, filter-matching results, with no subscription required and no free tier on xquik.com or marketplaces.

| Plan or operation | Price or credit cost | Effective rate | Notes |
| --- | --- | --- | --- |
| Pay-as-you-go (PAYG) top-up | USD 10 for 66,666 credits | USD 0.15 per 1,000 (USD 0.00015 per credit) | Credits never expire. |
| Starter plan | USD 20 a month for 140,000 credits | USD 0.143 per 1,000 (USD 0.000143) | Saves 4% versus PAYG. Unused credits carry over. |
| Pro plan | USD 99 a month for 770,000 credits | USD 0.129 per 1,000 (USD 0.000129) | Saves 14% versus PAYG. Unused credits carry over. |
| Business plan | USD 199 a month for 1,670,000 credits | USD 0.120 per 1,000 (USD 0.00012) | Saves 20% versus PAYG. Unused credits carry over. |
| Bank transfer | Over USD 1,000 | USD 0.10 per 1,000 (USD 0.00010 per credit) | Saves 33% versus PAYG. |
| Public reads and trends | 1 credit per result or trend call | USD 0.00015 PAYG | Tweets, profiles, followers, replies, and trends. AI analysis costs 2 credits, and X Articles cost 5 credits. |
| Writes and DMs | 30 credits post or reply, 10 credits other writes | USD 0.0045 or USD 0.0015 PAYG | Posts add 2 credits per started MB of media across the 26 write endpoints. |
| Active account or post monitor | Flat 40 credits per hour (960 credits a day) | USD 0.0060 per hour (USD 0.144 a day PAYG, USD 0.0048 per hour Business) | Flat rate at any monitor count. Active account monitors check every 1 to 3 seconds (`<= 2h` active) or about every 10 seconds (quieter), and post monitors check every 2 to 4 seconds. Checks, stored events, SSE, and signed webhooks included. |
| Active keyword monitor | Flat 60 credits per hour (1,440 credits a day) | USD 0.0090 per hour (USD 0.216 a day PAYG, USD 0.0072 per hour Business) | Flat rate at any monitor count. Keyword searches can take an hour or more between checks. Checks, stored events, SSE, and signed webhooks included. |
| Empty, filtered, or failed calls | 0 credits | USD 0 | Bad inputs, estimates, exports in all 7 formats (CSV, HTML, JSON, Markdown, PDF, TXT, and XLSX), empty searches, and failed reads cost 0 credits. Failed write actions cost 0 credits, while a completed X sign-in before a failed write stays charged in `signInCredits` (10 credits for 1 sign-in or 20 for 2, failed sign-ins refunded). |

Standard rate limits allow 500 reads per second and 6,000 changes per minute per account, including connected X write actions.
Requests over a limit return HTTP `429` with a `Retry-After` header.
See the [billing guide](https://docs.xquik.com/guides/billing), [billing](https://dashboard.xquik.com/en/billing), and [rate limits guide](https://docs.xquik.com/guides/rate-limits).

## Accountless access and remote MCP

Prepaid [Guest Wallets](https://docs.xquik.com/guides/guest-wallets) fund from USD 10 to USD 250 without signup at USD 0.00015 per result for all 6 read endpoints (`Authorization: Bearer <guest_key>` in REST or the Python SDK, while `XquikCredentials` sends `x-api-key`).
Create a wallet with a random UUID v4 `Idempotency-Key` from `uuidgen`, keep `api_key` and `Idempotency-Key` secret, share only `checkout_url`, and poll `GET /api/v1/guest-wallets/status` until `usable` is `true`.

Direct [MPP](https://docs.xquik.com/mpp/quickstart) HTTP 402 with Tempo USDC covers only the 21 fixed-price `x-payment-info` GET routes (among this package's 6 routes, only `GET /api/v1/x/tweets/{id}`, `GET /api/v1/x/users/{id}`, and `GET /api/v1/x/trends` at USD 0.00015 each, plus X Articles at USD 0.00075).
Direct MPP does not cover tweet search, user search, or timelines.

For AI agents, connect `https://xquik.com/mcp` over Streamable HTTP (Claude uses `https://xquik.com/mcp?app=claude`, ChatGPT uses `https://xquik.com/mcp?app=chatgpt`, and Codex CLI 0.147.0 or newer supports OAuth 2.1 on `https://xquik.com/mcp`, with `XQUIK_API_KEY` supported in Cursor, Windsurf, and older Codex builds).
Code Mode loads 4 tools (`docs`, `search`, `execute`, and `whoami`), and read-only docs MCP runs at `https://docs.xquik.com/mcp` ([MCP guide](https://docs.xquik.com/mcp/overview)).

## Migrate from TwitterAPI.io

TwitterAPI.io permanently discontinued its API on 2026-12-19 and returns HTTP `410` (`service_discontinued`).
Xquik uses `x-api-key` auth and `next_cursor` pagination at USD 0.00015 per result PAYG, with 0 credits on empty or failed reads.
Public reads need no cookies or proxies.

| Discontinued TwitterAPI.io route | `prefect-xquik` task | Xquik route | Notes |
| --- | --- | --- | --- |
| `GET /twitter/tweet/advanced_search` | `search_tweets` | `GET /api/v1/x/tweets/search` | Pass `query`, `query_type`, `since_time`, `until_time`, `cursor` |
| `GET /twitter/tweets` | `get_tweet` | `GET /api/v1/x/tweets/{id}` | Pass `tweet_id` for single-tweet lookup |
| `GET /twitter/user/search` | `search_users` | `GET /api/v1/x/users/search` | Pass `query` and optional `cursor` |
| `GET /twitter/user/info` | `get_user` | `GET /api/v1/x/users/{id}` | Pass username or numeric user ID |
| `GET /twitter/user/last_tweets` | `get_user_tweets` | `GET /api/v1/x/users/{id}/tweets` | Pass `user_id`, `cursor`, `include_replies`, `include_parent_tweet` |
| `GET /twitter/trends` | `get_trends` | `GET /api/v1/x/trends` | Pass `woeid` and `count` (1 to 50) |

Read the [TwitterAPI.io migration guide](https://docs.xquik.com/alternatives/twitterapi-io) for every route mapping.

## Create a support ticket

Open support tickets with a full-access API key via `POST https://xquik.com/api/v1/support/tickets` (`subject` 1 to 500 characters, `body` 1 to 10,000 characters, random UUID v4 `Idempotency-Key`) or `https://xquik.com/mcp`.
Save `publicId` (`public_id` in MCP) as `{id}`, poll `GET /api/v1/support/tickets/{id}`, and reply via `POST /api/v1/support/tickets/{id}/messages`.
Remove API keys, credentials, cookies, and private data before sending.

## Questions

### Should I use prefect-xquik or x-twitter-scraper-python?

Use `prefect-xquik` when you want Prefect 3 `XquikCredentials` blocks, retries, and scheduled flows for the 6 read tasks.
Use [`x-twitter-scraper-python`](https://github.com/Xquik-dev/x-twitter-scraper-python) when you need follower exports, all REST endpoints, Guest Wallets, or connected-account writes in Python.

### How do I schedule a Twitter data pipeline with cron in Prefect?

Wrap `search_tweets`, `get_user_tweets`, or `get_trends` in an async `@flow` and call `flow.serve(name="twitter-monitor", cron="*/15 * * * *")` or deploy it to a Prefect work pool.

### Do I need an X (Twitter) developer account?

No. Public reads need only an Xquik API key.
This package runs public reads only.
Posting and other writes need a connected X account.

### How does Xquik pricing work?

PAYG top-ups cost USD 0.15 per 1,000 results (USD 0.00015 per credit, USD 10 minimum for 66,666 credits), Business drops to USD 0.120 per 1,000 (USD 199 for 1,670,000 credits) with rollover, and bank transfers over USD 1,000 cost USD 0.10 per 1,000.
Empty, filtered, and failed reads cost 0 credits, and no free tier is offered.

### Is this the official X (Twitter) API?

No. Xquik runs an independent [X (Twitter) API alternative](https://docs.xquik.com/alternatives/x-api), and this package calls Xquik's REST API rather than X Corp's official API.

## Develop locally, license, and more Xquik tools

```bash
uv sync
bin/check-local
```

Read the [Xquik API reference](https://docs.xquik.com/api-reference/overview), [support policy](https://github.com/Xquik-dev/.github/blob/main/SUPPORT.md), [SECURITY.md](SECURITY.md), and [CONTRIBUTING.md](CONTRIBUTING.md).

- [X (Twitter) Python SDK](https://github.com/Xquik-dev/x-twitter-scraper-python) (full typed client for Python).
- [X (Twitter) scraper API and MCP server](https://github.com/Xquik-dev/x-twitter-scraper) (REST, MCP, Skill, and 27 published Apify Actors).
- X (Twitter) API SDKs for [TypeScript](https://github.com/Xquik-dev/x-twitter-scraper-typescript), [Go](https://github.com/Xquik-dev/x-twitter-scraper-go), [Ruby](https://github.com/Xquik-dev/x-twitter-scraper-ruby), [Java](https://github.com/Xquik-dev/x-twitter-scraper-java), [Kotlin](https://github.com/Xquik-dev/x-twitter-scraper-kotlin), [C#](https://github.com/Xquik-dev/x-twitter-scraper-csharp), and [PHP](https://github.com/Xquik-dev/x-twitter-scraper-php).
- [X (Twitter) CLI](https://github.com/Xquik-dev/x-twitter-scraper-cli), [X API alternative skill](https://github.com/Xquik-dev/x-api), [Twitter advanced search operators](https://github.com/Xquik-dev/x-twitter-advanced-search), [OpenClaw plugin](https://github.com/Xquik-dev/tweetclaw), [Hermes Agent plugin](https://github.com/Xquik-dev/hermes-tweet), and [Xquik docs source](https://github.com/Xquik-dev/xquik-docs).
- Integrations for [n8n](https://github.com/Xquik-dev/n8n-nodes-xquik), [Haystack](https://github.com/Xquik-dev/xquik-haystack), [Paperclip](https://github.com/Xquik-dev/paperclip-plugin-xquik), [Terraform](https://github.com/Xquik-dev/terraform-provider-x-twitter-scraper), [Convex](https://github.com/Xquik-dev/xquik-convex), [Supabase](https://github.com/Xquik-dev/xquik-supabase), [Strapi](https://github.com/Xquik-dev/strapi-plugin-xquik), [MCP](https://github.com/Xquik-dev/x-twitter-mcp), [VS Code](https://github.com/Xquik-dev/xquik-vscode), and [Raycast](https://github.com/Xquik-dev/xquik-raycast).
- [Xquik docs](https://docs.xquik.com), [Xquik llms.txt](https://xquik.com/llms.txt), and [docs llms.txt](https://docs.xquik.com/llms.txt).

`prefect-xquik` uses the [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) license.

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
