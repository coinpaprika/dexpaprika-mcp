# Changelog

All notable changes to the DexPaprika MCP Server will be documented in this file.

## [Unreleased]

### Added
- **Codex setup in the README**: the hosted server, the plugin and your own API key.

### Security
- **Dependencies updated to clear every `npm audit` finding**, including a critical one in `cross-spawn`. This moves `zod` from 3 to 4. The 20 tools, their names, parameters and results stay the same.
- **GitHub Actions are pinned to commit SHAs.**

## [2.10.1] - 2026-12-16

### Changed
- **Tool descriptions state the search page limit.** Since 16 December 2026 a free key reads the first 5 pages of a pool or token search, and page 6 answers `403` with `plan_required`, `required_tier` `dev`. Dev, Pro and Enterprise read every page; without a key you get the first page.
- **They also say to keep the other arguments the same between pages.** A cursor now works for one hour and only with the parameters that issued it. Keep the filters, the sort and `limit` the same from page to page, or the API answers `400` `invalid cursor`.

## [2.10.0] - 2026-12-08

### Changed
- **`rationale` is optional on every read tool**, as on the hosted server since 2.13.0. Calls without it work; a value, when sent, is capped at 500 characters and still never stored by this build. The field description and the server instructions now ask for a few words without names, wallet addresses, balances or other personal details.
- **The README's hosted-server notes** say the hosted server has the same market-data tools plus the optional `submitFeedback` (removed in 2.13.0, back in 2.14.0); this build adds `getKeyStatus` instead.
- **`server.json` follows the hosted server to 2.14.0.**

## [2.9.6] - 2026-11-23

### Changed
- **`getTokenMultiPrices` says it needs an API key.** Since 18 November 2026 `GET /networks/{network}/multi/prices` answers `403 plan_required` to a call without a key, and a free key is enough. The tool description no longer calls the tool keyless, and the README row and example name `DEXPAPRIKA_API_KEY`. No code path changed.
- **`server.json` carries the DexPaprika icons** and its version follows the hosted server (2.12.3), so directories that read the official MCP Registry show an icon.

## [2.9.5] - 2026-11-16

### Security
- **The API key only goes to DexPaprika.** `DEXPAPRIKA_API_BASE_URL` accepted any http or https origin, and every request to it carried `DEXPAPRIKA_API_KEY`, so a config with a wrong or planted base URL sent the key to that host, in plain text over http. Only `https://api.dexpaprika.com`, `https://api-pro.dexpaprika.com` and the local machine (`127.0.0.1`, `localhost`, `[::1]`, for tests and local proxies) are accepted now. Any other value falls back to `https://api.dexpaprika.com`, as an unusable value already did.
- **The Docker image installs from the lockfile and does not run as root.** It uses `npm ci --omit=dev`, copies only `src/` (a local `.env` could end up in the image before), runs as the `node` user, and is pinned to `node:22-alpine`. A `.dockerignore` keeps the git tree, tests and env files out of the build context.

### Changed
- **The npm package ships only the server.** It used to include the tests, the CI workflows, `openapi.yml` and the test scripts copied into `dist/`. It now holds `dist/` with the server modules, plus `package.json`, the README, the changelog and the license.
- **`node-fetch` is no longer a dependency.** Only a manual test script imported it, and Node 18 and later have `fetch` built in.

## [2.9.4] - 2026-11-16

### Fixed
- **filterNetworkTokens applies its FDV bounds.** The tool sent `fdv_min` and `fdv_max` to `/networks/{network}/tokens/search` under those names. The API calls them `fdv_usd_min` and `fdv_usd_max`, so the bounds were ignored and the results were not filtered by FDV. The tool arguments keep their names; only the wire names change. From 23 November 2026 the API answers `400` to a query parameter an endpoint does not accept, so before this fix any call that set an FDV bound would have failed from that date. A `query` argument, which no tool exposes and token search does not accept, is no longer forwarded either. A new test sends every argument the search tools pass through and checks each key against the routes' accepted lists.

## [2.9.3] - 2026-11-05

### Changed
- **Search on keyless and free keys is an hour behind on new pools and tokens, and the tools say so.** From 2026-11-05 the API leaves pools and tokens created in the last hour out of `/networks/{network}/pools/search` and `/networks/{network}/tokens/search` for keyless and free callers, and getNetworkPools, getDexPools, getTokenPools, getNetworkPoolsFilter, getTopTokens and filterNetworkTokens all read from them; Dev, Pro and Enterprise keys on `api-pro.dexpaprika.com` see them as they're indexed. There is no error, so a `created_after` window shorter than an hour comes back empty. The `getNetworkPoolsFilter`, `filterNetworkTokens` and `getTokenPools` descriptions, the `created_after` parameters, the `getCapabilities` common pitfalls and the README now say this, so an agent reads an empty result as the plan and not as a quiet market. No code path changed.

## [2.9.2] - 2026-10-21

### Security
- **Identifiers are checked against the characters real ids use.** 2.9.1 refused a list of bad characters, so a segment such as `..;` or a Unicode look-alike of `.` or `/` still reached the API, and whether it then meant `..` depended on how each server in front of the API parsed it. Now `network` must match `[a-z0-9_-]` and `pool_address`, `token_address` and each of `tokens` must match `[A-Za-z0-9:_-]` (EVM and Sui hex, Solana and Tron base58, TON addresses, Sui and Aptos type tags such as `0x2::sui::SUI`). Anything else returns `DP400_INVALID_NETWORK` or `DP400_INVALID_ADDRESS` before a request is made. The path shapes use the same alphabets and the parsed-path check stays.
- **Redirects from the API are no longer followed blindly.** fetch followed them by default, repeating the request with your key to wherever the redirect pointed, without the path check seeing the new URL. A redirect is now followed only to the same host and base path, only if the new path passes the same check, and at most three times; anything else returns `DP502_REDIRECT_REFUSED`.

