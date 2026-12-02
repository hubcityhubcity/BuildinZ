# Moonline Harbor Top-Clearance Correction

Date: December 2, 2026  
Scope: N08-I01 Lunar Marina Arcology III and N08-I03 Tidal Array II  
Authority: delegated, reversible final-export correction  
Final NFT certification advanced: no

## Source verification

The live evolution inventory at commit `08645cf50d1d79de9694f1a27e6e3fe8a6f9f95d` selects the following exact source masters:

| Asset | Source path | Bytes | SHA-256 | Git blob |
|---|---|---:|---|---|
| Lunar Marina Arcology III | `assets/pixel-evolutions/lunar-marina-arcology-v1.png` | 3,244,382 | `b5cd536846cd728c4067546ff75ca8c79e539cdf22b5e95f848608a741d5a023` | `cd1339b6c0d7eafe2f37ff771062b8684d742ae4` |
| Tidal Array II | `assets/pixel-evolutions/tidal-array-v1.png` | 3,000,301 | `d2398c1569b1c3b83d1de87b99aea57a36e9e18bb5ce0ac1400353ccbdb3b770` | `730f0d1495b36a8c601c502d29cf722aef56dee6` |

Both local audit copies reproduced the live SHA-256 values before correction.

## Measured defect

The 1024×1536 export guide reserves 46 px, or 3% of image height, above the architectural silhouette.

| Asset | Measurement band | Source top | Result |
|---|---|---:|---|
| Lunar Marina Arcology | Central crown/mast band x=490–534; first bright neutral crown-light pixel | 12 px | Fails 46 px guide |
| Tidal Array | Central mast band x=662–672; first bright neutral mast pixel | 35 px | Fails 46 px guide |

Clouds and moon pixels were excluded from these architectural-clearance measurements.

## Correction method

Each 1024×1536 source was placed unchanged at x=32/y=48 on a 1088×1632 edge-compatible extension of its own scene, then the complete canvas was point-resized to 1024×1536. This applies a uniform 94.12% reduction rather than a vertical squash or architecture redraw.

The extension plate was derived from the source scene with content-aware liquid rescaling. Duplicate top-light traces in the extension-only band were removed with feathered solid-sky patches before the uniform resize. Those patches do not overlap the placed source architecture. Originals remain preserved at their canonical paths.

## Corrected selected presentations

| Asset | Selected path | Bytes | SHA-256 | Git blob | Top clearance |
|---|---|---:|---|---|---:|
| Lunar Marina Arcology III | `assets/candidates/final-export-corrections/lunar-marina-arcology-safe-area-v2.png` | 2,999,907 | `b7ee166dbcf4687c35d95ed5fad3c3a5ff541c5e55d1b694294913ae0f4582b3` | `cfe593fbcb25dbc89e3a95cd145b971dbce4dcda` | 57 px |
| Tidal Array II | `assets/candidates/final-export-corrections/tidal-array-safe-area-v2.png` | 2,823,283 | `ac43dea84ed5db169cc9fb1f51c1fd00e629dac75c7428edeaa7a31cbf7c05e4` | `56b871bb56aba83448d6a4a4b627bf7e41ad9e1b` | 78 px |

Both are native 1024×1536 RGB PNGs.

## Visual acceptance

- Exact single names remain legible: `LUNAR MARINA ARCOLOGY` and `TIDAL ARRAY`.
- Lunar retains the crowned center residential tower, two side apartment towers, two enclosed supported resort/lounge bridge levels, elevated private pools, restrained planting and complete pier access.
- Tidal retains the secured research tower, repeated robotics/water-testing chambers, exactly two supported instrument decks, complete scientific mast/crown and complete pier access.
- Both retain the Moonline pearl/navy/aqua/deep-teal palette, moonlit water, full wet-street foreground and future scene reserve.
- No people, vehicles, boats, traits or unrelated functions were introduced.
- Native and 256×384 thumbnail inspection passed.
- Equal-width three-stage Residential and Technology comparisons preserve progression without using pixel height as a physical-height claim.

## QA evidence

`assets/qa/final-export/moonline-harbor-safe-area-lineages-v2.png`

- 768×768 PNG
- 1,286,305 bytes
- SHA-256 `b0c6ae6cb22d87416a92c23cb3787681552286bf636e670b655ad23508cdedcd`
- Git blob `3e7ddab3d733246385cd5d666a8f83029d18e70f`

## Boundary and next action

This closes only the Lunar Marina Arcology and Tidal Array top-clearance entries. It does not certify final NFT images, assign edition traits/rarities, freeze metadata or authorize deployment.

Exact next action: inspect Old World Steel Residential I/II/III at native and 256×384 sizes, measure left/right architectural safe areas, and create versioned derivatives only for stages that fail.
