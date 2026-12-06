# Changelog

## 0.6.2 (2026-12-06)

### Fixed

- Every tool's error message reaches the client again. Since the port to
  mcp 2 (0.4.1), an exception that is not a `ToolError` reaches the client as
  a bare "Error executing tool <name>", and `WebperfError` was not one.
  `WebperfError` now subclasses `ToolError`.
- An optional setting left empty in Claude Desktop arrives as the literal
  `${user_config...}` placeholder. Such values now count as unset for every
  `WEBPERF_*` variable. Before, the placeholder was used as the campaign
  convention's file name, relative to whatever folder the server started in.

### Changed

- The campaign tools (`get_campaign_convention`, `build_campaign_url`,
  `check_campaign_urls`, `save_campaign_convention`, `add_campaign_value`)
  return `ok: false` with a `code`, `errors` and, where there is one, a
  `next_step` instead of raising. Unexpected exceptions are logged with their
  traceback to stderr and returned as `INTERNAL_ERROR`. Successful results
  carry `ok: true`.
- Without an API key and without `WEBPERF_CAMPAIGN_CONVENTION`, the convention
  is read from and saved to `campaign_convention.json` in the user's config
  folder. `get_campaign_convention` reports which file it used in `path` and
  `path_from`.
- `WEBPERF_CAMPAIGN_CONVENTION` must be an absolute path; `~` is expanded.

## 0.6.1 (2026-11-10)

### Added

- Update check. At startup the server asks `api.webperf.se/info` (without the
  key, never GitHub) for the latest release. If this install is older, the
  first successful tool result of the session gets a one-line note with the
  download link, so the assistant can tell the user once. Nothing is installed
  automatically. Off with **Tell me about new versions** in the extension
  settings or `WEBPERF_UPDATE_CHECK=false`. Needs api.webperf.se 1.4.1; with an
  older API the check stays silent.
- `check_api_key` reports `server_version`, `latest_version`,
  `update_available` and `update_check_enabled`.

### Fixed

- The server announced an empty version to MCP clients, so an assistant
  could not tell which release it was talking to. It now sends its version.
- The `uvx` examples in the README installed 0.4.1.

## 0.6.0 (2026-11-10)

### Added

- `get_audit_overview(site_id, audit_id=None)`: the whole audit in one file of
  a few tens of KB, whatever the page count. Scores per category, the most
  important issues with WCAG references and fixes, privacy findings and CrUX,
  each with a link into the HTML report. Defaults to the newest audit that has
  an overview. Needs api.webperf.se 1.4.0 and an audit run since November 2026.
- `list_audits` reports `has_overview` per audit.

### Changed

- `get_audit_file` no longer returns files larger than 200,000 characters of
  JSON by default, since the category summaries of a big audit reach several
  MB and overflow the model's context. It returns the size and top-level keys
  with a pointer to `get_audit_overview`; `allow_large=true` returns the whole
  file. The limit is set with `WEBPERF_AUDIT_FILE_MAX_CHARS`.
- `get_audit_file` also accepts `agent_summary.json`.

### Fixed

- `list_audits` returned full `/audit_file/` URLs in `files` since the API
  started returning `result_files` as a list. It now returns file names, as
  documented.

## 0.5.1 (2026-10-16)

### Added

- Campaign tagging against the organisation's naming convention:
  `get_campaign_convention`, `build_campaign_url` and `check_campaign_urls`,
  plus the `setup_campaign_convention` prompt. The tagged URL is built in
  code, so values outside the convention are refused instead of drifting.
  Values are lowercase ASCII; aliases map known misspellings; every rewrite is
  reported. Warns when GA4 would put the medium in Unassigned and when a link
  points to the site it is placed on. With an API key the convention lives in
  Webperf Cloud per site (needs api.webperf.se 1.3.0); without one, in the
  local file named by `WEBPERF_CAMPAIGN_CONVENTION`.
- `save_campaign_convention` and `add_campaign_value`, opt-in with
  `WEBPERF_ALLOW_CONVENTION_EDITS=true` ("Allow editing the campaign
  convention"). Saves in Webperf Cloud carry the revision they were based on,
  so a colleague's change is never overwritten silently.
- `check_api_key` reports `convention_edits_enabled`.

## 0.5.0 (2026-10-14)

### Added

- `order_private_test(site_id, urls, confirm_large_order=False)`: run the
  whole suite on individual pages of your own site, 15 credits per page.
  Same opt-in as `order_retest` (`WEBPERF_ALLOW_ORDERING=true`) and the same
  write annotations. Before calling the API it checks that the pages are on
  the site's domain, caps at 10 pages, skips pages ordered in the last 24
  hours without charging, refuses orders beyond the remaining credits, and
  stops at more than 5 new pages until the user has confirmed the cost
  (`confirm_large_order=true`).
- `get_private_raw_check_data(site_id, private_test_id, type_of_test)`: raw
  machine data for one test type of a private test. Needs api.webperf.se
  1.2.1 or later.
- `get_private_test_result` reports progress: `tests_done`, `tests_expected`,
  `pending_types` and `complete`, so a client can tell a finished page from
  one still being tested.

## 0.4.1 (2026-10-13)

The v0.4.0 tag never produced a bundle: a dependency bump to `mcp>=1.10,<3`
let a fresh install pick mcp 2, where the `FastMCP` import no longer exists,
so the release workflow failed. 0.4.1 is 0.4.0 plus the port below.

### Changed

- Ported to mcp 2 (`MCPServer`, formerly `FastMCP`) and now requires
  `mcp>=2,<3`. No change in behaviour or tool surface; the wire protocol is
  the same, so existing clients are unaffected.

### Added

- `order_retest(site_id, test_numbers)`: queue new tests for one of your own
  sites, 1 credit per test. **Opt-in**: the tool exists only when
  `WEBPERF_ALLOW_ORDERING=true` (the "Allow ordering tests" setting in Claude
  Desktop). It is annotated as a non-idempotent write so clients ask before
  each call, requires an explicit list of tests, refuses tests that are not
  retestable and orders that exceed the remaining credits before calling the
  API, and reports what was queued, what was already queued and the queue ids.
- `get_retest_status`: queue position and state (queued, running, done,
  failed) for a site's ordered retests (`GET /0.1/retest/`, optionally one
  queue id). Needs api.webperf.se 1.2.0 or later.
