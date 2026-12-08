# Catho Reference Integration

The project is intended to use the wider Catholic intellectual and spiritual heritage without duplicating that heritage into every course.

## Current state

The provided historical **A-Kristal-Catho** artifacts have been inventoried in:

```text
federation/catho-legacy-bridge.json
```

This file records two exact artifact hashes and historical source entries. The archive analyzed for the prototype reported **38 Doctors of the Church** and **138 documentary source references**. These figures describe the material inventoried in the supplied snapshot; they are not proof that every entry has been checked against the latest external authority or migrated into v11.

The bridge's status explicitly identifies it as a **pinned historical artifact, not a v11 crosswalk**.

## What is not yet implemented

- No automatic assignment of new v11 `KQ` identities to old person records.
- No confirmed equivalence between identifiers based only on their labels.
- No claim that all historical references are publication-ready or fully licensed.
- No live semantic federation from every course to independently versioned Catho artifacts.

## Proposed staged migration

1. **Inventory:** preserve original artifacts, their SHA256 hashes, source metadata, and licenses.
2. **Set ownership:** distinguish corpus, people/works index, saints/witnesses, and teaching sequences.
3. **Create reviewed v11 identities:** establish new namespace-scoped entities from genuinely reviewed records.
4. **Maintain a crosswalk:** store historic ID, new local ID, evidence, reviewer, date, relationship type, and status (unresolved/candidate/confirmed/rejected).
5. **Validate:** run Framework v11 checks, examine lexical coverage and assertion provenance, and verify state commitments.
6. **Pin references:** only reviewed references to known committed states should be consumed by course Kristals.

**Never** treat lexical similarity or historical URN spelling as a definitive semantic equivalence.

## Saints: writings and lived witness

A saint may be significant not only for the works they wrote, but also for virtues embodied in their life. The ARK-21 prototype for Francis of Assisi therefore separates writings, historical actions, later hagiography, virtue exemplars, and miracle-attribution narratives. It does not independently authenticate miracles.

Future saint records should be built as separate source-bearing Kristals and reused by multiple lessons.

## Audit tool

`outils/auditer_catho.py` checks the current documentary bridge against local historical assets when those assets are supplied. It does **not** perform the semantic migration described above.

Related pages: [Arketypes](Arketypes-ARK-20-and-ARK-21.md) and [Editorial Principles](Editorial-Principles.md).

## Référence propriétaire — snapshot du 7 décembre 2026

Migration-specific integration; not public disclosure.

### Ce qui existe à ce stade

Les deux artefacts historiques suivants ont été identifiés et adressés **par empreintes exactes** dans `federation/catho-legacy-bridge.json` : `canon/domain/personnes-reconnaissances.json` et `knowledge-base/corpus/corpus-chretien.semantic.json`. Le premier contient 38 docteurs reconnus dans la taxonomie donnée. Le second contient 138 références documentaires. Les assertions bibliques, théologiques, et les titres d'auteurs font partie de ce corpus historique, qui n'est **pas** un graphe v11 natif. Les ressemblances textuelles ne valent pas approbation d'identité.

### Processus recommandé, sans migration destructive

**Phase 1 — Inventaire** : classer les artefacts existants, états, sources, licences et statuts historiques. Garder les octets d'origine et leurs SHA256 comme reçus immuables.

**Phase 2 — Définir les propriétaires** : séparer le patrimoine des textes, l'index des personnes et œuvres, les dossiers de saints et les séquences pédagogiques. Une école ne possède pas automatiquement toutes ces connaissances.

**Phase 3 — Nouveaux namespaces** : générer les KQ/KP/KA/KS v11 à partir des entités réellement relues. Les chaînes historiques telles que `urn:kristal:catho:personne:*` sont conservées comme références historiques, jamais renumérotées ni prises pour des KQ valables.

**Phase 4 — Table de correspondances révisée** : enregistrer l'ancienne référence, la nouvelle identité locale, le type de relation, sa preuve, le réviseur, la date et le statut. Autoriser les statuts *non résolu*, *candidat*, *confirmé*, *rejeté*; aucun texte de libellé ne déclenche une relation confirmée.

**Phase 5 — Test de cohérence** : check-v11, validation Framework, contrôle du catalogue linguistique, couverture des assertions et comparaison des engagements d'état. Pour les saints, distinguer l'écrit authentifié et le récit hagiographique.

**Phase 6 — Actualiser les liens pédagogiques** : seules des références vers des états connus (state_ref, logical State Commitment et identifiants namespacés) peuvent alimenter des cours par l'interface fédérée. La provenance doit être exportée avec le cours et une nouvelle décision est nécessaire lors de l'évolution d'une source.

L'audit actuel `auditer_catho.py` n'effectue **que la phase 1 pour deux artefacts** : il ne doit jamais être présenté comme une migration finale.

Source du dépôt : `docs/MIGRATION_CATHO_V11.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
