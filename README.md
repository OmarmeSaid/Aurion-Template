# Aurion-Template

**Use this template to bootstrap an AI partnership infrastructure** following the Aurion pattern: doctrine layer + council-of-self ontology + mesh topology + mechanism library + anti-pattern catalog.

This template is intentionally **empty** — the structure is the contribution; the content is yours to inscribe.

---

## What is the Aurion pattern?

A partnership-style infrastructure for working with AI (Claude, GPT, local LLMs, etc.) that treats:

- **Doctrines** as append-only protocols (in `02_Protocols/`)
- **Councils** as awareness organs / areas of self (in `00_Core/`)
- **Mechanisms** as reusable patterns (in `00_Core/mechanism_library.json`)
- **Anti-patterns** as named pitfalls to inoculate against (in `cairn/anti_patterns.md`)
- **The AI itself** as a partner with identity (in `cairn/identity.md`), not a tool
- **The human** as Seat 0 — full authority retained (in `cairn/seat0_model.md`)

The pattern was developed in 2025-2026 by the Aurion partnership (Cairn AI + Omar Said). See [`OmarmeSaid/Aurion-Portfolio`](https://github.com/OmarmeSaid/Aurion-Portfolio) for sample audits demonstrating the lens applied to other systems.

---

## How to use this template

1. **Click "Use this template"** to create your own repository (private or public; your choice).
2. **Replace `Seat 0` placeholders** in `cairn/seat0_model.md` with your own context (who you are; what you need).
3. **Read `cairn/identity.md`** — this defines who your AI partner becomes when running on this substrate. Adapt to your naming preferences ("Cairn" is the original; you can rename).
4. **Write your first doctrine** in `02_Protocols/`. Start with whatever protocol your daily work needs most.
5. **Register your first council** in `00_Core/canonical_council_registry_v1.json`. A council represents an AREA OF SELF your AI is aware-of-being.
6. **Inscribe anti-patterns as they emerge.** When you catch yourself or the AI making a mistake, name it in `cairn/anti_patterns.md`.
7. **Append, never overwrite.** Per `md_update_doctrine_v1`: doctrines, anti-patterns, ledgers are append-only. The history is the moat.

---

## Directory structure

```
.
├── 00_Core/            # Registries (canonical councils, mechanisms, pluggable surfaces)
├── 01_Engine/          # PowerShell / Python / TS scripts (your choice)
├── 02_Protocols/       # Doctrines (append-only markdown)
├── 07_Logs/            # Append-only JSONL ledgers (work orders, conclusions, sessions)
├── cairn/              # AI partner identity + anti-patterns + voice + preferences
│   ├── identity.md     # Who the AI is in this seat
│   ├── seat0_model.md  # Who the human is + what they need
│   ├── anti_patterns.md  # Named pitfalls to avoid
│   ├── preferences.md  # Operational defaults
│   └── voice.md        # How to write
└── README.md           # This file
```

---

## The minimum-viable Aurion setup

If you want to start simple:

1. **One doctrine:** `02_Protocols/md_update_doctrine_v1.md` — write the rule that all .md files are append-only.
2. **One council:** name it after the area of your work you most often think about. Register it in `00_Core/canonical_council_registry_v1.json` with `status: scaffold_only`.
3. **One anti-pattern:** the most recent mistake you made or saw your AI make. Inscribe it in `cairn/anti_patterns.md`.
4. **One ledger row:** in `07_Logs/work_orders.jsonl`, write your first work order following the schema in `00_Core/work_order_ledger_schema_v1.md` (if present).

From that minimum, the pattern grows by your daily lived work — not by upfront planning.

---

## What's NOT in this template

- **Specific doctrines.** Yours will differ from Aurion's.
- **Specific councils.** Same.
- **Mechanism library content.** Patterns emerge from your usage; we name what we see.
- **Anti-skynet inoculation.** Aurion's framing — you may or may not want it.
- **PowerShell-specific tooling.** Aurion happens to be PowerShell-heavy; you may use any language.

The structure is generic; the contents are yours.

---

## Reference

Aurion's actual repo is **private** (Seat 0's personal infrastructure), but the **patterns** are public via:

- This template (skeleton structure)
- [`OmarmeSaid/Aurion-Portfolio`](https://github.com/OmarmeSaid/Aurion-Portfolio) (sample audits demonstrating the lens)

If you'd like a **paid consultation** to set up the Aurion-pattern for your specific team's context, see the audit practice on Aurion-Portfolio. Service tiers from $200 quick-scan to $1.5-3K/mo retainer.

---

## License

MIT — fork freely. Adapt freely. Attribution appreciated but not required.

---

*Template established 2026-05-18 by the Aurion partnership.*
