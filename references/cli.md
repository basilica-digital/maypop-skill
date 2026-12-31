# Maypop CLI

Read this reference when a request involves installing the `maypop` command, authentication, project initialization, `maypop.toml`, app metadata, profiles, publication, or the KV and Drive data a published app has saved.

The CLI is a Rust Clap application. Prefer its self-documenting command tree over recalled syntax:

```sh
maypop --version
maypop --help
maypop auth --help
maypop init --help
maypop publish --help
maypop migrate --help
maypop app --help
maypop ai --help
maypop mcp --help
maypop profile --help
maypop data --help
```

The public workflow consists of `auth`, `init`, `publish`, `migrate`, `info`, `app apply`, `status`, `ai`, `mcp`, `profile`, `data`, and `reference`. Do not teach hidden or maintainer-only commands as normal app workflows.

## Install the CLI

First check whether Maypop is already installed. Do not replace an existing binary blindly:

```sh
command -v maypop
maypop --version
```

If it is missing, use Maypop's install script. On macOS and Linux (x86-64 and Arm64):

```sh
curl -fsSL https://maypop.ai/install.sh | sh
```

On Windows x86-64, in PowerShell:

```powershell
irm https://maypop.ai/install.ps1 | iex
```

The script verifies the release's SHA-256 checksum and installs for the current user only: `~/.local/bin` on macOS and Linux, `%LOCALAPPDATA%\Programs\maypop` on Windows. It never uses `sudo`. On macOS and Linux it prints the line to add when that folder is not on `PATH`; until then, call the binary by its full path. `MAYPOP_INSTALL_DIR` changes the folder, and running the script again updates the CLI.

Installing or replacing an executable changes the user's machine. Explain the destination and obtain authorization before running the script. If the script reports no build for this system, or the user prefers a manual download, follow the [CLI README](https://github.com/basilica-digital/maypop-cli#install). Do not disable platform security checks or invent an npm package, Homebrew formula, or Windows package that the project does not publish.

Installation does not authenticate the CLI, but the machine may already have a valid saved profile. After installation, run `maypop status`; continue with `maypop auth` only when the selected profile is not authenticated.

## Default workflow

Most people using one Maypop account and the production service do not need to think about profiles or API URLs:

```sh
maypop status
```

Only when status reports that the selected profile is not authenticated, obtain authorization and run:

```sh
maypop auth
```

Once the CLI is authenticated, continue with the project workflow:

```sh
cd my-app
maypop init
# Set [app].content_rating in maypop.toml for the app's content before publishing.
git add .
git commit -m "feat: create Maypop app"
maypop publish
```

Everything after the status check has real side effects:

- `auth`, when needed, opens a browser approval flow and saves or replaces a credential.
- `init` creates an unpublished Maypop app and changes local Git configuration.
- `publish` pushes committed source and creates an immutable published version.

Explain the effects and obtain authorization before running these commands for a user.

## Check authentication before authenticating

```sh
maypop status
```

`status` is read-only. It reports backend connectivity, the selected profile, and whether that profile has a valid authenticated account. If it reports `Authenticated: yes`, keep using that session and do not run `maypop auth` again.

`Authenticated: no` gives the reason in parentheses. A new sign-in helps only when the reason is `token expired or revoked`, or when there is no reason because the profile has no saved sign-in. For each other reason, such as new terms to accept or a server that does not answer, tell the user the reason and do not run `maypop auth`.

When a new sign-in helps, obtain authorization from the user and run:

```sh
maypop auth
```

The CLI then starts a device authorization, opens Maypop in the browser, waits for the user to approve the device, and saves the resulting credential in an owner-only profiles file. Maypop's existing account authentication handles the browser side; the CLI never asks for a password or Google credential in the terminal.

Useful options:

```sh
maypop auth --no-browser
maypop auth --device-name "Work laptop"
```

`--no-browser` prints the approval URL and code without launching a browser. The current CLI flow issues a 90-day credential that can be revoked from Maypop account settings. If an old credential predates Git access or has expired or been revoked, authenticate again.

Re-run the read-only check afterward to verify connectivity and the selected identity:

```sh
maypop status
```

## Generate media when the harness cannot

Use `maypop ai` as a fallback when the coding harness has no native generator
for the required media type. It uses the account from the selected authenticated profile and
does not require an initialized app or create an app SDK session.

Only pass `--force` when the user requested replacing that exact file.

Generate a PNG image:

```sh
maypop ai image \
  --prompt "A full-bleed paper-cut garden, warm neutral palette, no text" \
  --output Images/hero.png \
  --size 2048x1536
```

Choose `--tier` by the image's role: `lite` (the default, about 2 credits) for
most app art, `smart` (about 7) for a key image, and `pro` (about 10) for a hero
image or detailed text. `smart` images come out at 1K and `pro` at 2K; `3K` and
`4K` need `lite`. Image output must be `.png`. `--size` accepts the current API's resolution presets or an explicit
`WIDTHxHEIGHT`; use `maypop ai image --help` and let the API validate changing
provider limits.

Generate MP3 or WAV audio:

```sh
maypop ai audio --kind sfx --duration 2 \
  --prompt "Warm two-note completion chime" \
  --output Audio/done.mp3
```

`--kind` (or `--type`) picks what to make, and what it costs:

- `sfx`: chimes, foley, real sound effects and short loops, about 1 credit.
  `--duration` takes 0.5–30 seconds, and `--loop` makes an `.mp3` that loops
  smoothly.
- `music`: a full background track as `.mp3`, 20 credits. Never use it for a
  short sound.
- `speech` (the default): a voice, 1 credit per second.

Write UI clicks, ticks and simple beeps with the Web Audio API instead: they
cost 0 credits.

The output extension chooses the format. An explicit `--format mp3|wav` must
match it.

Generate an MP4 video:

```sh
maypop ai video \
  --prompt "Slow dolly through a paper garden at sunrise, leaves moving in the breeze" \
  --output Video/intro.mp4 \
  --duration 8 \
  --ratio 16:9 \
  --generate-audio
```

Fast video supports 4–15 seconds. Use `--model quality` for up to 30 seconds;
resolution is `480p` or `720p`. Generation can take several minutes, so allow
the process to finish instead of launching a duplicate request.

The CLI creates parent directories and refuses to overwrite an existing file
without `--force`. After success, verify that the output exists and is nonempty,
then wire it into the app. Do not read binary media as text. Use the harness's
normal media preview, browser, or file inspection facilities to assess it.

## Manage MCP servers

Custom MCP connections belong to the account selected by the usual profile
rules. Pass secrets through environment variables rather than literal command
arguments:

```sh
export SEARCH_MCP_AUTH="Bearer ..."
maypop mcp connect search https://mcp.example.com \
  --header-env Authorization=SEARCH_MCP_AUTH
maypop mcp list
```

The backend verifies the MCP endpoint before saving the connection and stores
its authentication material encrypted. Once connected, explicitly link it to
the app in the current Maypop repository:

```sh
maypop mcp link search
maypop mcp linked
maypop mcp unlink search
```

Names are case-insensitive selectors only when unique; IDs are always accepted.
`maypop mcp disconnect search` removes the personal connection and all of its
app links. `list` and `linked` accept `--json`. OAuth and managed provider
authorization still begins in Maypop account settings, after which the CLI can
list and link the resulting connection.

Inspect the live MCP tool catalog before invoking a tool. `docs` is an alias
for `tools`; `--json` preserves the raw tool-list response for agents and other
automation:

```sh
maypop mcp tools search
maypop mcp tools search --json
maypop mcp call search web_search \
  --arguments '{"query":"Maypop SDK"}'
```

These commands use the personal connection by default. From an initialized app
repository, add `--app` to use the app-linked endpoints and verify that the
connection is actually available to that app:

```sh
maypop mcp docs search --app --json
maypop mcp call search web_search --app \
  --arguments '{"query":"Maypop SDK"}'
```

`call` accepts only a JSON object matching the advertised input schema and
prints the raw MCP result. It exits unsuccessfully for transport errors and MCP
results with `isError: true`, so an agent can use its process status as a test.
Tool execution can change the external service; inspect the tool description
and arguments before running it. The tool catalog is the documentation
available through the current MCP integration API. MCP resources and prompts
are not exposed yet, so do not imply that these commands import arbitrary
server documents.