## [2.9.1] - 2026-10-21

### Security
- **Tool arguments can no longer change which API path a request goes to.** Arguments such as `network`, `pool_address` and `token_address` were placed into the request path as given, so a value containing `../` could send the request, with your configured key, to a path outside `/networks`. Every upstream URL now passes one check before it is fetched: it must have one of the known path shapes, no segment may be a dot segment or contain `\`, `%`, `#`, `?`, whitespace or control characters, and the path must be unchanged after URL parsing. Anything else is refused before a request is made. `src/test_path_safety.js` runs the server over stdio against a local recorder and fails if any request leaves the known shapes.

### Fixed
- **`getKeyStatus` works behind the new check.** Its `/usage` call is on the allowed list, so a working key is no longer reported as rejected.

## [2.9.0] - 2026-10-16

### Changed
- **Paging search results past the first page now says it needs an API key.** `api.dexpaprika.com` warns today and will return 403 soon when a keyless request pages with `cursor`; the first page stays keyless, and a free key pages without limit. `getNetworkPools`, `getDexPools`, `getNetworkPoolsFilter`, `getTokenPools`, `filterNetworkTokens` and `getTopTokens`: the tool and `cursor` descriptions say so instead of calling the tool "keyless" without qualification. `parsePlanRequired` now reads the API's `param` field, and on a 403 with `required_tier: "free"` and `param: "cursor"` the error gives a paging-specific message (the API's own message first, then a fallback) naming `DEXPAPRIKA_API_KEY`, instead of the generic free-key wording used for other `required_tier: "free"` refusals such as an OHLCV window. `getCapabilities` common_pitfalls and the README tool table, usage examples and rate-limit notes say the same.

### Verified
- **`getTokenOHLCV`'s 403 already carries the full plan-required guidance.** Checked the live API response for a keyless call: it sends `{"error":"plan_required","required_tier":"dev",...}`, the same envelope `getPoolTransactions` and `getTokenIndicator` get, so it already goes through the generic `DP403_PLAN_REQUIRED` path with `console_url`, `docs_url`, `pricing_url` and `paid_base_url` attached and the Dev/Pro/Enterprise, `api-pro.dexpaprika.com` wording. No code change was needed; the wire test for this case mocked an unrealistic body and has been corrected to match the live shape.

## [2.8.0] - 2026-10-13

### Added
- **`getPoolIndicator`.** RSI, EMA, MACD, Bollinger Bands or VWAP for one pool, computed by the API from the pool's completed candles and returned as a time series, so an agent no longer has to fetch `getPoolOHLCV` and do the maths itself. Pick one with `indicator`, pass `interval`, and optionally `start`, `end`, `limit` and `cursor`. History depth and interval follow the same plan limits as `getPoolOHLCV`.
- **`getTokenIndicator`.** The same indicators on a token's USD candles across every pool it trades in, the series `getTokenOHLCV` returns. Requires a Dev or Pro plan on `api-pro.dexpaprika.com`; keyless and free keys get `DP403_PLAN_REQUIRED`, whose suggestion now also points at `getPoolIndicator`.
- **Only the parameters the caller set are sent.** The API refuses a parameter that belongs to another indicator (`fast_period` on `rsi` is a 400), so neither tool fills in defaults. `period` goes with rsi, ema, bbands and vwap; `fast_period`, `slow_period` and `signal_period` with macd; `std_dev` with bbands. The server instructions and the `getCapabilities` workflows and pitfalls say the same. Tool count 18 to 20.

### Fixed
- **A keyless window refusal no longer sends the user to the paid host.** Since 2026-10-13 a keyless `getPoolOHLCV` or `getPoolIndicator` call outside the window (older than 24 hours, or an interval under `1h`) answers with the same `plan_required` body as a paid-only endpoint, but with `required_tier: "free"`. It came back as `DP403_PLAN_REQUIRED` with the Dev/Pro advice to switch `DEXPAPRIKA_API_BASE_URL` to `api-pro`, which a free key cannot use. That case now says to ask for less or to set a free key from console.dexpaprika.com, and to leave the base URL alone.

## [2.7.3] - 2026-10-12

### Added
- **Pool tools sort by the 48h price change.** `getNetworkPools`, `getDexPools`, `getNetworkPoolsFilter` and `search` pool results now accept `sort_by=price_change_percentage_48h`, which the REST API added to `/pools/search` and `/networks/{network}/pools/search`. Before this, the value failed the tool schema. Token tools stay on the 24h window, as `tokens/search` does.
- **`getNetworkPoolsFilter` filters on the 48h price change.** `price_change_percentage_48h_min` and `price_change_percentage_48h_max` bound the 48h move in percent, like the 24h, 6h, 1h and 5m bounds.

## [2.7.2] - 2026-10-02

