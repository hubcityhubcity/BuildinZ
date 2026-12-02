# Arcadia Beacon and Prime Mind Nexus final-export correction audit

Recorded December 2, 2026 (America/Chicago).

## Outcome

Two stale final-export queue items were tested against the current selected presentation files:

- **Arcadia Beacon Stage I:** queue finding is resolved by evidence; no correction is needed.
- **Prime Mind Nexus Stage III:** side-clearance defect is confirmed and corrected in a versioned v2 presentation master.

This closes only these two queue items. It does not certify either asset as a final NFT export.

## Production-safe guide

The current delegated review guide is 3% of the 1024×1536 canvas: approximately 31 px on each side and 46 px at top and bottom. It is a presentation-export guide, not a claim of prior owner approval.

## Arcadia Beacon finding

Selected file: `assets/pixel-stage-i/arcadia-beacon-v1.png`

- Actual top finial begins at y=321, leaving **321 px** of top clearance.
- Measurement used the central finial search window x=490–534, y=200–500 with a conservative gold-pixel threshold (R>160, G>80, B<90), followed by visual confirmation at native crop and 256×384 thumbnail size.
- The complete crown, observation gallery, exact ARCADA BEACON sign, ceremonial base and street approach remain inside the 3% guide.
- No source edit or derivative was created. The old “widen top clearance” finding referred to an earlier presentation state and is closed against the actual selected pixel master.

## Prime Mind Nexus finding and correction

Previous selected presentation:
`assets/candidates/environment-normalization/prime-mind-nexus-environment-composite-v1.png`

Promoted corrected presentation:
`assets/candidates/final-export-corrections/prime-mind-nexus-safe-area-v2.png`

The binary presentation mask gives these native subject bounds:

| Version | Left | Right | Top | Bottom | Result |
| --- | ---: | ---: | ---: | ---: | --- |
| v1 | 0 px | 0 px | 37 px | 30 px | Fails side and vertical 3% guides |
| v2 | 30 px | 31 px | 81 px | 74 px | Passes practical side guide and exceeds vertical guide |

Correction method:

1. Apply the accepted binary mask to isolate the unchanged v1 presentation architecture.
2. Point-resize the full isolated 1024×1536 layer to 94% (963×1444), preserving hard pixel edges.
3. Center at x=30, y=46 over the accepted Arcadia Prime environment plate.
4. Preserve the v1 selected presentation and the original architecture master.

Visual inspection at native and 256×384 thumbnail size confirms:

- exact PRIME MIND NEXUS sign remains readable;
- all three research towers, four enclosed bridges, computation core, sensor crown, foundations and entry remain visible;
- Stage III still exceeds Oracle Spire in breadth, program and structural complexity;
- no people, vehicles, scene events or edition traits were introduced.

## Artifacts

| Artifact | Dimensions | Bytes | SHA-256 |
| --- | ---: | ---: | --- |
| Prime Mind Nexus safe-area v2 | 1024×1536 | 2,570,064 | `d0965e37a8bf6d8d4c8401e83b19bfb5147fd7de9a52e6cd15c701d9df6ba40d` |
| Prime Mind Nexus v2 binary mask | 1024×1536 | 4,558 | `642fad3aa29f2cc2e78c9b000a4095c613fd531e7665376b37ae3d594eb1d3f9` |
| Arcadia Technology comparison v2 | 984×492 | 2,295,433 | `d6971091fce59ac71472108b0bc5fc556fd28a7215769de84a0663fa57aa7d31` |
| Beacon/Nexus thumbnail safe-area QA v1 | 768×384 | 553,578 | `4763b46c79f40b939716cedde4be6bb3a0fc0f8984e01a80533fcae1195814eb` |

## Status boundary

- Arcadia Beacon and Prime Mind Nexus correction-queue entries are closed.
- Prime Mind Nexus v1 presentation and original architecture remain preserved.
- Selected architectural-stage coverage remains 150/150.
- Final NFT-certified exports remain 0/150.
- Edition rendering, permanent URIs, metadata freeze and launch gates remain open.

## Exact next action

Audit Apollo Palace and Olympian Conservatory against the current isometric camera/style and safe-area guides at native and thumbnail sizes. Preserve both selected sources; correct only if the actual comparison demonstrates a reproducible camera or readability failure.
