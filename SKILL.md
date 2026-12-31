---
name: maypop-app
description: Explain, assess, design, develop, adapt, or publish web applications for Maypop's static runtime, platform SDK, local framework sandbox, and `maypop` CLI. Use when a user asks what a Maypop app is, whether an existing project is compatible, how Maypop's BaaS works, how to test SDK capabilities locally, how to use `maypop.toml`, how to generate app media with `maypop ai`, how to inspect or change KV and Drive data saved in a published app, or how to install, authenticate, initialize, configure, or publish with the CLI. Do not use for unrelated flower questions or for development of Maypop's own platform internals.
license: Apache-2.0
---

# Maypop apps

Help users understand and build for Maypop without confusing it with a general-purpose application server.

## Small edits to an existing app

For one precise colour, copy, spacing, or show/hide change to an existing
working app, reuse the existing code and conversation. Read only the target's
immediate source when it is not already in context, make a targeted edit,
and preserve unrelated content, behaviour, saved data and listing. Keep the
existing thumbnail through publication when it still represents the visible
result. If the edit makes the cover inaccurate, follow the thumbnail step below.
Skip unrelated SDK declarations and platform references for this route.

Verify the requested result with one focused check. Keep screenshots when
contrast, wrapping, responsive layout or another visual judgment needs them.
Avoid a separate production build when the publishing workflow already builds
the app. Finish once the edit is verified and any authorized publication succeeds.

Use the full routing below for unclear targets, redesigns, new behaviour or
state, dependencies, SDK, data, authentication, policies, storage or architecture.
If inspection or the focused check reveals a problem, verify the affected flow
before finishing. A short prompt alone does not qualify for the small-edit route.

## Start with the platform model

For conceptual questions, lead with this definition in language appropriate to the user:

> A Maypop app is a browser application packaged as static files and run by Maypop in a sandboxed iframe. Maypop hosts and versions the frontend, while optional backend-like features come from the `maypop` browser SDK. It is not a runtime for an app-owned Node, Python, Rust, or database server.

Read [references/app-model.md](references/app-model.md) before explaining the model, assessing compatibility, or proposing architecture.

Do not call every Maypop app “full stack.” A standalone static app may use no SDK. An attached app may use Maypop's backend-as-a-service capabilities. Say which case applies.

## Route the request

