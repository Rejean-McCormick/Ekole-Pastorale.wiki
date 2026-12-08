# Architecture

## Projection gates and editorial ownership (0.4)

The 32 ARK-20 learning workspaces and one ARK-21 witness workspace are the canonical content candidates; the Core consumes the derived `ekole.content-pack/0.1`. The content repository does not fork the neutral engine. Branch membership is a typed KQ–KP–KQ assertion, not inferred from a label. Cross-branch mandatory prerequisites are rejected under the current curriculum rule.

A rebuild must verify Framework v11 and logical state checks, local identity, graph, branch relation, modules, durations, rubrics, safeguards, prerequisites and v9 logical commitments. Editing `canon/domain/pedagogie/unite.json` requires a new reviewed revision and rebuild, not a correction in the projected HTML. ARK-20/21 extensions and their draft domain schemas are not universal Framework norms.

The Catho bridge pins historical artifacts (38 Doctors and 138 references); it is documentary, not a resolved v11 migration. Teacher rubrics and internal safeguards must not leak into learner views. The learner prototype remains marked non-approved; theological, pedagogical, safeguarding and licensing review are distinct gates. See [Content Pack Qualification](Content-Pack-Qualification).

### Snapshot code landmarks (static review)

- `outils/projeter_ekole.py` — `read`, `put`, `require`, `within`
- `outils/rebuild_local_candidates.py` — `locations`, `canonical_hashes`, `run`, `main`
- `outils/auditer_catho.py` — `audit`
- `tests/test_integration.py` — `TestsPastorale`
- `tests/test_pastorale.py` — `PastoralTests`

Owner documentation: `docs/DECISIONS_ARCHITECTURE.md`, `README.md`. Test files are present in the snapshot; their execution was not repeated for this wiki review.

## Design rule

**Ekole Core is a standalone, neutral learning engine.** It must not contain Catholic-specific logic, saints, miracles, or local curriculum rules. The same Core can consume `ekole-quebec` or `ecole-pastorale` as separate content packs.

```text
                        Content repositories

  ekole-quebec/                         ecole-pastorale/
  (separate school)                     (Catholic school)
                                       ┌───────────────────────┐
  Independent content                   │ 32 ARK-20 Kristals    │
                                       │ 1 ARK-21 witness      │
                                       │ Catho legacy bridge   │
                                       └───────────┬───────────┘
                                                   │
                                      validate / derive
                                                   │
                                       ┌───────────▼───────────┐
                                       │ pack.json + cours/    │
                                       │ publications/eleve/   │
                                       └───────────┬───────────┘
                                                   │
                        select a content pack      │
                                   ┌───────────────▼─────┐
                                   │      ekole/         │
                                   │ neutral Ekole Core  │
                                   └─────────────────────┘
```

## Responsibilities

| Layer | Owns | Must not own |
| --- | --- | --- |
| **Ekole Core** (`../ekole`) | Web servers, course loading, navigation, general student/teacher features | Catholic doctrine or site-specific curriculum |
| **Pastorale Kristal sources** (`kristals/`) | Canonical learning units, objectives, teaching sequence, assessments, namespace-scoped semantics | Other Kristals' primary historical sources |
| **Witness Kristals** (`kristals-temoins/`) | Sources and structured testimony about saints or witnesses | Automatic recognition of miracles, doctrinal authority |
| **Federation** (`federation/`) | Pinned documentary references and candidate links | Unreviewed v11 identity equivalences |
| **Ekole projection** (root `pack.json`, `cours/`, etc.) | Runnable, derived views for Core | Canonical source edits |

## Data flow

1. Write and review the **canonical learning-unit JSON** of one Kristal.
2. Validate its v11 graph, local workspace, and content quality.
3. Rebuild the v9 logical state commitment if canonical content has changed.
4. Run `outils/projeter_ekole.py` to regenerate the Core-facing files.
5. Verify the pack with `demarrer_pastorale.py --verifier`.
6. Open the school locally for testing.

## Two branches, no forced dependencies

The projector checks that a course prerequisite remains within its own branch. A mixed **pathway** may include materials from both branches, but no module in the message branch requires a learner to complete the miracles branch first.

Both branches are Catholic. Separation is an instructional design boundary, not a claim that religious teachings and miracles are doctrinally unrelated.

## Teacher and learner projections

- `cours/` contains the **teacher-oriented** generated JSON, including assessment fields and lesson guidance.
- `publications/eleve/` contains **learner-oriented** generated JSON; it omits private teacher rubrics and safeguarding notes.
- Learner views remain local demonstrations and explicitly indicate that publication is **not authorized**.

## Useful entry points

- `pack.json`: `ekole.content-pack/0.1` manifest.
- `demarrer_pastorale.py`: sibling-Core launcher.
- `outils/projeter_ekole.py`: strict content compiler/projector.
- `contracts/`: editorial schemas, **not** upstream v11 standards.
- `provenance-derivation.json`: generated provenance record.

Next: [Kristal Framework v11](Kristal-Framework-v11.md) and [Authoring and Projection](Authoring-and-Projection.md).
