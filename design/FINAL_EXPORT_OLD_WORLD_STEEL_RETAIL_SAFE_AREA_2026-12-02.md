# Old World Steel Retail final-export safe-area closure

Recorded December 2, 2026. Source parent: `63333dd9bae444e894fd5cf940a4e304e2b008cc`.

## Scope and authority

This closes only the final-export framing review for N07-I02 **Forge Market → Steelworks Arcade → Grand Industrial Exchange**. It does not certify edition art, rarity assignments, permanent URIs, token metadata, contracts or launch readiness.

## Actual-source audit

The three selected repository PNGs were decoded and inspected at native 1024×1536 and equal-width 512×768 sizes. Cyan lines on the QA derivative mark the 3% guides: 31 px horizontally and 46 px vertically at native size; 16 px and 23 px at review size.

| Stage | Selected source reviewed | Result |
|---|---|---|
| I — Forge Market | `assets/pixel-stage-i/forge-market-v2.png` | Pass without derivative. Complete sawtooth roof, chimney, market hall, attached stalls/base and approach clear all guides. |
| II — Steelworks Arcade | `assets/pixel-evolutions/steelworks-arcade-v1.png` | Pass without derivative. Complete roof/chimney, five-plus retail levels, atrium/escalators, attached base and approach clear all guides. |
| III — Grand Industrial Exchange | `assets/pixel-evolutions/grand-industrial-exchange-v1.png` | Fails the production-crop gate: the highest crown finial and right approach sit inside the top/right guides. Original preserved. |

All three source files reproduce their recorded dimensions, bytes, SHA-256 values and repository blob IDs:

| Source | Bytes | SHA-256 | Git blob |
|---|---:|---|---|
| Forge Market v2 | 2,557,904 | `b9e13cb1925803dae451f50694c5f0d3f884b2f4806d27fc87f29e011ae0acbf` | `1d4718fb91b8b2a3ebbf9cf9375fa2e233ea3bce` |
| Steelworks Arcade v1 | 3,106,920 | `936b8e4c2fbb4e463fb2f3632a103f8fdcb7fc99a28c48b55a5d6153de9a0a1d` | `567e50fa3c6dbcb7ce69c4a02b32e7b052b5bc6d` |
| Grand Industrial Exchange v1 | 3,727,106 | `d6c22f8ad4bfe2ca2a49318a896baad2798c28dc13be136c63246cfe09b7669c` | `d5b7607e30d3e05f040a684d5a88035f1a4359ad` |

## Versioned correction

Selected correction: `assets/candidates/final-export-corrections/grand-industrial-exchange-safe-area-v2.png`.

- The accepted v1 presentation is uniformly point-resized to 92.75% on an edge-compatible 1104×1656 extension and centered at x=40/y=60 before returning to the canonical 1024×1536 frame.
- The retained source frame is inset 37 px from both sides and 56 px from top and bottom, clearing the 31/46 px guides.
- A 12 px feather is limited to the source-frame edge background; the top architecture is fully opaque. No architecture was regenerated.
- Exact **GRAND INDUSTRIAL EXCHANGE** signage, stocked public-retail function, stacked atria, escalator banks, supported galleries/crossings, chimney, copper/iron crown, entrance and attached approach remain intact.
- Native and 512×768 review found no detached structures, visible seams, clipping, duplicate signage, people, water, non-retail program or baked edition traits.

## Integrity evidence

| File | Dimensions / mode | Bytes | SHA-256 | Git blob |
|---|---:|---:|---|---|
| `assets/candidates/final-export-corrections/grand-industrial-exchange-safe-area-v2.png` | 1024×1536 RGB PNG | 3,207,471 | `b2595d241faa1ea2f052827d0bbf6942f92ce7ea3159a7a9484bef43bf29b0d5` | `d848445474fd0ddb36fe763c78dadee2bb928370` |
| `assets/qa/final-export/old-world-steel-retail-safe-area-v2.png` | 1536×768 RGBA PNG | 2,806,500 | `5bdb0157dc4d68f80d58a743764c69a296e42a3221cef8cccd96fce977dbc1c5` | `3a4af82039781283d66897c2c8b2f4fc41b22cb5` |

The QA image is evidence only. It places unchanged Stages I/II beside corrected Stage III at equal width with all 3% guides visible; it is not token art.

## Gate result and next action

The Old World Steel Retail final-export framing gate is closed. Selected architectural-master coverage remains 150/150 and final NFT-certified stage art remains 0/150.

Next: audit Old World Steel Technology — Gearhouse Labs → Titan Mill → Machina Nexus — at native and thumbnail sizes for safe area, camera consistency, exact typography and functional readability. Preserve passing masters and version only measured failures.
