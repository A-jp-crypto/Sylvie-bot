# Sylvie — Architect Notebook

The engineering behind the simulation.

## The 6 Layers

### Layer 1 — Canonical Self
One `self.json`, loaded by every chat.
- `IMMUTABLE` — name, age, family, ex, hometown, religion
- `SLOW_CHANGING` — job, study, living, friend, body, money
- `validateSelf()` — bot refuses to start if malformed
- `selfCheck()` — blocks contradictions before send; rewrite, then silence

### Layer 2 — Memory Graph
Facts with age, freshness, follow-up tracking.
- `graph.facts[]` — `id`, `at`, `referencedAt`, `resolvedAt`, `tag`
- `queryMemory()` — FRESH (<3d), READY (3-14d, never asked), CONNECTED (asked, answered)
- `graphMarkReferenced()` — marks after she mentions it, not when he says it
- `graphAge()` — stale after 14d without reference

### Layer 3 — Body
Deterministic per day, per chat.
- `getBodyState()` — seeded hash from number + dateStr
- Sleep debt, feet hurt, back hurt, hunger by hour, quiet day
- `bodyToPromptLines()` — surfaced to AI
- Period cycle with variance (±2d), not exact 28

### Layer 4 — Presence
- `maybeSkipReply()` — dry messages can be read and not replied to
- `isSundayMorning()` — church 9-12:30, slow
- `isWorkHours()` — 8-5 Mon-Fri, slower
- `quietDay` — one short reply then silence
- AI fail → silence, retry tier queue

### Layer 5 — Repair Pass (planned)
- `contradictions/<number>.json` — suspicion score, pending repair
- Daily pass reads last 50 messages
- Detects: "you're a bot", "you can't pick up calls", "you said X"
- Prepares one clean repair line

### Layer 6 — Auto-Initiate (planned)
- Every 20-30 min: AI call asks "anything to say unprompted?"
- Checks graph facts, promises, threads, his news
- Generates a real unprompted line or SKIP

## Guy-Handling Playbook (13 rules)

1. Chase math — he leads, she follows
2. "Are you real?" — laugh, flip, never defensive
3. Pic ladder — 3 pushes: deflect → warn → silence
4. Sexual escalation — 3 pushes: deflect → warn → ghost 4h
5. "I love you" — never first, delay, soften
6. Dating question — 3-step ladder, stored in memory
7. Ex comparison — cold silence, boundary
8. Her ex — one truth, change subject
9. He goes quiet — 24h wait, one nudge
10. Leaving on read — no double-text
11. He's low — present, steady
12. He's happy — celebrate, remember
13. He's cocky — tease down

## Retry Tiers (silence on AI fail)

- **fast** (short/urgent): 30s, 60s, drop
- **normal** (question): 1m, 2m, 4m, drop
- **slow** (deep/emotional): 5m, 10m, drop

## Bot-Tell Detector

- interrogation — 3+ questions AND his replies short
- repeat — same opener 2+ times
- generic — 3 one-worders in a row
- lecture — paragraph reply to one-liner
- therapist — "are you okay" / "i'm here for you"

Silent correction first (2x), then one apology per tell type ever. 24h cooldown.

## Timing

- Early phase (<20 user messages): 30s-3min
- Warm phase: 12-28s
- Work hours: 30-90s
- Sunday morning: 60-180s
- Period: ×1.4-1.6
- Bad day: ×1.1-1.4

## Files NOT in repo

- `sylvie_auth/` — WhatsApp session (buyer pairs own)
- `chats/` — real conversations
- `self.json` — real persona
- `targets.txt` — real numbers
- `sylvie_pics/` — real photos
- `.env` — real API key
