# Registry Format (ClaimsRegistry.json)

Archivo: `VintagestoryData/ModConfig/AxinClaimsRules/ClaimsRegistry.json`

Schema documentado en código: **v2**.

## Estructura (alto nivel)

- `aliases` (global): `aliasKey -> axinClaimId`
- `foldersOrder` (global): lista de carpetas
- `outsideOrder` (global): orden de alias fuera de carpetas
- `folderOrders` (global): `folderName -> [aliasKey...]`
- `players`: `playerUid -> { lastKnownName, claims: { axinClaimId -> ClaimEntry } }`

## ClaimEntry

- `info` (observado): dueño y áreas (cuboids, bounds, center…)
- `claimRules` (editable): flags por claim
- `tp` (editable): TP por claim

## Recomendaciones

- Haz backup antes de editar.
- Mantén JSON válido.
- Para refrescar desde disco usa:
  - `/ac reload` (alias por defecto: `/ac refresh`)
