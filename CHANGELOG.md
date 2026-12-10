# tap releases

Written by each release, newest first; the same notes are on
[GitHub Releases](https://github.com/fschrhunt/tap/releases).

## v1.0.5 · 2026-12-10

- Remote connection failures now name the endpoint and preserve the underlying cause, so an
  unresolvable host is distinguishable from a rejected connection.
- A selected remote reloads its profile and retries once after a failed connection, so a
  renamed host or an edited URL no longer requires restarting the agent's MCP process.
- The `tap search` summary now reads "preview the tool search your agent gets".

- Releases are signed for [update](https://github.com/arocomputer/update) and served from
  get.fschrhunt.com/tap. When update is installed, install.sh sets it up to keep tap current.

## v1.0.4 · 2026-11-02

- `tap call` and `plugin_call` accept numeric arguments again. Validation read every
  number as a string, so a tool with an integer or number field refused any value for it.

## v1.0.3 · 2026-11-02

- `tap remote serve` works behind a local proxy such as `tailscale serve`; a loopback listener
  no longer refuses MCP requests that carry the proxy's public host name.
- Release automation proposes Homebrew formula updates through reviewed PRs.
- Move repository links, Go imports, installation sources and OAuth client homepage to
  `fschrhunt/tap`. Existing tap configuration, saved sign-ins and pairing remain compatible.

- Clarify installation, agent migration, remote pairing and examples; prefer `tap help`
  and `tap help COMMAND` in CLI guidance while retaining `-h` and `--help` aliases.
- Add `./x check` for shared local/CI formatting, vet, build and race tests, with
  a concise PR template that records actual verification results.

- Advertise configured integration names and explicit routing guidance in both MCP initialization
  instructions and `plugin_search`, including through remote relays without starting connectors.
  Bound escaped names and keep discovery usable when a remote overview is unavailable.
- Keep integrations with zero tools visible in server listings instead of silently omitting them.
- Reject unknown `config` verbs instead of treating them as `unset`; reject per-server idle
  timeout overrides unless they are positive and belong to a stdio server. Report missing
  servers when reading a per-server setting, disabled tap entries when connecting, and the
  actual registry edited by `--local`.
- Import agent configs from their configured home directories and distinguish OpenCode's
  nested server table from a server actually named `servers`. Reject unknown top-level MCP
  tool arguments so misspellings cannot silently turn into empty calls.
- Reject slash-containing downstream tool names so path globs cannot bypass deny policy.
- Bound downstream HTTP JSON/error bodies (including errors claiming SSE) and SSE events
  to 16 MiB; gate stdio raw lines (including delimiters) at 16 MiB before JSON validation or SDK decoding. Reject JSON
  split across lines and preserve bounded child shutdown and spawn diagnostics.
- Validate release tags and exact SHA-256 digests before generating Homebrew Ruby literals.
- Cap hosted MCP sessions at 64, serialize admissions, and return HTTP 429 when busy or full.
- Recheck saved OAuth grants before lending tokens; sign-out and local/remote removal
  invalidate that server's sessions and catalogs, including across process/re-add boundaries.
- Bound searches to 4096 query bytes, 32 distinct terms and 65536 candidate tools.
- Escape terminal controls in human CLI output, diagnostics and downstream stderr.
- Bound reference expansion to 128 copies / 8 MiB arguments and decode each source once.
- `tap auth` follows the selected registry. For a remote sign-in, the browser callback is
  relayed automatically while OAuth exchange and grant storage stay on the serving machine;
  immediate/no-OAuth sign-ins return normally, and `--local` explicitly targets this machine's registry.
- Save several named remote profiles, select one without losing the others, and optionally
  check reachability with `tap remote status --check`. CLI output identifies the selected
  target; `tap config` explicitly remains local.
- Remote `tap add` now reports whether it replaced an existing shared server definition.
- `tap remote serve` can enroll devices over TLS with a manually verified certificate
  fingerprint, one-time role-scoped codes, per-device revocation and optional mDNS
  discovery. Paired-device credentials stay in owner-only files.
- Remove legacy shared-token serving; `tap remote serve` always uses paired-device HTTPS on port 8443.

## v1.0.2 · 2026-10-02

- A `list_changed` notification that lands while tap is fetching a server's tools is retried,
  instead of `tap list`, `tap search` or a call failing with `catalog changed during refresh`.
- A command run without the remote's token variable now names it: `tap: remote
  token environment variable TAP_REMOTE_TOKEN is not set`.

## v1.0.1 · 2026-10-02

- Through a remote, a server that needs a sign-in says so instead of the generic
  `server unavailable`: `needs you to sign in: run "tap auth NAME" on the machine running
  tap remote serve`. The instruction carries only the server's name; every other connector
  error stays masked on the way out.

## v1.0.0 · 2026-10-02

- Releases: `.github/release/release.sh` names the Unreleased section in a PR, then tags it once CI has
  passed; the tag builds checksummed archives for macOS and Linux with build provenance, release
  notes from the changelog, the Homebrew formula on main, and an install of the release as people
  will run it. Install with
  `curl -fsSL https://raw.githubusercontent.com/fschrhunt/tap/main/install.sh | sh` or
  `brew tap fschrhunt/tap https://github.com/fschrhunt/tap && brew install fschrhunt/tap/tap`.
- Settings, in a `settings` block of `servers.json` and with `tap config`: `tap config` shows
  each one, its value and where it comes from; `tap config set` and `unset` change them, and
  `--server` keeps `start` or `idleTimeoutMs` for one server. A mistyped setting is refused with
  what it takes. `TAP_REFERENCES`, `TAP_DEADLINE_MS`, `TAP_IDLE_TTL_MS` and `TAP_FAIL_TTL_MS`
  still work, and win over the config. See [Settings](docs/settings.md).
- **Changed:** tap is lazier by default. The `start` setting says when a server starts: `call`,
  the new default, starts it only for a call, so a search answers from saved tools without
  starting anything; `search` is how tap behaved before; `start` starts a server with tap and
  keeps it running. A call still checks its tool against the live server either way.
- Result references and the search defaults are settings: `references`, `searchLimit` and
  `searchMaxBytes`. The defaults an agent is told in `plugin_search` follow them.
- **Changed:** `cmd/tap-bench` is `cmd/bench`.

- `tap auth NAME` signs in to an MCP server through your browser, and tap renews the sign-in
  by itself. It follows the MCP authorization spec, OAuth with the SDK's client: discovery,
  client registration, PKCE. `--no-browser` and a pasted address cover machines
  reached over SSH; `--client-id` covers providers that do not register clients. Sign-ins are
  kept in an owner-only file beside the config. A server waiting for one says so in `tap list`
  and in searches: `needs you to sign in: run "tap auth NAME"`.
- `tap connect` points your coding agents at tap: it runs each agent's own command
  (`claude mcp add`, `codex mcp add`, `opencode mcp add`) and reports each agent as
  `connected`, or `has tap already` when its config has tap in it. With no name it connects
  every agent it finds on this machine. Only the agent's own command writes the agent's config.
- `tap import` adds the servers that Claude Code, Codex, OpenCode, Cursor and VS Code already
  have, or those in any config file you name. `--dry-run` shows what it would do. It only
  reads the agents' files.
- A command line for people. Run in a terminal with no arguments, `tap` prints a short
  introduction instead of waiting silently. `-h` and `--help` work on every command and never
  run it; help leads with examples. Unknown commands and flags are errors that name the
  nearest real one, where they used to be ignored or searched for. Errors say what to do next,
  and reasons a server is unavailable are written for a person.
- **Changed:** a command called wrongly now exits 2 and prints its usage. `tap call` exits 1
  when the tool reports an error, and `tap remove` when there is no such server; both used to
  exit 0. `tap search` needs a query or `--server`, and `--limit` a whole number of at least 1.
  `tap add` refuses an address that is not http or https, and says `replaced` when the name
  existed. `tap list` asks each server afresh instead of printing a saved catalog marked stale;
  `tap list --cached` prints the saved one. Text output is aligned in columns; use `--json` in
  scripts.
- **Changed:** the two tools an agent loads take about 300 tokens, down from about 870 with
  references described. `plugin_call` offers `tool` and `arguments`; result references, their
  fields and their guidance are offered only when `TAP_REFERENCES=on` is set where tap runs,
  and are refused with `reference_unavailable` otherwise.
- **Changed:** a search returns the tools that hold every word of the query, and only when none
  does, the tools that hold any. A query that is a tool's name or id returns that tool. Results
  used to include every tool sharing one word, so `get me` no longer buries `github.get_me`.
  Scores and their order are otherwise the same, and the frozen retrieval benchmark is unchanged
  at 95.8% recall@1 with a third of the bytes in the top eight definitions.
- Faster first answers, with less memory. JSON is read and written in one pass. Searches read
  the catalogs directly instead of building an index first. The saved tool index is laid out
  one tool to a line, read side by side, and read while a serving tap answers its first
  messages. A server that answers the tool list it last answered is recognised by digest and
  is not decoded, or saved, again; over stdio the SDK no longer decodes tool lists a second
  time. An unchanged, settled config file is not read again on every search and call. With five
  servers and 213 real tools, a cold tap is ready in 3.3 ms and returns a first tool result in
  7.5 ms, where the build before this work took 18.4 ms, and its memory high-water mark is
  17 MiB, down from 25 MiB: medians of 30 local Linux/amd64 runs.
- Agent-oriented discovery while retaining two MCP tools: provider-scoped BM25 ranking, Unicode
  tokenization, conservative typo recovery, server browsing, exact inspection, paging and adaptive
  schema disclosure. Full schemas are never truncated; output schemas and untrusted server guidance
  are exposed when available. Initialization gives a bounded integration-name overview.
- Persistent, credential/config/environment-scoped metadata caching with explicit freshness and
  unverified cached availability. Live catalog refresh, pagination and tool-list-change invalidation;
  config changes retire old sessions. Per-server stdio idle timeout overrides never stop active operations.
- Complete local input-schema validation before calling, precise value-free diagnostics and
  structured recovery errors. User-configured tool allow/deny rules fail closed. No automatic call
  retries or argument coercion; post-send protocol failures report unknown execution outcome.
- Opt-in result references (raw/lossless stdio, SDK-supported HTTP fields) with bounded session memory, JSON Pointer inspection,
  deterministic paging, release and explicit argument copies. Cross-server copies require source
  policy grants. References are bound to actual MCP sessions, including authenticated remote relays.
  Results too large to retain stay inline without changing the execution outcome.
- CLI scoped search, full inspection, metadata refresh and policy/idle flags. Offline retrieval
  benchmark compares original search and recorded competitor rankings; measured-run evaluation
  reports verified task outcomes, real token usage, cost per success and latency under matched
  task/trial/environment/budget/model settings. Development scores are not independent leaderboard
  claims. Black-box tests cover cache scope, notifications, concurrency, policy and references.
- `tap remote serve` hosts shared connectors over authenticated HTTP or native TLS;
  `tap remote use` selects a lazy stdio relay without changing harness configurations.
  Server additions are discovered by existing agents on their next search. Optional
  separate admin credentials protect connector configuration. No Tailscale dependency.
- Discovery backs off unavailable servers, retains stale tool catalogs during refresh,
  persists private indexes across processes, bounds cold fan-out and closes idle sessions.
  Changed or removed definitions invalidate old sessions and tools. Tool pagination is read.
- Preserve top-level tool result metadata, clean up raw-response capture bookkeeping,
  and serialize configuration mutations using unique atomic temporary files.
- Keep HTTP sessions unwrapped so the SDK sends negotiated protocol headers and
  receives idle tool-change notifications. Forward application call metadata without
  letting connector metadata override tap's protocol identity. Stale catalogs are marked
  explicitly; index writes are coalesced and do not delay discovery.
- Reject MCP HTTP redirects to prevent configured credentials leaking to other
  destinations, and omit endpoint URLs from network-error diagnostics.
- Document remote trust boundaries, approval limitations and cancellation behavior;
  run the test suite with the race detector in CI.

- Built with Go 1.27; building from source needs Go 1.26 or newer. The MCP SDK's dependencies
  (golang.org/x/oauth2, sync, sys and time, segmentio/asm) are on their latest releases.
- Clients on MCP 2026-07-28 (current Claude Code) can list and call tap's tools again: the SDK now
  builds those results, with `resultType`, `ttlMs` and `cacheScope`, instead of tap writing them
  itself. Tools are listed by name, and a downstream `structuredContent: null` is no longer passed on.
- Rewritten in Go with the official MCP Go SDK: one binary, no Node runtime needed for tap.
  Release archives for Linux and macOS on amd64 and arm64, plus `go install` and source builds.
  The two tools, downstream transports, config format and CLI remain compatible.
- Startup to an MCP initialize reply: 3.0 ms versus 102.2 ms for the previous implementation.
  Resident memory after a fixture search: 12.0 MiB versus 90.8 MiB. These are medians of
  15 local Linux/amd64 runs with the same stdio fixture; memory is tap's RSS, excluding its child.
- Offline Go black-box tests replace the previous suite, including Streamable HTTP coverage.

- Brand assets: the tap logo, wordmark and lockup in black and white under `assets/`, and the
  lockup in the README header.
- Docs with examples in `docs/`: install and connecting each agent, servers and the config file,
  every command, and how tap works. The README is now a short overview.
- `TAP_DEADLINE_MS` overrides the 5 second per-server deadline; the test suite uses it and runs in
  seconds instead of nearly a minute.
- Prepare the first open-source release: two lazy MCP tools, five-second server
  deadlines with retries, quieter CLI commands, dot-free server names, and offline
  tests. Remove the `serve`, `mcp`, and `local` aliases.