### Fixed
- **`getPoolTransactions` no longer says it is keyless.** Since 2026-09-30 pool transactions answer only Dev, Pro and Enterprise keys, on `api-pro.dexpaprika.com`. The tool description, the server instructions and the `getCapabilities` workflows and pitfalls now say so, and name the two settings that make it work: `DEXPAPRIKA_API_KEY` set to the paid key and `DEXPAPRIKA_API_BASE_URL=https://api-pro.dexpaprika.com`. `getTokenOHLCV` names them too.
- **A paid-plan refusal is now its own error, `DP403_PLAN_REQUIRED`.** The API's `403` names the plan but not the host, so an agent whose user had just bought Dev could keep calling the default origin and keep failing. The error now says it is not retryable, tells the agent to tell the user, names both settings, points at `getPoolDetails` and `getPoolOHLCV` in the meantime, and carries `required_tier`, `paid_base_url`, `console_url`, `docs_url` and `pricing_url` as fields. Other 403s (an OHLCV window, a wrong host) keep their own advice.

## [2.7.1] - 2026-09-29

### Changed
- **README and the `getKeyStatus` 401 hint now just say to send the key on its own.** Both used to describe what a prefix in front of the key does on the wire. They now say only what to send: the key alone, as the entire `Authorization` value, with nothing in front of it.

## [2.7.0] - 2026-09-29

### Added
- **`getTokenOHLCV`.** Historical USD OHLCV candles for a token, computed as a volume-weighted price across every pool the token trades in on the network (volume is summed across those pools too), so it answers "price history of this token" rather than one pair. Same parameter shapes as `getPoolOHLCV` (`network`, `token_address`, `start`, `end`, `interval`, `limit`), but there is no `inversed` parameter: there is no second token to flip against. The endpoint requires a Dev or Pro plan on `api-pro.dexpaprika.com`; keyless and free keys get 403 with the API's own message naming the plan needed, and Dev history stops 30 days back. On that 403, fall back to `getPoolOHLCV` on the token's main pool, found with `getTokenPools`. `getCapabilities` workflows and common_pitfalls, and the server instructions, carry the same guidance.

## [2.6.1] - 2026-09-28

### Fixed
- **`getCapabilities` reports 36 networks.** `/networks` returns 36 again and the pricing page and docs say 36 chains; the capabilities document still said 35. The token and pool figures are unchanged.
- **The server reports its real version.** The `initialize` handshake and `getCapabilities` said `2.0.0` whatever the package version was. Both now report the package version.

## [2.6.0] - 2026-09-28

### Changed
- **Time filters take relative offsets.** Since 2026-09-28 the API accepts the same shapes as OHLCV `start` on `getPoolTransactions` `from` / `to` and on `created_after` / `created_before` in `getNetworkPoolsFilter` and `filterNetworkTokens`: a relative offset from now (`-1h`, `-24h`, `-7d`), Unix seconds, RFC3339 or `YYYY-MM-DD`. These parameters were typed as numbers, so `-24h` was rejected before it reached the API. They are strings now, and a number is still accepted and sent as it is. An agent asking for pools created in the last day can pass `created_after: "-24h"` instead of working out a timestamp.
- Tool and parameter descriptions, the server instructions and the `getCapabilities` workflows and pitfalls lead with the relative form.
- `from` and `to` are URL-encoded on the way out, so an RFC3339 value with a `+02:00` offset arrives intact.
- **The bundled `openapi.yml`** is the current spec from the API, with these parameters as strings.

## [2.5.2] - 2026-09-25

### Changed
- **`getPoolOHLCV` recommends a relative `start`.** The API accepts an offset from now since 2026-09-25, so `start: "-24h"` means the last 24 hours. An agent does not know today's date and used to guess an absolute one; without a key, anything older than 24 hours now returns 403. The tool and parameter descriptions, the server instructions and the `getCapabilities` workflow hint lead with `-24h` / `-7d`, and `end` takes the same forms.
- **The OHLCV window per plan is in the description and in `common_pitfalls`.** Without a key: the last 24 hours at `1h` and longer. A free key opens 7 days at `10m` and longer.

### Fixed
- **A 403 now reaches the agent with the API's message.** A request outside the plan's OHLCV window came back as `API request failed: 403 Forbidden` with the body dropped, so the agent could not tell that a shorter window, a coarser interval or a key would work. The error message is now the API's own (`OHLCV history beyond the last 24 hours requires an API key (free key: 7 days, Dev plan: 30 days, Pro plan: unlimited)`), marked not retryable. A 400 carries the API message too (`Bad request: invalid start`) instead of the status text.
- **`getCapabilities` reported 30,000 keyless credits.** Keyless went to 10,000 per IP per rolling 30 days on 2026-09-23.
- **`limit` max is 1000, not 366**, matching the API and the hosted server.
- **README example** used `start: "2023-01-01"`, which returns 403 without a key.
- **`end` was described as capped to 1 year after `start`.** The API has no such cap: one request on a paid key returned 692 daily candles spanning November 2024 to September 2026. The claim is gone from the tool, the parameter and the README.
- **The bundled `openapi.yml` still said OHLCV `limit` stops at 366** and knew nothing about relative `start`. It is now the current spec from the API.

## [2.5.1] - 2026-09-16

### Fixed
- **`getCapabilities` was publishing the pre-v2.0 quotas.** It reported 50,000 keyless and 300,000 free-key credits a month. Pricing v2.0 (2026-09-15) made those 30,000 and 100,000, and moved both to a rolling 30-day window instead of a calendar month, so an agent that sizes a run against the old figures takes a 402 a third of the way in. Second time this document has gone stale; `limits_url` is the live source and takes precedence over anything frozen into a tarball.
- **The advertised free-tier data delay was 15 seconds.** The cap has been up to 60 since 2026-08-28.
- **`networks: 36`.** Botanix came out in August. Live `/stats` and `/networks` both answer 35.
- **The 402 message told a keyed caller to wait for the next period.** A free key counts a rolling window that refills continuously and has no reset moment; only Dev and Pro reset with a billing period. Waiting for a date that never arrives is worse advice than no advice.
- **README.** Pro is 500 requests a minute, not 300, there is now a $30 Dev plan at 120, and the free delay is up to 60 seconds.

