# Maypop app skill

Rules for `skill/`. The root `AGENTS.md` still applies; the layout is in
[`README.md`](README.md).

- **The reader is an agent building an app outside the company.** Like
  `docs/`, it never names internal services, tables, flags or tickets.
- **`SKILL.md` routes; `references/` explain.** Keep `SKILL.md` to routing
  and the platform invariants an agent must not break, and put detail in the
  reference the route points to.
- **The installed SDK declarations are the source of truth.** Point to them
  for exact signatures and limits instead of copying them here.
- **A change to what apps can do** (SDK, CLI or platform behaviour) updates
  the skill in the same MR.
