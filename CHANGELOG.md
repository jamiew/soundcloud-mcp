# Changelog

## 2026-12-25 — 1.2.2

- Uses MCP SDK 2.6.0, with bugfixes and improvements to the local server.

## 2026-12-11 — 1.2.1

- A request to the local login callback without this login's `state` no longer
  ends the login. The page answers "Invalid state" and the login keeps waiting
  for SoundCloud's redirect until it times out.
- The hosted server answers a malformed `/authorize` request or an unknown
  client with 400 (or the OAuth error redirect, once the client's redirect URI
  is validated) instead of 500.
- Uses MCP SDK 2.5.0.

## 2026-11-27 — 1.2.0

- Published to npm as `@jamiew/soundcloud-mcp` (`npx -y @jamiew/soundcloud-mcp`)
  and listed in the MCP Registry as `io.github.jamiew/soundcloud-mcp`. GitHub
  releases publish both from `.github/workflows/publish.yml`.
- The package ships only the stdio build. Worker-only dependencies moved to
  `devDependencies`, so `npx` doesn't install them.
- The local login callback listens only on the redirect URI's host instead of
  every network interface. The token folder is created private (`700`) and the
  token file is replaced atomically.
- Ids that contain `/`, `?`, `#`, `.` or `%` are refused before any request, so
  a crafted id can't point a call at a different SoundCloud endpoint.
- Windows opens the login page without `cmd.exe`, which split the URL at `&`.

## 2026-11-07 — 1.1.2

- The 20-second deadline and tool-call cancellation now also cover waiting for
  an access token or a token refresh, so a stalled refresh no longer hangs the
  call. A refresh that finishes after the call gave up still saves the new
  single-use refresh token.

## 2026-11-07 — 1.1.1

- Each SoundCloud API call now gives up after 20 seconds with a short "did not
  answer in time" error instead of hanging. Cancelling a tool call, resource
  read or prompt also stops its SoundCloud requests.
- When SoundCloud rate limits a call and sends `Retry-After`, the error now says
  how many seconds to wait.
- Tool results are smaller. Each track, user and playlist now carries only the
  fields a model needs: ids, URNs, title or name, uploader, duration, links,
  counts, access and dates. Descriptions and fields like `waveform_url` or
  `subscriptions` are gone unless you pass `verbose: true`. Playlists inside
  lists keep `track_count` but not their tracks, and permalinks lose their
  `utm_*` tracking parameters. A 10-track search drops from about 30 KB to
  7 KB, and `get_my_playlists` with 5 playlists from 83 KB to 1.3 KB.
  Prompts embed the compact form; resources still return full objects.
- API responses are now checked against the fields the server reads, instead
  of being trusted as typed. A response with a wrongly typed field returns a
  short error.
- The hosted approval page is plainer. It shows the client's name, website and
  redirect URIs, and drops the Cancel button and the client's policy, terms and
  contact lines. CSRF checks, state binding and the signed approved-clients
  cookie work as before and now have tests.
- `pnpm test` also runs the bundled Worker in workerd and checks the install
  page, the `/mcp` token gate and the approval dialog.
- The server version comes from `package.json`, so it can no longer drift.

## 2026-11-07 — 1.1.0

- Moved both servers to MCP SDK v2 (`@modelcontextprotocol/server` 2.4) and
  `agents` 0.33. They now serve the 2026-07-28 protocol alongside 2025-era
  clients, which keep working unchanged. The v1 `@modelcontextprotocol/sdk` is
  no longer a dependency.
- The local server starts without SoundCloud credentials, so clients can list
  its tools. Calls that need them say which variables to set.
- Dependencies refreshed within their majors (`hono`, `wrangler`, `vitest` 5.1, `biome`, `workers-types`). A pnpm override lifts `katex` to 0.18.2 for GHSA-238p-pmpm-9mq7, a low-severity dev-only path through `markdownlint-cli2`.
- Likes, follows, reposts, comments, new playlists and `connect_soundcloud` no
  longer look destructive to clients. They now set `destructiveHint: false`, so
  clients that confirm destructive calls stop asking for them.