## [2.5.0] - 2026-08-14

### Added
- **Optional API key.** Set `DEXPAPRIKA_API_KEY` and the server sends it. Keyless is and remains the default: with nothing configured the outbound request is what it always was, plus a User-Agent. The key is the **entire** `Authorization` value, with no `Bearer` prefix and no other scheme word, because the API checksums the raw header and nothing strips a scheme off the front. That is the most common reason a working key looks broken, so it is pinned by tests at two levels rather than left to review.
- **`DEXPAPRIKA_API_BASE_URL`** for Pro customers, who are served on `api-pro.dexpaprika.com`. The host is never inferred from the presence of a key: free keys are served on the default host and sending one to api-pro returns 403, so guessing would break exactly the people who just registered.
- **`getKeyStatus`**, a new tool that takes no arguments and reads no market data. It exists because on this API you cannot tell from a normal call whether your key works: the data endpoints ignore an unreadable key and serve the keyless tier with a `200` and real data, so a typo looks exactly like success. `/usage` is the only endpoint that reports the truth, and the tool turns it into an answer with a named cause.
- **User-Agent** on every request: `dexpaprika-mcp/<version> (node/<v>; <platform>; client=<mcp client>)`. The client segment comes from the initialize handshake and is omitted rather than guessed when unknown. Previously the package called `fetch(url)` with no second argument and therefore sent no User-Agent at all.

### Fixed
- **The 429 handler was giving agents bad advice.** It reported a *daily* rate limit and computed the retry time by rounding up to local midnight, ignoring the `Retry-After` the server sends. The limit is per-minute and clears in seconds, so an agent that believed this could abandon a task for hours over something that resolves immediately. It now reports the per-minute limit and honours the server's header, or returns `null` and says it does not know rather than inventing a number.
- **`getCapabilities` was publishing retired quota figures.** It reported 200,000 keyless and 500,000 free-key credits; those changed on 2026-08-11 to 50,000 and 300,000. Version 2.3.4 corrected the README for exactly this reason and missed this document, which is worse because agents read it and act on it. A `limits_url` field now points at the live rate-limits page and takes precedence over anything frozen into a tarball.
- **`getCapabilities` reported `tools_count: 16`**, hand-typed and wrong the moment a tool was added. It is now derived from the tools actually registered, with a test that fails if the two ever disagree.
- `pricing_url` pointed at `https://dexpaprika.com/pricing`, which is a 301. It now points at the destination, `https://dexpaprika.com/api/pricing`.

### Added (errors)
- **402 handling.** Previously fell through to a generic "check the documentation" message. It now separates the monthly credit allowance from the per-minute limit and, when running keyless, points at a free key. Deliberately absent from the 429 path: a free key raises the monthly allowance but not the per-minute rate, so suggesting registration at that moment would be false.

### Testing
- 40 tests across four files, wired into CI ahead of the existing smoke check on node 18, 20 and 22. Unit coverage of the bare-key format against five scheme words, keyless behaviour, header injection through both the key and a hostile MCP client name, and the host rules; full coverage of `Retry-After` parsing including a guard that the multi-hour value cannot return; wire tests that spawn the built server over stdio against a recording origin and assert on the request that actually leaves the process; and capability tests pinning the advertised numbers against reality.

## [2.4.0] - 2026-08-14

### Breaking
- `getDexPools` no longer calls `GET /networks/{network}/dexes/{dex}/pools`. That endpoint was removed from the API and answers HTTP 410, so the tool returned an error for every caller. It now proxies `GET /networks/{network}/pools/search` with the DEX passed as the `dex_name` query parameter.
- The response shape follows the replacement endpoint: rows arrive under `results` instead of `pools`, pagination is `has_next_page` and `next_cursor` instead of `page_info`, and 24h volume is `volume_usd_24h` instead of `volume_usd`. The output schema, tool description and server instructions all state this, so an agent reading `tools/list` gets the new shape.
- `page` is kept in the schema but the replacement endpoint ignores it. `page=1` (or 0) works as the first page; `page=2` or above returns a structured error pointing at `cursor`, rather than silently handing back page 1 forever.

### Notes
- Despite its name, `dex_name` matches the DEX **id**, case-insensitively, not the human display name. Pass the `dex_id` field from `getNetworkDexes` (`uniswap_v3`), not that response's `dex_name` field (`Uniswap V3`). A display name returns HTTP 200 with an empty `results[]` rather than an error, so a wrong value looks like a real but empty answer.
- The retired endpoint is gone from `openapi.yml`.

## [2.3.4] - 2026-08-13

### Changed
- README no longer states the monthly free-tier quotas. They changed on 2026-08-11 (keyless 400K to 50K, free key 500K to 300K) and the published README is frozen into each tarball, so a hard-coded figure goes stale the moment it ships. The page now links https://dexpaprika.com/api/pricing, which is the canonical URL; the previous link to /pricing was a 301.

## [2.3.3] - 2026-08-05

### Changed

