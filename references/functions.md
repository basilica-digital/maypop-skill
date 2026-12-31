# Server functions

A server function is a small handler that Maypop runs for an app on request.
It decides on the server what a modified client could otherwise fake. The
installed SDK declarations are the source of truth for signatures:
`@basilica-digital/maypop-sdk` (`maypop.functions`, `maypop.notify`) for the
browser and `@basilica-digital/maypop-sdk/functions` for handlers.

## Choose the boundary

- Put a rule in a function when a modified client could bypass it: trusted
  scores and badges, allowed state transitions, app-wide totals across KV keys
  the caller cannot read, or notifications to people the server chooses.
- Keep interactive state, drafts, browser APIs, realtime peers, purchase prompts
  and streaming UI in the browser.
- Protect the keys a function owns with the app's KV policy so browsers cannot
  write them directly. Validate the caller and the input before any write:
  `reject` does not undo writes made earlier in the same call.
- Resolve recipients on the server. Never trust a client-supplied recipient
  list.

## Declare functions in maypop.toml

```toml
[functions.score]
source = "functions/score.ts"
title = "Submit score"
description = "Records a verified score for the caller."
input_schema = { type = "object", required = ["points"], properties = { points = { type = "number" } } }
access = "signed_in"
roles = ["writer", "editor", "admin"]
elevated = true
quota_scope = "user"
```

- `source` is a `.ts`, `.js` or `.mjs` file inside the repository, or a prebuilt
  `.wasm` component. At most 16 functions per app; names use letters, digits,
  `_` and `-`.
- `access` defaults to `"none"`: nobody can call the function until you choose
  `"any"` (signed-out visitors included), `"signed_in"`, `"member"`, `"admin"`
  or `"owner"`. `roles` narrows the callers further.
