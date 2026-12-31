# Maypop SDK and publishing

Use this reference for architecture, implementation planning, compatibility assessment, or publication. It is a capability map, not a substitute for the current typed SDK contract.

## SDK lifecycle

This reference follows the current Maypop SDK. The browser SDK is published as `@basilica-digital/maypop-sdk` and is also available as a hosted script served from the Maypop API host, not from the app's own origin: `<script src="https://api.app.maypop.ai/sdk/v1.js"></script>`. A relative `/sdk/v1.js` returns 404. Both forms expose the same `maypop` object. The host does not inject it: `window.maypop` exists only after the app imports the package or loads the script, so an app that uses any SDK feature, deep links included, installs it first. Never read a `window.maypop` the app did not load.

Always wait for the host handshake:

```js
await maypop.ready();
```

Only then read identity, mode, permissions, theme, or other capabilities. The session is real in Studio preview as well as in a published app; preview writes are not disposable mocks.

This differs from the local framework host described below. Studio preview is attached to real Maypop services; the default sandbox uses development-only identity, audience, KV, Drive, MCP, sharing, and notification behavior on the developer's machine. Hybrid and connected modes can opt into authenticated services.

Exact types and signatures are defined by the current SDK declarations. Before implementing a capability, inspect a package-based app's installed `@basilica-digital/maypop-sdk` types, a locally provided SDK source, or the host's `/sdk/v1.d.ts`. Do not guess.

## Capability map

| Surface | Purpose | Important semantics |
| --- | --- | --- |
| `maypop.user`, `maypop.mode`, `maypop.permissions`, `maypop.standalone` | Viewer identity, access, and standalone detection | Identity is pseudonymous and app-scoped; permissions can change at runtime; `signOut()` is standalone-scoped |
| `maypop.app` | Which app this is (`app.id`) | `null` until `ready()`; the id is the app's own, never a group's |
| `maypop.on(event, handler)` | Changes after load: `sessionchange`, `modechange`, `revoked`, `themechange`, `languagechange`, `ownedchange`, `writerefused` | Returns an unsubscribe function; re-read the matching property in the handler. `writerefused` instead receives the refused `key`, `value` and `reason` |
| `maypop.theme` | Maypop's `"light"` or `"dark"` theme | Already mirrored to `<html data-theme>` and `color-scheme`, so style with CSS; read it, with `themechange`, only for canvas and charts. `<html data-maypop-theme="manual">` keeps an app's own fixed theme |
| `maypop.setAmbientColor([r, g, b])` | The color Maypop glows behind the app | Only canvas-drawn apps need it, since Maypop reads the color of other apps itself; channels are 0–255 and `null` hands the choice back |
| `maypop.preview` | `true` only in a live thumbnail on a Maypop discovery card | There is no session there: `user` is `null`, KV reads are empty and other calls reject, so render a good-looking empty state. Not the Studio preview, and not `maypop.session.isPreview` |
| `maypop.kv` | JSON-serializable persistent records | One shared store per app; subscribe for rendered/live state |
| `maypop.drive` | Durable app files | Store file identity or content id, not temporary signed or object URLs |
| `maypop.ai` | Decisions (`decide`), chat and streaming, image, video, audio, and transcription calls | Uses platform access; capability and limits belong to the viewer/session |
| `maypop.agent` | Persistent or ephemeral conversational agents with tools | Give agents explicit tools over app data rather than implicit authority |
| `maypop.members()` | App roster and recent activity | Roster belongs to the app's whole audience, not one group |
| `maypop.apps` | Ask the host to open another known app | Does not enumerate apps; host may refuse |
| `maypop.multiplayer` | Ephemeral rooms and peer-to-peer sessions | Use KV for durable state; use multiplayer for session state or low-latency traffic |
| `maypop.mcp` | User-connected external services | Discover servers and tool schemas at runtime; never hardcode ids or credentials |
| `maypop.link` | Deep links into this app (`to`) and server-side URL previews (`unfurl`) | `unfurl` is useful where iframe CORS prevents fetching arbitrary pages |
| `maypop.share` | Maypop's Share card for a deep link, or the main screen without a `path`: send to a chat, copy, or the device share sheet | Unavailable in the Studio preview of an unpublished draft |
| `maypop.haptics` | Short tactile feedback (`impact`, `selection`, `notification`) | Native haptics in Maypop's phone apps, a short vibration in browsers that support it, nothing elsewhere; never throws |
| `maypop.notify` | Notification topic subscriptions (`list`, `subscribe`, `unsubscribe`) and legacy direct sends | Direct client sends are refused except on older private apps without server functions; use topic subscriptions and send from a server function |
| `maypop.functions` | Invoke and inspect server functions (`list`, `invoke`, `status`, `stats`) | Synchronous invocations return a discriminated outcome on `status`, including `rate_limited`; write handlers with [functions.md](functions.md) |
| `maypop.purchase`, `products`, `owned` | Sell the app's products through Maypop's purchase sheet and read what the viewer owns | Preview, requires Pro and payouts: read Selling below before using |

