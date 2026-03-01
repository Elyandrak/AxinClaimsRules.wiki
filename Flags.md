# Flags

En v0.6.6.4 los flags viven en `ClaimsRegistry.json` (por claim), y se exponen por:

- `/ac flags` (ver estado + toggles)
- `/ac flag <alias> <flag> true|false` (modificar)

## Lista de flags soportados

| Flag | Tipo | Qué significa |
|---|---|---|
| `fireSpread.enabled` | bool | Permite o bloquea **propagación** del fuego dentro del claim |
| `fireIgnition.enabled` | bool | Flag de ignición (presente en registry/UI; no se detectó enforce de gameplay) |
| `allowTorches` | bool | Sub-flag de ignición (UI/registry) |
| `allowFirepit` | bool | Sub-flag de ignición (UI/registry) |
| `allowCharcoalPit` | bool | Sub-flag de ignición (UI/registry) |
| `allowFirestarterOnBlocks` | bool | Sub-flag de ignición (UI/registry) |

## Cómo se aplican (enforce real)

### Fire spread

Existe un Harmony patch que intercepta el spread y lo bloquea si:
- estás dentro de un claim
- y `fireSpread.enabled` es `false`

### Ignition

Los flags de ignition existen (config, defaults, registry y UI), pero en v0.6.6.4 no se encontró un patch que los aplique.
