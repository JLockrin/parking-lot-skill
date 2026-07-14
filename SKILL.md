---
name: parking-lot
description: >
  Continually maintains `.codex-harness/parking-lot.md` for open product/design
  questions. Default: park every unresolved decision when it arises — do not wait
  for the user to say "park that." Sweep at loop checkpoints (product-engineering,
  concept-evaluation, introspect) and end of material chats. Remove or move items
  when addressed. Use whenever open questions, undecided choices, deferred work,
  "we'll decide later," or parking-lot come up — and when a parked item is decided
  or implemented. Newly parked PL-* items must immediately get /concept-evaluation-loop.
---

# parking-lot

Keep open questions in one file. **Park by default** when unresolved; remove when resolved.

This is a **continual capture** skill — not an on-request notepad. Agents must add
items as work produces questions, not only when someone remembers to invoke the skill.

## File

`.codex-harness/parking-lot.md`

Create it if missing (use the template at the bottom).

## Continual capture (default posture)

| Do | Don't |
|---|---|
| Park as soon as a question is unanswered in the same turn | Wait for "park that" / "add to parking lot" |
| **Immediately run `/concept-evaluation-loop` on each newly parked `PL-*`** (same turn / next agent step) | Park and leave unevaluated |
| Sweep at every mandatory checkpoint below | Assume "someone else will park it later" |
| Prefer one clear question per bullet | Dump brainstorm noise or already-locked decisions |
| Deduplicate — update an existing `PL-*` if the same question reappears | Duplicate the same question under a new ID |

If unsure whether something is open vs locked: **park it** with a short Context line,
then run the concept-evaluation loop. Owner can clear it later; an empty parking lot
that missed real questions is worse.

## Evaluate on park (mandatory)

Owner lock (2026-07-11): **every newly parked open decision gets `/concept-evaluation-loop` immediately.**

Skill: `.agents/skills/concept-evaluation-loop/SKILL.md` (or Cursor `/concept-evaluation-loop`).

| Trigger | Action |
|---|---|
| New `PL-*` added under Open / At Launch / Post-launch | Run concept-evaluation-loop on that question **before ending the turn** (or in the immediate next agent step) |
| Existing `PL-*` updated with a **materially new fork** | Re-run or extend eval; link new artifacts on the Docs line |
| Item only **moved** between sections (e.g. Open → At Launch) with no new question | No new eval |
| `PL-*` Docs already link a **dedicated** eval whose subject is this same question | Skip re-eval; do not spawn duplicates |
| Eval synthesis parks *further* open questions | Park each as new `PL-*` **and** evaluate each (same rule) |

After the eval finishes:

1. Link `evaluations/<eval-id>/synthesis.md` (or `meta-synthesis.md`) on the item’s **Docs** line.
2. Put the eval recommendation in **Context** (owner still locks).
3. Sweep parking lot per concept-evaluation checkpoint (park residual open Qs from synthesis — then evaluate those too).

Mode: auto-detect from the parked question (concept vs problem). Prefer problem mode when the item asks “which / how / what surfaces,” concept mode for yes/no or single proposals.

## Mandatory sweeps

Run this skill (read file → add/remove → one-line chat note) at **each** of these:

1. **End of a material chat turn** — anything deferred, undecided, or "need owner input" that was not locked in-thread. **New parks → evaluate immediately.**
2. **Product-engineering loop** — after Orient (surface existing open items that block or inform the ticket) and again in Record (park new questions raised during implement/validate). **New parks → evaluate immediately.**
3. **Concept-evaluation loop** — after `synthesis.md` / `meta-synthesis.md`: park every open question, deferred choice, and "if you proceed / if you defer" item that still needs a human or product decision — **then evaluate each newly parked item** (unless it already has a dedicated eval).
4. **loop-introspect** — any Follow-ups that are human decisions or design questions → parking lot (not only a checkbox in the introspection artifact) → **evaluate.**
5. **When the user decides or ships** — clear matching Open items (or move to Resolved).

Skipping a sweep because the turn "wasn't about parking lot" is a miss. If the sweep finds nothing new, leave the file unchanged — no chat noise required.

## When to add

Add an item when **any** of these is true and the answer is **not** locked in the same turn:

- User asks something that can’t be answered yet
- A decision is deferred (“later”, “not now”, “park that”, “we’ll decide”)
- Eval / design / synthesis leaves a follow-up question or undecided fork
- Implementation needs a choice that isn’t locked (copy, scope, UX, theology bar, pricing, etc.)
- Validator or introspect surfaces a product/design question (not a pure code bug)
- Agent would otherwise ask the user a clarifying question that doesn’t block the *current* task — park it and evaluate when safe

Do **not** park:

- Things already locked in `02_Project_Revisions/` or clearly answered in-thread
- Pure implementation TODOs that already have (or should immediately get) a `BJG-*` ticket — link the ticket instead; park only if it’s still an open *decision*
- Transient debug hypotheses (“maybe it’s a cache issue”)

## When to remove

Remove (or move to **Resolved**) when:

- User decides / locks it
- It ships in code or a revision log
- It is superseded by a newer decision

Prefer **delete from Open** (keep the list short). Optionally append one line under **Resolved** with date + one-line outcome.

## Format

Each open item (Problem first):

```markdown
- [ ] **ID:** `PL-YYYYmmdd-xx` — <one-line title>
  - Problem: <one-sentence decision fork — required for every open item with or awaiting an eval>
  - Context: <optional one line>
  - Docs: [Label](relative-path) · …
  - Source: <chat / eval-id / ticket / file>
```

**Problem line:** Always the first field under the ID. Mirror the eval brief’s Problem / Subject in one sentence so the parking lot is scannable without opening artifacts.

**Docs links:** Prefer clickable markdown links to the underlying artifacts when they exist (eval `synthesis.md` / `meta-synthesis.md`, `02_Project_Revisions/*`, tickets). Paths are relative to `.codex-harness/parking-lot.md` (e.g. `evaluations/<id>/synthesis.md`, `../02_Project_Revisions/<file>.md`). Omit the Docs line only when the source is chat-only with no written artifact yet — and only until the mandatory park-eval lands, then add the Docs link.

Resolved lines should also link revision/eval docs when present (inline after the outcome).

IDs: date + sequential (`PL-20260711-01`). Don’t duplicate the same question — update the existing bullet.

## Workflow

1. Read `.codex-harness/parking-lot.md`.
2. Scan the current turn / loop artifacts for add/remove candidates (see Mandatory sweeps).
3. **Add** new open questions; **remove** addressed ones in the same edit when both happen.
4. For each **newly parked** `PL-*` without a dedicated eval: run `/concept-evaluation-loop`, then update Docs + Context.
5. If anything changed: one sentence in chat — what was parked / cleared / evaluated (don’t dump the whole file).
6. If nothing changed after a mandatory sweep: silent OK.

## Template (new file)

```markdown
# Parking lot

Open questions and deferred decisions. Agents: add when unresolved; remove when addressed.
**New parks → immediate `/concept-evaluation-loop`.**
Skill: `.agents/skills/parking-lot/SKILL.md`

## Open

<!-- none -->

## Resolved

<!-- optional: - YYYY-MM-DD — <question> → <outcome> -->
```
