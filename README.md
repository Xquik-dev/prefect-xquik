# Prefect tasks for X (Twitter) automation, tweet search, and API workflows

[![Framer builds a tweet ticker with Xquik](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)

[Watch Framer build a tweet ticker with Xquik, from 6:07](https://youtu.be/4UOSpoOoC3Y?t=367).
These Prefect tasks call the [Xquik X (Twitter) data API](https://xquik.com) in Python, documented at [docs.xquik.com](https://docs.xquik.com).

Use these Prefect tasks by Xquik for X (Twitter) automation and Twitter search.
Run 6 async read-only tasks in Prefect 3 with your API key stored in a credentials block.
Search tweets and posts, scrape tweets, monitor Twitter accounts, read Twitter profiles, and track Twitter trends on schedule.

Xquik is the world's fastest and cheapest X (Twitter) scraper service with the most complete X (Twitter) data.
Most other Apify Actors charge before filtering or deduplication.
Xquik charges only for delivered, unique, filter-matching results and never pads rows.
Public reads and search run on Xquik's own infrastructure without an X account or X (Twitter) developer account.
Connected X accounts serve only posting and write actions.
Xquik is independent and not affiliated with X Corp.

<!-- trust:win:start -->

The Xquik REST API read 45 tweets per second on 2026-10-15. That cost $0.15 per 1,000. The fastest of 4 rival Actors read 12.5 per second. The cheapest cost $0.173 per 1,000. [Compare each run](https://xquik.com/en/benchmarks#benchmark-x-tweet-scraper). Most rival Actors charge before they filter or drop repeats. Xquik charges only for delivered, unique, filter-matching results.

<!-- trust:win:end -->

## Install the Prefect X (Twitter) tasks

The package requires Python 3.11 or newer.

```bash
pip install prefect-xquik
```

## Store X (Twitter) API credentials

Sign up at [dashboard.xquik.com/en/signup](https://dashboard.xquik.com/en/signup).
Copy an X (Twitter) API key from [dashboard.xquik.com](https://dashboard.xquik.com/en/api-keys), then register the block.

```bash
prefect block register -m prefect_xquik
```

Create a Prefect block in the UI or with Python.

```python
from prefect_xquik import XquikCredentials

credentials = XquikCredentials(api_key="your_xquik_api_key_here")
credentials.save("xquik", overwrite=True)
```

Keep API keys in Prefect blocks. Never put them in flow source files.

## Run an X (Twitter) monitor flow in Prefect

Run advanced Twitter search, Twitter scraping, or Twitter search by date in Prefect flows.
Search tweets by date with `since_time` and `until_time`, paginate with `cursor`, or pass Twitter search operators for Twitter advanced search.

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
```

## Schedule X (Twitter) automation with Prefect

Run this flow as a scheduled Twitter monitoring tool.
Use Prefect deployments alongside other Twitter automation tools.
Each run checks new posts and what is trending on Twitter every 15 minutes.

```python
if __name__ == "__main__":
    twitter_signal_flow.serve(name="twitter-monitor", cron="*/15 * * * *")
```

Next, read the [Xquik Prefect guide](https://docs.xquik.com/guides/prefect), the [task table](#tasks), or the [Prefect workflow docs](https://docs.prefect.io/v3/how-to-guides/workflows/write-and-run).

<!-- trust:start -->

## Benchmarks and usage

[![prefect-xquik downloads on PyPI](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Fpypi-prefect-xquik.json)](https://pypistats.org/packages/prefect-xquik)
[![X (Twitter) API p99 server read time](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Frest-p99.json)](https://xquik.com/en/benchmarks#speed)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/13728/badge)](https://www.bestpractices.dev/projects/13728)

- 880+ downloads of prefect-xquik on PyPI ([source](https://pypistats.org/packages/prefect-xquik)) <!-- trust:pypi-prefect-xquik 887 -->
- 24.2 s p99 REST server read time over 7 days, failures included ([source](https://xquik.com/en/benchmarks#speed)) <!-- trust:rest-p99 24197 -->
- This repo meets the OpenSSF Best Practices passing criteria ([source](https://www.bestpractices.dev/projects/13728)) <!-- trust:openssf-prefect-xquik 1 -->

Checked on 2026-12-21. See each number with its date and source on [xquik.com/en/benchmarks](https://xquik.com/en/benchmarks) or as [JSON](https://xquik.com/trust.json).

<!-- trust:end -->

## Tasks

| Workflow step | Prefect task | Xquik endpoint |
| --- | --- | --- |
| Search tweets and Twitter posts | `search_tweets` | `GET /api/v1/x/tweets/search` |
| Run tweet lookup for 1 public tweet | `get_tweet` | `GET /api/v1/x/tweets/{id}` |
| Search X (Twitter) profiles and run Twitter user search | `search_users` | `GET /api/v1/x/users/search` |
| Read 1 profile for a Twitter profile viewer | `get_user` | `GET /api/v1/x/users/{id}` |
| Read a public Twitter timeline | `get_user_tweets` | `GET /api/v1/x/users/{id}/tweets` |
| Read regional Twitter trends and Twitter topic trends | `get_trends` | `GET /api/v1/x/trends` |

- `search_tweets` accepts `limit` from 1 to 200, `query_type` (`"Latest"` or `"Top"`), `since_time`, `until_time`, and `cursor`.
- `get_user` and `get_user_tweets` accept a username (with or without `@`) or a numeric user ID.
- `get_user_tweets` accepts `cursor`, `include_replies`, and `include_parent_tweet`.
- `get_trends` accepts `count` from 1 to 50 (default 30) and a positive `woeid` (default 1 for worldwide).

Paginated tasks return `has_next_page` and `next_cursor`.
Pass `next_cursor` back as `cursor` to read the next page.
Use the [REST API](https://docs.xquik.com/api-reference/overview) for follower exports, monitors that check every second, or connected-account publishing.

## Import tasks

```python
from prefect_xquik import (
    get_trends,
    get_tweet,
    get_user,
    get_user_tweets,
    search_tweets,
    search_users,
)
```

Tasks return raw Xquik JSON dictionaries and support Prefect's `with_options`.

```python
from prefect_xquik import search_tweets

search_recent_tweets = search_tweets.with_options(
    name="Search recent tweets",
    retries=2,
    retry_delay_seconds=10,
)
```

## API contract

`XquikCredentials` calls `https://xquik.com/api/v1` with a 30-second default timeout.
Each request sends `x-api-key` and `xquik-api-contract: 2026-04-29` headers.

## X (Twitter) API pricing and rate limits

Xquik is the cheapest X (Twitter) data API and bills only delivered, unique, filter-matching results.
Official X (Twitter) API pricing charges USD 0.005 per post read, or USD 5.00 per 1,000 posts, verified on the [X (Twitter) pricing page](https://docs.x.com/x-api/getting-started/pricing).
Pay-as-you-go (PAYG) credits on Xquik cost USD 0.00015 per credit, or USD 0.15 per 1,000 results (33 times less per post read), starting at a USD 10 top-up for 66,666 credits that never expire.
Monthly plans save up to 20% versus PAYG, and unused plan credits carry over every billing period.

| Plan | Monthly price or minimum | Credits included | Effective rate per 1,000 | Savings versus PAYG |
| --- | --- | --- | --- | --- |
| PAYG top-up | USD 10 minimum | 66,666 | USD 0.150 (USD 0.00015 per credit) | Baseline |
| Starter | USD 20 a month | 140,000 | USD 0.143 (USD 0.000143 per credit) | 4% |
| Pro | USD 99 a month | 770,000 | USD 0.129 (USD 0.000129 per credit) | 14% |
| Business | USD 199 a month | 1,670,000 | USD 0.119 (USD 0.000119 per credit) | 20% |

Xquik has no free plan and offers no free tier on marketplaces.
Across Xquik products, action credit costs follow this schedule.

- Public reads for tweets, profiles, followers, and replies cost 1 credit per delivered result, and trend reads cost 1 credit per request.
- AI post analysis costs 2 credits per analyzed post, and X Articles cost 5 credits per article.
- Posts and replies cost 30 credits each, plus 2 credits per started MB of attached media.
- DMs and standard writes such as likes, reposts, follows, bookmarks, and media uploads cost 10 credits each.
- Active account, keyword, and post monitors cost 30 credits per active monitor-hour.
- Empty, failed, bad-input, and filter-excluded calls cost 0 credits.

Compare live [X (Twitter) API pricing](https://docs.xquik.com/guides/billing) or manage plans in [billing](https://dashboard.xquik.com/en/billing).

Read endpoints allow 500 requests per second per account.
Across Xquik's REST API, resource changes allow 6,000 requests per minute and connected-account X actions allow 120 requests per minute.
Requests over a limit return HTTP `429` with code `rate_limit_exceeded` and a `Retry-After` header.
See the [rate limits guide](https://docs.xquik.com/guides/rate-limits) to avoid Twitter rate limit exceeded errors.

## Migrate from TwitterAPI.io

TwitterAPI.io permanently discontinued its API on 2026-12-19 and now returns HTTP `410` (`service_discontinued`).
Xquik is the fastest, cheapest active TwitterAPI.io alternative at USD 0.00015 per unique, delivered, filter-matching result, with 0 credits on empty calls, failed requests, and filtered rows.
Both APIs authenticate with `x-api-key` and paginate with `has_next_page` and `next_cursor`.

Replace discontinued TwitterAPI.io HTTP tasks in Prefect flows with these typed async tasks.

| Discontinued TwitterAPI.io route | `prefect-xquik` task | Xquik route | Notes |
| --- | --- | --- | --- |
| `GET /twitter/tweet/advanced_search` | `search_tweets` | `GET /api/v1/x/tweets/search` | Pass `query`, `query_type`, `since_time`, `until_time`, `cursor` |
| `GET /twitter/tweets` | `get_tweet` | `GET /api/v1/x/tweets/{id}` | Pass `tweet_id` for single-tweet lookup |
| `GET /twitter/user/search` | `search_users` | `GET /api/v1/x/users/search` | Pass `query` and optional `cursor` |
| `GET /twitter/user/info` | `get_user` | `GET /api/v1/x/users/{id}` | Pass username or numeric user ID |
| `GET /twitter/user/last_tweets` | `get_user_tweets` | `GET /api/v1/x/users/{id}/tweets` | Pass `user_id`, `cursor`, `include_replies`, `include_parent_tweet` |
| `GET /twitter/trends` | `get_trends` | `GET /api/v1/x/trends` | Pass `woeid` and `count` (1 to 50) |

Public reads run on Xquik's own infrastructure with no X account, cookies, or proxies.
Read the [TwitterAPI.io migration guide](https://docs.xquik.com/alternatives/twitterapi-io) for full route mappings, including batch lookups and follower exports.

## Accountless access and remote MCP

Prepaid [Guest Wallets](https://docs.xquik.com/guides/guest-wallets) start at USD 10, up to USD 250, with no Xquik signup or connected X account.
Eligible paid reads cost USD 0.00015 per result and cover all 6 endpoints in this package.
That includes tweet search on `GET /api/v1/x/tweets/search`, user search on `GET /api/v1/x/users/search`, and user timelines on `GET /api/v1/x/users/{id}/tweets`.
Confirm the amount first, then create a hosted checkout with a UUID v4 `Idempotency-Key` generated by `uuidgen`.

```bash
idempotency_key=$(uuidgen | tr '[:upper:]' '[:lower:]')
curl -fsS -X POST https://xquik.com/api/v1/guest-wallets \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $idempotency_key" \
  -d '{"amount_minor": 1000, "currency": "usd"}'
```

Store the returned guest `api_key` and `Idempotency-Key` as secrets, because no email recovery exists.
After hosted checkout finishes, poll `GET https://xquik.com/api/v1/guest-wallets/status` until `usable` is `true`.
Then send `Authorization: Bearer <guest_key>` to eligible paid-read REST routes or the Python SDK `bearer_token` option.
`XquikCredentials` sends `x-api-key` for account API keys.

Direct [MPP](https://docs.xquik.com/mpp/quickstart) HTTP 402 per-request payments with Tempo USDC cover only the 21 fixed-price GET routes marked with `x-payment-info` in the [OpenAPI schema](https://xquik.com/openapi.yaml).
Among this package's 6 routes, only `GET /api/v1/x/tweets/{id}`, `GET /api/v1/x/users/{id}`, and `GET /api/v1/x/trends` are direct MPP routes.
The remaining 18 fixed-price routes cover tweet translation and embed, X Articles at USD 0.000750, follow checks, `GET /api/v1/trends`, community info and analytics, list info, broadcasts, Spaces and replays, and 7 sports game routes.
Direct MPP never covers tweet search on `GET /api/v1/x/tweets/search`, user search on `GET /api/v1/x/users/search`, or user timelines on `GET /api/v1/x/users/{id}/tweets`.
Use an account API key or a prepaid Guest Wallet for search and timelines.

For AI agents and coding tools, connect the hosted Streamable HTTP remote MCP server at `https://xquik.com/mcp`.
Claude uses `https://xquik.com/mcp?app=claude` and ChatGPT uses `https://xquik.com/mcp?app=chatgpt` with OAuth 2.1.
Cursor, Windsurf, and Codex also support `XQUIK_API_KEY`.
Code Mode loads 4 tools (`docs`, `search`, `execute`, and `whoami`).
Read-only documentation search runs at `https://docs.xquik.com/mcp`.
Follow the [MCP guide](https://docs.xquik.com/mcp/overview) for client setup.

## Create a support ticket

AI agents can open an Xquik Support ticket through REST or MCP with a full-access Xquik API key.
Use `POST https://xquik.com/api/v1/support/tickets` for REST, or connect `https://xquik.com/mcp` for MCP.

1. Send `POST /api/v1/support/tickets` with JSON fields `subject` and `body`.
2. Pass a random UUID v4 in the `Idempotency-Key` header for retries.
3. Save the ticket's `publicId` as `{id}`, or `public_id` in MCP.
4. Check status and replies with `GET /api/v1/support/tickets/{id}`.
5. Add details with `POST /api/v1/support/tickets/{id}/messages` and a JSON `body` field.

Keep `subject` between 1 and 500 characters, and keep `body` between 1 and 10,000 characters.
Include the goal, expected result, endpoint name, sanitized inputs, HTTP status, error code, and `x-request-id` header.
Remove API keys, credentials, cookies, and private data before you send a report.

## Questions

### How do I monitor a Twitter account or trends on a schedule?

Schedule a Prefect flow with `get_user_tweets`, `search_tweets`, and `get_trends`.
Use `flow.serve` with a cron schedule for automated X (Twitter) monitoring workflows.

### Do I need an X (Twitter) developer account?

No. Run Twitter search without account credentials on Xquik's infrastructure using 1 Xquik API key and no X account or X (Twitter) developer account.
Public reads and search run on Xquik's own infrastructure, and this package runs public reads only.
Connected X accounts serve only posting and write actions such as creating posts, replies, likes, reposts, bookmarks, follows, and direct messages.

### Is this the official X (Twitter) API?

No. Xquik runs an independent [X (Twitter) API alternative](https://docs.xquik.com/alternatives/x-api) with its own REST API.
This Python X (Twitter) API package calls Xquik, not the official X (Twitter) API.

## More Xquik tools

- [X (Twitter) scraper API and MCP server](https://github.com/Xquik-dev/x-twitter-scraper) with REST, MCP, and Skill setup.
- X (Twitter) API SDKs for [TypeScript](https://github.com/Xquik-dev/x-twitter-scraper-typescript), [Python](https://github.com/Xquik-dev/x-twitter-scraper-python), [Go](https://github.com/Xquik-dev/x-twitter-scraper-go), [Ruby](https://github.com/Xquik-dev/x-twitter-scraper-ruby), [Java](https://github.com/Xquik-dev/x-twitter-scraper-java), [Kotlin](https://github.com/Xquik-dev/x-twitter-scraper-kotlin), [C#](https://github.com/Xquik-dev/x-twitter-scraper-csharp), and [PHP](https://github.com/Xquik-dev/x-twitter-scraper-php).
- [X (Twitter) CLI](https://github.com/Xquik-dev/x-twitter-scraper-cli) for terminal workflows.
- The [X (Twitter) API alternative skill](https://github.com/Xquik-dev/x-api) and [X (Twitter) advanced search operators](https://github.com/Xquik-dev/x-twitter-advanced-search).
- X (Twitter) agent plugins for [OpenClaw](https://github.com/Xquik-dev/tweetclaw) and [Hermes Agent](https://github.com/Xquik-dev/hermes-tweet).
- The [X (Twitter) API documentation source](https://github.com/Xquik-dev/xquik-docs).
- X (Twitter) integrations for [n8n](https://github.com/Xquik-dev/n8n-nodes-xquik), [Haystack](https://github.com/Xquik-dev/xquik-haystack), [Paperclip](https://github.com/Xquik-dev/paperclip-plugin-xquik), [Terraform](https://github.com/Xquik-dev/terraform-provider-x-twitter-scraper), [Convex](https://github.com/Xquik-dev/xquik-convex), [Supabase](https://github.com/Xquik-dev/xquik-supabase), and [Strapi](https://github.com/Xquik-dev/strapi-plugin-xquik).
- X (Twitter) MCP for [AI agents](https://github.com/Xquik-dev/xquik-mcp), [VS Code](https://github.com/Xquik-dev/xquik-vscode), and [Raycast](https://github.com/Xquik-dev/xquik-raycast).
- [Xquik X (Twitter) API and scraper](https://xquik.com) and the [X (Twitter) API documentation](https://docs.xquik.com/api-reference/overview).
- [Xquik docs](https://docs.xquik.com), [Xquik llms.txt](https://xquik.com/llms.txt), and [docs llms.txt](https://docs.xquik.com/llms.txt) for AI agents.

## Develop locally

```bash
uv sync
bin/check-local
```

`bin/check-local` runs the format, lint, type, audit, test, and build checks.

## Help and contributing

- Read the [Xquik API reference](https://docs.xquik.com/api-reference/overview).
- Ask usage questions through the [organization support policy](https://github.com/Xquik-dev/.github/blob/main/SUPPORT.md).
- Report vulnerabilities through the [security policy](SECURITY.md).
- Read the [contribution guide](CONTRIBUTING.md).

## License

`prefect-xquik` uses the [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) license.

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
