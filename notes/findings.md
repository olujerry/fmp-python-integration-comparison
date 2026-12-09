# Technical findings

Fill this in as the investigation runs. Every claim gets a label: **Verified**, **Documented** or **Unverified**.

## Environment

- Python version: 3.12.10 (venv `.venv`, created with `py -3.12`)
- OS: Windows 11 Pro 10.0.22621
- Date tested: 2026-12-08
- Full dependency snapshot: `outputs/pip-freeze.txt`
- `.env` loads via `python-dotenv`; `FMP_API_KEY` present (length check only, never printed). **Verified**

### Package versions (from `pip show`, release dates from PyPI JSON on 2026-12-08)

| Package | Version | Maintainer (PyPI metadata) | Direct deps | Release date of tested version |
| --- | --- | --- | --- | --- |
| requests | 2.34.2 | Kenneth Reitz (PSF-maintained) | certifi, charset_normalizer, idna, urllib3 | n/a |
| python-dotenv | 1.2.4 | Saurabh Kumar | none | n/a |
| fmpsdk | 20260824.0 (latest) | Dax Mickelson | requests | 2026-08-24 |
| fmp-data | 2.9.0 (latest) | Mehdi Zare | httpx, pydantic, tenacity | 2026-11-21 |

Release cadence (PyPI, **Verified**):
- fmpsdk: 20240209.0 → 20240330.0 → 20250102.0 → **20260824.0**. A ~20-month gap, then a release whose summary now reads "stable API — typed responses, automatic retries, and methods organized into per-category client namespaces". Looks like a major rewrite; older tutorials/README examples may not match. To confirm from source.
- fmp-data: frequent releases (2.7.0 2026-08-19, 2.7.1 2026-08-20, 2.8.0 2026-09-13, 2.9.0 2026-11-21). Also ships an `fmp-mcp` console script (MCP server) — **Verified** from package entry points.

## Approach A: direct `requests`

- requests version: 2.34.2 (Python 3.12.10, venv kernel `fmp-demo`) **Verified**
- Code: `notebooks/01_direct_requests.ipynb`; cached responses `outputs/a_requests_profile_AAPL.json`, `outputs/a_requests_invalid_key.json`
- Auth method: `apikey` query parameter, key read from `.env` via `python-dotenv` + `os.environ`. **Verified** (200 OK)
- Output (key fields): HTTP 200, `application/json`. Body = `list` of 1 `dict`, 36 fields. **Verified**
  - symbol `'AAPL'` (str), companyName `'Apple Inc.'`, sector `'Technology'`, industry `'Consumer Electronics'`, marketCap `5145125410000` (int), price `354.05` (float), currency `'USD'`, exchange `'NASDAQ'`, ipoDate `'1980-12-12'` (str — dates are not parsed)
  - Fields: address, averageVolume, beta, ceo, change, changePercentage, cik, city, companyName, country, currency, cusip, defaultImage, description, exchange, exchangeFullName, fullTimeEmployees, image, industry, ipoDate, isActivelyTrading, isAdr, isEtf, isFund, isin, lastDividend, marketCap, phone, price, range, sector, state, symbol, volume, website, zip
- Invalid-key behaviour: HTTP **401**, JSON body `{"Error Message": "Invalid API KEY. Feel free to create a Free API Key or visit https://site.financialmodelingprep.com/faqs?search=why-is-my-api-key-invalid for more information."}`. `raise_for_status()` raises `HTTPError: 401 Client Error: Unauthorized for url: https://financialmodelingprep.com/stable/profile?symbol=AAPL&apikey=<the key>`. **Verified**
  - **Key-leak risk (Verified):** the `HTTPError` message contains the full URL including the `apikey` value. Any traceback, log line or notebook output that shows the exception exposes the key. FMP's useful explanation is in the body, not in the exception — `raise_for_status()` alone hides it.
