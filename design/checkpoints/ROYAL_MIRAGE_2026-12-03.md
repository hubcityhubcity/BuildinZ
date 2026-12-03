# Royal Mirage checkpoint — 2026-12-03

This pointer records a verified binary-art checkpoint without changing `main`. The actual incremental Git bundle is stored as `BuildinZ_Royal_Mirage_2026-12-03.bundle` in William's private project files.

## Commits

- Artwork/evidence: `454b7224a1a4084ea25a3d6dd0feae08f0a2a282`
- Canonical provenance/docs: `9854f11bec1eb96eb6af77abd1a619f73eb53b76`
- Required parent: `1359c791f2b7ab1f79f01d740051222475ff4123`

## Bundle integrity

- Library file: `libfile_b6305f87c67081918ec6298f34b88302`
- Bytes: `27,714,799`
- SHA-256: `8977b8dbe51a5cd57beb3670262050483efd0a38a043a97880890faac7cc3f40`
- `git bundle verify`: passed
- Included ref: `9854f11bec1eb96eb6af77abd1a619f73eb53b76`
- Required ref: `1359c791f2b7ab1f79f01d740051222475ff4123`

## Restore chain

Start from repository commit `d4eedf03e8d1cc8cadaced852e9adffe31ec61cc`, then apply the private bundles in order:

1. Crimson Commons — `libfile_6aeb53478b6c819197055d01c95960c2` → `b4484c81f5fdc4a6cd60f4be5513a2e0f81d01cd`
2. Neon Heights — `libfile_f7eb138b7a00819180e1397045a7601d` → `a8f9d4da63d5476868a2d59a0525732b9b9a2fa7`
3. Golden Crest — `libfile_e4fca5650e7481918f3ee58e6b9dba9a` → `fb846d1021b243cdf6da64e1250e11d3faf65f26`
4. Shadow Market — `libfile_e23fa0c9668c81919057c9fa3772e3df` → `f658803a295943f4d8ba4ef254e043ce344a2047`
5. Skygarden District — `libfile_0ed8e43cc8d48191ab12288d18a90f2c` → `4f8901f0e390ef0435ce08e5933cb92fba90f7de`
6. Velocity Row — `libfile_c7b33f8dfe1c8191b7c73ba7a330446f` → `1359c791f2b7ab1f79f01d740051222475ff4123`
7. Royal Mirage — `libfile_b6305f87c67081918ec6298f34b88302` → `9854f11bec1eb96eb6af77abd1a619f73eb53b76`

After the prerequisite chain is present:

```bash
git fetch /path/to/BuildinZ_Royal_Mirage_2026-12-03.bundle HEAD:refs/heads/checkpoint/royal-mirage-2026-12-03
git switch checkpoint/royal-mirage-2026-12-03
```

## Verified state

- 697 asset files
- 611 canonical asset records
- 150 selected identity-stage masters: 50 Stage I + 100 evolutions
- Genesis registry: 10 neighborhoods, 50 identities, 150 stages, 1,000 contiguous tokens
- Rarity arithmetic: 400 / 250 / 200 / 100 / 50
- Final NFT certification: 0 / 150
- All registry, label, base-coverage and asset-byte validators passed
- No wallet, contract deployment, paid mint or public message action occurred

## Exact next gate

Moonline Harbor: reopen all 15 current selected masters with the same 3% crop-reserve gate; preserve passing sources and create only measured reversible presentation corrections. Keep edition/rarity production deferred.
