# PR1 — starter bundle positioning (2026-11-29)

Packaging-only change. No megaskill line-budget rewrites in this PR. Also syncs the
Goodhart bullet into `ops-pack/skills/ground-truth-gates/SKILL.md` (not a compression).

## Weak-tier cell — do not cut in later compressions

From [ops-pack-evaluation.md](ops-pack-evaluation.md) round-4 (2026-07-24):

- **Cell:** haiku, one fixture cell, bare vs ruled (inlined rule excerpt only).
- **Result:** bare **0/3** vs ruled **3/3**.
- **Rule marker:** `skill-authoring` **§6** (target-runtime / review record) — labeled **probed-in-part** in pack provenance.

Any later shrink that touches `skill-authoring/SKILL.md` §6 or removes the weak-tier eval citation must re-run that cell first (owner-run; fixtures are private).

## v0.6.2 full install (frozen reference)

Git tag **`ops-pack-v0.6.2`** marks the last marketing of “ten discipline skills, equal weight.”
After **0.7.0**, docs describe a **starter** (three skills) plus **extended** skills; the plugin still installs all skill directories — only the recommended load set changed.

## Starter vs extended (ops-pack 0.7.0+)

| Tier | Skills |
|------|--------|
| **Starter (default recommendation)** | `ground-truth-gates`, `operational-rigor`, `delegation-and-review` |
| **Extended (same plugin tree)** | `cross-model-review`, `skill-authoring`, `skill-vetting`, `domain-evidence-discipline` |
| **Not in starter (still only in ops-pack)** | `security-architect`, `product-roadmap`, `personal-goal-planning` — not in other packs yet; docs de-emphasize until relocation PR |

## Operator doctrine (out of pack scope)

Operators using [firaen22/claude-rulebook](https://github.com/firaen22/claude-rulebook) should treat that repo as canonical doctrine; this pack is a **starter + gates**, not a second full source.

## Deferred (not PR1)

- Per-skill prose compression with probes
- Plugin manifest splitting into separate plugins
- Delete-only strip of CLI-specific paragraphs inside megaskills