## Initialize a project

Run `init` inside the app directory, or pass a directory explicitly:

```sh
maypop init
maypop init ./my-app --name "My app" --description "What it does" --visibility private
```

Available initial visibility values are `private`, `unlisted`, and `public`; the default is `private`. The app name defaults to the directory name.

`maypop init`:

1. Initializes a Git repository when necessary.
2. Creates an unpublished app identity on Maypop.
3. Records the app id and API URL in repository-local Git configuration.
4. Adds a `maypop` remote at `/git/apps/{appId}` on the API host, and a repository-local Git credential helper for that URL. It leaves `origin` alone.
5. Creates or validates `maypop.toml` and detects the framework adapter.

It refuses to continue if the repository is already attached to a Maypop app or already has a `maypop` remote. It does not change `origin`. Never delete or overwrite an existing remote to make room for it.

`maypop publish` pushes through whichever remote points at the app repository, matched by URL, and does not set the branch's upstream. `origin` can stay on GitHub.

Initialization does not publish a version. Commit the files normally before publishing.

## Understand `maypop.toml`

The configuration can describe app metadata, the build, and products.

```toml
[app]
name = "My app"
description = "What this app does"
visibility = "private"
content_rating = "general"
link_access = "request"
allow_remixing = true
tags = []
# thumbnail = "assets/thumbnail.png"

[build]
framework = "vite"
```

### `[app]`: remote app metadata

List the languages people can use throughout the app in `languages` as
two-letter codes. Set `language_neutral = true` only
when no reading is required. Apply these fields with `maypop app apply`.

For example, use `languages = ["en", "pt"]`.
Initialize multilingual apps with `maypop.language`, fall back to a supported
translation, and repeat on `maypop.on("languagechange", render)`. Set the
document language to the translation actually shown.


- `name`: use the agreed brand name, or a few concrete words in sentence case; do not silently invent a brand.
- `description`: aim for one concise sentence of roughly 140 characters covering what the app does and its clearest value or audience.
- `visibility`: `private`, `unlisted`, or `public`.
- `content_rating`: `mature` for apps containing sexual content, graphic violence, gambling, drugs, or alcohol; `general` otherwise. Set it before publishing.
- `link_access`: `request`, `view`, or `use`; the backend validates it together with visibility.
- `remix_only`: For a personal or single-group app without per-user data isolation, set `remix_only = true` under `[app]` in `maypop.toml` with remixing enabled. Examples include expense splitters, family albums, trip planners, RSVPs, and habit or budget trackers. Guests can still read shared data, so keep private information out of public demos. Apply the declaration with `maypop app apply` after approval. When `maypop.session.isPreview` is true, guest KV edits and Drive uploads disappear on reload.
- `orientation`: `portrait`, `landscape`, or `both`, for phones and tablets. The iOS and Android apps turn a phone to match, or let it turn freely for `both`; a browser or a tablet asks the person to turn the device. Undeclared apps stay upright on a phone. Declare only orientations whose layout you checked, at 390x844 for portrait and 844x390 for landscape. Apply it with `maypop app apply` after approval.
- `allow_remixing`: whether others may create a new app derived from this one.
- `tags`: use at most one current store category id: `education`, `social`, `productivity`, `games`, `entertainment`, `design`, `music`, `family`, `travel`, `sports`, or `fitness`. Maypop reads the first tag as the category, so do not add invented or SEO-style tags.
- `thumbnail`: repository-relative image path; it must remain inside the repository. Use a full-bleed 4:3 cover, preferably a 2048x1536 source or a 1200x900 optimized asset. When an image-generation skill is available, prefer purpose-made cover art over a placeholder, icon, or UI screenshot; see the thumbnail guidance in `SKILL.md`.

`maypop init` starts private and unlisted apps at `link_access = "request"`; public apps start at `link_access = "use"`, so signed-in visitors can save. An explicit `link_access` is kept. Not every reach pair is valid—for example, a publicly listed app cannot use `request` link access.