## Integration availability

Use SDK v1.9.0 or later and call `maypop.mcp.discover()` after `maypop.ready()` to check integration availability before offering a dependent action. Its `available` entries have an `id` and may have a service-kind `need`; its `unavailable` entries have a `need` and a `reason`. A need identifies a catalog toolkit or a custom server host, and an available entry's need can be absent. Do not assume discovery provides an account name or a label for every available entry.

Each server and available entry has a `scope`: `shared` is an app admin's connection used for everyone, `personal` is the viewer's own account. When the app should act as each person (their own inbox, calendar or tracker), call `maypop.mcp.request({ toolkit or host, reason })` from a tap: it resolves `{ status: "connected", server }` at once when the viewer already linked one, otherwise after Maypop's connect sheet, or `cancelled` / `unavailable`. At the app's own address the sheet opens on Maypop in a popup; on phones or with popups blocked it takes over the tab and the page reloads on return, so check `servers({ scope: "personal" })` on load instead of relying only on the promise. Filter with `servers({ scope: "personal" })` or `tools({ scope: "personal" })`. Never ask the viewer for credentials, and do not fall back to the shared connection unless you pass `allowSharedFallback: true`. In `.maypop/local/mcp.json`, a server with `"scope": "personal"` appears only after `request()` connects it.

Availability can change after discovery. Handle failures when listing or calling tools as well: import `isIntegrationUnavailableError` from `@basilica-digital/maypop-sdk` to recognize the typed error, whose code is `maypop/integration-unavailable`. Treat other errors separately. Inspect the installed SDK declarations for the current API.

When an integration is unavailable, explain which feature is affected in plain language and suggest asking an app admin to reconnect the integration or link a replacement. For example: “This feature is unavailable because its integration is disconnected. Ask an app admin to reconnect it or link a replacement.” Keep unrelated features usable, and check availability again when the person retries. Never ask anyone for passwords, API keys, tokens, or other credentials; connection and authorization belong in Maypop's integration flow.

Availability reasons describe the integration's state, not its owner's identity or account details. Do not infer or expose those details. A retained integration need can also reflect an intentional unlink, so avoid presenting every reason as a service outage.

## Deep links

A deep link opens the app on one screen: a list, a record, a result. The app is always loaded at its entry file; the screen arrives as a site-relative path such as `/item/42`, delivered in the iframe's `location.hash` and as `maypop.launchPath`. Opening the link needs the same access as opening the app. An app that hands out links imports the SDK even when it uses nothing else from it; without it there is no `link.to`, and any fallback built from `location` copies the preview's own origin, which nobody else can open.

- Open on that screen in the first render. `maypop.launchPath` is set the moment the SDK loads, before `maypop.ready()`, so use it as the initial state or the router's initial location: `useState(() => photoIdFrom(maypop.launchPath))`, not an effect that waits for `ready()` and then navigates, which paints the first screen and then jumps. A hash router picks it up on its own; a path-based router never sees it in the URL. Load the screen's data after `ready()` as usual, showing that screen's own loading state.
- Build links with `maypop.link.to(path)`. It is synchronous, so a share button can write it straight to the clipboard inside the click (`navigator.clipboard.writeText(maypop.link.to("/item/42"))`) or pass it to `navigator.share`. `maypop.link.to()` with no path, or `"/"`, is the app's own link to its main screen. Never assemble the URL from `location`, the app id, or a hardcoded host, and never fall back to them when `link.to` throws: the app runs on a different origin from the link, so that URL leaks the app's own domain. The SDK rewrites the app's own address in `navigator.share` and `navigator.clipboard.writeText` to the app's link as a safety net, but only `link.to` names a screen reliably.
- Use `maypop.share({ path, title, text })` from a tap to open Maypop's Share card, where people send the page to a Maypop chat, copy its link, or go on to the device's share sheet. `text` (or `title`) becomes the suggested note, so write it as something the sharer would say. Pass a `path` whenever the person is sharing a specific thing; omit it only when the main screen is the right destination, such as "Invite friends to play". An `undefined` path also shares the main screen, so make sure the record id exists before building `path`. On the app's own public address it opens the browser's share sheet instead. It rejects with `maypop/share-unavailable` and an end-user message in the Studio preview of an unpublished draft; show that message.
- Use the same path in `maypop.notify({ path })` so a notification opens the screen it is about.
- Make every path the app hands out resolvable from a cold start: the record id must be in the path, not in memory or `localStorage`, and a missing or forbidden record should land on a useful screen instead of a blank one.

