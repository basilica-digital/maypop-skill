# Make the first visit useful and the next one easy

## The first five seconds

Put the main action on the first screen. A puzzle opens with a playable board,
a music pad makes a sound on the first tap, and a calculator accepts input
immediately. Teach by doing. Skip onboarding walls and feature tours. Every
empty, completed or recoverable error state needs a useful next action.

Seed a meaningful example with `maypop.kv.seed(prefix, entries)`, using fixed
keys. It waits for the first sync, does nothing if the collection has entries,
and never rewrites a key that was changed or deleted. Never check `get`, `list`,
`subscribe` or a "seeded" marker and then call `set`: in a new browser they are
empty until the first sync, so the samples would overwrite saved data. If the
installed SDK has no `seed`, update it.
Prefer a local, editable sample until the person chooses to keep it.
Never invent activity from other people or refill a list someone cleared.
Give the owner a "Clear sample data" control that removes every seeded record.

## Give people a reason to return

Save work in `maypop.kv` instead of `localStorage`. Scope private keys and
access policies to the app-specific user. Offer to resume a game from its last
checkpoint or reopen an unfinished sketch. Preserve a clear way to start over.

Pick one reason to come back that fits the activity. A runner can show a
personal best and offer another try. A practice journal can show a history
timeline or a streak. A puzzle can use the same daily or weekly challenge
seed for friends and let late arrivals replay earlier challenges. Keep simple
utilities focused. A calculator needs no streak, badge row or invite prompt.

## Share a specific moment

- Use `maypop.members()` for an app roster. Put lasting shared boards or moves
  in shared `maypop.kv` with an explicit access policy. Use `maypop.multiplayer`
  for live cursors, presence and low-latency room play. Restore durable results
  when a player reconnects.
- Invite a friend into a specific challenge, board or co-op room. Build the
  link with `maypop.link.to(path)` or offer `maypop.share({ path })` on a
  deliberate tap. Route from `maypop.launchPath` and offer another activity
  if the room closed. A link never grants access to private data.
- Offer opt-in `maypop.notify` topic subscriptions for useful events such as
  the next player's move. Send from a server function with a link back to the
  game. Make unsubscribing easy. Skip generic reminders.

## Sound that responds to play

Pick the cheapest sound that fits:

- **UI clicks, ticks, simple beeps and tones:** the Web Audio API (0 credits)
- **Chimes, foley, real sound effects and short loops:** `--kind sfx` (about 1 credit)
- **Full background music tracks:** `--kind music` (20 credits)

Never use `music` for a short sound. If `sfx` fails, fall back to Web Audio.

Use the Web Audio API for immediate UI clicks, synth hits and notes that
change pitch with play. Resume the audio context from a user gesture and give
people a mute control. Keep the app usable without sound.

Generate rich audio once during the build and ship the files:

```sh
maypop ai audio --kind sfx --duration 1 --prompt "Single wooden tile drop" --output public/audio/drop.mp3
maypop ai audio --kind sfx --duration 10 --loop --prompt "Quiet forest ambience" --output public/audio/forest.mp3
```

Play them from a relative path such as `./audio/drop.mp3`, never `/audio/drop.mp3`.
In Studio, use `maypop-media audio --kind music` or `--kind sfx`. It can save to
the app shelf instead, and the page then uses `/_shelf/<name>`. Preload short effects.

Do not ask for music of a set length: it can stop mid-phrase. Ask for a seamless
instrumental loop, or for a full track with a clean ending. Looping the raw file
leaves a jump or a gap, so decode a loop with Web Audio, trim the silence and
crossfade 1.5–2 seconds of its tail into its head. Let a full track end, pause
briefly, then start it again.

A game soundtrack starts on the first interaction and keeps going for the
whole session, with a mute toggle in the HUD. In other apps, keep long music off until
someone asks for it.
