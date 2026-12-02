# Old World Steel Entertainment final-export safe-area closure

Recorded December 2, 2026. Source parent: `6e06aac64a30d12d5c408bb87117e5cf172135b3`.

## Scope and authority

This closes only the final-export framing review for N07-I04 **Boiler Hall → Foundry Palace → Imperial Engineworks**. It does not certify edition art, rarity assignments, permanent URIs, token metadata, contracts or launch readiness.

## Actual-source audit

The three selected repository PNGs were decoded and inspected at native 1024×1536 and equal-width 512×768 sizes. Cyan lines on the QA derivative mark the 3% guides: 31 px horizontally and 46 px vertically at native size; 16 px and 23 px at review size.

| Stage | Selected source reviewed | Result |
|---|---|---|
| I — Boiler Hall | `assets/pixel-stage-i/boiler-hall-v1.png` | Pass without derivative. Complete chimney, roof, hall, entrance steps and approach clear all guides. |
| II — Foundry Palace | `assets/pixel-evolutions/foundry-palace-v1.png` | Fails the production-crop gate: attached side-hall/edge structures enter the horizontal guides. Original preserved. |
| III — Imperial Engineworks | `assets/pixel-evolutions/imperial-engineworks-v1.png` | Fails the production-crop gate: attached side-hall/edge structures enter the horizontal guides. Original preserved. |

All three source files reproduce their recorded dimensions, bytes, SHA-256 values and repository blob IDs:

| Source | Bytes | SHA-256 | Git blob |
|---|---:|---|---|
| Boiler Hall v1 | 2,897,929 | `44922bf49169618aa6a1670cc6b58d53e0f4be45417f0ac20e16a1c7ad3aae38` | `9339dff97eef8154aee390d95d85da4976e834e4` |
| Foundry Palace v1 | 2,980,414 | `06354ccb5f248f6921e988cdd9e894942c3eb4f73fd644713f9738a3b07ca76f` | `76af2fff7210a7c5e76349a7d7016a76f300c28f` |
| Imperial Engineworks v1 | 3,172,704 | `a8dae6124f29ac6fb93305e8de9435a756101ccbc22c459b99c56fcfd92587c3` | `1b5e02923f0ca19525badd2fa21029ac03be5266` |

## Versioned corrections

Selected corrections:

- `assets/candidates/final-export-corrections/foundry-palace-safe-area-v2.png`
- `assets/candidates/final-export-corrections/imperial-engineworks-safe-area-v2.png`

For each correction, the accepted v1 presentation is uniformly point-resized to 92.75% and centered at x=40/y=60 on an edge-compatible 1104×1656 atmospheric extension before returning to the canonical 1024×1536 frame. The retained source frame is inset 37 px from both sides and 56 px from top and bottom, clearing the 31/46 px guides. The extension is a low-frequency blurred derivative of the corresponding source plus a building-free vertical sky sample at the top; this prevents duplicated or detached architecture in the presentation margin. A 12 px feather is limited to source-frame edge background and top architecture remains opaque. No architecture or venue program was regenerated.

An initial unselected plate variant retained distorted edge-structure fragments and was rejected before inventory or manifest promotion. It is not committed or counted.

Native and 512×768 review confirms:

- exact single **FOUNDRY PALACE** and **IMPERIAL ENGINEWORKS** signage;
- three visible instrumented performance stages in each evolution;
- empty audience seating, supported galleries/circulation and attached entrance canopies;
- complete chimneys, copper/iron crowns, foundations, stairs and dry street reserve;
- clear single hall → three-hall palace → monumental engine-crowned complex escalation; and
- no detached structures, visible seams, people, water, hotel, retail, residential, laboratory program or baked edition traits.

## Integrity evidence

| File | Dimensions / mode | Bytes | SHA-256 | Git blob |
|---|---:|---:|---|---|
| `assets/candidates/final-export-corrections/foundry-palace-safe-area-v2.png` | 1024×1536 RGB PNG | 2,451,965 | `efecfca17390a5cd6e180137e7b3f4604f44f46609796eb0f686f9758a64a1de` | `8fe4e62eeea10664ff7e30002b347898fbe6ded4` |
| `assets/candidates/final-export-corrections/imperial-engineworks-safe-area-v2.png` | 1024×1536 RGB PNG | 2,602,036 | `479e9cdd582c4b4ab5204c318fc62bcdcb241b87d67fa549e7451e9a6fe5321a` | `00833dab7fab23c6d066f6795983a2261746f10a` |
| `assets/qa/final-export/old-world-steel-entertainment-safe-area-v2.png` | 1536×768 RGBA PNG | 2,436,319 | `60edc180ee12fa3e827e54cf1cd18aba87134c4a232be2f104b363888c164f83` | `4cac38c1d42d1f7f9483893a380cd028da5c3933` |

The QA image is evidence only. It places unchanged Stage I beside corrected Stages II/III at equal width with all 3% guides visible; it is not token art.

## Gate result and next action

The Old World Steel Entertainment final-export framing gate is closed. Selected architectural-master coverage remains 150/150 and final NFT-certified stage art remains 0/150.

Next: audit Old World Steel Landmark — Rivet Monument → Iron Crown Spire → Colossus of Steel — at native and thumbnail sizes for safe area, camera consistency, exact typography, structural support and landmark-function readability. Preserve passing masters and version only measured failures.
