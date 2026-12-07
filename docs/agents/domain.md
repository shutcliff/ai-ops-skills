# Domain Docs

How the engineering skills read this repo's domain documentation.

## Before exploring, read these

- **`GLOSSARY.md`** at the repo root: the terms this repo uses.
- **`.agents/adr/`**: the numbered decision records. This repo keeps them here, not in `docs/adr/`. Read the ones that touch the area you are about to work in, and write new ones here.

If a file is missing, proceed silently. The `/domain-modeling` skill creates them when terms or decisions get resolved.

## Use the glossary's vocabulary

When your output names a concept (an issue title, a proposal, a test name), use the term as `GLOSSARY.md` defines it. If the concept is not there yet, either you are inventing language (reconsider) or there is a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts a decision record, say so explicitly instead of overriding it silently:

> _Contradicts ADR-0002 (ship as a Claude Code plugin), but worth reopening because..._