The local host opens deep links the way Maypop does, so a link that lands correctly in development lands correctly once published.

## Haptics

Use `maypop.haptics` to make key moments in a game or interactive app felt on a phone. It needs an SDK whose declarations include `haptics`; check the installed types first.

- `impact(style)` for something landing, snapping or colliding (`light`, `medium`, `heavy`, `rigid`, `soft`; `medium` by default), `selection()` for moving between choices, and `notification("success" | "warning" | "error")` for how an action turned out.
- Call it after `maypop.ready()`, from the same code that shows the result. It returns at once, never throws and reports nothing, so do not feature-detect, await or wrap it.
- Pick a few moments: a meaningful tap, a match, a level win, an error. Never fire it every frame, on scroll or on every tap; calls made before about 50 ms have passed since the last haptic ended are dropped.
- Never make it the only feedback. iPhone browsers and desktops play nothing, so pair it with a visible change.

## Authentication and authorization

Do not build a second login page, password flow, or Google/social authentication by default. The Maypop host owns account authentication and the SDK provides the current app-scoped viewer. The surrounding Maypop shell already exposes global account identity, so do not add a redundant account menu merely to show who is logged in.

Treat SDK roles as presentation hints. Gate mutation controls on current mode or scopes, handle permission failures, and let the Maypop backend enforce authorization. Listen for session or mode changes when a long-lived UI needs to react.

Anonymous link visitors can be read-only even when signing in would grant write access. When `maypop.mode === "read-only" && maypop.signInRequired`, offer a contextual write action (for example, "Sign in to save") that calls `maypop.signIn()`; do not collect credentials inside the app, and do not show a write prompt when signing in would leave the session read-only.

Gate any header Sign in or Sign out button on `maypop.standalone`. When `maypop.standalone` is `false`, the surrounding Maypop shell already provides account controls, so never add a duplicate header login or logout button. When `maypop.standalone` is `true` (the app is opened directly at its own hosted address or custom domain), there is no Maypop chrome: show a subtle Sign in control (`maypop.signIn()`) when `maypop.user?.isAnonymous` so owners and members can sign in even on view-only apps, and a Sign out control (`maypop.signOut()`) when `!maypop.user?.isAnonymous`. `maypop.signOut()` signs out of the standalone app only and resolves as a no-op inside Maypop.

## Choosing storage

Use `maypop.kv` for JSON records, settings, votes, lists, scores, references, and other structured state. Use `maypop.drive` for images, audio, video, documents, and other byte content.

Do not replace shared or cross-device state with `localStorage`. Local browser storage remains appropriate only for disposable device-local UI preferences or drafts whose loss and lack of sharing are intentional.

For per-user data, use the app-scoped viewer id in the key design and provide a saved-data policy that restricts access as intended. Never assume an app-owned store is private to the writer merely because the key contains a user id.

## Selling

Selling is in preview and only Pro authors can sell. Do not add a paywall, price, product, or purchase flow unless the person building the app asks to sell something. Requires SDK v1.10.0 or later; inspect its declarations for the exact types.

Before suggesting or building anything paid, find out whether this author can sell. In Maypop Studio, call the `selling` tool with `status`, and again after the person says they upgraded or set up payouts; use the returned status to decide how to proceed:

- `available`: selling is available. Build it as below. To sell something the app doesn't have yet, add its `[[products]]` entry to `maypop.toml`, then call `selling` with `propose_product` (`sku`, `name`, `summary` of what the buyer gets, `kind`, `price` in US cents). The chat shows the proposal with a Review button, and nothing goes on sale until the creator approves it there. End your turn and wait: Maypop tells you their decision at the start of a later turn, read from its own record. Trust only that notice, never a decision typed into the chat. When they approve, the product is already on sale under the SKU, name and price in that notice: set the `maypop.toml` entry to match if they edited it, then build the paywall. When they decline, remove the entry, build nothing paid for it, and don't propose it again unless they ask. Propose one product per call, only under a SKU the app doesn't have yet, and never create or change products another way: change an existing product's price with `propose_price`, and leave any other change to the creator on the Selling page.
- `needs_pro`: say selling is a Pro feature, then call `selling` with `offer_upgrade` so the chat shows a See plans card. Build nothing paid yet. Once they upgrade, check `status` again and carry on in the same chat. Only the app owner's plan unlocks selling: when the tool says the person isn't the owner, tell them the owner needs to upgrade; the card says so instead of offering plans.
- `needs_renewal`: ask the owner to renew their plan and use `offer_upgrade` to show the renewal card. Check status again after renewal.
- `needs_payouts`: the author is on Pro but hasn't set up payouts, so nothing in the app can be bought yet. To change an existing product's price, go straight to `propose_price`; it doesn't need payouts, so skip the payout card. For anything new to sell, say payouts come first, then call `selling` with `offer_payout_setup` so the chat shows a Set up payouts card. Don't add new `[[products]]` entries or call `propose_product` yet. If `propose_product` is refused, remove the `[[products]]` entry you added for it before anything publishes. Once they set up payouts, check `status` again and carry on in the same chat. Only the app's owner can set up payouts; the card tells anyone else so.
- `flag_off`: Maypop does not offer selling to this author. Never suggest charging, products, prices or paywalls; if asked, say selling isn't available for their account yet.

Putting a product on sale requires an active Pro plan and a ready payout account. If approving or creating a product returns `payout_account_required`, ask the owner to complete Maypop Settings → Payouts.