- Both servers report the `package.json` version. The hosted one said `0.1.0`.
- Tool results put compact JSON in their text block instead of pretty-printed
  JSON. The data is the same, and it costs fewer tokens. Resources and prompts
  also use compact JSON.
- Resources, prompts, `auth_status` and both `sign_out` tools now return the
  same short error messages as other tools instead of raw exception text. A
  missing track, user or playlist resource returns a not-found error.
- When the local server's login expires and cannot refresh, tools now say to
  use `connect_soundcloud`, and failed token requests show their own message,
  instead of a generic failure.
- Dropped the `nanoid`, `source-map-js` and `vite` pnpm overrides. `postcss`
  now requires the fixed `nanoid` and `source-map-js`, and the lockfile already
  resolves Vite 8.3.5.
- Without a local login, a library tool like `get_profile` now asks you to call
  `connect_soundcloud`. Before, each such call minted a new public token and
  could burn through SoundCloud's limit of 50 per 12 hours.
- The hosted landing page mentions the allowlist only when `ALLOWED_USERS` is
  set.

## 2026-11-01

- The worker now uses `@cloudflare/workers-oauth-provider` 1.2 and `agents`
  0.32. Tokens are bound to `<origin>/mcp`, the resource the worker already
  advertised, so existing connections keep working.
- `next_page` and the API client now refuse URLs outside
  `https://api.soundcloud.com`, so a crafted link can no longer receive the
  user's token.
- The worker allowlist now matches numeric user ids and profile URL slugs, not
  display names, which are not unique. Update `ALLOWED_USERS` if it lists a
  display name, then reconnect.
- `add_tracks_to_playlist` and `remove_track_from_playlist` no longer delete
  blocked tracks. The playlist read hid them by default, so the rewrite dropped
  them. They now refuse playlists where SoundCloud hides other tracks.
- The local server shares one refresh between parallel tool calls, so it no
  longer spends a single-use refresh token twice.
- Updated dependencies within their ranges.
- Added `get_station` for stations (system playlists), and `kind="stations"` on
  the likes list tools. `like_playlist` and `unlike_playlist` accept station
  URNs.
- Added `sign_out` to the hosted server. It revokes the app at SoundCloud with
  `/disconnect` and deletes the user's stored grants. The local `sign_out` tool
  and the new `pnpm run auth --sign-out` now use `/disconnect` instead of the
  unsupported `secure.soundcloud.com/sign-out`, and delete the token file even
  when SoundCloud refuses.
- The hosted server leaves out write tools (like, repost, follow, comment, and
  playlist edits) unless the `ENABLE_WRITE_TOOLS` secret is `true`. Existing
  deployments must set it to keep them.
- The worker serves a privacy page at `/privacy`, linked from the install
  page, and deletes stored tokens for accounts removed from `ALLOWED_USERS`.

## 2026-09-17

- Added a project `.mcp.json` so Claude Code can run the local server from any
  clone as `soundcloud-local` without global setup.
- Updated dependencies, TypeScript, Vitest, and CI actions. Requires Node 22.18+
  or 24.11+. Pinned pnpm and patched two vulnerable transitive dependencies.
- Fixed the dev watch target, and made `pnpm verify` portable across clones and
  exit non-zero when a check fails.
- Shortened docs, tool descriptions, prompts, and worker pages. Fixed invalid
  heading markup on the consent page.
- Errors returned to clients and browsers no longer include upstream response
  bodies or exception text; details are logged server-side.
- Worker OAuth now requires S256 PKCE for public clients.
- Refreshed the SoundCloud API audit through 2026-09-16, the latest release.
  `get_stream_url` now links the HLS stream and falls back to the MP3 preview,
  since SoundCloud removed the progressive `http_mp3_128_url` on 2026-08-12.
  `resolve_url` notes that station links resolve to system playlists.
