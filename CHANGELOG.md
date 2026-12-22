# Changelog

All notable changes to the Maypop agent skill are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/).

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