Editing `[app]` does not change Maypop by itself. `maypop publish` sends the content rating before publication, using `general` if the field is omitted. A later publication failure can still leave the app's rating changed, including to `general` when omitted. The server may retain a different effective rating; inspect the app rather than assuming the declaration took effect. Publishing does not apply the other `[app]` fields. Apply metadata explicitly:

```sh
maypop app apply
```

Only fields present in `[app]` are sent; omitted fields remain unchanged. If a thumbnail is configured, `app apply` uploads it before updating the app. This command mutates remote app metadata, so review the file and obtain authorization first.

An older server may omit the content rating from its response. The CLI warns and continues in that case; the warning does not confirm that the rating was applied.

Inspect the connected remote app without changing it:

```sh
maypop info
```

### `[build]`: local static build

- `framework`: `auto`, `vite`, `next`, `rsbuild`, or `static`.
- `command`: optional argv array such as `["pnpm", "run", "build"]`, not a shell string.
- `output`: optional repository-relative build directory.
- `entry`: optional repository-relative entry file, defaulting to `index.html`.

Adapter defaults:

| Framework | Build | Output | Routing |
| --- | --- | --- | --- |
| Vite | Package manager's build script | `dist/` | SPA fallback |
| Rsbuild | Package manager's build script | `dist/` | SPA fallback |
| Next.js | Package manager's build script | `out/` | Static route files |
| Static | No build command | Repository root | SPA fallback |

Next.js must use `output: "export"`; a `.next` server build is not publishable. Build output and entry paths must stay inside the repository, and the entry file must exist.

Package-manager detection uses `packageManager` in `package.json` first, then lockfiles, and otherwise falls back to npm. Override the build fields only when the adapter defaults do not match the project.

## Server functions

Read [functions.md](functions.md) before writing one. Use
`maypop functions --help` for the installed commands. In the project root,
run `maypop dev` to build functions and launch the dev script. After editing a
handler, rebuild before testing against the local sandbox.

```sh
maypop functions build
maypop functions invoke score --local --port 5173 --input '{"points":3}'
```

For a release, `maypop publish` activates the declared set with the new app
version. Omitting the section preserves live functions. An empty `[functions]`
clears them. Only use `maypop functions deploy` when the user
wants an immediate replacement independent of the app release; inside Maypop
Studio, let Studio publish instead.

```sh
maypop functions list
maypop functions status <execution-id>
maypop functions logs
maypop functions logs score
maypop functions stats --function score --days 7
```

## Publish a version

```sh
maypop publish
maypop publish --changelog "Add shared collections"
```

Publication operates on the exact committed Git `HEAD`. It:

1. Refuses an invalid `.maypop/kv-policy.json` or `.maypop/drive-policy.json`, before it builds, pushes or uploads anything.
2. Verifies the repository is connected to the expected Maypop app and finds the remote whose URL is `/git/apps/{appId}`. The remote can have any name, so `origin` can stay elsewhere. If a remote is still the older per-user URL, that remote is moved to `/git/apps/{appId}` before the clean-tree check, build, and push. There is no flag to keep the old URL. A later failure leaves that remote on the app repository; do not point it back at the per-user URL and do not `git push --force`. `maypop migrate` does that move and push without publishing a version.
3. Refuses a dirty worktree; commit or stash first.
4. Builds using `[build]`.
5. Refuses a build that modifies tracked files.
6. Pushes `HEAD` to that remote's `main` branch as a normal Git pack. It does not set the branch's upstream, and it does not push to a remote that points somewhere else.
7. Uploads and validates the static build output.
8. Records the source commit and bundle as the next immutable app version.

Check both policy files without publishing. This works offline and signed out, reads the working files even when they are not committed, and exits with an error that names each invalid file and the reason:

```sh
maypop policy check
maypop policy check --json
```

The CLI works on every plan, within the app owner's limits. Daily limits reset at 00:00 UTC:

| Plan | Active apps | New apps a day | CLI publishes a day |
| --- | --- | --- | --- |
| Free | 15 | 3 | 25 |
| Explorer | 200 | 30 | 300 |
| Pro | no limit | safety limit only | safety limit only |