- Removed `PLAN.md`. The synced-through date now lives in the
  `soundcloud-api-sync` skill and the coverage gap list in issue #2.
- Raised the worker compatibility date from 2025-03-10 to 2026-09-11. The
  runtime now provides `process`, `console`, `os`, `perf_hooks`, and `tty`, so
  the bundle no longer ships those polyfills.
- Added social tools: artist links, track likers, track and playlist reposters,
  followers and followings for any user, `get_my_followers`, `is_following`,
  repost lists, and playlist like and repost pairs. The likes and reposts list
  tools take `kind="playlists"`, and `get_feed` takes `kind="all"`.
- Replaced the worker's `McpAgent` Durable Object with a stateless per-request
  handler, so rotated tokens apply on the next request. Removed the legacy
  `/sse` route; connect to `/mcp`. Deploying applies a `deleted_classes`
  migration for `SoundCloudMCP`.

## 2026-07-30

- Fixed worker auth across MCP sessions. The OAuth grant now owns SoundCloud
  refreshes through `tokenExchangeCallback` and persists rotated tokens for
  future sessions. Access-token lifetimes follow SoundCloud's expiry.
- Removed token state from the session-scoped Durable Object, which had reused
  spent single-use refresh tokens.

## 2026-07-28

- Added worker autodeploy on pushes to `main`, without path filters.
- Replaced SoundCloud's logo on the consent page with the project's own mark and
  an unofficial-integration notice. Clarified that `next_page` targets SoundCloud.
- Moved open work to GitHub issues.
- Merged `soundcloud-mcp-cloudflare/` into the main package at `src/worker.ts`
  and `src/worker/`. Both transports now share the client, types, tools, prompts,
  resources, metadata, and icon.
- **Breaking:** renamed stdio `get_likes` and `get_playlists` to `get_my_likes`
  and `get_my_playlists` to match the worker.
- Corrected nullable response fields and removed deprecated `stream_url` typing.
  Added typed errors and 401 refresh-and-retry to stdio.
- Added `get_user_playlists` and `discover_new_music` to the worker.
- Consolidated pnpm, Biome, Vitest, and CI. Removed the unused Workers test pool;
  retained separate Node and Workers typechecks. CI now checks worker bundling.

## 2026-07-27

- Added loose output schemas for list envelopes. Extra upstream fields no longer
  cause client-side schema failures.
- Added MCP discovery metadata, instructions, an SVG icon, and resource templates
  for tracks, users, and playlists. Added personal resources to the worker.
- Added the install-page favicon, Open Graph tags, and `/icon.svg`.
- Documented the API audit workflow and live-worker verification rules.

## 2026-07-26

- Bound global `fetch` correctly for Workers, fixing tool calls that failed with
  "Illegal invocation" despite passing Node tests.
- Made `get_recently_played` honor `limit` by trimming the upstream response in
  both transports.
- Added the `soundcloud-api-sync` skill and method-aware spec/release audit script.
  Recorded API coverage and the synced-through date in `PLAN.md`.
- Added the worker install page.

## 2026-07-25

- Added a remote Workers server with OAuth 2.1 PKCE and client-registration
  approval. Its original Durable Object token storage was replaced on 2026-07-30.
- Removed recommendations and six messaging tools whose retired endpoints
  returned 405.
- Adopted URN paths while accepting numeric IDs at the client boundary.
- Added URL resolution, artist uploads and likes, related artists, the follow
  feed, listening history, and track reposts.

## 2026-07-01

- Documented Claude Desktop setup.

## 2026-06-30

- Added MCP tool titles, behavior annotations, structured results, and resource
  links. Separated tool registration from stdio transport.
- Added persistent stdio auth and token refresh, plus `get_stream_url`.
- Fixed playlist writes for track IDs above int32 by sending URN strings.
- Added Biome and Vitest. Replaced `dotenv` with Node's native environment loading.

## 2025-01-26

- Added the first local OAuth callback server and token exchange.
