# FMP in Python: requests vs fmpsdk vs fmp-data

Supporting code for the article *FMP in Python: Should You Use an SDK, a Wrapper, or Direct API Calls?* <!-- TODO: link to the published article -->

One task, three approaches: fetch Apple's company profile from Financial Modeling Prep's `GET /stable/profile` with

- plain [`requests`](https://pypi.org/project/requests/)
- [`fmpsdk`](https://github.com/daxm/fmpsdk)
- [`fmp-data`](https://github.com/MehdiZare/fmp-data)

plus an invalid-key case and a plan-restricted request, so you can see what each approach does when something goes wrong.

## Results in brief

- All three return the same 36-field AAPL profile. `requests` and fmpsdk return FMP's JSON unchanged; fmp-data returns a Pydantic model with renamed fields and parsed types.
- fmpsdk sends the key as a header; `requests` (as usually written) and fmp-data send it in the URL. A plain `raise_for_status()` puts the key in the exception message; neither package does.
- An invalid key gives HTTP 401 on all three. A plan-restricted endpoint gives HTTP 402 with a plain-text body: `requests` raises `HTTPError`, fmpsdk `FMPPlanLimitError`, fmp-data a generic `FMPAPIError`.
- The profile request works on FMP's free Basic plan.
- fmp-data logs three ERROR tracebacks on a caught 401; `ClientConfig(logging=LoggingConfig(level="CRITICAL", handlers={}))` silences them.

Full evidence, with every claim labelled Verified, Documented or Unverified: [`notes/findings.md`](notes/findings.md). Summary table: [`notes/comparison-table.md`](notes/comparison-table.md).

## Tested versions

Python 3.12.10 on Windows 11, December 2026: requests 2.34.2, fmpsdk 20260824.0, fmp-data 2.9.0 (httpx 0.29.0, pydantic 2.14.4, tenacity 9.2.1). Full environment: [`outputs/pip-freeze.txt`](outputs/pip-freeze.txt).

## Run it

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env   # then put your FMP key in .env
jupyter lab
```

Get a key by [creating an FMP account](https://site.financialmodelingprep.com/register). The key is read from `.env` with `python-dotenv` and never printed. `.env` is gitignored.

On macOS/Linux, use `python3.12 -m venv .venv` and `source .venv/bin/activate`.

## Notebooks

| Notebook | What it tests | Live API calls on first run |
| --- | --- | --- |
| [`01_direct_requests`](notebooks/01_direct_requests.ipynb) | Baseline with `requests`; invalid key | 2 |
| [`02_fmpsdk`](notebooks/02_fmpsdk.ipynb) | fmpsdk: source mapping, profile call, missing and invalid key | 2 |
| [`03_fmp_data`](notebooks/03_fmp_data.ipynb) | fmp-data: source mapping, model fields, missing and invalid key | 2 |
| [`04_plan_restriction`](notebooks/04_plan_restriction.ipynb) | An Ultimate-only endpoint on the main key (it returned data) | 2 |
| [`05_free_tier`](notebooks/05_free_tier.ipynb) | Profile on a free Basic key; real HTTP 402 through all three approaches. Needs `FMP_API_KEY_FREE` | 4 |
| [`06_fmp_data_logging`](notebooks/06_fmp_data_logging.ipynb) | Whether fmp-data's `LoggingConfig` silences its error tracebacks (uses a fake key, no quota) | 2 |

Each notebook caches its responses in `outputs/` and reuses them on later runs, so re-running makes no further calls. The committed notebooks include the outputs from our run; the cached JSON files are not committed, because redistributing raw FMP data requires a licence from FMP.

Notebook 05 needs a key from a free Basic account; skip it if you only have one key.

## Further reading

- [How to Make FMP API Calls with Python](https://site.financialmodelingprep.com/how-to/how-to-call-the-financial-modeling-prep-api-with-python)
- [How to Keep Your FMP API Key Private](https://site.financialmodelingprep.com/insights/platform/how-to-keep-your-fmp-api-key-private-in-spreadsheets-notebooks-and)
- [FMP Company Profile API](https://site.financialmodelingprep.com/developer/docs/stable/profile-symbol)
