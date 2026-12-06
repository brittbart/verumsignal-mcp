# Changelog

All notable changes to the Verum Signal MCP server are documented here.

## [0.4.0] — 2026-12-06

### Added

- **Hosted endpoint, nothing to install: `https://api.verumsignal.com/mcp`.** The same seven tools over Streamable HTTP, for any MCP client that supports remote servers. Send your key as `Authorization: Bearer vs_live_...`. Connecting and listing the tools need no key; every tool call is checked, rate-limited and counted exactly like a direct API call. The MCP Registry lists it next to the bundle.
- **Every tool is marked read-only** (`readOnlyHint`), so clients can tell that none of them changes anything.

### Changed

- **`live_now` no longer names a 60-minute revision window.** Ratings made during live coverage are described as provisional and subject to revision; each claim still says whether its rating is provisional.

## [0.3.1] — 2026-11-21

### Added

- **`speaker` on `search_claims` and `list_event_claims` — one person's rated claims.** Give a full name as it appears on the claims (exact, case-insensitive) to get that person's rated claims from debates and press conferences, newest first, as a list. `search_claims` no longer needs `q` when `speaker` is given. A name with no exact match returns `speaker_match.did_you_mean`, names on record to retry with. No counts, totals or grades are returned for any speaker, and the tool descriptions tell agents not to make them. News claims are not filtered by speaker. Backed by the API's speaker filter, which needs an API key.

## [0.3.0] — 2026-11-21

### Added

- **`search_claims` — one search across live events and the news.** Rated claims about a topic from debates, press conferences and news outlets in one call, newest first, each with its rating, the speaker for live events, and a link to its page. Narrows by event type, rating and date. A multi-word phrase that matches nothing returns a count per word, so an agent can say the phrase was not found rather than that nothing related exists. Backed by the API's new `/v1/search`.
- **`list_event_claims` — claims across every debate and press conference.** Filters by topic, event type, rating and date, with a cursor, so an agent can page past the first search results. Backed by `/v1/event-claims`.
- **`live_now` — what is being rated live.** The event being covered, its page and its newest rated claims, or the next listed event when nothing is live. Backed by `/v1/live`, which uses the same definition of live as verumsignal.com.

### Distribution

- **Ships as an MCP bundle (`.mcpb`) on GitHub Releases**, which Claude Desktop installs with a double-click and which the MCP Registry lists. The bundle is built reproducibly by `scripts/build_mcpb.py`, and its SHA-256 is recorded in `server.json`. The PyPI package stays at 0.2.0 until the next release.

### Fixed

- **`get_debate_verdicts` now reports `is_provisional` correctly.** The API sends `verdict_status`, never a field named `is_provisional`, so every claim came back with `is_provisional: null` and an agent could not tell a provisional rating from a final one. It is now true when the rating is provisional and false otherwise.

## [0.2.0] — 2026-10-25

### Changed

- **Published on PyPI and listed in the official MCP Registry.** Install with `pip install verumsignal-mcp` or run with `uvx verumsignal-mcp`. The server moved into the `verumsignal_mcp` package; `mcp_server.py` at the repository root still starts it from a clone, so existing configs keep working.
- **`list_recent_claims` returns claims news outlets report themselves.** Quoted claims an outlet attributes to someone else are no longer served, and the `claim_origin` parameter is gone.

### Removed

- **`get_outlet_score` and `list_outlets`.** Outlet-level scores are not offered while Verum Signal's outlet pages are held for review. Breaking change for agents that called either tool, hence 0.2.0. They may return in a later version.

## [0.1.6] — 2026-08-16

### Changed

- **`list_outlets` returns the scored set by default.** An external retest measured this as the lowest-utility tool on the surface — 8 useful calls out of 23 — because it returned all 166 tracked outlets and models could not extract an answer from the list. 146 of those carry no score. Since it is the designed recovery path for the outlet 404, its low usefulness weakened the recovery it exists to complete. The counts remain in every response, so a coverage question is still answerable in one call, and `include_tracked=true` returns the full list. The note now states how many outlets are tracked without a score and how to reach them, so the shorter default does not silently understate coverage.

## [0.1.5] — 2026-08-16

### Added

- **`list_outlets` — enumerate covered outlets.** The structured 404 on `get_outlet_score` tells an agent to call the outlets endpoint to see what is covered, but no tool exposed it, so the recovery path terminated in an instruction an agent could not follow. Found by an external reviewer after delivery. Returns domain, score, tier and evaluated-claim count, scored outlets first, with the tracked/scored split stated so "how many outlets do you cover" resolves in one call.

## [0.1.4] — 2026-08-16

### Fixed

