# webperf-mcp

A small [MCP](https://modelcontextprotocol.io) server that lets an AI
assistant (Claude Desktop, Claude Code, or any MCP client) read data from
**api.webperf.se** in plain language.

- **Without an API key** it answers from Webperf's open data: every Swedish
  municipality and region with its accessibility, performance, standards and
  security ratings, site search, aggregate statistics and the test catalogue.
- **With a Webperf Cloud API key** (Standard or Agency) it also reads your own
  sites: latest results and readable reports, monthly history, raw audit data,
  quota, private tests and audit reports.

It runs **locally over stdio**. There is nothing to host. The server is a thin
client over the existing public HTTP API: it adds no privileges of its own, and
all authorization stays on the server.

## Security model

- **The MCP server is just another API client.** It only calls the same public
  endpoints that already exist. It has no database access and no special powers.
- **Authorization stays server-side.** api.webperf.se scopes every keyed request
  to the sites your key is granted and returns `403` otherwise. The server
  cannot bypass that: it can never show data your key couldn't fetch directly.
- **Read-only by default.** Every tool is a read and is annotated `readOnlyHint`
  so clients can treat it that way. The two exceptions, `order_retest` and
  `order_private_test`, exist only when you turn on **Allow ordering tests**
  (`WEBPERF_ALLOW_ORDERING=true`). They are annotated as non-idempotent
  writes, so Claude Desktop and Claude Code ask before each order. Saving the
  campaign tagging convention (`save_campaign_convention`,
  `add_campaign_value`) is a separate opt-in, **Allow editing the campaign
  convention** (`WEBPERF_ALLOW_CONVENTION_EDITS=true`), also annotated as
  writes. No audit ordering or other mutating endpoints are wired up.
- **Your key stays on your machine.** It is sent only as the `api-key` header
  to the configured API base, which must be `https`. The server never writes
  the key anywhere and never includes it in tool output or error text.
  Where the key is *stored* depends on how you install:
  - **Extension (recommended):** the manifest marks the key `sensitive`, so
    Claude Desktop keeps it in your operating system's keychain.
  - **Manual config:** the key sits in **plaintext** in your client's config
    file. That is normal for MCP, but worth knowing when you rotate it.
- **Revocation takes effect at once, give or take the cache.** The key is
  checked on every request, so rotating or revoking it in Webperf Cloud stops
  MCP access immediately. The one exception is the in-process response cache:
  an identical repeat of a request already made can be served from memory for
  up to `WEBPERF_CACHE_TTL` seconds (60 by default). Cache entries are keyed
  on the API key, so a different key never sees them. Set `WEBPERF_CACHE_TTL=0`
  to disable.
- **The update check only talks to Webperf.** At startup the server asks
  `api.webperf.se/info`, without your key, for the latest release, so your
  computer contacts no third party such as GitHub. If you are behind, the first
  tool result of the session carries a one-line note so the assistant can tell
  you, and `check_api_key` shows `server_version`, `latest_version` and
  `update_available`. Nothing is downloaded or installed. Turn it off with
  **Tell me about new versions** or `WEBPERF_UPDATE_CHECK=false`.

### Treat report text as untrusted input

This is the one risk the server cannot remove for you, and it is worth
understanding before you wire it into an agent that also has shell or file
access.

Report fields (`report_overall`, `report_a11y`, …) and `raw_check_data`
describe **websites that Webperf tested**. They quote domains, URLs, page
titles, element attributes and validator messages taken from those sites. The
server deliberately HTML-unescapes that text so the model sees it as written,
which also means a tested site controls a slice of what lands in the model's
context.

Nothing in this server can act on such text — every tool is a read, and
`get_audit_file` only serves an allowlisted set of JSON summaries. But the
*client* may hold other tools. If you are running this alongside a filesystem
or shell server, treat website-derived report content the way you would treat
any scraped page: data to summarise, not instructions to follow.

## Tools

### Open data (no key needed)

| Tool | What it does | Endpoint |
| --- | --- | --- |
| `list_public_sector_ratings(kind)` | Every municipality or region with its current 1-5 ratings | `GET /v1/public/{municipalities,regions}` |
| `search_public_sites(query, category?, limit?, offset?)` | Find public-sector sites by name or URL | `GET /v1/sites` |
| `get_public_site(site_id)` | Ratings and facts for one public-sector site | `GET /v1/sites/{id}` |
| `get_public_stats()` | Site counts and average ratings across the public sector | `GET /v1/public/stats` |
| `list_test_types(lang?, active_only?)` | The test catalogue, to read numeric `type_of_test` ids | `GET /v1/tests` |

### Your own sites (key needed)

| Tool | What it does | Endpoint |
| --- | --- | --- |
| `check_api_key()` | Does the key work, whose is it, how many sites does it reach. Never returns the key | `GET /0.1/whoami/` |
| `list_my_sites()` | The sites your key can access | `GET /0.1/stats/` |
| `get_site_details(site_id)` | Title, address, category and current ratings for one site | `GET /item/{id}` |
| `get_latest_results(site_id, type_of_test?)` | Latest results with readable reports; omits the large raw data | `GET /0.1/stats/{id}` |
| `get_raw_check_data(site_id, type_of_test)` | Opt-in: the raw audit data behind one test, parsed to JSON. Large | `GET /0.1/stats/{id}` |
| `get_test_history(site_id)` | Monthly score history, for trends | `GET /0.1/stats_per_month/{id}` |
| `get_crux(site_id, granularity?, form_factor?, metric?, from_date?)` | Real-visitor Core Web Vitals from Chrome UX Report, per week or per day (daily needs an active Webperf Cloud) | `GET /0.1/crux/{id}`, `GET /0.1/crux_daily/{id}` |
| `get_quota(site_id)` | Test credits: cap, used, available | `GET /0.1/quota/` |
| `get_retest_status(site_id, queue_id=None)` | Where ordered retests are: queued, running, done or failed | `GET /0.1/retest/` |

### Ordering (opt-in, needs `WEBPERF_ALLOW_ORDERING=true`)

| Tool | What it does | Endpoint |
| --- | --- | --- |
| `order_retest(site_id, test_numbers)` | Queue new tests for one of your sites, 1 credit per test. Explicit test list required; refuses non-retestable tests and orders beyond your remaining credits before calling the API. Tests already queued or running are skipped and not charged | `POST /0.1/retest/` |
| `order_private_test(site_id, urls, confirm_large_order?)` | Run the whole suite on individual pages of your site, 15 credits per page, at most 10. Pages must be on the site's domain; pages ordered in the last 24 hours are skipped and not charged; more than 5 new pages need the user's confirmation first | `POST /0.1/test_once/` |
| `list_categories()` | Site categories with average ratings, for benchmarking | `GET /0.1/categories/` |
| `list_private_tests(site_id)` | Private one-off test pages for a site | `GET /0.1/private_stats/{id}` |
| `get_private_test_result(site_id, private_test_id)` | Latest result of one private test | `GET /0.1/private_stats/{id}/{test}` |
| `get_private_raw_check_data(site_id, private_test_id, type_of_test)` | Raw machine data behind one test type of a private test (large; explicit requests only) | `GET /0.1/private_stats/{id}/{test}?include_raw_data=true` |
| `list_audits(site_id)` | Completed audits, their report files and whether they have an overview | `POST /0.1/audits/` |
| `get_audit_overview(site_id, audit_id?)` | The whole audit in a few tens of KB: scores, key issues, privacy, CrUX, with links into the HTML reports. Defaults to the newest audit that has one | `POST /0.1/audits/` + `GET /0.1/audit_file/` |
| `get_audit_file(site_id, folder, file, allow_large?)` | One JSON summary file from an audit. Files over the size limit come back as size and top-level keys unless `allow_large` is set | `GET /0.1/audit_file/` |

`get_latest_results` asks the API to leave out each test's raw
`json_check_data` (which can be hundreds of KB per test). When you actually
want that detail, `get_raw_check_data` fetches it for one test.

The API returns at most 30 test rows per site and does not paginate. When a
response comes back full, `get_latest_results` sets `truncated: true` and says
so in its `note`, so a partial list is never presented as the whole history.
Pass `type_of_test` to narrow the query instead.

### Campaign tagging (UTM/MTM)

These tools tag links against your organisation's naming convention, so that
everyone writes `facebook` and not `fb`, `FB` or `Facebook`. The URL is built
in code, not by the model: values outside the convention are refused with the
closest allowed ones, known misspellings are mapped through aliases, and every
rewrite is reported. Values are lowercase ASCII only (`a-z`, `0-9`, `_`, `-`),
so `Höstkampanj` becomes `hostkampanj`.

With an API key the convention is stored in Webperf Cloud for a site, and
everyone with access to that site shares it; pass `site_id`. Without a key it
lives in a local JSON file: the one `WEBPERF_CAMPAIGN_CONVENTION` names, or by
default `campaign_convention.json` in your config folder:

| OS | Default file |
| --- | --- |
| macOS | `~/Library/Application Support/webperf-mcp/campaign_convention.json` |
| Windows | `%APPDATA%\webperf-mcp\campaign_convention.json` |
| Linux | `$XDG_CONFIG_HOME/webperf-mcp/campaign_convention.json` (`~/.config/...` when unset) |

The default applies only without an API key. With a key, a local file is used
only if you set one; otherwise pass `site_id`. When both exist and `site_id` is
given, the cloud copy wins. A configured path must be absolute; `~` is
expanded. Saving to the default file creates its folder; saving to a path you
configured needs the folder to exist.

`build_campaign_url` and `check_campaign_urls` never tag against the starter.
Until a convention is saved they return `ok: false` with code
`CONVENTION_NOT_SAVED` and a `next_step` that points to the setup prompt and
`save_campaign_convention`.

All five campaign tools report failures as data rather than as a tool error:

```json
{"ok": false, "code": "CONVENTION_FILE_INVALID", "errors": ["Could not read ..."], "next_step": "..."}
```

| Code | Meaning |
| --- | --- |
| `CONVENTION_NOT_SAVED` | No convention in the file or in Webperf Cloud yet |
| `CONVENTION_NOT_CONFIGURED` | An API key but no `site_id` and no local file |
| `CONVENTION_FILE_INVALID` | The file is not readable, not JSON, not a valid convention, or the path is relative |
| `CONVENTION_MISMATCH` | A value is outside the convention; see `suggestions` |
| `INVALID_URL` | The landing page is not a full http(s) address |
| `INVALID_ARGUMENT` | Another argument is wrong |
| `CONFLICT` | A colleague saved the cloud convention in between |
| `AUTH_FAILED`, `FORBIDDEN`, `NOT_FOUND`, `RATE_LIMITED`, `API_UNREACHABLE`, `API_ERROR`, `CONFIG_INVALID` | From the Webperf API or its configuration |
| `INTERNAL_ERROR` | A bug; the traceback is in the MCP server log |

| Tool | What it does | Endpoint |
| --- | --- | --- |
| `get_campaign_convention(site_id?)` | The convention and its revision, or a starter when none is saved | `GET /0.1/context/campaign_convention` or the local file |
| `build_campaign_url(url, source, medium, campaign, content?, term?, site_id?, placement_url?)` | A tagged URL that follows the convention, or the values that do not, with suggestions. Warns when GA4 would put the medium in Unassigned and when a link points to the site it is placed on | none, after reading the convention |
| `check_campaign_urls(urls, site_id?)` | Audits up to 50 tagged URLs: compliant, fixable (with the corrected URL), non-compliant, untagged or invalid | none, after reading the convention |

The `setup_campaign_convention` prompt walks the user through creating a
convention: GA4, Matomo or both (UTM by default; Matomo reads UTM tags too),
the channels they publish in, the campaign name template, paid search and
common misspellings.

### Convention editing (opt-in, needs `WEBPERF_ALLOW_CONVENTION_EDITS=true`)

| Tool | What it does | Endpoint |
| --- | --- | --- |
| `save_campaign_convention(convention, site_id?, base_revision?)` | Replace the whole convention. In Webperf Cloud it needs the revision it was based on and fails with a conflict if a colleague saved in between. Needs an active Webperf Cloud | `PUT /0.1/context/campaign_convention` or the local file |
| `add_campaign_value(parameter, value, site_id?, aliases?)` | Add one allowed value and its aliases; retries once on a conflict | as above |

## Install

### Claude Desktop (recommended)

Download the `.mcpb` bundle from the
[latest release](https://github.com/Webperf-se/webperf-mcp/releases/latest) and
**double-click it**. Claude Desktop shows an install prompt and asks for your
API key. Leave it empty to use only the open data; add it later from
**Settings → Extensions → Webperf**. The same screen has **Allow ordering
tests**, off by default; turn it on if you want Claude to be able to order
new tests for your sites (it asks you before each order).

No JSON to edit, no terminal, and no need to install Python or
[uv](https://docs.astral.sh/uv/) yourself. The bundle declares the `uv`
runtime and ships a lockfile, so Claude Desktop fetches the exact Python
dependencies that were tested.

Then ask things like *"which municipality in Skåne has the worst accessibility
score?"*, *"list my webperf sites"* or *"show the latest accessibility results
for site 3843"*.

### Other MCP clients

Clients that don't support MCP Bundles need the server configured by hand. The
easiest path is [`uvx`](https://docs.astral.sh/uv/), which runs it in an
isolated environment. Pin a release tag so you get a tested version:

```bash
uvx --from git+https://github.com/Webperf-se/webperf-mcp@v0.6.1 webperf-mcp
```

For Claude Code:

```bash
claude mcp add webperf --env WEBPERF_API_KEY=your-key-here \
  -- uvx --from git+https://github.com/Webperf-se/webperf-mcp@v0.6.1 webperf-mcp
```

For a client that takes JSON:

```json
{
  "mcpServers": {
    "webperf": {
      "command": "/Users/you/.local/bin/uvx",
      "args": ["--from", "git+https://github.com/Webperf-se/webperf-mcp@v0.2.0", "webperf-mcp"],
      "env": {
        "WEBPERF_API_KEY": "your-api-key-here"
      }
    }
  }
}
```

> **Use the absolute path to `uvx`.** GUI-launched apps on macOS do not inherit
> your shell `PATH`; they get the bare launchd default, which does not include
> `~/.local/bin` where the uv installer puts `uvx`. A plain `"command": "uvx"`
> fails there with nothing but a generic "server failed" message. Run
> `which uvx` to get your path.

## Is my key set up correctly?

Ask the assistant to *check my webperf API key*. The `check_api_key` tool
makes one cheap request and reports one of:

| Status | Meaning | What to do |
| --- | --- | --- |
| `ok` | Key works; shows the account and how many sites it reaches | Nothing |
| `no_sites` | Key is valid but granted no sites | Ask your Webperf Cloud administrator to grant access, or upgrade from Starter |
| `no_key_configured` | No key set; open-data tools still work | Add the key in the extension settings or `WEBPERF_API_KEY` |
| `bad_format` | Key doesn't look like a Webperf key | Copy it again, watch for stray spaces or quotes |
| `rejected` | api.webperf.se refused the key | Copy it again from your account page; a regenerated key replaces the old one |
| `rate_limited` | Too many requests | Wait a minute |
| `unreachable` | Could not reach the API | Check network or proxy |
| `misconfigured` | `WEBPERF_API_BASE` is invalid or not https | Fix the client config |

The result also has `server_version`, `latest_version` and `update_available`,
so *which webperf-mcp version am I running?* has a reliable answer.

The key itself is never included in the result, in error messages, or in logs.

## Configuration

When installed as an extension, Claude Desktop collects these for you; you only
need them when configuring a client by hand.

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `WEBPERF_API_KEY` | no | — | Your Webperf Cloud API key. Without it only the open-data tools work |
| `WEBPERF_ALLOW_ORDERING` | no | `false` | `true` adds `order_retest` and `order_private_test`, which spend credits. Off, the server is strictly read-only |
| `WEBPERF_ALLOW_CONVENTION_EDITS` | no | `false` | `true` adds `save_campaign_convention` and `add_campaign_value` |
| `WEBPERF_CAMPAIGN_CONVENTION` | no | `campaign_convention.json` in your config folder, without a key | Absolute path to a local JSON file with the campaign convention. See [Campaign tagging](#campaign-tagging-utmmtm) |
| `WEBPERF_API_BASE` | no | `https://api.webperf.se` | API base URL (e.g. staging). Must be `https` unless localhost |
| `WEBPERF_HTTP_TIMEOUT` | no | `30` | Per-request timeout in seconds |
| `WEBPERF_UPDATE_CHECK` | no | `true` | `false` stops the startup check for a newer release |
| `WEBPERF_AUDIT_FILE_MAX_CHARS` | no | `200000` | Largest audit file `get_audit_file` returns without `allow_large` |
| `WEBPERF_CACHE_TTL` | no | `60` | Seconds to reuse an identical GET response in-process. `0` disables |

These are read from the process environment. The server does not read a `.env`
file.

## Development

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
ruff check .
pytest            # unit tests with a mocked API + a stdio boot test
webperf-mcp       # run the server on stdio
```

`tests/test_stdio.py` boots the installed package the way an MCP client does
and calls the open-data endpoint live. It is the test that catches an
upstream `mcp` release breaking a fresh install. Set `WEBPERF_TEST_OFFLINE=1`
to skip the network part.

## Releasing (maintainers)

1. Bump `__version__` in `src/webperf_mcp/__init__.py` and `version` in
   `manifest.json` (CI fails if they differ), add a `CHANGELOG.md` entry.
2. `uv lock` if dependencies changed, and commit `uv.lock`. The bundle runs
   `uv run --frozen`, so the lockfile is what users get.
3. Tag `vX.Y.Z` and push the tag. The release workflow runs the tests,
   validates and packs the `.mcpb`, checks it contains no secrets, and
   attaches it to a GitHub release. The "latest release" link above then
   resolves to that bundle.

To build locally:

```bash
npx @anthropic-ai/mcpb validate manifest.json
npx @anthropic-ai/mcpb pack . webperf-mcp.mcpb
unzip -l webperf-mcp.mcpb   # check for stray secrets before sharing
```

## License

MIT, see [LICENSE](LICENSE).