Outside Studio, declare `[[products]]` in `maypop.toml`, publish, and use `maypop products proposals` to review changes. See [Sell products](cli.md#sell-products) for the schema and approval commands. `maypop.purchase()`, `maypop.products()`, and `maypop.owned()` return `unavailable` where selling is off.

Gate paid data in `.maypop/kv-policy.json`. This example lets everyone read
the free keys, buyers read the premium keys, and the author edit premium keys.

```json
{
  "schemaVersion": 1,
  "mode": "advanced",
  "rules": [
    { "key": "free/**", "actions": ["read", "sync"], "roles": ["guest", "user", "admin", "owner"] },
    { "key": "premium/**", "actions": ["read", "sync"], "entitlement": "premium" },
    { "key": "premium/**", "actions": ["read", "sync", "create", "update", "delete"], "roles": ["owner"] }
  ]
}
```

Each rule must name exactly one of `roles` and `entitlement`. Both or neither
fails validation. An entitlement names the product SKU. KV's optional `owner`
predicate is `{ "source": "entryAuthor" }` or
`{ "source": "jsonPointer", "pointer": "/ownerId" }`. Advanced policies deny
unlisted access. Add all other paths the app needs, including
`~chat/{memberId}/**` if it uses agents.

Policy roles `"owner"`, `"admin"`, `"user"`, and `"guest"` match SDK viewer
roles `"admin"`, `"editor"`, `"writer"`, and `"reader"`, respectively. Keep
paid secrets out of client code, seed data, and public keys. Show an author-only
editor when `maypop.user?.role === "admin"` and save with
`await maypop.kv.set("premium/reveal", value)`.

Use the same manifest shape in `.maypop/drive-policy.json`, with `name` in
place of `key`. Drive actions omit `sync`, and its optional owner predicate
supports `entryAuthor`.

```json
{
  "schemaVersion": 1,
  "mode": "advanced",
  "rules": [
    { "name": "premium/**", "actions": ["read"], "entitlement": "premium" },
    { "name": "premium/**", "actions": ["read", "create", "update", "delete"], "roles": ["owner"] }
  ]
}
```

Wire the purchase button and subscriptions after the SDK is ready. Here
`renderOffer`, `renderOwnership`, `renderPremium`, and `handlePurchase`
are app UI functions.

```js
await maypop.ready();
const refreshOwnership = async () => renderOwnership(await maypop.owned());
maypop.on("ownedchange", refreshOwnership);
maypop.kv.subscribe("premium/", renderPremium);
await refreshOwnership();

const catalog = await maypop.products();
if (catalog.status === "available") {
  const product = catalog.products.find(({ sku }) => sku === "premium");
  if (product) {
    renderOffer(product, async () => handlePurchase(await maypop.purchase(product.id)));
  }
}
```

- Subscribe to the paid keys. They sync to a buyer once the purchase lands and leave when ownership ends, so the UI follows without a reload.
- Use `owned()` and the `"ownedchange"` event only to decide what the screen shows. Product names, prices and ids come from `products()`; never hardcode a price. Products and their SKUs are defined by the app's author outside the app.
- Call `purchase(product.id)` (a product's SKU works too) only from a button the viewer pressed, and switch on the result's `status`:
  - `purchased`: unlock by reading the data again; it also answers when the viewer already owned it.
  - `cancelled`: leave the offer as it was; never call `purchase()` again on your own.
  - `pending`: the viewer may already have paid. Say the payment is processing, hide the offer, and wait for `"ownedchange"`. Never retry or offer the product again.
  - `unavailable`: show no paywall or a short note. `reason` `platform` is the iOS or Android app: say buying is not available here and never link or point to another place to buy. `error` may work later.
- Plan tiers: when the author groups monthly products as tiers of one plan (such as Basic and Premium), offer every tier and call `purchase()` with the one the viewer picks, even while they hold another; Maypop upgrades or downgrades their one subscription. A higher tier owns every lower tier's SKU, so gate each feature on the lowest tier that includes it.
- Purchases work only in the published app on the web. Studio's preview and the local framework host answer `unavailable`. Local `strictStorage` accepts entitlement rules, but local viewers hold no SKUs. Verify buyer access in the published web app.

## Choosing an AI call

Use `maypop.ai.decide()` when the answer is one of a fixed set: classify input, route a message to a screen, gate a destructive action, or verify and rank something a chat model produced. It is also the answer to any request phrased as a classifier, intent detector, guardrail, moderation or safety check, triage, sentiment or quality score, confidence or calibrated probability, relevance ranking, or duplicate check, and to any request that names the model behind it: Gemini Decision, Jev, a System One model, RLCD (reinforcement learning for calibrated decisions), a noul, or OpenRouter's decisions endpoint. It asks a decision model closed questions (yes/no, pick one, rate on an ordered scale) about a `state` and resolves with typed answers and calibrated probabilities. `state` can be text, JSON, or an array mixing text with `image_url` and `video_url` parts; a video must be an inline `data:video/mp4;base64,...` URL (mp4, mpeg, mov or webm), and the whole request must stay under 24 MiB. Expect roughly 70–500 ms per call and a small fraction of a chat call's cost, so it can run on every interaction without an explicit user gesture. It never returns free text and does not stream; there is no `model` field because the platform pins the decision model. The upstream model is in preview, so new optional response fields may appear.

Use `maypop.ai.chat()` or `maypop.ai.stream()` for generated text, and `maypop.agent` when the assistant needs tools over app data or a persistent conversation. Do not ask a chat model for a JSON label, boolean, or score; that is a decision. Pair the two: decide first, then generate.

Generated text is markdown. Render it with a markdown library (`react-markdown` with `remark-gfm` in React), re-rendering the growing text while it streams. Never show it raw, never hand-roll a parser, and keep raw HTML disabled.

Tune each probability threshold to the cost of that mistake rather than 0.5: act on a low probability when gating something irreversible, and require a high one before auto-applying a label the user cannot easily undo. When a `choice` answer's top two `probabilities` are close, show both or ask instead of picking silently.

`decide` is gated by the same `ai:use` scope and limits as `chat`, so it fails with the same `maypop/ai-limit`, `maypop/sign-in-required`, and `maypop/forbidden` errors. The pure local sandbox never grants `ai:use`; test decisions in hybrid mode with the `ai` remote capability.

## Develop with the local host

The `@basilica-digital/maypop-sdk` package includes local host integrations for Vite, Rsbuild, and Next.js. They let an app use the normal SDK handshake and exercise identity, members, KV, Drive, agents, multiplayer, MCP, sharing, and notification inspection through the framework's ordinary development server. CLI authentication, `maypop init`, and deployment are not required for the default local loop.

Inspect the project's manifest and lockfile first. If the SDK is absent, or its installed declarations lack something the app needs, install or update it with the project's existing package manager so the manifest and lockfile stay in sync. Keep it as an application dependency when browser code imports it. For example, this installs the newest compatible release:

```sh
pnpm add @basilica-digital/maypop-sdk@^1.4.0
```

Use the equivalent `npm`, Yarn, or Bun command when that is what the project already uses. Do not introduce a second package manager merely to add the SDK.

Application code does not need a sandbox branch:

```ts
import { maypop } from "@basilica-digital/maypop-sdk";

await maypop.ready();
const records = await maypop.kv.list({ prefix: "record/" });
```

Configure the matching development host.

### Vite

```ts
import { maypop } from "@basilica-digital/maypop-sdk/vite";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [maypop()],
});
```

### Rsbuild

```ts
import { defineConfig } from "@rsbuild/core";
import { maypop } from "@basilica-digital/maypop-sdk/rsbuild";

export default defineConfig({
  plugins: [maypop()],
});
```

### Next.js

```ts
import { withMaypop } from "@basilica-digital/maypop-sdk/next";

export default withMaypop({
  output: "export",
});
```

`withMaypop` adds its proxy only during `next dev`; production builds retain the static-export configuration. The Vite and Rsbuild plugins likewise apply only to their development servers. Run the framework's normal development command and open its normal URL. The local Maypop host wraps the app.

The default sandbox viewer is a synthetic signed-in admin named `Developer`. State for this machine persists across server restarts in `.maypop/local/`:

- `.maypop/local/config.json` for the generated app and viewer identity.
- `.maypop/local/kv.json` for KV data.
- `.maypop/local/drive/` for Drive metadata and file bytes.
- `.maypop/local/notifications.json` for captured notification sends.
- `.maypop/local/dev.json` and `.maypop/local/mcp.json`, described below, and the development server's lock.

The development server creates `.maypop/local/` with its own `.gitignore`, so it stays out of Git without any entry in the project's `.gitignore`; `maypop init` also writes `.maypop/.gitignore` with `/local/`. Never ignore the whole `.maypop/` directory: `.maypop/kv-policy.json` and `.maypop/publish/` are committed app source. SDK v1.3 moves state that older versions left directly in `.maypop/` into `.maypop/local/` on first run; if an old `.maypop/.lock` was committed, untrack it with `git rm --cached .maypop/.lock`.

Vite and Rsbuild accept sandbox options directly. Next.js accepts them as the second `withMaypop` argument:

```ts
maypop({ username: "Alice", dataDirectory: ".maypop/alice" });
withMaypop(nextConfig, { username: "Alice", dataDirectory: ".maypop/alice" });
```

Use separate data directories to test isolated local identities or datasets. One directory cannot be written by two development servers at once.

The local host provides configurable identity and audience fixtures, KV, Drive, mock MCP tools, a local Share card, and captured notifications. Open `/_maypop/notifications` to inspect whom each `maypop.notify()` call addressed, its content, and its deep link. Captured calls never prove real delivery.

Use `.maypop/local/dev.json` in sandbox mode to exercise read-only, anonymous, and signed-in flows without application-only branches:

```json
{
  "mode": "sandbox",
  "viewer": {
    "username": "Guest",
    "role": "reader",
    "anonymous": true,
    "signInGrantsWrite": true,
    "signedInUsername": "Alice",
    "signedInRole": "writer"
  },
  "members": [
    { "username": "Bob", "role": "editor", "connected": true }
  ],
  "guestCount": 2,
  "strictStorage": true
}
```

`viewer.session` picks the session a signed-in viewer gets: `"member"`, or `"guest"` for someone who opened a public app from its link. Server functions with `access = "member"` refuse a guest. It defaults to `"member"`, or to `"guest"` for an anonymous viewer whose `signedInRole` is `"writer"`.

When `signInGrantsWrite` is true, the normal SDK sign-in request transitions the local fixture and reloads the app. Set `"standalone": true` in `.maypop/local/dev.json` to simulate `maypop.standalone` and exercise `maypop.signIn()` and `maypop.signOut()` locally. Local KV writes always validate production size limits; `strictStorage` additionally applies the committed `.maypop/kv-policy.json` rules. Without it, sandbox storage remains permissive except for the viewer's read or write scope.

Mock MCP servers live in developer-local `.maypop/local/mcp.json`. Define each server's id, name, mock URL, and tools plus an optional static `result`; calls without one echo their arguments. This is for deterministic local integration testing, not emulating real external services.

The local Share card clearly labels its URL as unpublished. Notification deep links can be reopened inside the local host from the inspector. These simulators validate app behavior but not Maypop delivery or host-shell presentation.

### Authenticated and connected development

`.maypop/local/dev.json` is a developer-local opt-in that stays out of Git. Never put credentials in it: its mode can use a developer's AI allowance or real app data.

Hybrid mode keeps KV and Drive local while forwarding selected capabilities through a valid CLI profile. Confirm the selected profile with `maypop status`; run `maypop auth` only when that check reports no valid authentication:

```json
{
  "mode": "hybrid",
  "profile": "dev",
  "remoteCapabilities": ["ai", "members", "link", "mcp", "multiplayer"],
  "notifications": "inspect"
}
```

`ai` covers chat, streaming, decisions, images, video, audio, transcription, and agent model calls and consumes the selected account's real allowance. Agent execution stays in the local page while its model calls use the authenticated AI capability. `members` reads the real app roster. `link` performs server-side URL unfurling. `mcp` exposes the app's real linked integrations; connect and link them with `maypop mcp connect` and `maypop mcp link`. `multiplayer` uses the real ephemeral room service and also exposes the real member roster needed for peer display. KV, Drive, sharing, and notifications remain local. Do not configure real `mcp` and `.maypop/local/mcp.json` fixtures together in hybrid mode.

Connected mode skips local KV/Drive initialization and sends the app API surface to the real app while preserving the local host handshake:

```json
{
  "mode": "connected",
  "profile": "dev",
  "notifications": "inspect"
}
```

The repository must already be connected by `maypop init`, and the selected profile must have access to the app. Confirm that profile with `maypop status` before starting connected development; authenticate only if the check fails. Omit `profile` to use normal CLI selection, including `MAYPOP_PROFILE` and repository API URL matching. The Node development host reads the owner-only CLI profile store, mints an app-scoped session itself, and never exposes the long-lived CLI credential or refresh token to the iframe. Connected mode forwards linked MCP discovery and tool calls with the rest of the app API without another capability flag.

Real notification delivery requires connected mode plus `"notifications": "live"`. Use `"disabled"` to remove notification permission. The safe default in every mode is `"inspect"`.

Capabilities that require navigation in the surrounding Maypop product shell, such as `maypop.apps.open()` and opening group settings, remain unavailable locally. Treat that as supported degradation and verify those interactions in Maypop before release.

The local sandbox is development tooling, not a security boundary. Bind the development server only to a trusted interface unless the project is safe to expose.

## Build compatibility

Maypop publishes static output. Current CLI adapters include Vite, Rsbuild, Next.js static export, and plain static files. Read [cli.md](cli.md) for authentication, initialization, `maypop.toml`, metadata application, profiles, and publication commands.

For Next.js, the production configuration must use static export:

```ts
const nextConfig = {
  output: "export",
};
```

The expected output is static files, normally under `out/`. A `.next` server build is not publishable as a Maypop app. Route handlers, server actions, SSR, middleware, and other server-runtime features must be removed, replaced, or hosted elsewhere.

## Compatibility decision

Classify a project using these outcomes:

### Already compatible

The production output is static, browser-only, and contains no required server behavior. It may publish directly after build verification.

### Convertible to Maypop-native

The UI is browser-compatible, and server responsibilities map cleanly to Maypop identity, KV, Drive, AI, agents, multiplayer, MCP, sharing, or notifications. Explain the data-model and permission changes before editing.

### Requires a separate backend or product redesign

The app depends on arbitrary SQL queries, trusted secret-bearing operations, background jobs, inbound webhooks, custom server libraries, or server rendering that cannot become static. Keep those services external or change the product behavior; `maypop.toml` alone does not solve them.

## Verification

At minimum, verify:

- The normal development server loads the app through the local Maypop host when framework bindings are configured.
- Local identity, KV, and Drive behavior survives a development-server restart when persistence matters.
- The configured build creates the declared static entry file.
- Direct navigation and asset paths work from the published routing model.
- No required feature calls an unavailable local server route.
- SDK initialization waits for readiness and handles read-only sessions.
- Shared data and file behavior use the intended app-wide or per-user policy.
- Optional AI, agent, multiplayer, integration, share, and notification features work in the intended sandbox, hybrid, or connected mode and fail gracefully elsewhere.
- Every deep link the app hands out, opened in a fresh tab, lands on its screen.
- The app works at iframe dimensions and does not assume the top-level browser window.