- Code a developer must maintain: base URL + path, param names (`symbol`, `apikey`), timeout, `raise_for_status()`, JSON decoding, reading FMP's `"Error Message"` body to distinguish bad key vs plan restriction, keeping the key out of logged URLs/exceptions, retries/rate limiting (none in the example). ~5 lines for the call itself.
- Notes:
  - Live API calls made for Approach A: 4 total. The first run accidentally executed on the global Python 3.11 kernel (requests 2.31.0) because `python -m jupyter nbconvert` resolves the `jupyter-nbconvert` executable from PATH, not the venv. Fixed by registering a venv kernel (`.venv/share/jupyter/kernels/fmp-demo`) and putting `.venv/Scripts` first on PATH; caches were deleted and re-fetched so the recorded evidence matches the documented versions. Responses were identical across both runs.
  - Real key not present in any file under notebooks/, outputs/, notes/, article/ (scanned programmatically). **Verified**
  - Plan-restriction behaviour not yet observed (profile returned 200 on this account).

## Approach B: fmpsdk

- Version tested: 20260824.0 (latest on PyPI), Python 3.12.10 in project venv. **Verified**
- Code: `notebooks/02_fmpsdk.ipynb`; cached `outputs/b_fmpsdk_profile_AAPL.json`, `outputs/b_fmpsdk_invalid_key.json`. Live API calls: 2.
- Maintainer / last release or commit: Dax Mickelson (github.com/daxm/fmpsdk). Release 20260824.0 on 2026-08-24; last commit 2026-08-29 (MCP-registry publishing for a separate `fmpsdk-mcp` package). Repo not archived. **Verified** (PyPI JSON + GitHub API, 2026-12-08)
  - **Full rewrite** (README, **Documented**): the maintainer says roughly half the old methods had gone defunct against FMP's current API, so the package was rebuilt from scratch on `stable/`. Versions ≤ 20250102.0 use the old pre-rewrite methods. Practical consequence: older tutorials and Stack Overflow answers for fmpsdk (module-level functions such as `fmpsdk.company_profile(apikey=..., symbol=...)`) do not match the current API. *Old function signature recalled from pre-rewrite versions; not re-tested.* **Unverified**
- Profile method → actual URL called: `client.company.profile(symbol="AAPL")` (also `client.profile(...)`) → `self._get("profile", {"symbol": ...})` → `GET https://financialmodelingprep.com/stable/profile?symbol=AAPL`. Seen in source **and** captured live via a `requests.Session` response hook. **Verified**
- Stable API support: `BASE_URL = "https://financialmodelingprep.com/stable/"` hard-coded; every method goes through `Client._request`. 238 public methods (README: "29 data groups, ~240 methods"). **Verified** (source + count). Only `profile` tested live.
- Auth method: `Client()` reads `FMP_API_KEY` from the environment, or `Client(api_key=...)`. Key is sent as an **`apikey` request header**, not a query parameter (source; header auth returned 200). **Verified**
  - Missing key fails fast locally, no API call: `FMPAuthenticationError: No API key provided. Pass api_key=... to Client() or set the FMP_API_KEY environment variable.` **Verified**
  - Key stored as public attribute `client.api_key`; not included in `repr(client)`. **Verified**
- Return type: annotated `list[ProfileResult]`, where `ProfileResult` is a `TypedDict` (static hint only). At runtime: plain `list` of `dict`, identical field set (36) and identical values to direct `requests`. No conversion or validation; `ipoDate` stays a string. **Verified**
  - Minor hint mismatch: TypedDict declares `marketCap: float`, runtime value is `int`. **Verified**, harmless.
- Invalid-key behaviour: raises `fmpsdk.FMPAuthenticationError` (subclass of `FMPError`), `.status_code == 401`, `.response_text` = FMP's JSON body. Message: `FMP API returned 401 for https://financialmodelingprep.com/stable/profile?symbol=AAPL: {"Error Message": "Invalid API KEY. ..."}`. **Key is not in the message** (header auth keeps it out of the URL), and FMP's explanation **is** included — both improvements over `raise_for_status()`. **Verified**
- Error mapping (source, **Verified** by inspection; only 401 observed live): 400 → `FMPValidationError`, 401/403 → `FMPAuthenticationError`, 402 → `FMPPlanLimitError`, 404 → `FMPNotFoundError`, 429 → `FMPRateLimitError`, 5xx → `FMPServerError`. 429/5xx and connection errors are retried with exponential backoff + jitter (default `max_retries=3`, ~1–2s, 2–3s, 4–5s); 4xx never retried. Timeouts default to 5s connect / 30s read.
  - That FMP signals plan restrictions with HTTP 402 is **Documented** (fmpsdk README/docstrings), not yet observed on this account.
