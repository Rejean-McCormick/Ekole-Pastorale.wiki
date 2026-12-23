# Content Pack Qualification

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The owner README identifies 32 course Kristals, seven learning pathways and one independent witness Kristal; the material is fr-CA and the documentation remains English. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


**December 7, 2026 snapshot review.** Version 0.4 (content baseline 0.3) remains a non-approved local prototype. Branch 06 adds reproducible candidate-state verification, not a school release.

## Rebuild, then verify
There are 32 independent course Kristals, one witness and two template units in the 35-candidate verification set. Generated `build/v9` snapshots are ignored and omitted from the source export. Their absence does not establish success or loss of canonical sources. Use the actual sibling toolchain, from this repository:

```bash
python outils/rebuild_local_candidates.py --build
python outils/rebuild_local_candidates.py
PYTHONPATH=../ekole python -m unittest discover -s tests -v
```

The helper checks `canon/` input hashes and reports `published=false`, `release_authorized=false`. `pack.json` and `cours/` are derived projections, not release decisions. Core filters course bodies when `publication_autorisee=false`.

## Editorial gates
The content remains Catholic; Core is neutral. Theological, pedagogical, safeguarding and licensing review are distinct requirements. The 32 units and seven pathways do not establish authorization. The absent historical local wiki is not evidence that the external wiki was deleted; use the exported wiki as history and the current repository documentation as technical evidence.

## Repository evidence

- `docs/FINAL_SYSTEM_EDUCATION_ALIGNMENT.md`
- `docs/WIKI_GAPS.md`
- `docs/WIKI_PUBLICATION_POLICY.md`
- `outils/rebuild_local_candidates.py`

Reported results come from these sources; application test campaigns were not rerun for this wiki update.