- **`getCapabilities` reports the real free-tier numbers instead of `free: true` / `requires_api_key: false`.** Those two booleans read as "unmetered and never needs a key", which is wrong now that paid plans exist. `stats` now carries `free_tier`, `key_required_to_start`, `free_tier_credits_per_month` (200,000 keyless per IP), `free_key_credits_per_month` (500,000), `free_tier_requests_per_minute` (30), `free_tier_max_data_delay_seconds` (15) and `pricing_url`. The `getCapabilities` output schema was updated to match, so `structuredContent` still validates.
- README: the rate-limit section said "Free Tier Limits: 10,000 requests per day". There is no daily quota. It now states the monthly credit allowances, the per-minute rate and the 15 second free-tier data delay.
- README: the install section claimed "The server runs on port 8010 by default. You'll see `MCP server is running at http://localhost:8010`". It does not. This is a stdio server, it binds no port, and it prints `DexPaprika MCP server v<version> (tool contract v<contract>) is running...` to stderr. The `dexpaprika-mcp --version` verification step did not work either: the flag is ignored and the server just starts.
- README: the JSON-RPC transport endpoint was listed as `https://mcp.dexpaprika.com/mcp`, which returns 404 Not found. The working path is `https://mcp.dexpaprika.com/json-rpc`; a live `tools/list` there returns the same 17 tools as the streamable-http transport.
- README: fixed the Smithery install command and link (the `@coinpaprika/dexpaprika-mcp` slug 404s; the live listing is `coinpaprika/dexpaprika`), replaced the dead Model Context Protocol link, dropped the stale "Version 1.3.0 Update Highlights" block, and noted that self-host exposes 16 tools while the hosted server exposes 17.

## [2.3.2] - 2026-07-30

### Changed

- **Stopped calling `order_by`/`sort` deprecated.** They are the parameter names the REST API at `api.dexpaprika.com` actually requires, so labelling them deprecated pushed people toward using `sort_by` against REST, where an unrecognized parameter *name* is silently dropped and the default `volume_usd_24h desc` ordering makes it look like the sort worked. Both spellings remain accepted here; the descriptions now say so and point at which name each layer uses.
- `sort_by` and `sort_dir` descriptions now cross-reference their REST equivalents (`order_by`, `sort`).
- Added a `getCapabilities` pitfall spelling out the MCP versus REST naming difference, including that an unrecognized `order_by` *value* does return a 400 listing the valid fields.

## [2.3.1] - 2026-07-29

### Changed

- **Sharpened all 16 read-tool descriptions for tool-definition quality.** Each now surfaces the sort options (canonical `sort_by`/`sort_dir` with their legacy `order_by`/`sort` aliases), pagination model and defaults, key filters, and the returned shape into the description prose (previously only in the schema), plus clearer differentiation among the pool/token tools. Corrected the stated return envelope for `getNetworkDexes` (`dexes`), `getDexPools` (`pools`), and `getPoolTransactions` (`transactions`) with `page_info`, versus the `results`+cursor tools. No behavior, parameter, or output change.

## [2.3.0] - 2026-07-27

### Removed

- **`submitFeedback` tool removed from the self-host build.** The stdio build had no analytics sink, so the tool only returned an acknowledgement and persisted nothing. Feedback collection now lives solely on the hosted MCP (`mcp.dexpaprika.com`), where it is actually stored. Self-host now exposes 16 read tools; the hosted server keeps `submitFeedback`. Agents that previously called it should submit feedback via the hosted server or open a GitHub issue.

### Changed

- **Intent-first tool descriptions.** Every tool description was rewritten so agents pick the right tool from the description alone: each leads with what the tool returns and adds `Use when asked '...'` cues (e.g. `getNetworkPools` for "the biggest pools on Base", `getTokenPools` for "which pools hold WETH"). The `z.coerce.number()` parameter schemas and all output schemas are unchanged. Matches the descriptions now served by the hosted worker so hosted and self-host read identically.

## [2.2.1] - 2026-07-22

### Fixed

- **Numeric tool parameters now accept string-encoded numbers.** Every numeric input param (`limit`, `page`, `from`, `to`, and the `*_min`/`*_max`/`created_after`/`created_before` filters) used a strict `z.number()` schema, which rejected values like `"3"` with `-32602 Input validation error: Expected number, received string`. Several LLMs serialize numeric tool arguments as strings, and because the error is deterministic the model re-sends the same call and the agent loops until it hits its recursion limit and gives up with no answer. Switched these params to `z.coerce.number()` so `"3"` and `3` both validate. Output-schema fields are unchanged. Verified end-to-end: a model that previously looped on `getTokenPools(..., limit: "3")` now completes on the first call.

Migrate `getTokenPools` to the unified pool search endpoint. DexPaprika removed `/networks/{network}/tokens/{token_address}/pools` (HTTP 410 with `"replacement": "/networks/:network/pools/search"`), so `getTokenPools` was returning the deprecation error from 2.1.1 until this release. `/networks/{network}/pools/search` gained a `token_address` query param that restricts results to pools containing that token.

### Breaking changes

- **`getTokenPools` now returns rows under `results`** (was `pools` + `page_info`) with cursor pagination (`has_next_page` + `next_cursor`), matching the four tools migrated in 2.1.0. The `page` parameter is replaced by `cursor`. Rows use the canonical field names (`volume_usd_24h`, `liquidity_usd`, `price_change_percentage_24h`, ...).
- **`inversed`/`reorder` and `paired_token_address`/`address` are dropped**: the replacement endpoint has no pair-perspective flip and no second-token pair filter (repeating `token_address` does not act as a pair filter; the API uses only one of the values, not guaranteed by order; spec is final per the API team). The parameters stay in the input schema so existing callers do not fail validation, but supplying `inversed`/`reorder: true` or a `paired_token_address`/`address` value returns a structured `DP400_UNSUPPORTED_PARAM` error with a client-side workaround (compute `1/price` for the flipped pair; filter `results[].tokens` for pair queries).