- Dependencies added: `requests` only. **Verified** (`pip show`)
- Escape hatch for endpoints without a method: none public. `Client._get(path, params)` works but is private API. **Verified** (inspection)
- Docs vs implementation mismatches:
  - README example (`client.company.profile(symbol=...)`, `fmpsdk.Client()` reading `FMP_API_KEY`, typed exceptions) matches the installed code. **Verified**
  - README says "every method's own docstring says which FMP plan tier it needs". The `profile` docstring has no tier note (others such as Starter/Premium-gated methods do). Probably "no note = Free", but not stated. **Verified** (inspection)
  - Package metadata has no Project-URL / Home-page, so `pip show` doesn't link to the repo. **Verified**
- Relevant open issues: 0 open issues/PRs on GitHub (2026-12-08). **Verified**
- Notes:
  - README states every method was verified live against every tier, except 7 TipRanks methods (need a separate add-on). Tier claims are **Documented**, not checked here.
  - Net: thin layer over `requests` — same data, but handles base URL, auth header, timeouts, retries and typed errors.

## Approach C: fmp-data

- Version tested: 2.9.0 (latest on PyPI), Python 3.12.10 in project venv; httpx 0.29.0, pydantic 2.14.4, tenacity 9.2.1. **Verified**
- Code: `notebooks/03_fmp_data.ipynb`; cached `outputs/c_fmp_data_profile_AAPL.json` (raw body + key-stripped URL), `outputs/c_fmp_data_invalid_key.json`. Live API calls: 2.
- Maintainer / last release or commit: Mehdi Zare (github.com/MehdiZare/fmp-data). 2.9.0 released 2026-11-21 (commit "FMP changelog update for 2.9"); repo last pushed 2026-12-04; frequent releases (4 between Aug and Nov 2026). 1 open item: a Dependabot PR. Not archived. **Verified** (PyPI JSON + GitHub API, 2026-12-08)
- Profile method → actual URL called: `client.company.get_profile("AAPL")` → `self.client.request(PROFILE, symbol=...)`, where `PROFILE` is a declarative `Endpoint(path="profile", version=APIVersion.STABLE, mandatory_params=[symbol], response_model=CompanyProfile)` → `GET https://financialmodelingprep.com/stable/profile?symbol=AAPL&apikey=…`. Seen in source **and** captured live via an httpx response hook (stored with `apikey` stripped). **Verified**
- Stable API support: `PROFILE` declares `APIVersion.STABLE`; tested live for profile only. README claims "100% coverage of FMP stable endpoints" and "VCR cassette-backed integration tests with 100% endpoint contract validation". **Documented**, not checked.
- Auth method: key sent as the **`apikey` query parameter** (source comment in `base.py`: header dropped because a client-wide header would be forwarded on a cross-origin 302; cross-origin redirects are refused). **Verified** (source + live URL capture)
  - Env var: **`FMPDataClient()` does not read `FMP_API_KEY`**. With no argument it raises `ConfigError: Invalid client configuration: API key is required`. Env route is `FMPDataClient.from_env()` (raises `ConfigError: API key must be provided either explicitly or via FMP_API_KEY environment variable` if unset). Both fail locally, no API call. **Verified**
  - `from_env()` also reads `FMP_TIMEOUT`, `FMP_MAX_RETRIES`, `FMP_BASE_URL`, `FMP_DAILY_LIMIT` and others. **Verified** (source)
  - Key stored as Pydantic `SecretStr`; not in `repr(client)` or `repr(client.config)`. Masked in `model_dump`. **Verified**
  - Leak hardening in source (**Verified** by inspection): API keys redacted from error payloads; exceptions raised `from None` so httpx's URL-bearing exception isn't chained into tracebacks; cross-origin redirects rejected.