- Someone who opens a public or unlisted app from its link gets a guest session
  even when signed in, so `"member"` refuses them. For a public game's scores or
  anything else visitors do under their own name, use `"signed_in"`: it accepts
  members and signed-in visitors and refuses signed-out ones. A signed-in visitor
  has role `writer` when the link lets people use the app and `reader` when it is
  view only. Keep `"member"` for member-only actions and for functions that use
  the [notify calls that need a member session](#notifications).
- `elevated` defaults to `false`: KV calls enforce the caller's own KV policy.
  Set `elevated = true` only when the function must read or write KV keys
  outside the caller's policy (such as app-wide totals or server-owned keys);
  check `caller()` before using that authority and return only what the caller
  may see. Deploying, staging, or publishing an `elevated = true` function
  requires app admin access. Drive always uses the caller's Drive permissions.
- `notify = true` allows `notify.send`, `notify.subscribe`,
  `notify.unsubscribe` and `notify.subscribers`.
- `feed = true` (preview; read [Feed cards](#feed-cards) first) allows
  `feed.post` and `feed.remove`. Deploying it fails with
  "`feed = true` is not available for this app" until feed cards are on for
  the app's owner; drop it then.
- All calls share the app budget. With `quota_scope = "user"` (default),
  signed-in callers also spend their own budget. Signed-out visitors always use
  only the app budget.
  Set `quota_scope = "app"` to charge only the app for everyone. `cost` (1 to
  100, default 1) sets how many call units each call uses. A timed-out call
  spends its full fuel reservation.
- `input_schema` is an object JSON Schema, inline or a path to a JSON file in
  the repository. Calls whose input does not match are refused before the
  handler runs. `timeout_ms` (at most 30000) and `fuel` bound one call.

The manifest rejects keys it does not know.

## Write the handler

Default-export one function. It receives the validated input and returns
`accept(data)` or `reject(reason, { code, details })`. Host helpers are
synchronous; there is no network, timer or filesystem access.

```ts
import { accept, caller, kv, reject } from "@basilica-digital/maypop-sdk/functions";

export default function score(input: { points: number }) {
  const me = caller().userId;
  if (!me) return reject("Sign in to submit a score", { code: "signed_out" });
  if (!Number.isInteger(input.points) || input.points < 0 || input.points > 100)
    return reject("Scores are whole numbers from 0 to 100", { code: "invalid" });
  const best = kv.get<number>(`scores/${me}`) ?? 0;
  if (input.points > best) kv.set(`scores/${me}`, input.points);
  return accept({ best: Math.max(best, input.points), players: kv.count("scores/") });
}
```

The CLI also accepts the import name `maypop-functions`. Helpers:

- `caller()`: app id, user id (`null` when signed out), roles, `isOwner`, `isAdmin`.
- `kv.get`, `kv.set`, `kv.delete`, `kv.count(prefix)` and
  `kv.query(prefix, { after, limit })`, which returns `{ entries, nextCursor,
  hasMore }`. Page with `after: nextCursor` while `hasMore`; each page holds at
  most 100 entries.
- `drive.write`, `read`, `url`, `metadata`, `list`, `delete`.
- `members()`, `roles.has(role)`, `roles.listMembers()`.
- `ai.chat`, `ai.decide`, `ai.image` and the other non-streaming AI calls.
- `purchases.products()` and `purchases.owned()`.
- `emit(topic, data)` writes an event record; `log(message, fields)` adds a
  log line that editors and admins can read.

## Notifications

A function with `notify = true` sends with `notify.send` and exactly one target:

- `{ recipients: [userId, ...] }`: 1 to 32 people in the app's audience.
- `{ topic: "leaderboard" }`: everyone subscribed to the topic. Delivered
  notifications carry `data.appTopic` with the topic name.
- `{ all: true }`: everyone the app can reach.

Add `title` and optionally `body`, `path` (an in-app path that opens on tap)
and `data`. A function can manage subscriptions with
`notify.subscribe({ topic, userId })`, `notify.unsubscribe(...)` and read
`notify.subscribers(topic)`.

Some calls need a caller with a member session and throw `forbidden` for a
guest, even a signed-in one: `notify.send` with `topic` or `all`,
`notify.subscribers`, and `notify.subscribe` or `notify.unsubscribe` with a
`userId`. Give functions that make them `access = "member"`. A signed-in guest
can still be subscribed or unsubscribed by leaving out `userId`.

In the browser the signed-in viewer manages their own topics with
`maypop.notify.list()`, `maypop.notify.subscribe(topic)` and
`maypop.notify.unsubscribe(topic)`. Anyone signed in can subscribe, and success
doesn't mean they will be notified. Maypop doesn't tell the app when they won't
be, so don't promise a notification in the UI. Direct client sends with
`maypop.notify({ to, title })` are refused with `403`; send from a function.

## Feed cards

Feed cards are in preview. In Maypop Studio, build or suggest them only when
`$MAYPOP_FEED_CARDS` is `1` in your shell. Otherwise don't, and if asked, say
they aren't available for this app yet. Outside Studio, deploying a function
with `feed = true` is refused unless the app's owner has feed cards on.

A function with `feed = true` posts cards to people's Home. Post a card for
something that stays true for a while (today's puzzle, an open poll, a running
score); send a notification when something needs attention now.

```ts
import { accept, feed } from "@basilica-digital/maypop-sdk/functions";

export default function handle() {
  return accept(feed.post({ key: "puzzle/today", title: "Today's puzzle is ready", path: "/puzzles/today" }));
}
```

- Each `key` (1-128 letters, digits and `_-/.:`) holds one live card. Posting
  it again replaces that card's `title` (required, at most 120 characters),
  `body` (at most 1,000), `path`, `blocks` and `buttons` in place and returns
  `replaced: true`; a field you leave out is cleared.
- `feed.remove(key)` returns `{ removed }`. Posting a removed key makes a new
  card.
- Cards take only `key`, `title`, `body`, `path`, `blocks` and `buttons`; any
  other field is refused.

### Stats

Put 1-4 numbers in large type between the body and the buttons when the numbers
are the news, such as a score or a final result:

```ts
feed.post({
  key: "record/5k",
  title: "New club record",
  path: "/records/5k",
  blocks: [{
    type: "stats",
    items: [{ label: "Points", value: 412 }, { label: "Time", value: "3:42" }],
  }],
});
```

- Send a number as a number, never formatted text: Home writes it for each
  reader's language, with at most 3 decimals. Use text of at most 16 characters
  for a time or a value with its unit; Home shows it as sent.
- `label` is at most 40 characters. Labels and text values are one line.
- `stats` is the only block `type`, and a card has at most 6 blocks. Older app
  versions leave out blocks they don't know, so the title must make sense alone.

### Buttons

Offer buttons for a quick choice someone can make without opening the app, such
as a poll vote or a like; anything longer opens the app through `path`. A press
on Home runs one of the app's functions as the person who pressed. A lunch poll,
posted when an admin calls `open-poll` from a control in the app:

```toml
[functions.open-poll]
source = "functions/open-poll.ts"
access = "admin"
feed = true
elevated = true

[functions.vote]
source = "functions/vote.ts"
access = "signed_in"
elevated = true
input_schema = { type = "object", required = ["pollId", "option", "on"], properties = { pollId = { type = "string" }, option = { type = "string" }, on = { type = "boolean" } } }
```

```ts
// functions/open-poll.ts
import { accept, feed, kv } from "@basilica-digital/maypop-sdk/functions";

export default function openPoll() {
  const pollId = "friday-lunch";
  const options = [{ id: "tacos", label: "Tacos" }, { id: "ramen", label: "Ramen" }];
  kv.set(`polls/${pollId}`, { options });
  return accept(feed.post({
    key: `poll/${pollId}`,
    title: "Where should we eat on Friday?",
    path: `/polls/${pollId}`,
    buttons: options.map(({ id, label }) => ({
      id, label, run: "vote",
      input: { pollId, option: id, on: true },
      undo: { pollId, option: id, on: false },
      tally: `votes/${pollId}`,
    })),
  }));
}
```

```ts
// functions/vote.ts
import { accept, caller, kv, reject } from "@basilica-digital/maypop-sdk/functions";

export default function vote({ pollId, option, on }: { pollId: string; option: string; on: boolean }) {
  const { userId } = caller();
  if (!userId) return reject("Sign in to vote.");
  const poll = kv.get<{ options: { id: string }[] }>(`polls/${pollId}`);
  if (!poll?.options.some(({ id }) => id === option)) return reject("This poll has closed.");
  const key = `votes/${pollId}/${userId}`;
  if (on) kv.set(key, option);
  else if (kv.get(key) === option) kv.delete(key);
  return accept();
}
```

A like is one button with `id: "like"`, its own `tally` such as
`likes/<photoId>`, and `on` in `input` and `undo` as above. Its function runs
`kv.set(key, "like")` when `on` is true and `kv.delete(key)` when it is false,
after rejecting a `photoId` the app doesn't have, as `vote` does for a poll.

- `tally` is a KV prefix. Each person has one record at `<tally>/<userId>` whose
  value is the `id` of the button they chose. Home counts the records, so never
  store a total or pass a count, and keep nothing else under the prefix. Give
  each new poll its own id, or it opens with the old votes.
- Only `elevated` functions may write those records; without a policy, any writer
  can add votes from the browser. In an `advanced`
  [`.maypop/kv-policy.json`](sdk-and-publishing.md#selling), allow at most `read`
  and `sync` on every tally prefix (`votes/**`, `likes/**`) and on `polls/**`.
  Any matching rule allows a write, so never make `**` writable. List every other
  key the app uses, because unlisted keys are denied.
- The function that posts a card with a `tally` needs `elevated = true`. The one
  a button runs has `access` `"signed_in"` or `"any"`, no `roles`, checks its
  input and can't use AI. Its `reject` reason is shown on the card, so write it
  for the person who pressed.
- One press can run the function twice, so set or delete the record as the input
  says and never flip it. For a poll's undo, check that the saved option matches
  before deleting. Without `undo`, pressing your current choice does nothing.
- A tally can't enforce limited places such as "first 10 to join".
- At most 6 buttons and 2 tallies a card, and 40 characters a label.
- `/_maypop/feed` on the dev server shows posted cards but can't press buttons.
  Test with `maypop functions invoke vote --local` and the button's `input`, then
  its `undo`.

## Call it from the browser

```ts
await maypop.ready();
const result = await maypop.functions.invoke<{ best: number }>("score", { points });
switch (result.status) {
  case "accepted":
    showBest(result.data.best);
    break;
  case "rejected":
    showError(result.rejection.reason);
    break;
  case "rate_limited":
    if (result.quota) disableFor(result.retryAfterSeconds);
    else showBusy();
    break;
  default:
    showError(result.error ?? result.status);
}
```

`maypop.functions.list()` returns the functions the current viewer may call.
`invoke` resolves with the outcome instead of throwing for rejections and rate
limits; handle transport errors separately and do not retry side effects
automatically. A caller the function's `access` or `roles` refuses gets a thrown
`maypop/forbidden` error whose message says why, such as "Sign in to use this
function". `maypop.functions.status(executionId)` reads a recorded call.

## Build and test locally

```sh
maypop functions build
maypop functions invoke score --local --port 5173 --input '{"points":42}'
```

Run `maypop functions build` in the app root after every handler or manifest
change. `maypop dev` builds them and starts the dev server, whose local host
runs the built functions against local KV, Drive, members and notifications.
The running dev server picks up a new build on the next call; pass its real
port to `--local`. To test as a signed-in visitor of a public app, set
`"viewer": { "session": "guest", "role": "writer" }` in `.maypop/local/dev.json`
and restart the dev server. Test a rejection and an acceptance, then reload the
app and check the saved data. `/_maypop/notifications` on the dev server shows captured
notifications and topic subscriptions.

Building `.ts`, `.js` and `.mjs` needs `esbuild`; local `.wasm` components need
Node and `@bytecodealliance/jco-transpile`. Install them in the project or point
`MAYPOP_FUNCTIONS_TOOLCHAIN_DIR` at a directory whose `node_modules` has them.
Maypop Studio has both installed.

## Publish and inspect

`maypop publish` builds the declared functions first, stages them and activates
them with the new app version, so the frontend and its functions go live
together and roll back together. Omitting `[functions]` keeps the live set; an
empty `[functions]` table clears it. In Maypop Studio, never publish or run
`maypop functions deploy` from the shell: Studio publishes milestones and
activates their functions itself.

After publishing, editors and admins can inspect the live app with
`maypop functions list`, `maypop functions status <execution-id>`,
`maypop functions logs [name]` and `maypop functions stats --function score --days 7`.
