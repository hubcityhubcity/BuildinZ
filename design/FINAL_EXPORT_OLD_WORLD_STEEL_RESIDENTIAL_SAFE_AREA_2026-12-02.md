# Old World Steel Residential final-export safe-area closure

Recorded December 2, 2026. Source parent: `afde1aa9529bde42f1ed260660dcd20d3c030325`.

## Scope and authority

This closes only the recorded side-safe-area review for N07-I01 **Foundry Flats → Riveted Habitat → Ironclad Arcology**. It does not certify edition art, permanent URIs, token metadata, contracts or launch readiness. William's November 19 standalone isometric pixel-art direction remains controlling.

## Actual-source audit

The three selected repository PNGs were decoded and inspected at native 1024×1536 and equal-width 512×768 sizes. Cyan vertical lines on the QA derivative mark the 3% horizontal crop guide: 31 px at native size and 16 px at the 512 px review width.

| Stage | Selected source reviewed | Result |
|---|---|---|
| I — Foundry Flats | `assets/pixel-stage-i/foundry-flats-v1.png` | Pass without derivative. Complete building, roof, attached base and street clear both guides. |
| II — Riveted Habitat | `assets/pixel-evolutions/riveted-habitat-v1.png` | Pass without derivative. Both towers, sky lounge, attached podium/base and street clear both guides. |
| III — Ironclad Arcology | `assets/pixel-evolutions/ironclad-arcology-v1.png` | Fails as a production-crop source: outer architecture/base approaches the side guides. Original preserved. |

## Versioned correction

Selected correction: `assets/candidates/final-export-corrections/ironclad-arcology-safe-area-v2.png`.

- The accepted v1 presentation is uniformly point-resized to 92.75% on an edge-compatible 1104×1656 extension and centered at x=40/y=60 before returning to the canonical 1024×1536 frame.
- The retained source frame is inset 37 px from both sides and 56 px from top and bottom after the uniform resize. This clears the 31 px guide.
- A 12 px feather is limited to the source-frame edge background. The architecture begins beyond that blend and remains fully visible.
- The original v1 file is not overwritten. Exact **IRONCLAD ARCOLOGY** signage, three inhabited towers, supported sky bridges/lounges, two elevated resident pools, restrained planting, iron/copper crown, full entrance and attached base all remain readable.
- Native and 512×768 review found no detached structures, clipping, duplicate signage, ground-level pool, people, vehicles or baked edition traits.

## Integrity evidence

| File | Dimensions | Bytes | SHA-256 | Git blob |
|---|---:|---:|---|---|
| `assets/candidates/final-export-corrections/ironclad-arcology-safe-area-v2.png` | 1024×1536 RGB PNG | 3,072,364 | `1d6ab014609421ca0b696efdfeb92af2f083b6972fb6170238dd286d87b208ae` | `24f77b026dd2a82bed4126061e0acee255815eb6` |
| `assets/qa/final-export/old-world-steel-residential-safe-area-v2.png` | 1536×768 RGBA PNG | 2,921,044 | `33b8eb676c211fa9497480fb742f432eacf5ce5e87dbbb21347652976dad5b8e` | `05eed10c6c7658f8418e0247ed1da817c693b17b` |

The QA image is evidence only. It places the unchanged Stage I and Stage II sources beside corrected Stage III at equal width with the 3% guide visible; it is not token art.

## Gate result and next action

The specific Old World Steel Residential side-safe-area queue item is closed. Selected architectural-master coverage remains 150/150 and final NFT-certified stage art remains 0/150.

Next: run the same actual-file safe-area, camera, typography and thumbnail check on the next open neighborhood/type lineage in `FINAL_EXPORT_CORRECTION_QUEUE.md`; create a versioned derivative only for a measured failure.