- **`get_outlet_score` tier wording corrected to describe volume, not confidence.** v0.1.2 shipped the auditor's suggested text verbatim; it described `published` as "solid and citation-ready" and `tracked` as "minimal data, not yet reliable". The tiers are claim-count bands and nothing else — 100, 50 and 20 scoreable claims — with no confidence input in the computation. Verum Signal's published methodology does not define tiers at all, so that wording asserted a meaning no governing document states, and "not yet reliable" read as a judgement about the outlet rather than a statement about how much evidence exists. The description now gives the thresholds and says explicitly that the tier describes evidence volume.

## [0.1.3] — 2026-08-16

### Added

- **`list_recent_claims` can now search by topic.** The underlying API gained a `q` parameter, and the tool exposes it: pass `q` to find claims whose text contains a term, omit it for the previous recency-ordered behaviour. All filters combine.

### Changed

- **`list_recent_claims` description rewritten around search.** The previous text stated there was no keyword or topic search over the corpus, which stopped being true when the API gained one. An agent-readiness audit had found topic queries reaching the server in only 80 of 90 observations, and topic questions the heaviest task type at 3.59 calls per attempt with the lowest completion rate — models were enumerating debates or answering from their own knowledge because nothing told them a topic search existed.
- The tool keeps its name. It was renamed from `search_claims` in v0.1.0 precisely because it could not search; renaming back would be a second rename in two months against a published integration, and a description that leads with the capability does the discovery work instead.

## [0.1.2] — 2026-08-16

### Changed

- **`get_outlet_score` now explains what each tier means.** The description returned a `tier` field without ever saying what the values signify, so a model had a label and nothing to map it onto. An external agent-readiness audit found this directly: Gemini 3.1 Pro made a single successful call and still failed prompts asking whether a score was "solid yet". The description now defines `published`, `stabilizing`, `limited_data` and `tracked`, and says to answer solid-or-still-early questions using the tier. Text shipped as the auditor wrote it.

- **`list_recent_claims` and `get_api_status` gained routing cues.** The same audit found corpus-meta questions invoked the server in 76 of 90 observations and topic queries in 80 of 90, against full invocation everywhere else — models were answering from their own knowledge instead of calling. `list_recent_claims` now says what to do about topic questions given there is no text search, and points at `get_api_status` for corpus size, coverage and freshness. `get_api_status` now names the corpus-meta use case explicitly. The auditor's suggested replacement text was adapted rather than taken verbatim: their quoted "current" description was abridged, and a wholesale swap would have deleted the recency-order sentence and two cross-tool pointers the real description carries.

### Fixed

- **Brand-prohibited language removed from three tool descriptions.** `get_debate_verdicts` described "verified claims" and told models to "fact-check" debate statements; `get_api_status` reported "verified claim counts". Verum Signal does not describe itself in those terms in user-facing copy, and a tool description is the most user-facing text in this repository — every model reads it before deciding whether to call. This was not in the audit's findings; it surfaced while checking the auditor's quoted text against the deployed file. The v0.1.0 compliance sweep covered the README and CHANGELOG but not the descriptions themselves.

## [0.1.1] — 2026-07-12

### Fixed

- `Retry-After` is now surfaced in the `_quota` field on rate-limit errors. The REST API has always sent this header on 429s caused by the per-minute rate limit; the MCP server's header mapping simply never looked for it, so an agent hitting a rate limit saw `rate_limit_remaining: 0` with no indication of how long to wait before retrying. It now appears as `retry_after_seconds` alongside the other quota fields whenever the API sends it — not present on successful calls or monthly-quota rejections, since a fixed retry time is meaningless for a quota that resets monthly rather than every minute.

## [0.1.0] — 2026-07-12

Initial packaged release.

### Breaking changes

- **`search_claims` renamed to `list_recent_claims`.** The original tool never performed text search — it filtered and returned recent claims, with a "search" name that implied a capability it didn't have. Any integration calling `search_claims` by name will need to update to `list_recent_claims`. The tool's `query` parameter has also been removed entirely, since it was never validated or used server-side; `outlet`, `verdict`, and the newly-added `claim_origin` remain as filters.
- **`get_debate_verdicts` now returns complete results.** Previously, debates with more than 50 claims were silently truncated to the first 50 with no indication anything was missing. It now paginates through the full result set automatically. An integration built against the old truncated behavior will now receive more claims per call than it did before — for most consumers this is strictly an improvement, but it is a change in response size and shape worth knowing about.

### Fixed

- `get_outlet_score`'s `scoreable_claims` field previously always returned `null` due to a field-name mismatch against the underlying API response; it now returns the real value.
- Error responses now include the actual message from the API (e.g. "Outlet not found: example.com") instead of a generic HTTP reason phrase.
- Every tool response now includes a `_quota` field reflecting the calling key's current rate-limit and monthly-quota status.

### Removed

- Dead code in two tool handlers that referenced a `verdict_summary` field the API never returns. This was inert (always `null`), not a live leak, but was removed as a precaution — it's exactly the kind of code that could start leaking real data the day someone else changes an unrelated part of the API without knowing why that field was excluded.