- For an explanation, distinguish app code, the Maypop host, and Maypop platform services. Correct misconceptions directly.
- For compatibility assessment, inspect the supplied project and classify it as already compatible, convertible, or dependent on a separate backend.
- For interface or product design, read [references/host-environment.md](references/host-environment.md) so the app complements Maypop's authentication and surrounding chrome instead of duplicating them.
- For a new app, a repeat activity, collaboration or sound, follow [Build for return and sharing](#build-for-return-and-sharing) and read [references/engagement-and-retention.md](references/engagement-and-retention.md) for more first-use, return and sharing patterns.
- For architecture, implementation beyond the small-edit route, or local SDK testing, also read [references/sdk-and-publishing.md](references/sdk-and-publishing.md). Target the current `@basilica-digital/maypop-sdk` and update an older declared dependency with the project's package manager before relying on newer behavior. Prefer its framework host for Vite, Rsbuild, and Next.js projects that need local data, authenticated AI, notification inspection, or a connected app session before deployment.
- For logic a modified client must not bypass (trusted scores, validated state changes, app-wide KV totals, or notifications the server addresses), read [references/functions.md](references/functions.md) before writing a server function. Keep UI, drafts and browser APIs in the client.
- For using another Maypop app as a reference, read [references/app-references.md](references/app-references.md). Inspect imported source with filesystem tools and respect any requested aspect.
- For CLI installation, authentication, initialization, `maypop.toml`, metadata, profiles, AI media generation, publishing, or KV and Drive data saved in a published app, read [references/cli.md](references/cli.md). Check the selected session with `maypop status` before proposing `maypop auth`; authenticate only when status reports no valid signed-in account. Use the installed command's `--help` output as the final authority on available flags. `maypop data` reads and changes a published app's saved data. Never pass `--yes` on your own: only for the exact command the user approved after seeing its dry run, and run a new dry run for any change. Local data stays on the framework host in [references/sdk-and-publishing.md](references/sdk-and-publishing.md).
- When the harness has no native image, audio, or video generator, use authenticated `maypop ai` commands as the fallback for deliberate app assets.
- For exact SDK code, inspect the installed `@basilica-digital/maypop-sdk` declarations or the host's `/sdk/v1.d.ts` contract before writing code. Never infer method names or signatures from this skill's summary.
- Declare `[app].languages` or `[app].language_neutral` and follow `maypop.language` for multilingual apps. See [CLI metadata](references/cli.md).
- When an app needs a sideways phone, or supports both ways, declare `[app].orientation` as `landscape` or `both`. See [CLI metadata](references/cli.md).
- For publication, inspect `maypop.toml`, framework configuration, Git state, and build output. Before publishing, set `[app].content_rating` in `maypop.toml` to `mature` if the app contains sexual content, graphic violence, gambling, drugs, or alcohol; otherwise set it to `general`. Authentication, initialization, metadata application, publication, and `maypop data` writes change local or remote state; do not run them without explicit authorization. Never pass `--yes` to `maypop data` on your own.

For a personal or single-group app without per-user data isolation, set `remix_only = true` under `[app]` in `maypop.toml` with remixing enabled. Examples include expense splitters, family albums, trip planners, RSVPs, and habit or budget trackers. Guests can still read shared data, so keep private information out of public demos.

## Build for return and sharing

Whenever people can return, compare, collaborate or invite friends, build on the Maypop SDK instead of local-only state: `maypop.kv` with a `.maypop/kv-policy.json` access policy, `maypop.user`, `maypop.members()`, `maypop.share({ path })`, `maypop.link.to(path)`, `maypop.launchPath` and opt-in `maypop.notify`.

Unless the request is explicitly solo, private or static (a calculator, a one-off utility), give a new app both:

- **A daily or recurring return loop** that fits the activity: a UTC daily seed, challenge or prompt, a streak, or a shared board or leaderboard in `maypop.kv`.
- **Contextual in-app sharing and friend invites** at peak moments: a scorecard, a win screen, a finished creation, an invite button for a room or board. Put the moment in the link path with `maypop.share({ path })` or `maypop.link.to(path)`, and open straight on it from `maypop.launchPath`. Omit `path` only when the main screen is the right destination, such as "Invite friends to play".

A complete `.maypop/kv-policy.json` can be this small:

```json
{ "schemaVersion": 1, "mode": "shared_app_data" }
```

Choose the `mode` that gives the access the app needs. Any other top-level field, such as `version`, makes publishing fail. Run `maypop policy check` after every change to a policy file.

- `shared_app_data`: everyone with access reads everything; writers and above change anything.
- `owner_private`: each person reads and writes only `private/{memberId}/**`.
- `everyone_reads_admins_write`: everyone reads; only editors and admins write.
- `advanced`: your own `rules`, shown in [SDK and publishing](references/sdk-and-publishing.md). The other modes must not declare `rules`.

## Write useful listing metadata

Write metadata for the finished app after its purpose, audience, scope, and main functionality are clear. Preserve metadata the user supplied or edited.

- **Name:** Use the agreed product or company name with its original spelling and capitalization. Otherwise choose a few concrete, specific words in sentence case, without quotes or a trailing period. Do not invent a brand name unless the user explicitly delegates naming.
- **Description:** Aim for one concise sentence of roughly 140 characters that says what the app does and conveys its clearest value or audience. Use concrete language without hype, Markdown, or line breaks.
- **Tags:** Maypop currently uses the first tag as the app's store category. Choose the single best-fitting canonical category and do not invent extra SEO-style tags. Read [references/cli.md](references/cli.md) for the current category ids.

## Ship a deliberate thumbnail

Treat the thumbnail as part of the app's identity, not optional polish. For a literal edit to an existing app, preserve its listing metadata and thumbnail through publication when the cover still represents the visible result. For creation, preparation or publication beyond that case, use an available image-generation tool to create bespoke cover art unless the user supplied an image or asked not to generate one. If the harness has no native image generator and the authenticated CLI is installed, `maypop ai image` is the fallback. A placeholder, generic icon, or incidental UI screenshot leaves the app looking unfinished.

Compose the image as a full-bleed 4:3 cover. Prefer a 2048x1536 source when the generator supports exact dimensions; Maypop's browser import flow caps the longest edge at 1200 pixels, making 1200x900 the corresponding optimized 4:3 asset size. Keep one clear focal point near the center because the same art can appear in square app icons and responsive wide heroes. Extend the background to every edge, leave crop-safe breathing room around the subject, and avoid text, lettering, logos, borders, and UI screenshots.

Save generated art inside the app repository, set `[app].thumbnail` in `maypop.toml` to its repository-relative path, and preview the important crops before applying metadata. Do not replace user-provided art without permission. Applying metadata remains a remote mutation and still requires explicit authorization.

## Give the app a favicon

When creating an app, draw an app-specific SVG favicon at `public/favicon.svg` and link it from `index.html` with `<link rel="icon" type="image/svg+xml" href="/favicon.svg" />`, replacing any placeholder icon. Design it to read at 16x16 and 32x32: one bold shape or glyph in the app's palette on a solid rounded square, with no fine detail and no text beyond a single letter. An app without its own favicon shows the Maypop mark. Do not generate PNG favicons, Apple touch icons, or PWA icon sets such as `public/apple-touch-icon.png` or `public/icon-192.png`. Maypop provides the install manifest and home-screen icons from the app's thumbnail.

## Assess an existing application

Separate the application into browser code and server dependencies. Look for server routes, server actions, middleware, Node built-ins, filesystem access, databases, secrets, background jobs, webhooks, and server-render-only behavior.

Map requirements deliberately:

| Existing requirement | Maypop-native direction |
| --- | --- |
| Login and user identity | Host session and `maypop.user`; never add a second login system by default |
| Shared structured state | `maypop.kv` and an explicit saved-data access policy |
| User or app files | `maypop.drive` |
| Model calls, classification/routing/guardrails (Gemini Decision, Jev, RLCD, System One decisions), or an in-app assistant | `maypop.ai` (`decide` for closed questions, `chat`/`stream` for text) or `maypop.agent` |
| App audience and recent presence | `maypop.members()` |
| Ephemeral live sessions | `maypop.multiplayer` |
| External connected services | `maypop.mcp`, discovered at runtime |
| App notifications | `maypop.notify` |
| Paid features or content (only when asked to sell; in preview) | `maypop.purchase` with the paid data in KV or Drive behind an `entitlement` policy rule |
| Arbitrary server computation, SQL, secrets, jobs, or webhooks | Redesign for Maypop services or retain a separately hosted backend |

Do not claim a project is compatible merely because it contains `maypop.toml`. Confirm its production build is static and that no required feature depends on a server process.

For a framework project, report:

1. What can publish unchanged.
2. What can move to the Maypop SDK.
3. What needs redesign or an external backend.
4. The smallest verification needed to prove the result.

## Preserve Maypop invariants

- The app owns its identity, data, files, versions, sessions, and release state. A group is an audience, not an owner or a separate deployment.
- Maypop owns account authentication. Do not add an app-level login, signup, password, or social-auth flow by default; use the SDK's host sign-in path when an anonymous visitor needs an account.
- Maypop's shell already presents global app identity, authoring, sharing, navigation, and account controls. Product apps should avoid duplicating that chrome, including a generic "share this app" button, while still using headings and app-specific actions when they help the content. Contextual share and invite actions are app-specific and belong in the app: challenging a friend on a score or seed, inviting people to a room or group, or sharing a specific creation, built with `maypop.share({ path })` or `maypop.link.to(path)` and routed from `maypop.launchPath`.
- Apps may be served under a subpath such as `/__app/<id>/`. Store raster images, audio, video, and 3D models on the app shelf and reference them as `/_shelf/<name>` instead of saving them in `src/assets/` or `public/` (when the shelf is unavailable, use a Vite import or relative path). Reference local SVG, fonts, and other repository assets with a Vite import (`import mark from "./assets/mark.svg"`) or a relative `./mark.svg` path, never a leading-slash `/mark.svg`; `/_shelf/` paths are the exception.
- Generate a distinct, purpose-built image for each distinct card, slot or subject. Never reuse one generated image across unrelated cards.
- Show people with their real identity: `maypop.user.avatarUrl` and the avatars from `maypop.members()`, with initials when one is null. Never invent profile photos.
- When you seed demo content, write it with `maypop.kv.seed`, never with `set` after an empty read, mark it as sample data and give the app's owner a "Clear sample data" control. The author's `maypop.user.role` is `"admin"`; hide the control from everyone else and limit the deletes in the data policy.
- When an SDK call fails, say in plain words what really failed and offer a retry; log the raw error to the console. Never blame an invented platform limit, and never work around a failed `maypop.drive` upload by storing base64 photos in `maypop.kv`.
- When someone declines or ignores a suggestion to sell, upgrade or add an extra, drop it. Raise it again only if they ask.
- Games fill the viewport edge to edge (`100vw × 100dvh`, `overflow: hidden`) with no page header, card, sidebar or scrolling page around the canvas. Float the start prompt, score, mute and restart over the live scene. A soundtrack keeps going from the first interaction, through deaths and restarts, with no mid-phrase cut.
- The app has one shared data space wherever it is opened. Per-person records require keys and policies scoped to the app-specific `maypop.user.id`.
- Await `maypop.ready()` before using the SDK. Treat identities as app-scoped and pseudonymous.
- Gate mutation UI on live permissions or mode. Server enforcement remains authoritative.
- Use durable Maypop storage instead of `localStorage` for shared or cross-device state.
- Selling is in preview: add a paywall only when asked, and then gate the paid data with an `entitlement` (SKU) rule in the KV or Drive policy, never by hiding UI, since the published bundle is public. Never retry or re-offer after a `pending` purchase. Read the Selling section of [references/sdk-and-publishing.md](references/sdk-and-publishing.md) first.
- Use persistent KV for durable collaboration and multiplayer only for ephemeral presence or low-latency sessions.
- Feature-detect optional integrations and degrade gracefully.
- Deep links arrive as `maypop.launchPath`, not as the page path: render the first screen from it without waiting for `maypop.ready()`, and build links with `maypop.link.to(path)`, never from `location`. Both need the SDK imported; the host does not inject `window.maypop`.
- Use `maypop.ai.decide()` for classification, routing, gating, and verification: closed questions with a fixed set of answers. That covers anything a user calls a classifier, intent detector, router, guardrail, moderation or safety check, triage, sentiment or quality score, confidence or calibrated probability, relevance ranking, or duplicate check, and any request that names Gemini Decision, Jev, a System One model, RLCD (reinforcement learning for calibrated decisions), a noul, or OpenRouter's decisions endpoint. Never ask a chat model to return a JSON label for those, and do not substitute logprobs, embeddings, or keyword matching. Choose each probability threshold by the cost of the mistake, not 0.5, and never display a decision as text; generate text with `chat` or `stream` after deciding.
- Text generated by `maypop.ai` and `maypop.agent` is markdown. Render it with a markdown library wherever the app shows it, never as raw text.
- Treat Studio iterations as editing history and published versions as released artifacts; do not use the terms interchangeably.

## Communicate uncertainty precisely

The platform can evolve. Stable concepts belong in explanations; exact limits, methods, supported adapters, and CLI behavior require the current local SDK or Maypop source. If that source is unavailable, state the boundary and avoid fabricating details.
