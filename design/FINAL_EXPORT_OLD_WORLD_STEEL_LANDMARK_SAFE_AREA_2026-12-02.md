# Old World Steel Landmark final-export safe-area closure

Recorded December 2, 2026. Source parent: `e8f11addfc91908571d96f1cb192d6389407a05c`.

## Scope and authority

This closes only the final-export framing review for N07-I05 **Rivet Monument → Iron Crown Spire → Colossus of Steel** and completes the bounded five-lineage Old World Steel final-export review. It does not certify edition art, rarity assignments, permanent URIs, token metadata, contracts or launch readiness.

## Actual-source audit

The three selected repository PNGs were decoded and inspected at native 1024×1536 and equal-width 512×768 sizes. Cyan lines on the QA derivative mark the 3% guides: 31 px horizontally and 46 px vertically at native size; 16 px and 23 px at review size.

| Stage | Selected source reviewed | Result |
|---|---|---|
| I — Rivet Monument | `assets/pixel-stage-i/rivet-monument-v1.png` | Pass without derivative. Complete lantern, roof, observation room, riveted support, brick base, steps and approach clear all guides. |
| II — Iron Crown Spire | `assets/pixel-evolutions/iron-crown-spire-v1.png` | Fails the production-crop gate: the lantern finial enters the 46 px top guide. Original preserved. |
| III — Colossus of Steel | `assets/pixel-evolutions/colossus-of-steel-v1.png` | Fails the production-crop gate: the lantern finial enters the top guide and the expanded base/approach enters both horizontal guides. Original preserved. |

All three source files reproduce their recorded dimensions, bytes, SHA-256 values and repository blob IDs:

| Source | Bytes | SHA-256 | Git blob |
|---|---:|---|---|
| Rivet Monument v1 | 2,550,197 | `2dfee6c68c7472d13e5da5b75dadfde2991f2c94810098b70d376828759fef45` | `34aaf7ee13b0852d19f03b0e7d4d43d118a25729` |
| Iron Crown Spire v1 | 2,599,507 | `af10a3c84d300e825674faa0b1a027d01abd1c3b71f55825d9eb0ddaae02d760` | `82741aa7aaeea99ff7fcdfc365caec24efa584e7` |
| Colossus of Steel v1 | 2,934,006 | `7609cb6b3c77c673e0f90b9f34fdd2ee054baabb8d78509ebd5c889878873dd1` | `f4edc5d673abc0b55844319ebe09e12b56d9ccbb` |

## Versioned corrections

Selected corrections:

- `assets/candidates/final-export-corrections/iron-crown-spire-safe-area-v2.png`
- `assets/candidates/final-export-corrections/colossus-of-steel-safe-area-v2.png`

For each correction, the accepted v1 presentation is uniformly point-resized to 92.75% and centered at x=40/y=60 on a low-frequency edge-compatible 1104×1656 atmospheric extension before returning to the canonical 1024×1536 frame. The retained source frame is inset 37 px from both sides and 56 px from top and bottom, clearing the 31/46 px guides. The extension is a blurred derivative of the corresponding atmosphere plus a building-free vertical sky sample at the top. A 12 px feather is limited to source-frame edge background and the top monument remains opaque. No monument geometry was regenerated.

The first unselected top-extension sample crossed the source finial and produced a horizontal gold artifact. It was rejected on actual-output review, replaced with a building-free sky sample and never promoted, committed or counted.

Native and 512×768 review confirms:

- exact single **IRON CROWN SPIRE** and **COLOSSUS OF STEEL** signage;
- vertically separated enclosed blue-glass observation levels and public telescope galleries;
- complete riveted supports from expanded brick footings through the crown structures;
- complete copper roofs, lanterns, finials, entrances, steps and dry ceremonial approaches;
- clear compact monument → two-level crown spire → massive multi-tier civic colossus escalation; and
- no detached structures, visible seams, people, occupied-building program or baked edition traits.

## Integrity evidence

| File | Dimensions / mode | Bytes | SHA-256 | Git blob |
|---|---:|---:|---|---|
| `assets/candidates/final-export-corrections/iron-crown-spire-safe-area-v2.png` | 1024×1536 RGB PNG | 2,193,106 | `e713f5228066de4b0a1c580e8167bf046a0377242209d87429e9adc1eaef056a` | `791cdaf820fe037e7f44a0f1dc788d64244a924e` |
| `assets/candidates/final-export-corrections/colossus-of-steel-safe-area-v2.png` | 1024×1536 RGB PNG | 2,461,781 | `56f0d39b31b8dcd4e1cf5273a0f2385774502fdb240d377dfc2e748654dcff8b` | `d7d9762f7b475362bc76afd34f700a7e5c4b3a3d` |
| `assets/qa/final-export/old-world-steel-landmark-safe-area-v2.png` | 1536×768 RGBA PNG | 2,229,166 | `02ab846aec42b3f7a8e099c91877364a539b45bad496818007cf9ec4456c6b06` | `cf598a2b5e0907af79e17ab7f270c365a4740b16` |
| `assets/qa/final-export/old-world-steel-collection-safe-area-v2.png` | 768×1920 RGBA PNG | 3,216,969 | `dc6a326fe155d72884bc5bfb864506b908b6521e3479feda9a102027550f9d67` | `09a3daa922e696446a5d8230c688fc90dbd43fc8` |

Both QA images are evidence only. The first compares the Landmark lineage at 512×768; the second compares all five Old World Steel lineages at 256×384 with 3% guides. Neither is token art.

## Neighborhood reconciliation

All 15 selected Old World Steel architectural masters were reopened in a five-row, three-stage comparison after the Residential, Retail, Technology, Entertainment and Landmark corrections. The resulting selected set passes:

- exact stage-specific naming and distinct building types;
- coherent brick, riveted iron, copper roofwork, industrial-blue glass and furnace-orange lighting;
- readable Stage I → II → III architectural escalation in every row;
- attached structural support for bridges, decks, galleries, crowns and observation levels;
- complete primary architecture, crowns, bases and future sky/street reserve outside the 3% guides; and
- no embedded people, vehicles, edition traits or cross-type program substitutions.

This is an architectural-master final-export review, not edition-level or NFT certification.

## Gate result and next action

The Old World Steel Landmark gate and bounded 15-stage Old World Steel final-export review are closed. Selected architectural-master coverage remains 150/150 and final NFT-certified stage art remains 0/150.

Next: reconcile the correction queue against the remaining neighborhoods and select the next unclosed collection-level final-export gate. Do not begin edition rendering, rarity assignment or metadata freeze until that queue is closed.