### Changed

- `getTokenPools` proxies `/networks/{network}/pools/search?token_address=...`, reusing the shared `src/search-mapping.js` normalization: legacy sort values (`volume_usd`, `transactions`, ...) map to the canonical search names, so existing callers keep working.
- Tool description, server instructions, and `getCapabilities.common_pitfalls` now spell out that the token filter is network-scoped only (the cross-network `/pools/search` accepts `token_address` but silently ignores it) and that an unknown `token_address` returns an empty `results` array with HTTP 200, not an error.

### Fixed

- **Structured errors now actually reach clients**: error results set `isError: true` per the MCP spec. Without the flag, SDK 1.29 validates every result against the tool's `outputSchema` and rejects results that lack `structuredContent`, so any tool error on a schema-bearing tool (including the 2.1.1 deprecation-aware 410 errors) surfaced as an opaque JSON-RPC `-32602 Output validation error` instead of the structured `code`/`suggestion` payload. Found while testing the unsupported-parameter errors in this release.

## [2.1.3] - 2026-07-14

### Fixed
- **Repackage of 2.1.2, which is broken on npm**: the 2.1.2 tarball was published without the dist/ directory, so its bin target (dist/bin.js) does not exist and fresh `npx dexpaprika-mcp` installs fail or silently fall back to an older binary on PATH. 2.1.2 is deprecated on the registry; no source changes besides packaging.
- Added a `prepack` hook that runs the build automatically, so any future `npm pack`/`npm publish` always includes dist/.

## [2.1.2] - 2026-07-14

### Fixed
- Startup banner reports the real package version instead of a hardcoded v2.0.0; the hosted tool-contract version is shown separately.
- `getCapabilities` stats refreshed to live coverage: 36 networks, 33M+ tokens, 36M+ pools.
- README tool count corrected from 14 to 17; added the missing `getTopTokens`, `filterNetworkTokens`, and `submitFeedback` rows to the tools tables.

## [2.1.1] - 2026-07-01

### Added
- **Deprecation-aware errors**: when the API returns an error whose body carries a `replacement` field, the error now includes the API's message plus `Use <replacement> instead.` and a `metadata.replacement`, so agents are pointed at the new endpoint instead of a bare status line. Generic across any error status, not hardcoded to specific endpoints.

## [2.1.0] - 2026-06-30

Migrate the pool and token list/filter tools to the unified search endpoints. DexPaprika removed `/networks/{network}/pools`, `/networks/{network}/pools/filter`, `/networks/{network}/tokens/top`, and `/networks/{network}/tokens/filter` (HTTP 410), so `getNetworkPools`, `getNetworkPoolsFilter`, `getTopTokens`, and `filterNetworkTokens` were erroring until this release.

### Breaking changes

- **`getNetworkPools`, `getNetworkPoolsFilter`, `getTopTokens`, and `filterNetworkTokens` now return rows under `results`** (was `pools` / `tokens` / `data`) with cursor pagination (`has_next_page` + `next_cursor`) instead of `page_info` and page numbers. The `page` parameter is replaced by `cursor`. Rows use the canonical field names (`volume_usd_24h`, `txns_24h`, `liquidity_usd`, `fdv_usd`, `price_change_percentage_24h`). This mirrors the upstream API change and is unavoidable.
- **`getTopTokens` no longer supports ordering by price**: the search endpoint rejects it, so a supplied `price_usd` falls back to `volume_usd_24h`.

### Changed

- `getNetworkPools` and `getNetworkPoolsFilter` now proxy `/networks/{network}/pools/search`; `getTopTokens` and `filterNetworkTokens` proxy `/networks/{network}/tokens/search`. Tool names are unchanged for client back-compat.
- Legacy sort-field values (`volume_usd`, `transactions`, `last_price_change_usd_24h`, `volume_24h`, `liquidity`, ...) and legacy filter param names (`volume_24h_min` → `volume_usd_24h_min`, ...) are auto-mapped to the canonical search names, so existing callers keep working. A shared `src/search-mapping.js` does the normalization.
- Output schemas and the README examples updated to the search response shape.

## [2.0.0] - 2026-06-03

Full 1:1 contract parity with the hosted DexPaprika MCP worker (`mcp.dexpaprika.com`) v2.0.0. Only the transport differs (stdio vs HTTP); tools, parameters, aliases, synonym resolution, sort normalization, output schemas, server instructions and version now match the worker.

### Breaking changes