- Return type: **Pydantic v2 model** `fmp_data.company.models.CompanyProfile` (one object, not a list). **Verified**
  - Renames to snake_case, sometimes to a *different* name than FMP's docs: `marketCap→mkt_cap` (with a `market_cap` property alias), `averageVolume→vol_avg`, `change→changes`, `lastDividend→last_div`, plus 10 straightforward camel→snake renames. **Verified**
  - Converts types: `ipoDate` `'1980-12-12'` → `datetime(1980,12,12,0,0)`; `website` → `AnyHttpUrl`; `marketCap` int → float `5145125410000.0`. `cik` stays str `'0000320193'`. **Verified**
  - Declares 3 fields FMP doesn't send for AAPL (`exchange_short_name`, `dcf`, `dcf_diff`) → always `None` here. **Verified**
  - `extra="allow"`: unknown new FMP fields would be kept, not dropped. **Verified** (source)
  - `model_dump(by_alias=True)` does *not* round-trip to FMP's names: gives `volAvg`, `mktCap`, `lastDiv` (old v3-style names) rather than `averageVolume`, `marketCap`, `lastDividend`. **Verified**
  - Raw body seen on the wire: 36 fields, identical field set to direct `requests`. **Verified**
- Invalid-key behaviour: raises `fmp_data.exceptions.AuthenticationError` (→ `FMPAPIError` → `FMPError`), `.status_code == 401`, message `"Invalid API key or authentication failed"`, `.response` = FMP's parsed JSON body (`{"Error Message": "Invalid API KEY. …"}`). Key not in exception or recorded error. **Verified**
  - **Noisy logging (Verified):** even when the caller catches the exception, the library logs **three ERROR-level entries with full tracebacks** to stderr (`fmp_data.base`, `fmp_data`, and "Error in context manager"), plus INFO lines "Initializing API client" / "FMP Data client closed" on every client. In a notebook these appear as red stderr blocks. Configurable via `LoggingConfig`/`debug`, not tested.
