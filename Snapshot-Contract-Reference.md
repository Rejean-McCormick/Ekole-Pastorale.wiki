# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** Local content candidates, not approved school or ecclesial material.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](Authoring-and-Projection) · [Home](Home)

## `contracts/pastorale.temoin-native.schema.json`

SHA-256: `8d2a50c375b0eca6f6daeadb72492dee865e79fd39a40dc461a344004657bfeb`

- `$id`: `"urn:pastorale:temoin-native:0.1-draft"`
- `title`: `"Témoin et vertus - forme d'auteur candidate ARK-21 non normative Kristal Framework"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="pastorale.temoin-native/0.1-draft" |
| `namespace_id` | yes | type="string"; minLength=3 |
| `temoin_id` | yes | type="string"; pattern="^KQ[1-9][0-9]*$" |
| `statut` | yes | type="string" |
| `nom` | yes | type="string"; minLength=3 |
| `sources_primaires_a_collationner` | yes | type="array"; minItems=1; items: type="object" |
| `vertus_et_actes` | yes | type="array"; minItems=1; items: type="object" |
| `narrations_hagiographiques` | yes | type="object" |
| `miracles_attribues` | yes | type="object" |
| `statut_ecclesial` | yes | type="object" |
| `liens_vers_ekole` | yes | type="array"; items: type="object" |
| `publication_autorisee` | yes | const=false |
| `validations` | yes | type="object" |

## `contracts/pastorale.unite-native.schema.json`

SHA-256: `e519552c7763feb7a7208f459ecbad8b49840a53b10fe7822f43fcf62757e525`

- `$id`: `"urn:pastorale:unite-native:1.1-draft"`
- `title`: `"Unité pédagogique catholique fédérée, contrat éditorial expérimental (non normatif Framework)"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="pastorale.unite-native/1.1-draft" |
| `namespace_id` | yes | type="string"; minLength=3 |
| `unite_id` | yes | $ref="#/$defs/KQ" |
| `branche_id` | yes | $ref="#/$defs/KQ" |
| `theme_id` | yes | $ref="#/$defs/KQ" |
| `reference_id` | yes | $ref="#/$defs/KQ" |
| `predicat_appartenance_branche` | yes | $ref="#/$defs/KP" |
| `branche_code` | yes | enum=["message","miracles"] |
| `curriculum_id` | yes | type="string"; pattern="^[A-Za-z0-9_-]{1,80}$" |
| `langue` | yes | const="fr-CA" |
| `statut` | no | type="string" |
| `objectif` | yes | type="string"; minLength=20 |
| `preuve` | yes | type="string"; minLength=20 |
| `prerequis` | yes | type="array"; uniqueItems=true; items: type="string" |
| `niveau` | yes | enum=["introduction","approfondissement","application"] |
| `duree_minutes` | yes | type="integer"; minimum=120; maximum=1200 |
| `modules` | yes | type="array"; minItems=4; items: type="object" |
| `competences` | yes | type="array"; minItems=3; items: type="string" |
| `questions_difficiles` | yes | type="array"; minItems=1; items: type="string" |
| `references` | yes | type="array"; minItems=1; items: type="object" |
| `activites` | yes | type="array"; minItems=1; items: type="object" |
| `evaluation` | yes | type="object" |
| `sauvegarde` | yes | type="object" |
| `bibliographie_cible` | yes | type="array"; minItems=1; items: type="object" |
| `registres_documentaires` | yes | type="array"; minItems=3; uniqueItems=true; items: type="string" |
| `diffusion` | yes | type="object" |
| `approbations` | yes | type="object" |
| `epistemologie` | yes | type="object" |
| `validation` | yes | type="object" |
| `publication_autorisee` | yes | const=false |
| `guide_enseignant` | yes | type="object" |

Named definitions: `KQ`, `KP`, `KS`.