- **Response shape — the `{ data, meta }` wrapper is gone.** Previously every tool wrapped its payload as `{ data: <payload>, meta: { rate_limit, response_time_ms, cached, timestamp } }`. Now each tool returns the upstream payload directly, in two forms: `content[0].text` (the JSON string, for older clients) and `structuredContent` (the same object, validated against the tool's `outputSchema`, MCP 2025-06-18+). The per-request `meta` block (rate-limit counters, response time) is no longer emitted. Consumers that read `response.data` must now read the top level. This is intentional and aligns the self-host build with the worker's wire shape.
- **Array tools wrap under named keys** in `structuredContent`: `getNetworks` → `{ networks: [...] }`, `getPoolOHLCV` → `{ ohlcv: [...] }`. `getTokenMultiPrices` now returns `{ prices: [{id, chain, price_usd}], missing_tokens: [...] }` — tokens upstream could not price are surfaced in `missing_tokens` instead of being silently dropped.
- **`rationale` is now required on every read tool** (all tools except `submitFeedback`): a 20-500 char string explaining why the call is made. The self-host build accepts it to satisfy the schema and does not persist it (no analytics sink). `submitFeedback` is the one tool with no `rationale` field — its `goal`/`expected`/`observed` fields serve that purpose.
- **Minimum SDK bump**: `@modelcontextprotocol/sdk` is now `^1.29.0` (was `^1.4.1`). Tools migrated from the deprecated `server.tool()` signature to `server.registerTool()` with explicit `inputSchema`/`outputSchema`/`annotations`.

### Added

- **Network synonym resolution at the wire layer** — `eth` → `ethereum`, `matic` → `polygon`, `sol` → `solana`, and 30+ more across 35 canonical networks. The rewrite happens at the single fetch chokepoint, so advertised synonyms now actually resolve instead of 404ing. The same map drives `getCapabilities.network_synonyms`.
- **Canonical sort aliases** — `sort_dir` (canonical) alongside `sort` (legacy), and `sort_by` (canonical) alongside `order_by` (legacy), on `getNetworkDexes`, `getNetworkPools`, `getDexPools`, `getTokenPools`, `getTopTokens`. The two filter tools (`getNetworkPoolsFilter`, `filterNetworkTokens`) gain the legacy `sort`/`order_by` aliases. Canonical wins when both are supplied; the legacy wire param each tool already used is preserved.
- **`getTokenPools` aliases** — `inversed` (canonical, alias of legacy `reorder`) and `paired_token_address` (canonical, alias of legacy `address`).
- **`submitFeedback` tool (17th tool)** — low-friction feedback channel with `goal`/`attempted_tools`/`blocked_at`/`expected`/`observed`/`severity`. The self-host build returns a structured ack (`{ ok: true, tracking_id: null, ... }`) rather than persisting; the hosted worker writes to its analytics DB.
- **Per-tool output schemas** — every tool advertises an `outputSchema` (permissive `.passthrough()` so extra upstream fields don't break strict validators like Cursor / Claude Desktop).
- **Server `instructions`** — onboarding notes (rationale convention, parameter naming, time formats, output shape) advertised once per session via the initialize result.

### Changed

- `getCapabilities` is now a lean, local-only doc matching the worker: top-level `name`/`aliases`/`server`/`tools_count: 17`/`stats` (35 networks, ~29M tokens, ~31M pools, free, no API key)/`network_synonyms`/`workflows`/`common_pitfalls`/`documentation`/`agent_skills`. The previous sprawling capabilities object (validation rules, rate limits, parameter examples, version history, etc.) was replaced. Stale "33 networks" corrected to 35.
- `page=0` is coerced to `page=1` in all paginated handlers (1-indexed, backward-compat).
- The structured error handling (`parseAPIError`) is preserved and still surfaces actionable `code`/`suggestion` payloads.

### Notes

- `filterNetworkTokens` advertises a `results` array in its output schema for parity, but the live API returns its rows under `data` (plus a `query` echo). Both pass through `structuredContent` via the schema's outer passthrough; the documented key is optional so real responses validate.

## [1.3.0] - 2026-03-19

### ⚠️ BREAKING CHANGES

#### Parameter Naming — snake_case Alignment
All tool parameters now use snake_case to match the hosted MCP server at `mcp.dexpaprika.com`:
- `poolAddress` → `pool_address` (getPoolDetails, getPoolOHLCV, getPoolTransactions)
- `tokenAddress` → `token_address` (getTokenDetails, getTokenPools)
- `orderBy` → `order_by` (getNetworkDexes, getNetworkPools, getDexPools, getTokenPools)

#### Pagination — 1-indexed
All `page` parameters now default to `1` (1-indexed) instead of `0` (0-indexed), matching the hosted server behavior.

#### Token Multi Prices — Comma-Separated Format
`getTokenMultiPrices` now serializes tokens as a single comma-separated query param (`?tokens=a,b,c`) instead of repeated params (`?tokens=a&tokens=b`).

### ✨ Added

- **New tool: `getCapabilities`** — Returns server capabilities, workflow patterns, network synonyms, common pitfalls, and best-practice sequences. Essential for agent onboarding.
- **New tool: `getNetworkPoolsFilter`** — Server-side pool filtering by volume (`volume_24h_min`, `volume_24h_max`), transactions (`txns_24h_min`), and creation time (`created_after`, `created_before`). More efficient than client-side filtering.
- **Structured error handling** — All errors now return structured objects with `code`, `message`, `retryable`, `suggestion`, `corrected_example`, and `metadata` fields. Error codes include `DP400_INVALID_NETWORK`, `DP404_NOT_FOUND`, `DP429_RATE_LIMIT`, etc.
- **Response metadata** — All successful responses now include `meta` with `rate_limit` info, `response_time_ms`, and `timestamp`.
- **Batch validation** — `getTokenMultiPrices` now validates max 10 tokens and returns a structured error if exceeded.
- **OHLCV interval validation** — `interval` parameter on `getPoolOHLCV` now uses `z.enum()` for strict validation of allowed values.

### 🔧 Changed

- All tool descriptions updated to match the hosted MCP server exactly (added TIP references, REQUIRED/OPTIONAL labels).
- Server name changed from `dexpaprika-mcp` to `dexpaprika` to match hosted server.
- JSON responses are now pretty-printed (`JSON.stringify(data, null, 2)`).
- Startup log uses `console.error` instead of `console.log` (proper MCP stdio convention).
- Version bumped to 1.3.0.

### 📝 Notes

- The npm package now matches the hosted MCP server at `mcp.dexpaprika.com` exactly — same tools, same schemas, same error handling, same response format.
- All 14 tools are now available: getCapabilities, getNetworks, getNetworkDexes, getNetworkPools, getDexPools, getNetworkPoolsFilter, getPoolDetails, getPoolOHLCV, getPoolTransactions, getTokenDetails, getTokenPools, getTokenMultiPrices, search, getStats.
- For users who prefer a hosted solution with zero setup, use `mcp.dexpaprika.com/streamable-http` directly.

### 🔄 Migration Guide

**Parameter renames:**
```javascript
// Before (v1.2.0)
getPoolDetails({ network: 'ethereum', poolAddress: '0x...', inversed: false })
getTokenDetails({ network: 'ethereum', tokenAddress: '0x...' })
getNetworkPools({ network: 'ethereum', orderBy: 'volume_usd' })

// After (v1.3.0)
getPoolDetails({ network: 'ethereum', pool_address: '0x...', inversed: false })
getTokenDetails({ network: 'ethereum', token_address: '0x...' })
getNetworkPools({ network: 'ethereum', order_by: 'volume_usd' })
```

**Pagination:**
```javascript
// Before: 0-indexed
getNetworkPools({ network: 'ethereum', page: 0 })

// After: 1-indexed
getNetworkPools({ network: 'ethereum', page: 1 })
```

## [1.2.0] - 2025-10-14

### ✨ Added

- New MCP tool: `getTokenMultiPrices` for batched token price retrieval via repeatable `tokens` query parameters (e.g., `?tokens=a&tokens=b`). Unknown tokens are omitted from the response.

### 🔧 Changed

- `getNetworkDexes` now supports `sort` (asc|desc) and `order_by=pool` to align with the latest OpenAPI.
- Updated tests to cover the new batched prices endpoint and expanded parameter combinations.
- Documentation updates in README for 1.2.0 usage examples and configuration notes.
- Version bumped to 1.2.0.

### 📝 Notes for 1.2.0

- No breaking changes in this release.
- The batched prices endpoint improves efficiency when you only need current USD prices for multiple tokens.

## [1.1.0] - 2025-01-27

### ⚠️ BREAKING CHANGES

#### API Deprecation - Global Pools Endpoint Removed
- **REMOVED**: `getTopPools` function that used the deprecated global `/pools` endpoint
- The global `/pools` endpoint has been permanently removed and now returns `410 Gone`
- All pool queries now require a specific network to improve performance and provide more relevant results

### 🔄 Migration Guide

#### For users who were using `getTopPools`:

**Before (v1.0.x):**
```javascript
// This will no longer work
getTopPools({ page: 0, limit: 10, sort: 'desc', orderBy: 'volume_usd' })
```

**After (v1.1.0):**
```javascript
// Use network-specific queries instead
getNetworkPools({ network: 'ethereum', page: 0, limit: 10, sort: 'desc', orderBy: 'volume_usd' })
getNetworkPools({ network: 'solana', page: 0, limit: 10, sort: 'desc', orderBy: 'volume_usd' })
```

### ✨ Added

- **Enhanced Error Handling**: Added specific error handling for `410 Gone` responses with helpful migration messages
- **Improved Function Descriptions**: All functions now include better guidance on parameter usage
- **New Parameter Support**: Added `reorder` parameter to `getTokenPools` function
- **Better Documentation**: Enhanced parameter descriptions with references to helper functions (e.g., "use getNetworks to see all available networks")
- **Network Guidance**: All network-dependent functions now reference `getNetworks` for discovering valid network IDs

### 🔧 Changed

- **Version**: Updated from 1.0.5 to 1.1.0 to reflect breaking changes
- **Primary Pool Method**: `getNetworkPools` is now highlighted as the primary method for pool data retrieval
- **Parameter Limits**: Updated limit descriptions to reflect API maximum of 100 items per page
- **OHLCV Documentation**: Improved parameter descriptions for better clarity on supported formats
- **Transaction Pagination**: Enhanced documentation for both page-based and cursor-based pagination options

### 🛠️ Technical Improvements

- **Better Error Messages**: More descriptive error messages that guide users toward correct usage patterns
- **Consistent Parameter Descriptions**: Standardized network parameter descriptions across all functions
- **Enhanced Type Safety**: Maintained strong typing with Zod schemas while improving usability

### 📝 Notes

- This update aligns with DexPaprika API v1.3.0 changes
- The API is now considered stable (no longer in beta)
- No API key is required for any endpoints
- All existing network-specific endpoints remain unchanged and fully functional

## [1.0.5] - Previous Release

### 🔧 Changed
- Updated dependencies
- Minor bug fixes and improvements

## [1.0.4] - Previous Release

### ✨ Added
- Initial stable release with full DexPaprika API coverage
- Support for networks, DEXes, pools, tokens, and search functionality
- OHLCV data retrieval for price analysis
- Transaction history access
- Comprehensive error handling and rate limiting support

---

## Migration Support

If you need help migrating from v1.0.x to v1.1.0, please:

1. **Replace all `getTopPools` calls** with `getNetworkPools` calls specifying the desired network
2. **Use `getNetworks`** first to discover available networks if you need to query multiple networks
3. **Update any error handling** to account for the new `410 Gone` error messages
4. **Consider the performance benefits** of network-specific queries for your use case

For additional support, please refer to the [DexPaprika API documentation](https://docs.dexpaprika.com/) or open an issue in this repository. 