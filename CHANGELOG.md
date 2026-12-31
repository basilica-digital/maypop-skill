# Changelog

All notable changes to the Maypop agent skill are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/).

## 1.17.0 - 2026-12-31

### Added

- The skill's setup covers Cursor alongside Codex and Claude Code.
- The skill covers `maypop.app`, `maypop.on`, `maypop.theme`, `maypop.setAmbientColor` and `maypop.preview`.
- The skill lists each plan's limits on apps and CLI publishes.

### Changed

- The skill no longer says the `maypop` CLI needs a Pro plan; it works on every plan.
- The skill installs the CLI with Maypop's one-line install script.

## 1.16.0 - 2026-12-31

### Added

- The skill covers `maypop policy check`, which validates `.maypop/kv-policy.json` and `.maypop/drive-policy.json` without publishing.

### Changed

- The skill explains when to use the `lite`, `smart` and `pro` image tiers with `maypop ai image`.
- The skill shows the smallest valid `.maypop/kv-policy.json` and lists the access modes you can choose.
- The skill explains how to prompt for music and repeat it without a mid-phrase cut or a gap.
- The skill explains when to call `maypop.share()` without a `path` to share the app's main screen.
- The skill explains when to use Web Audio, a sound effect or music, and what each costs.

## 1.15.0 - 2026-12-28

### Added

- The skill now covers `orientation` in `maypop.toml`, for apps that need a sideways phone or support both ways.
- The skill now covers `maypop.haptics` and when to use tactile feedback in games and interactive apps.
- The skill now asks for a daily return loop and contextual invites in new apps, and has a guide to first-use, sharing and sound.

### Changed

- The skill now covers relative media paths, full-screen games, real member avatars, owner-only sample data cleanup and showing real SDK errors.
- The skill explains `access = "signed_in"` and uses it for recording scores in public apps, where `access = "member"` refuses signed-in visitors.
- The README links to the Maypop site and documentation.
- The skill now says `maypop init` starts public apps at `link_access = "use"`.
- The skill now asks apps to explain a failed SDK call in plain words, offer a retry and keep the raw error in the console.
- The skill now describes `maypop.share()` as opening Maypop's Share card and covers its `text` option.
- The CLI reference now says which `maypop status` reasons a new sign-in fixes.

### Fixed

- The skill adds sample data with `maypop.kv.seed`, so opening an app in a new browser no longer overwrites saved data.

## 1.14.0 - 2026-12-22

### Changed

- The skill sends `maypop.ai.decide` video as inline `video_url` data URLs in `state` and names Gemini Decision among the models that mean "use decide".

## 1.13.0 - 2026-12-17

### Added

- Documented `maypop.standalone`, `maypop.signOut()`, and local standalone sandbox configuration for gating standalone Sign in and Sign out controls.
- Documented `maypop.mcp.request()` for personal user connections and `personal` vs `shared` MCP server scopes.
- App builders now declare supported languages, use the viewer's language in multilingual apps, recommend `remix_only = true` for personal or single-group template apps, and generate an app-specific SVG favicon at `public/favicon.svg`.

### Changed

- Clarified how `maypop.mcp.request()` behaves on standalone hosted addresses, noted that the runtime rewrites an app's own address in `navigator.share` and `navigator.clipboard.writeText`, and instructed apps to use `maypop.link.to` instead of falling back to `location`.

## 1.12.0 - 2026-12-04

### Changed

- The skill no longer warns about credits or paid-request authorization for `maypop ai` media generation.

## 1.11.0 - 2026-11-26

### Added

- The skill teaches selling with `maypop.purchase()`, `maypop.products()` and `maypop.owned()`: paid data stays behind an `entitlement` policy rule, `pending` is never retried, and nothing is sold unless the builder asks.

### Changed

- The skill tells agents to show AI-generated text through a markdown renderer instead of as raw text.
- The CLI reference points to the CLI README for installation instead of repeating it, and lists `maypop reference` with the other public commands.
- The host environment reference explains that signing in from an app returns the person to it, and that a write refused before sign-in is not replayed.

### Fixed

- The SDK reference gives the full URL of the hosted `sdk/v1.js` script, which is served from the Maypop API host rather than the app's own origin.