- `list_test_types` now includes `retestable` and `public_sector_only`.
- `check_api_key` reports `ordering_enabled`.

### Changed

- The server is read-only **by default** rather than unconditionally. With
  ordering off nothing changes; the instructions still say nothing here can
  start a test.

## 0.3.0 (2026-10-12)

### Added

- `get_crux`: Chrome UX Report field data per week (`/0.1/crux/{id}`) or
  per day (`/0.1/crux_daily/{id}`, active Webperf Cloud only). Defaults to
  LCP, CLS and INP, and to phone (weekly) or all devices (daily), so a
  plain call stays small.
  Needs api.webperf.se 1.1.0 or later.

## 0.2.0 (2026-09-19)

### Fixed

- Fresh installs crashed on import since mcp 2.0 (2026-07-28) renamed
  `FastMCP`. The dependency is now pinned to mcp 1.x and a `uv.lock` is
  committed and shipped inside the bundle, which `uv run --frozen` honours.
- Report text (`check_report*`) reached the model HTML-escaped. All report
  fields are now unescaped, not only the raw audit data.
- A rejected key on the site-list endpoint surfaced as a raw "API error 400".
  It is now the same friendly rejection as a 401.
- The 429 message claimed a fixed 200 requests/hour. It now reports the
  endpoint's actual limit and Retry-After from the response headers.
- `__init__.__version__` had drifted from `pyproject.toml` and
  `manifest.json`. The package version is now the single source, and CI
  checks the manifest and release tag against it.
- No `LICENSE` file despite the MIT claim.
- The response cache never evicted anything, so a long-lived stdio process
  grew for as long as it ran — raw audit responses included. Lapsed entries
  are now dropped and the cache is capped at 128 entries.
- A malformed `WEBPERF_HTTP_TIMEOUT` or `WEBPERF_CACHE_TTL` killed the server
  at import with a `ValueError`. Both now warn on stderr and fall back to the
  default, the way an invalid `WEBPERF_API_BASE` already did.
- `get_latest_results` presented a truncated list as if it were complete.
  `/0.1/stats/{id}` caps at 30 rows server-side and does not paginate, so the
  response now carries `truncated` and says so in its `note`.

### Added

- Open-data tools that work without a key: `list_public_sector_ratings`,
  `search_public_sites`, `get_public_site`, `get_public_stats`. The API key
  is now optional in the extension settings.
- `check_api_key`: one cheap request that says whether the configured key
  works, what account it belongs to and how many sites it reaches, with a
  plain-language next step. Never includes the key.
- Keyed tools for the rest of the read-only API: `get_site_details`,
  `get_quota`, `list_categories`, `list_private_tests`,
  `get_private_test_result`, `list_audits`, `get_audit_file`.
- Server instructions and `readOnlyHint` annotations on every tool.
- A `User-Agent` header so API logs can tell MCP traffic apart.
- In-process 60 s response cache (`WEBPERF_CACHE_TTL`), so a follow-up
  question does not hit the API and its rate limit twice.
- `WEBPERF_API_BASE` must be https (localhost excepted); non-Webperf hosts
  are flagged on stderr.
- Uses the API's `type_of_test` and `include_raw_data` parameters so
  `get_latest_results` no longer downloads every test's raw data, and still
  filters client-side on API versions without them.
- `list_my_sites` shows title and website when the API provides them.
- Tests (unit with a mocked API, plus a stdio boot test), CI on push, PR and
  a weekly schedule, a tag-driven release workflow that packs and attaches
  the `.mcpb`, and Dependabot.
- `SECURITY.md`, and a README section on treating report text as untrusted
  input: reports quote the websites Webperf tested, and this server
  deliberately unescapes them.

### Security

- Workflows now pin every GitHub Action to a commit SHA and the `.mcpb`
  bundler to `@anthropic-ai/mcpb@2.1.2`, so a released bundle can't be packed
  by an unreviewed upstream version. CI is explicitly `contents: read`.

## 0.1.1 (2026-07-16)

- Stop dumping raw `json_check_data` by default; add `get_raw_check_data`.

## 0.1.0 (2026-07-15)

- First release: `list_my_sites`, `get_latest_results`, `get_test_history`,
  `list_test_types`, Claude Desktop `.mcpb` bundle.
