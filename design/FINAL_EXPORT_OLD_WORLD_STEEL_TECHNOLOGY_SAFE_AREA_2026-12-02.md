# Old World Steel Technology final-export safe-area closure

Recorded December 2, 2026. Source parent: `b03556f66a98f653f72e1f0538ef66bb4ab2df98`.

## Scope and authority

This closes only the final-export framing review for N07-I03 **Gearhouse Labs → Titan Mill → Machina Nexus**. It does not certify edition art, rarity assignments, permanent URIs, token metadata, contracts or launch readiness.

## Actual-source audit

The three selected repository PNGs were decoded and inspected at native 1024×1536 and equal-width 512×768 sizes. Cyan lines on the QA derivative mark the 3% guides: 31 px horizontally and 46 px vertically at native size; 16 px and 23 px at review size.

| Stage | Selected source reviewed | Result |
|---|---|---|
| I — Gearhouse Labs | `assets/pixel-stage-i/gearhouse-labs-v1.png` | Pass without derivative. The complete roof, chimney, secure lab, attached yard wall, entrance and approach clear all guides. |
| II — Titan Mill | `assets/pixel-evolutions/titan-mill-v1.png` | Fails the production-crop gate: the attached secure-yard wall enters the left guide and leaves inadequate crop tolerance. Original preserved. |
| III — Machina Nexus | `assets/pixel-evolutions/machina-nexus-v1.png` | Fails the production-crop gate: the attached secure-yard wall enters the left guide. Original preserved. |

All three source files reproduce their recorded dimensions, bytes, SHA-256 values and repository blob IDs:

| Source | Bytes | SHA-256 | Git blob |
|---|---:|---|---|
| Gearhouse Labs v1 | 2,931,327 | `0202d34660f0a161aaf1b34db67731d2a1ac193c717738b6e87e4bc52e387829` | `988b6e16cdbfaf28a9efc23c1392bb1adb4caff1` |
| Titan Mill v1 | 3,151,950 | `54415e70a261d70b9e273128fd5fcbbb2b0586f733b14615782a022bc5349bf2` | `6ad60c7612a6518800b637ef7b684561bd85be1e` |
| Machina Nexus v1 | 3,352,949 | `7214a59b7f1c20c64fd6886b0b7a0ffd90409f0f8860c2d5eb6d4982cc877ac6` | `91378aefcf8fbc0b49d3a78d29ad4d15da469554` |

## Versioned corrections

Selected corrections:

- `assets/candidates/final-export-corrections/titan-mill-safe-area-v2.png`
- `assets/candidates/final-export-corrections/machina-nexus-safe-area-v2.png`

For each correction, the accepted v1 presentation is uniformly point-resized to 92.75% on an edge-compatible 1104×1656 extension and centered at x=40/y=60 before returning to the canonical 1024×1536 frame. The retained source frame is inset 37 px from both sides and 56 px from top and bottom, clearing the 31/46 px guides. A 12 px feather is limited to source-frame edge background; the top architecture remains opaque. The added top reserve uses a building-free vertical sky sample from the corresponding source. No architecture was regenerated.

Native and 512×768 review confirms:

- exact single **TITAN MILL** and **MACHINA NEXUS** signage;
- sealed blue research chambers, orange engineering rigs and visible gear/robotics systems;
- attached, visibly supported test decks, service bridges, towers and machinery crowns;
- complete secure yards, entrances, foundations and dry street reserve;
- clear compact lab → taller research mill → three-tower computation nexus escalation; and
- no detached structures, visible seams, people, water, retail/residential program or baked edition traits.

## Integrity evidence

| File | Dimensions / mode | Bytes | SHA-256 | Git blob |
|---|---:|---:|---|---|
| `assets/candidates/final-export-corrections/titan-mill-safe-area-v2.png` | 1024×1536 RGB PNG | 2,783,226 | `acbc2b82563ebb9659a0ce48eefacadbc2994d5e10c059c4da4d61fc39e4c802` | `af09e9ea80ea4b9d4090631affeeb87285bb592a` |
| `assets/candidates/final-export-corrections/machina-nexus-safe-area-v2.png` | 1024×1536 RGB PNG | 2,919,013 | `60431d7a8e63f16905d3e977b6bcf7d46d54d5b5596f63a75d4b58955fde5232` | `41d3693736b790c8a33fbaa7962bbeff83b00fb4` |
| `assets/qa/final-export/old-world-steel-technology-safe-area-v2.png` | 1536×768 RGBA PNG | 2,556,908 | `41b3ae225f57ca94f320d6c12897a9c8bec24e12e24fda5274aeceae8dc88ff6` | `d95c896a6b3d9fdd171f91ca1c96b1e41e24a06a` |

The QA image is evidence only. It places unchanged Stage I beside corrected Stages II/III at equal width with all 3% guides visible; it is not token art.

## Manifest selection reconciliation

The selected-set validator initially found 154 records marked `selected_for_architectural_master` despite the canonical 150-slot summary. The four extras were superseded sources whose newer corrected paths were already selected in `PIXEL_EVOLUTION_INVENTORY.json`: Lunar Marina Arcology v1, Tidal Array v1, Apollo Palace environment-composite v1 and Olympian Conservatory environment-composite v1. Their manifest flags are now corrected to preserved source records. Missing identity IDs were also restored on the already-selected Harmony Habitat (`N09-I01`) and Scarlet Habitat (`N10-I01`) environment composites. No artwork, inventory path, stage name or coverage count changed. The manifest now resolves to exactly 150 selected records covering 150 unique identity/stage slots.

## Gate result and next action

The Old World Steel Technology final-export framing gate is closed. Selected architectural-master coverage remains 150/150 and final NFT-certified stage art remains 0/150.

Next: audit Old World Steel Entertainment — Boiler Hall → Foundry Palace → Imperial Engineworks — at native and thumbnail sizes for safe area, camera consistency, exact typography, supported venue program and functional readability. Preserve passing masters and version only measured failures.