Test on the local host instead of publishing every small change. Never create a second app to get around a limit; when a command is refused, tell the user the message it prints. Every public or unlisted app gets an automatic web address; choosing its name needs Explorer or Pro. Apps published with the CLI show a `Hosted on Maypop` badge at that address.

Do not commit, stash, change remotes, or publish merely to get past a failed precondition without the user's approval. Fix the underlying build or configuration, then retry. Publishing sends the content rating; applying the other `[app]` metadata remains a separate operation.

## Sell products

Where selling is available, the app owner needs an active Pro plan and a
ready payout account in Maypop Settings → Payouts before putting products on sale.

Declare one entry per product in `maypop.toml`:

```toml
[[products]]
sku = "recipe-club"
name = "Recipe Club"
kind = "monthly"
price = 499
tier = { group = "membership", rank = 1 }
```

Use a stable SKU, a name, `kind = "one_time"` or `"monthly"`, and an integer
price in US cents. The optional `tier` needs both `group` and `rank` and applies
to monthly products only. Use a new SKU to change the payment kind.

Commit the declarations and run `maypop publish` to propose catalog changes.
After the first publish with declarations, omitting a SKU proposes archiving
it. Removing the declarations or setting `products = []` proposes archiving
the full active catalog. Changes take effect after approval.

```sh
maypop products list
maypop products proposals
maypop products approve <id>
maypop products reject <id>
```

Run these commands from the app repository or pass `--app <app-id>`. Use
`maypop products --help` for options. Review each proposal and get the
owner's approval before approving it.

To manage the catalog directly, use `maypop products create` with a SKU.
Use `maypop products update`, `maypop products archive`, or
`maypop products restore` with an ID from the catalog.

## Profiles are optional

For one account on production, start with plain `maypop status`. If the default production profile is not authenticated, use plain `maypop auth`; it creates or updates the `default` profile against the production API. Do not introduce profile ceremony into the basic workflow.

Profiles become useful for multiple accounts or environments. Common profile and API URL pairs are:

| Profile | API URL |
| --- | --- |
| `local` | `http://localhost:3000` |
| `dev` | `https://api.dev.maypop.ai` |
| `prod` | `https://api.app.maypop.ai` |

Check the intended profile first, using its matching URL:

```sh
maypop --profile dev --url https://api.dev.maypop.ai status
```

Only when that check reports no valid authentication, obtain authorization and run the matching `auth` command:

```sh
maypop --profile dev --url https://api.dev.maypop.ai auth
```

Manage profile selection separately:

```sh
maypop profile list
maypop profile set-default prod
```

Select a profile for one command with `--profile NAME` or `MAYPOP_PROFILE`. Global Clap options may appear before or after the subcommand, but use one consistent style in examples.

Each initialized repository stores its API URL locally. Commands such as `info`, `app apply`, and `publish` normally locate a saved credential for that URL even when another profile is the default. Specify `--profile` when multiple accounts share the same API endpoint or when the intended identity must be explicit. An explicitly selected profile must match the repository's API URL.

Other one-process overrides are:

- `--url` or `MAYPOP_URL` for the API origin.
- `--token` or `MAYPOP_TOKEN` for an access token.
- `MAYPOP_CONFIG_DIR` for the credentials directory.

A token override is sent only to the default API, an API with a signed-in profile, or one passed as `--url` on the command line. `MAYPOP_URL` alone does not count, so with `MAYPOP_TOKEN` and any other server, pass `--url` too.

Do not print, commit, or place access tokens in `maypop.toml` or Git remotes. The repository credential helper reads the saved profile; the token is not embedded in `.git/config`.

## Diagnose before changing state

Use read-only commands first:

```sh
maypop status
maypop profile list
maypop info
git status --short
git remote -v
```

Then explain the intended change. `auth`, `init`, `app apply`, and `publish` require explicit user authorization because they create credentials, alter repository configuration, or change remote Maypop state. A `maypop data` write or delete prints a dry run and changes nothing. Never pass `--yes` on your own. The next section says when.

