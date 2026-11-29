# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev                    # next dev (Cloudflare bindings via initOpenNextCloudflareForDev)
npm run lint                   # eslint (next/core-web-vitals + next/typescript)
npm run build                  # next build only — does NOT produce the deployable Worker

npm run db:generate            # drizzle-kit generate from src/db/schema/index.ts
npm run db:migrate:local       # wrangler d1 migrations apply DB --local
npm run db:migrate:remote      # --remote (needs a concrete database_id in wrangler.jsonc)
npm run db:seed                # POST /api/seed against localhost:3000

npm run deploy                 # opennextjs-cloudflare build + wrangler deploy
npm run deploy                 # build and deploy; migrate later from Admin settings
npm run preview                # local OpenNext preview
npm run cf-typegen             # regenerate cloudflare-env.d.ts from wrangler.jsonc
```

There is no test script in `package.json`; the checks under `tests/` are `node:test` files run with `node --test tests/*.test.mjs` (pass the glob — on Node 24 a bare `tests/` is read as a module path). They must not need Workers bindings, so anything that reaches D1 or R2 belongs in a script under `scripts/` run against `npm run dev` instead. End-to-end checks of the mobile web app live in `journeys/` as Android CLI journeys (natural-language XML). Each has a deterministic script in `journeys/run/<id>.mjs` (adb input on an emulator, Chrome DevTools for waits and assertions) whose steps must match the XML actions one for one; `node journeys/run/index.mjs` runs them (this repo has no CI workflow for them). Change a journey and its script together. `journeys/README.md` covers the device and server setup.

`next.config.ts` sets `typescript.ignoreBuildErrors: true` and `tsconfig.json` sets `noImplicitAny: false`, so the build will not catch type errors. Run `npx tsc --noEmit` if you want real type checking.

Do not deploy with `opennextjs-cloudflare deploy`. The deploy script deliberately builds with OpenNext and uploads with Wrangler because `worker.ts` — not the generated Next worker — is the entrypoint.

## Architecture

Next.js 16 App Router running on Cloudflare Workers via OpenNext. Drizzle ORM over D1, R2 for raw MIME, attachments, and record backups, Queues for async mail processing, a Durable Object for realtime, and a cron trigger for scheduled backups.

### worker.ts is the entrypoint

`worker.ts` wraps the generated `.open-next/worker.js` and adds handlers Next.js cannot express:

- **`fetch`** — intercepts `/api/realtime` for the WebSocket upgrade (authenticates the session cookie, then routes to `env.REALTIME.getByName(user.id)`), and answers `/jmap`, `/jmap/*` and `/.well-known/jmap` with `handleJmapRequest` without starting Next (`isJmapPath` in `worker-utils.ts` gates it, since the handler answers any OPTIONS with an open CORS preflight; `withDefaultHeaders` adds the `next.config.ts` security headers a response has not set itself). Everything else is delegated to Next.
- **`email`** — the Cloudflare Email Routing handler. Resolves domain routing rules first (`resolveIncomingMail` in `src/lib/email/incoming.ts`) because `message.setReject()` and `message.forward()` only exist here, then applies optional account-level forwarding (loop-guarded by the `MAILFLARE_FORWARDED_HEADER`), writes raw MIME to R2, and enqueues to `INBOUND_QUEUE`. It never parses mail inline.
- **`queue`** — a single consumer for both queues; `isInboundQueueMessage` and `isWebhookRetryMessage` in `worker-utils.ts` discriminate inbound mail, webhook retries, and outbound payloads. Failures `retry({ delaySeconds: 10 })`.

It also re-exports `RealtimeHub`, which is why that class must live outside the Next build.

### Mail pipeline

Inbound: `email` handler → R2 → queue → `processInboundMessage` (`src/lib/email/inbound.ts`) → `resolveInboundAddress` routing decision (deliver / reject / forward) → `parseRawMime` (postal-mime) → insert message + attachments → upsert contacts → `dispatchWebhooks` → `notifyUsersOfNewMessage` over the Durable Object.

Outbound: `src/lib/email/send.ts` / `sender.ts`, composing with mimetext and sending through the `EMAIL` send_email binding, with `outbound_jobs` rows tracking queued sends. `to`, `cc` and `bcc` accept a header string or an array; `toAddr`/`ccAddr`/`bccAddr` on `messages` store the full comma-joined lists (use `splitEmailAddressList` from `src/lib/email/address.ts`, not `getEmailAddress`, when a value may be a list).

Composer: `src/components/compose/rich-text-editor.tsx` is a contentEditable HTML editor; the body is one HTML string and the text/plain part is derived with `htmlToPlainText` (`rich-text-utils.ts`). Quoted/forwarded content is wrapped by `wrapQuotedHtml` and folded by both the composer and the reader (`splitQuotedHtml`). Forward copies the source's attachments onto the draft (`copyMessageAttachments`); `/api/send` with `draftId` sends them.

Threading: `resolveThreadId` in `src/lib/email/threading.ts` files an inbound or imported message under the thread of the stored message its `In-Reply-To`/`References` name (matched against `providerMessageId` in the same mailbox); otherwise its own Message-ID seeds a new thread. Outbound replies carry `inReplyTo`/`references`/`threadId` from the draft, and a fresh send is keyed by the Message-ID Cloudflare returns. `/api/messages/[id]/thread` returns the conversation. Lists pass `group=thread` (the "conversation view" toggle, `use-conversation-view.ts`) to get one row per thread plus `threadMessageIds`, which row actions and bulk actions expand to.

### Routing rules have two scopes

`routing_rules.scope` splits two genuinely different mechanisms, and mixing them up is the easy mistake:

- **`domain`** — evaluated by `resolveInboundAddress` (`src/lib/email/routing.ts`) *while resolving the address*, in three phases: `reject` rules first (so a sender can be blocked even when the recipient is a real mailbox), then exact mailbox and alias lookup, then `forward`/`store` catch-all fallbacks. Ordered by descending `priority`, then oldest first. This phase split is what stops a `*` catch-all from shadowing real mailboxes — preserve it.
- **`mailbox`** — evaluated by `resolveInboxRuleDestination` *after* delivery, to pick a folder or move to spam/trash.

Both queries filter on `scope`, so any new rule must set it explicitly. `forward` and `reject` are actioned in `worker.ts`, never in the queue consumer.

### Webhook retries ride the outbound queue

`src/lib/email/webhooks.ts` records every attempt (status, error snippet, duration, `nextRetryAt`) on `webhook_deliveries` and re-enqueues failures onto `OUTBOUND_QUEUE` with a `delaySeconds` backoff rather than adding a third queue binding. `env.d.ts` widens `OUTBOUND_QUEUE` to the union of both payload types accordingly. `runDelivery` is shared by the retry queue and the manual retry endpoint.

### Cloudflare is a live dependency, not just a host

Domain and mailbox management call the Cloudflare API at runtime (`src/lib/cloudflare-api.ts`, `src/lib/domains/`). Adding a domain enables Email Routing DNS and sending subdomains on the zone; creating a mailbox creates a Cloudflare Email Routing rule targeting `CF_EMAIL_WORKER_NAME`; removing a domain cleans those up (`src/lib/domains/cloudflare-cleanup.ts`).

Consequence: `CF_EMAIL_WORKER_NAME`, the deployed Worker `name`, and `services[].service` for `WORKER_SELF_REFERENCE` in `wrangler.jsonc` must all agree (`getEmailWorkerName` reads the `CF_EMAIL_WORKER_NAME` var and defaults to `mailflare`). Cloudflare service bindings need a literal name and cannot reference the top-level `name`.

There are two production installs of this one codebase, kept fully separate: `wrangler.jsonc` (Worker `mailflare`, personal account) deployed by `npm run deploy`, and `wrangler.snowsign.jsonc` (Worker `mailflare-snowsign` at mail.snowsign.io, Snow Digital account, its own D1/R2/queues) deployed by `npm run deploy:snowsign`. Each config pins its `account_id`, which overrides `CLOUDFLARE_ACCOUNT_ID`, so any wrangler command for the second install needs `-c wrangler.snowsign.jsonc` (including `d1`, `r2`, `queues` and `secret`), or it acts on the first.

Auth is `CF_TOKEN` (preferred) or the legacy `CF_EMAIL` + `CF_API_KEY` pair.

### Schema and the dual-migration gotcha

Schema lives in one file: `src/db/schema/index.ts` (22 tables). Migrations are generated into `drizzle/migrations/`. Note that `drizzle-kit generate` currently prompts interactively about a snapshot rename conflict, so recent migrations were hand-written to match the generated style.

`npm run db:bundle` packages the SQL files for the Worker. `/api/setup/prepare` and the admin migration endpoint use the shared runner in `src/lib/migrations/service.ts`; migration files remain the only schema history to maintain. Build, deploy, preview, and development scripts generate the bundle before loading application code.

The setup path only ever initializes an empty database — it refuses to touch one that already has tables.

### Two runtimes, one code path

The app reaches every platform service through `getEnv()` (`src/lib/cloudflare.ts`). On Workers that is OpenNext's context. In the self-hosted runtime, `server/index.ts` builds an object with the same shape (`server/runtime/env.ts`: a D1-compatible wrapper over better-sqlite3, an R2-compatible file bucket, `EMAIL` over nodemailer or the Cloudflare Sending REST API, in-process queues, a WebSocket hub standing in for the Durable Object, a fixed-window rate limiter) and publishes it as `globalThis.__mailflareNodeEnv` before Next starts; `getNodeEnv()` in `src/lib/runtime.ts` returns it. Application code must not care which one it got. The few places that must differ check `isNodeRuntime(env)`: setup requirement checks, the self-update button, and domain provisioning, which without Cloudflare credentials records the zone as `"manual"` (`src/lib/domains/provision.ts`) so every Cloudflare call is a no-op and the DNS page lists records to set by hand. Inbound mail off Workers goes through `intakeIncomingMail` (`src/lib/email/intake.ts`) from either the SMTP listener (`server/runtime/smtp.ts`) or the signed `/api/inbound` webhook the relay Worker in `deploy/cloudflare-email-relay` calls. `npm run build:node` builds Next in Node mode and bundles the server with esbuild to `dist/server.mjs`; the Dockerfile runs that. Migrations are applied from `drizzle/migrations` at start (`server/runtime/migrate.ts`).

### JMAP lives in `src/lib/jmap/`

`handleJmapRequest` (`src/lib/jmap/handler.ts`) owns `/jmap/*` and `/.well-known/jmap`. It is framework-free (nothing it imports may reach for `getEnv`, `next/*` or a request context: it gets `env` passed in), so on Workers `worker.ts` serves it directly; the Next routes under `src/app/jmap/[[...segments]]` and `src/app/.well-known/jmap` only delegate to it and stay for the Node runtime, which never passes through `worker.ts`. Auth is an API key with the `jmap` scope (or `jmap-read`: `jmapAccess` in `access-utils.ts` sets `ctx.readOnly`, `processRequest` answers every method in `JMAP_WRITE_METHODS` with `accountReadOnly`, uploads get 403, and the session and `myRights` say so; a new write method must join that set) via `authenticateApiRequest` (`src/lib/api/key-auth.ts`, the Next-free core that `src/lib/api/auth.ts` now wraps). `Identity/get` builds every mailbox's sender addresses in one batch (`getMailboxDomainAddressesByMailbox`, sharing `composeMailboxDomainAddresses` with the one-mailbox `getMailboxDomainAddresses`). JMAP Mailbox ids encode `mailboxId`, `mailboxId~role` or `mailboxId~f~folderId` (`ids.ts`); `email-query.ts` maps filters onto `messages` columns, `email-objects.ts` builds Email objects from stored rows (no MIME parsing), and states are digests of counts (`state.ts`), which is why every `/changes` method answers `cannotCalculateChanges`.

`Email/set` create and `Email/import` share one insert (`insertDraft` in `emails.ts`) and one target rule (`resolveDraftsMailbox` in `email-import-utils.ts`): a new message goes into exactly one Drafts mailbox, never Inbox or a folder, because delivered mail is the inbound pipeline's job. A message with no From header (clients that compose MIME locally often leave it to the server, and `from` is optional on `Email/set` create) is filed under the target mailbox's own address via `resolveDraftSender` rather than rejected; `getAuthorizedSenderAddress` still vets the result. `Email/import` parses the uploaded blob with `parseRawMime`, stores the `Message-ID` in `providerMessageId` with its angle brackets (as inbound rows do) and keeps the uploaded bytes at `drafts/<messageId>.eml` in `rawR2Key`, so `readBlob` serves the client's own MIME back instead of the rebuilt minimal message; the `jmap-uploads/` object is deleted once claimed. `Email/copy` and `Email/parse` are still `emailUnsupported`.

`email-query.ts` answers the `header` filter from columns — `Message-ID` from `providerMessageId` (compared with and without angle brackets, since inbound rows store them and outbound rows do not), `In-Reply-To` from `inReplyTo`, `References` by a padded `LIKE` on the space-joined chain. Any other header name throws `unsupportedFilter` (RFC 8620 §5.5). Filter conditions must never be silently dropped: a client that de-duplicates with `header` would otherwise match every message in the mailbox.

`Email/query` has two paths over one WHERE/ORDER BY (`emailQueryParts` in `emails.ts`): a plain page (no `anchor`, no `collapseThreads`, integer `position >= 0`; `planEmailQueryPage` in `email-query-utils.ts`) is read with LIMIT/OFFSET plus a `count(*)` only for `calculateTotal`, and everything else, including `Email/queryChanges`, materialises the ordered list in `runEmailQuery`. Both stop at `QUERY_WINDOW` (10,000 rows), so they agree on ids, positions and totals; change one and the other must follow. Each call logs its argument shape (keys only) with `console.debug`. The `text` filter is the `messages_fts` predicate built by the search box's `buildFtsMatch` (word prefixes, quoted phrases, every word somewhere in subject/from/to/cc/bodies); only text with no letters or digits falls back to LIKE, and D1 rejects LIKE patterns over 50 bytes.

### Web Push rides the outbound queue

`src/lib/push/` sends new-mail notifications without the `web-push` package: `encrypt-utils.ts` (RFC 8291 aes128gcm) and `vapid-utils.ts` (RFC 8292 ES256 JWT) use Web Crypto only, so the same code runs on Workers and Node. Push is on only when `VAPID_PUBLIC_KEY` (uncompressed P-256 point, base64url), `VAPID_PRIVATE_KEY` (32-byte scalar, base64url) and `VAPID_SUBJECT` are all valid (`getPushConfig`). `notifyUsersOfNewMessage` calls `enqueuePushNotifications`, which asks each subscribed user's `RealtimeHub` for `/connections` and enqueues one `push.notify` job per user with no open socket onto `OUTBOUND_QUEUE` (v2 pages hold their socket only while shown: `realtimeStep` in `app.js` closes it on `visibilitychange` and reconnects and catches up when the page is shown again, #45); `processPushMessage` fans out to that user's `push_subscriptions` rows (migration 0036), first deleting unsent any row whose session is gone or expired or whose `vapid_key_id` (a short hash of the key it subscribed under) is not the current one, deletes on 404/410, and re-enqueues only a failing device (with `subscriptionId`/`attempt`) on 429/5xx instead of `msg.retry`, so other devices are not notified twice. Each row's `session_id` cascades from `sessions`, so `deleteSession` (sign-out) and `deleteUserSessions` remove it with no push code involved. Browsers subscribe through `POST /v2/push/subscribe`, `/v2/push/unsubscribe` and `/v2/push/check` (JSON, handled before the form parse; the pages call check on load and drop a browser subscription the server no longer has, so whoever signs in next starts with notifications off); `sw.js` shows a notification for every push, because Chrome requires one, which is why suppression is decided server-side.

### Password reset and MFA

`reset_email` on `users` is the destination for reset links (`src/lib/auth/password-reset.ts`); links are hashed, single-use, 30 minutes, and redeeming one revokes every session. Reset mail is sent by `sendSystemEmail` (`src/lib/email/system-mail.ts`), which writes straight to the send binding from the first admin mailbox on a sending-enabled domain, so nothing lands in Sent and no webhooks fire. If no domain can send, the request still returns 200 and a warning is logged. TOTP lives in `src/lib/auth/totp.ts` (RFC 6238 over Web Crypto, no dependency); the secret is stored on `users` at enrolment but only counts once `totp_enabled` is set by a verified code. A login with MFA returns `{ mfaRequired, challengeToken }` (`login_challenges`, 5 minutes) instead of a session, and `/api/auth/mfa/verify` finishes it with a TOTP or recovery code. Password changes and admin resets call `deleteUserSessions`.

### Search is an FTS5 index kept by triggers

`messages_fts` (migration 0030) is an external-content FTS5 table over `messages`; three triggers in the same migration keep it in sync on insert, update and delete, so no application code touches the index. `buildSearchConditions` in `src/lib/search/conditions.ts` turns the Gmail-style grammar (`src/lib/search/query-utils.ts`) into a `rowid IN (SELECT rowid FROM messages_fts WHERE messages_fts MATCH ?)` predicate plus plain column filters. Two consequences: the migration bundle is split with `splitSql` (`scripts/migration-bundle-utils.mjs`), which keeps trigger bodies whole; and the backup coverage check skips `messages_fts%`, since the shadow tables are derived and repopulate on restore. `wrangler d1 export` does not work on databases with virtual tables; the app's own JSON backup is unaffected.

### The v2 interface is server-rendered HTML

`/v2` is a second, gated interface: `src/app/v2/[[...segments]]/route.ts` only delegates to `handleV2Request` (`src/lib/v2/handler.ts`), which renders whole pages as HTML strings (no React) and answers POST actions with the next page to show. Those answers leave the address alone (`HX-Push-Url: false`) unless the view changes; a send answers with `HX-Replace-Url` when the composer's page (`/v2/drafts/<id>`, `/v2/compose`) is not the page shown, because a sent draft's address is gone (`historyHeaders` in `handler-utils.ts`). htmx (vendored at `public/v2-assets/htmx.min.js`) boosts links and forms and swaps only `#main`, refreshing `#nav` and `#toast` out of band, so the composer dock outside `#main` survives navigation. Its `htmx-config` sets `defaultSettleDelay: 0`: htmx wires a swapped-in page's `hx-` attributes, and `app.js` runs its page setup (which closes menus), only at settle, so any delay is a window in which a click on the new page is lost (#31). Back and Forward restore only `#main` (`hx-history-elt`, no history cache), and htmx drops everything else in the page it fetches, so the `htmx:historyRestore` handler in `app.js` swaps `#nav` from that same response and `syncClassicLinks` points both "Switch to classic" links at the page shown. `public/v2-assets/app.js` is plain JS with no build step: Gmail keyboard map, selection, frame sizing, composer autosave. While a reply is loading or a composer is open (and not left with Escape), single-character keys go to the composer instead of the keymap (`composerHoldingKeys`), so a stray letter cannot archive or delete the conversation being answered. Bump `ASSET_VERSION` in `src/lib/v2/render/layout.ts` when changing those assets. v2 is also an installable PWA: `public/manifest.webmanifest` (scope `/v2/`) and `public/sw.js`, which `app.js` registers from the `data-sw` URL on `<body>` (`SERVICE_WORKER_URL`, carrying `ASSET_VERSION` and the htmx version). The worker precaches exactly those versioned assets, so a bump also rolls the worker, and serves `/v2-assets/offline.html` when a full-page v2 navigation cannot reach the server and nothing is cached.

Offline reading and queued actions share `public/v2-assets/offline.js` (a `<script>` before `app.js`, and `importScripts` in the worker). Everything is keyed by the user id on `<body data-user>`: visited pages, opened `/v2/body/<id>` fragments (which name their owner in `X-Mailflare-User`) and attachments live in one `mf-user-<id>` cache, and storing anything for a user deletes every other user's cache. Pages are network-first; htmx-boosted navigations never pass through the worker, so `app.js` posts their documents to it (`store-page`) and turns boosted links into full navigations while offline. A page answered from the cache carries `data-cached-at`; once the browser is online, `refreshCachedPage` in `app.js` replays the outbox and reloads `#main` for any page kind (keeping scroll and expanded messages), retrying with backoff (`retryDelay`) while the server stays out of reach, so the banner (`bannerText`) says "Couldn't reach Mailflare" only after a try failed; a composer, selection or open menu in `#main` holds the reload. Failed `/v2/act` (forward actions only), `/v2/draft` and `/v2/send` requests go to an IndexedDB outbox and replay in order on `online`, on load, on Background Sync and when the realtime socket reconnects; a live page whose replay could not reach the server although the browser is online (the network up before the server is) drains again with `retryDelay` backoff (`drainRetryDelay`), since Background Sync's own retry is minutes away; replays carry `X-Mailflare-User` (the handler answers 409 for anyone else), and a send always saves its draft first and sends by `draftId`, which `/v2/send` refuses with 410 once the draft is gone (`draftForSend`), so a lost response cannot send twice. Discarding a composer deletes every outbox entry under its key (`ofComposer`) while holding the outbox lock, so an autosave in flight lands first; if the server may have a draft, `/v2/draft/discard` gets the draft id and the `composeKey` (a draft saved under the key alone is found by it), and a discard that cannot reach the server is queued as a `discard` entry. The worker cannot see a sign-out: `logoutClientSession` and the login page call `clearOfflineData` (`src/lib/auth/offline-data.ts`), whose names must match `offline.js`.

- Templates go through `html` in `src/lib/v2/html.ts`, which escapes every value; `raw` is only for markup built in `src/lib/v2`. Always quote attributes (`attr="${value}"`).
- Email HTML is never sanitised server-side (there is no parser on Workers); it renders in an `<iframe sandbox="allow-same-origin allow-popups…">` srcdoc with its own CSP, after `neutralizeEmailHtml` renames active tags. Pages send a strict CSP (`script-src 'self'`), which is what keeps HTML in the contenteditable composer inert. Reply and forward quotes are stored as escaped text for the same reason.
- Data access is in `src/lib/v2/data/` with lean column lists (the classic list API loads every body). Lists read `conversation_views` (migration 0033): one row per mailbox, view (`inbox`, `sent`, `archive`, `spam`, `trash`, `all`, `starred`, `folder:<id>`) and conversation, maintained by triggers on `messages` like `messages_fts`, so nothing else has to update it. `memberInView` in `list-utils.ts` must stay in step with the trigger predicates. Searches and drafts still group messages at read time; `coalesce(thread_id, id)` is backed by an expression index, so queries must spell it exactly that way. `resolveActionTargets` + `pickActionTargets` decide which messages an action on a conversation touches. Mutations reuse `applyMessageAction` (`src/lib/messages/actions.ts`), shared with `/api/messages/bulk`; it updates statuses in one batch and leaves audit rows and spam training to `runAfterResponse`.
- List actions are optimistic: `app.js` removes or restyles the rows, posts with `partial=1`, and gets back only `#nav` and `#toast`; a 422 makes it reload the list. The signed-in user and their mailboxes are cached per isolate for 15 s (`loadIdentity` in `handler.ts`).
- Auth is the `ep_session` cookie; POSTs must pass the same-origin check. Preferences live in cookies: `mf_theme`, `mf_mb` (mailbox scope), `mf_tz` (set by app.js), `mf_ui` (last interface chosen via `/v2/switch`, which `homePathForRequest` uses for the post-login redirect).
- Touch and small screens are CSS plus one self-contained section of `app.js`. Below 900px menus and the message details panel are bottom sheets over `.scrim`, and an open sheet or the drawer holds one history entry (`{ mfSheet: true }`, same URL) so Back closes it: `app.js` wraps htmx's `window.onpopstate` (installed on DOMContentLoaded, so the wrapper must be too) to swallow that popstate, steps back off the entry when the sheet closes another way, and turns htmx's push into a replace when a sheet leads to a new page; under `pointer: coarse` controls are 44px, rows swipe (right archive or back to Inbox, left delete, taken from the row's own hover buttons and run through `actOnList`) and lists pull to refresh. Recipient fields become chips on every device (a comma, semicolon, Enter, or a space after a complete address finishes one; the classic composer's `splitTypedRecipients` follows the same rule, and `tests/recipient-chips.test.mjs` holds both to one table): a hidden input keeps the field's `name`, so drafts, sending and validation still read one comma-separated value, and code that writes or focuses a recipient field goes through `recipientSet` / `recipientInput` on that hidden input. From 900 to 1199px the sidebar is an icon rail and a thread page fetches its list into a `.split-list` pane beside `.page` (outside it, so selection and `rows()` ignore it). The section's DOM-free helpers sit between `pure:start`/`pure:end` markers, which `tests/v2-touch.test.mjs` runs on their own.

### Access control

Two independent auth surfaces:

- **Session cookie** (`ep_session`) — `getCurrentUser` / `requireUser` in `src/lib/auth/cookies.ts`, backed by `src/lib/auth/session.ts`. Used by dashboard/admin API routes. `requireUser` *throws*, which Next surfaces as a 500; prefer `requireSessionUser` from `src/lib/api/auth.ts`, which returns a proper 401 response. Most older routes still use `requireUser` and 500 on unauthenticated requests.
- **API key bearer token** — `authenticateApiKey` + `requireScope` in `src/lib/api/auth.ts`, used by the public `/api/v1/*` surface (JMAP also takes the key as a Basic password). A key is verified by its SHA-256 digest (`api_keys.key_digest`, migration 0039): one indexed query joined to `users`, no bcrypt. Rows minted before 0039 have no digest; a digest miss falls back to the prefix lookup and bcrypt compare over those rows only, and a match writes the digest (lazy upgrade). New keys still store a bcrypt `key_hash` (NOT NULL, and it keeps them valid under an older build). `lastUsedAt` is written at most once a minute per key, skipped in JS when fresh. Nothing about a key is cached between requests, so deleting the row revokes it on the next one.

Mailbox authorization is separate from user role and goes through `src/lib/mailboxes/access.ts` (`getMailboxAccessLevel`, `listAccessibleMailboxes`, `listAccessibleMailboxIds`), which accounts for ownership, the `mailbox_access` sharing table, and admin role. Message queries scope by accessible mailbox IDs, not by `userId` — see `src/app/api/messages/route.ts` for the canonical pattern.

### Folders are mostly virtual

`messages.status` is a free-text column driving the folder views: `received` (inbox), `sent`, `draft`, `spam`, `trash`, `archived`. Orthogonal to that are `starred`, `snoozedUntil`, and `folderId` (user-created folders in the `folders` table). A "folder" route under `src/app/(dashboard)/` is usually a status filter, not a table.

### Branding

There is no license gating: custom branding, account management, forwarding and shared mailboxes are always available (admin-only where the role says so). The `license_settings` table is left over from the removed Paymug licensing and is no longer read; it stays in the schema and backups only because dropping it would need a migration.

Branding carries into the installed v2 app. Without custom branding v2 links the static `/manifest.webmanifest` and icons; with it, `brandingHead` (`src/lib/branding/install-utils.ts`) points at `/api/branding/manifest` and `/api/branding/icon/<192|512|maskable-512|apple-touch>`, versioned by `app_settings.updated_at`. Neither runtime can resize images, so the admin branding page renders those PNGs with a canvas (`install-icons.ts`) and the API checks each one's IHDR size; the icon routes always answer, falling back to the packaged file of the same size. v2 pages and push notices read branding through `getCachedBranding` (15 s per isolate), so a page render does not query the settings row each time.

### Self-update

The admin overview dispatches `deploy-update.yml` (constant in `src/app/api/admin/update/utils.ts`) in the installation repo, which merges the upstream default branch and pushes it. It does not migrate, build, or deploy; the connected Cloudflare Git integration deploys the push. The admin update card separately reports and applies pending D1 migrations through the Worker binding.

## Conventions

- Tabs for indentation. `@/*` maps to `src/*`.
- Types and pure helpers are split out of components and modules into sibling `*-types.d.ts` and `*-utils.ts` files (41 and 27 of them respectively). Follow this when adding anything non-trivial.
- Server code reaches bindings through `getEnv()` / `getEnvAsync()` in `src/lib/cloudflare.ts`, then `getDb(env)` from `src/db`. Never import `getCloudflareContext` directly.
- API routes return `NextResponse.json({ error: "..." }, { status })` for failures; there is no shared error envelope helper.
- UI is Tailwind v4 + shadcn/Radix primitives in `src/components/ui/`. `DialogContent` caps itself at `max-h-[calc(100dvh-4rem)]` and scrolls, so a tall dialog keeps its submit button reachable on a phone; hand-rolled `fixed inset-0` modals need the same two classes.
- `cloudflare-env.d.ts` is generated (500KB) — regenerate with `cf-typegen`, never hand-edit.

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