- Error mapping (source, **Verified** by inspection; only 401 observed live): 400 → `ValidationError`, 401 → `AuthenticationError`, 429 → `RateLimitError` (with `retry_after`), 404 → empty list/dict for some endpoints else `FMPAPIError`, **402 (plan restriction) and 403 → generic `FMPAPIError`** with `status_code` — no dedicated plan-limit exception (unlike fmpsdk's `FMPPlanLimitError`).
- Rate-limit / retry features:
  - Retries via tenacity, `max_retries=3` default, exponential wait 4–10 s or server `Retry-After` on 429. **Verified** (source), not exercised live.
  - **Client-side quota:** `RateLimitConfig(daily_limit=250, …)` by default, in-memory per client instance (resets daily, not persisted across processes). Paid-plan users running long jobs in one process would need to raise `FMP_DAILY_LIMIT`. **Verified** (source); behaviour at the limit not exercised.
  - Opt-in response caching (memory/file/Redis) — **Documented** (README), not tested.
- Escape hatch for endpoints without a dedicated method: public `client.request(endpoint, **params)` accepts any `Endpoint` object, so a custom `Endpoint(path=..., response_model=...)` can be declared. **Verified** (public signature); not tested live.
- Dependencies added: `httpx`, `pydantic`, `tenacity` (+ their deps: anyio, httpcore, h11, pydantic-core, annotated-types, typing-inspection). Optional extras: `[cache-redis]`, `[langchain]`, `[mcp]`. **Verified** (`pip show` + README)
- Notes:
  - Also ships async client (`AsyncFMPDataClient`, `request_async`), LangChain tool binding and an `fmp-mcp` MCP server. **Documented** / entry point **Verified**; not tested.
  - README example (`FMPDataClient.from_env()`, `client.company.get_profile("AAPL")`, `profile.company_name`, `profile.mkt_cap`) matches installed code. **Verified**
  - Package size: 58,690 lines of Python in 130 files, vs fmpsdk's 10,427 lines in 65 files (same recursive `wc -l` count on both installed packages; includes docstrings, so indicative only). **Verified**
  - Net: the only approach that changes the data — typed, validated objects with parsed dates — at the cost of renamed fields, three extra dependencies and chattier logs.

## Account access

- Test: `notebooks/04_plan_restriction.ipynb` called `GET /stable/income-statement-ttm?symbol=AAPL&limit=1`, which fmpsdk's docstring marks "Requires an FMP Ultimate-tier plan — 402s on free, Starter, and Premium (confirmed working on Ultimate 2026-08-24)". One call per package (2 calls). Cached: `outputs/d_plan_fmpsdk.json`, `outputs/d_plan_fmp_data.json`.
- Result: **both returned data**, no error. fmpsdk → 1 row (plain dict: `date, symbol, reportedCurrency, cik, filingDate, …`); fmp-data → 1 `IncomeStatement` model. **Verified**
- Plan on this key: **most likely Ultimate** (or at least has access to an endpoint fmpsdk documents as Ultimate-only). Inferred from the above; FMP doesn't expose the plan name via the API and the account dashboard wasn't checked. **Unverified** (inference)
- Endpoints that failed due to plan restrictions: **none observed.** On this key a real 402 probably cannot be produced, so:
  - FMP returning **HTTP 402** for plan restrictions stays **Documented** (fmpsdk README + docstrings), not observed.
  - fmpsdk → `FMPPlanLimitError` and fmp-data → generic `FMPAPIError` on 402: **Verified by source inspection only**, not live.
- Consequences for the article:
  - **Nothing can be called "free" from this key.** Every successful call here only proves the endpoint works on (probably) Ultimate. Whether `/stable/profile` is available on the free plan is **Unverified** on this account (FMP's own docs/pricing page would be the source; cite as Documented if used).
  - Plan-gating guidance should be phrased as "FMP returns 402 for requests outside your plan (per fmpsdk's docs); here's how each approach surfaces it", not as a tested result.
  - Fair-test note: an Ultimate key cannot exercise per-tier behaviour; a free-tier key would be needed to verify gating. Flagged as an open uncertainty.
- Total live API calls so far: 10 (A: 4, B: 2, C: 2, plan test: 2).

### FMP pricing page (https://site.financialmodelingprep.com/pricing-plans, read 2026-12-09) — all **Documented**

- Plans: Basic $0/month; Starter $29/month ($19 billed yearly); Premium $69 ($49 yearly); Ultimate $139 ($99 yearly). Personal-use prices shown; commercial use is a separate tab.
- Basic: "Ideal for testing our endpoints and exploring our data"; **250 calls/day**; lists "Profile and Reference Data" and "150+ Endpoints"; 5 years history; no real-time data. Feature table: Company Information — Basic "Limited Coverage", Ultimate "Full Coverage".
- Call limits: Starter 300/min, Premium 750/min, Ultimate 3,000/min. Bandwidth caps (trailing 30 days): Free 500MB, Starter 20GB, Premium 50GB, Ultimate 150GB.
- Ultimate-only per the table: Earnings Call Transcripts, Form 13F, ESG, Bulk delivery; Financial Statements "Full Coverage" only on Ultimate (Limited on lower tiers) — consistent with fmpsdk's docstring that `income-statement-ttm` is Ultimate-only and with this key's access to it.
- The page does **not** mention HTTP status codes; nothing on 402.
- Cross-check: fmp-data's default client-side `daily_limit=250` equals the Basic plan's 250 calls/day, i.e. the default suits free accounts and must be raised (`FMP_DAILY_LIMIT`) on paid plans. **Verified** (source value) + **Documented** (pricing).
- Article wording allowed: "FMP's pricing page lists profile and reference data on its free Basic plan (250 calls/day)", cited as documented.

### Free (Basic) key test — `notebooks/05_free_tier.ipynb`, 2026-12-09

Second key from a free Basic account, created for this test only (deleted afterwards), stored in `.env` as `FMP_API_KEY_FREE`. 4 live calls; cached `outputs/e_free_*.json` with any key value replaced by `<redacted>`. Neither key appears in any project file (scanned). **Verified**

- **`/stable/profile?symbol=AAPL` works on the free plan:** HTTP 200, 36 fields, same field set and values as the Ultimate-key response. → The shared example can be described as working on a free account. **Verified**
- **Real plan restriction observed:** `/stable/income-statement-ttm?symbol=AAPL&limit=1` → **HTTP 402**, header `Content-Type: application/json; charset=utf-8`, but the body is **plain text, not JSON**: "Restricted Endpoint: This endpoint is not available under your current subscription please visit our subscription page to upgrade your plan at https://financialmodelingprep.com/". **Verified**
  - Consequence: `response.json()` raises on a 402; error handling that assumes JSON bodies breaks here. Use `response.text`. **Verified**
- What each approach surfaced (**Verified**):
  - `requests`: `HTTPError: 402 Client Error: Payment Required for url: …&apikey=<key>` — key in the message again (redacted before saving).
  - fmpsdk: `FMPPlanLimitError`, `.status_code` 402, message is fmpsdk's own text ("Your current FMP plan doesn't include this request. See FMP's pricing plans to upgrade: …pricing-plans"); FMP's body in `.response_text`; key not in message.
  - fmp-data: generic `FMPAPIError` (not a subclass specific to plan limits), `.status_code` 402, message `HTTP 402 error occurred: {'raw_content': 'Restricted Endpoint: …'}`, body in `.response`; key not in message.
- fmp-data logging: setting `logging.getLogger('fmp_data').setLevel(logging.CRITICAL)` **before** creating the client did not suppress the three ERROR tracebacks, because the library's logger setup calls `self._logger.setLevel(logging.INFO)` when the client initialises (`fmp_data/logger.py:406`). **Verified** (observed + source). The intended route is `ClientConfig(logging=LoggingConfig(...))` — **Documented**, not tested.
- Supersedes earlier statements: FMP using HTTP 402 for plan restrictions, fmpsdk → `FMPPlanLimitError`, fmp-data → generic `FMPAPIError` are now **Verified live**, no longer Documented/source-only. "Is `/stable/profile` free?" is now **Verified (works on a Basic key)**.
- Total live API calls: 14 (A: 4, B: 2, C: 2, Ultimate plan test: 2, free-tier test: 4).

### Revision checks — 2026-12-09 (reviewer checklist)

- `requests.Response.raise_for_status()` raises `HTTPError(http_error_msg, response=self)` (`requests/models.py:1167`). The message is built from status, reason and URL; FMP's body is **not** in the message but stays reachable on `e.response` (`e.response.text`). **Verified** (source)
- fmpsdk release history (PyPI JSON): 20250102.0 on 2025-01-02, then 20260824.0 on 2026-08-24, a gap of ~19.7 months. **Verified**
- fmpsdk 20260824.0: 238 unique public endpoint method names across 29 groups (some names appear in several groups, e.g. `quote`; 237 also mirrored at top level). Recounted on the installed version. **Verified**. 238 methods is not evidence of complete Stable coverage; no public method takes an arbitrary path. **Verified** (inspection)
- fmpsdk retries: 429, any 5xx, and connection errors/timeouts; exponential backoff `2**attempt` s + up to 1 s jitter; `Client(max_retries=3)` configurable; 400/401/402/404 never retried. **Verified** (source `client.py`)
- fmp-data retries: tenacity, `stop_after_attempt(max_retries)` (default 3 attempts, `FMP_MAX_RETRIES`), on timeouts/network errors, 429 (`RateLimitError`, honours `retry_after`) and 5xx; wait exponential 4–10 s. **Verified** (source `base.py`)
- fmp-data 250/day: `RateLimitConfig.daily_limit=250` default (`FMP_DAILY_LIMIT`), an in-memory counter per client instance. It is not linked to the FMP account's plan. When reached, `_handle_rate_limit` sleeps until the next midnight, raising `RateLimitError` only after `max_rate_limit_retries`. **Verified** (source), not exercised live.
- fmp-data `client.request(endpoint)`: takes an `Endpoint` you declare, including a `response_model`; the response is validated into that model. So a custom endpoint means writing a model too. **Verified** (source), not tested live.
- fmp-data README still claims "100% coverage of FMP stable endpoints" in the 2.9.0 metadata. **Documented**
- Direct dependencies from `importlib.metadata.requires`: fmpsdk → `requests`; fmp-data → `httpx`, `pydantic`, `tenacity` (others are optional extras). **Verified**
- **fmp-data logging fix, tested live** (invalid-key calls only, no quota; reproducible in `notebooks/06_fmp_data_logging.ipynb`, each case in a fresh process; cached `outputs/f_fmp_data_logging_*.json`): default config → 3 ERROR lines with 3 tracebacks + INFO lines on stderr; `ClientConfig(api_key=..., logging=LoggingConfig(level="CRITICAL", handlers={}))` → nothing on stderr, `AuthenticationError` (401) still raised. **Verified**. Trade-off: CRITICAL also hides the package's rate-limit warnings.
- Total live API calls: 18 (14 earlier + 4 invalid-key logging tests: 2 ad hoc, 2 in notebook 06).

### Second review — 2026-12-09

- Retry counting differs. fmpsdk: `attempt` starts at 0 and retries while `attempt < max_retries`, so `max_retries=3` means 3 retries, up to 4 requests (`client.py` ~L233–258). fmp-data: `stop_after_attempt(max_retries)`, so 3 attempts in total. **Verified** (source)
- fmp-data daily counter resets when `datetime.now().date()` changes, i.e. at the machine's local midnight (naive local time, not UTC, not rolling). When exhausted, `get_wait_time()` returns the seconds until the next local midnight and the client sleeps (`rate_limit.py`, `base.py`). **Verified** (source), not exercised live.
- FMP's own limits: the FAQ describes usage and bandwidth limits as rolling 30-day windows that update daily (https://site.financialmodelingprep.com/faqs, read 2026-12-09). The pages checked don't state the Basic plan's daily reset time, so the article doesn't give one. **Documented** (FAQ); daily reset time **Unverified**.
- fmp-data release history (PyPI JSON): 2.5.0 (2026-08-07), 2.6.0 (08-10), 2.7.0 (08-19), 2.7.1 (08-20), 2.8.0 (09-13), 2.9.0 (11-21): six releases Aug–Nov 2026. **Verified**
- fmpsdk's 238 methods kept (counted on the installed version above); PyPI's "approximately 240" is a rounded description. **Verified**
- Article checked against `outputs/` (401 messages, 402 exception types, profile fields): consistent. Draft at 1,797 words excluding code.

## Technical summary

- **Which approaches worked:** All three retrieved the AAPL profile from `/stable/profile` with identical underlying data (36 fields, same values). Direct `requests` and fmpsdk return FMP's JSON unchanged (`list[dict]`); fmp-data returns a validated Pydantic object. No package bugs or compatibility failures found for the shared task.
- **Versions tested:** Python 3.12.10; requests 2.34.2; python-dotenv 1.2.4; fmpsdk 20260824.0; fmp-data 2.9.0 (httpx 0.29.0, pydantic 2.14.4, tenacity 9.2.1). Full freeze in `outputs/pip-freeze.txt`.
- **Limitations found:**
  - Direct `requests`: the key leaks into `raise_for_status()` exception messages via the URL; FMP's explanatory error text sits in the body and is easy to miss; no retries.
  - fmpsdk: no public way to call an endpoint without a dedicated method; the August 2026 rewrite means pre-2026 tutorials no longer apply; small docs gaps (no tier note on `profile`; `marketCap` hint says float).
  - fmp-data: `FMPDataClient()` ignores `FMP_API_KEY` (need `from_env()`); attribute names differ from FMP's docs and `by_alias` dumps don't restore them; three ERROR tracebacks logged even when the error is caught; no dedicated plan-limit exception; client-side 250 calls/day default; three extra dependencies.
- **Claims supported by testing (Verified live):** endpoint mapping to `/stable/profile` for both packages; auth placement (query param for requests and fmp-data, header for fmpsdk); env-var loading behaviour; return types and field mapping; invalid-key exception types, status codes, messages and whether the key appears; fmp-data's log noise; access to an Ultimate-documented endpoint on the main key; on a free Basic key, `/stable/profile` works and `income-statement-ttm` returns HTTP 402 (plain-text body), surfaced as `HTTPError` / `FMPPlanLimitError` / `FMPAPIError`.
- **Verified by source inspection only (not exercised):** retry/backoff policies; 404/429/5xx exception mapping in both packages; fmp-data's daily cap, redaction and redirect handling, and custom-`Endpoint` escape hatch.
- **Documented only:** fmpsdk's per-tier verification; FMP pricing tiers and limits (pricing page, 2026-12-09); fmp-data's "100% stable coverage", caching, async, LangChain and MCP features.
- **Unresolved uncertainties:**
  - The main key's plan (inferred Ultimate; free-tier behaviour now tested with a separate Basic key).
  - fmp-data's behaviour when the 250/day cap is reached (source: sleeps until local midnight; not exercised). Logging noise: `LoggingConfig(level='CRITICAL', handlers={})` silences it — now Verified (notebook 06).
  - Endpoint coverage beyond profile and income-statement-ttm for either package.
  - The pre-rewrite fmpsdk function names (`fmpsdk.company_profile(apikey=…, symbol=…)`) are recalled, not re-tested.
- **API usage:** 14 live calls in total (10 on the main key, 4 on a free Basic key); every response cached in `outputs/`; real key absent from all notebooks, outputs and notes (checked by script after each notebook).