## Inspect and change saved data

`maypop data` lists, reads, writes, and deletes KV entries and Drive files in a published app. Use it to see what real users saved, to debug why saved data looks wrong, or to check data after a schema change. Do not use it to test the local development server. Data created there lives in the framework sandbox; read [sdk-and-publishing.md](sdk-and-publishing.md) and test with that host.

Never pass `--yes` on your own. `kv set`, `kv rm`, `drive put`, and `drive rm` print the change and leave the app unchanged unless `--yes` is present. Run the command without it. The dry runs of `kv set` and `kv rm` print the stored value, so warn the user before you show that output. Pass `--yes` only for the exact command the user approved after seeing its dry run. A different key, file, or value, or a retry after a failure, needs a new dry run and a new go-ahead. A write or delete names one key or one file. There is no bulk change and no prefix delete.

The command shipped in CLI v0.6.0. If `maypop data --help` does not list it, the installed CLI is older. Check `maypop status` first; the selected profile has to be authenticated. Run the command inside the app repository, or pass `--app <id>`. Outside an initialized repository, `--app` is required. `--app` and `--json` belong to `maypop data` and apply to every subcommand. `--json` prints machine-readable JSON. `drive get --json` prints the file's metadata and a download `url`, not the bytes. `--output` writes the bytes and, with `--json`, still prints that metadata. Do not paste the URL.

Only the app's owner or an app admin can run it. A group the app is published to never grants that access. A 403 means this account can reach the app but is not its owner or an app admin (a non-admin member, for example), or the credential is one a Studio sandbox holds. A 404 from a list means the app does not exist or this account has no access to it. A 404 on one key or file means that entry is absent, or this account has no access to the app. The CLI cannot tell those two apart, so check with a list first.

List keys or file names before reading a value. Fetch one entry only when you need that entry.

```sh
maypop data kv ls --prefix notes/ --limit 20
maypop data kv get theme
maypop data drive ls --prefix images/
maypop data drive get images/hero.png --output "$TMPDIR/hero.png"
```

`kv ls` and `drive ls` return one page. `--prefix` limits the listing to keys or names that start with it, and the page is cut after that filter, so a page holds up to `--limit` matches. `--limit` is from 1 to 100; the server default is 50. Pass `--cursor` from the previous page to continue. Without `--json` the CLI prints `Next cursor:`. With `--json` the field is `nextCursor`.

Never copy values or file contents that other people saved into code, commits, fixtures, tests, or `maypop.toml`. Show the user only what the task needs. A list of keys, sizes, and authors is usually enough. `drive get` writes the file bytes, so point `--output` at a path outside the repository, such as a temporary directory. The dry runs of `kv set` and `kv rm` print the stored value; warn the user before you show that output, and do not copy it.

```sh
maypop data kv set theme '{"color":"green"}'
maypop data kv set config @config.json
maypop data kv rm theme
maypop data drive put ./hero.png images/hero.png
maypop data drive rm images/hero.png
```

`kv set` takes a JSON value, or `@file` containing JSON. A text value is a JSON string, so keep its quotes through the shell: `'"hello"'`. A bare `hello` is not JSON and the command fails. `kv rm` deletes that one key.

`drive put` adds a row. It does not replace one. The name defaults to the local file's name. When that name already exists, the new row is added beside the earlier ones. They still appear in `drive ls`, and `drive get` returns the newest. `drive rm` removes every live row with that exact name. Its dry run says how many, and it cannot drop just one of them. Replacing a file means asking the user which result they want before any dry run. The dry run does not check policy, quota, or conflicts. Those can still reject the filing after `--yes`, and the file is uploaded before that check. The error names the upload's cid. Report the rejection and do not retry it.

An agent running in a Studio sandbox has a read-only credential. Listing, reading, and a dry run still work. `--yes` returns 403 and leaves the app unchanged. Tell the user to run the write on their own account.

## App source references

Use `maypop reference import <app-id>` from the destination app directory to import the released source under `.maypop/local/references/`. See [app-references.md](app-references.md) for Studio attachments, aspect guidance, and source-sharing permissions.
