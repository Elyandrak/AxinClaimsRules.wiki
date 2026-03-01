# Addons & Extensions

El core detecta *extensiones* (addons) si otro mod implementa `IRuleExtension`.
Estas extensiones pueden registrar subcomandos bajo `/ac`.

## ClaimFlight (opcional)

En el modelo de reglas existe:

- `claimRules.claimFlight` (solo se crea si está cargada la extensión/mod `axinclaimsrulesflight`)

Si no está cargada la extensión, `claimFlight` será `null` y no afecta al juego.

## Cómo saber si hay addons cargados

- Revisa el `server-main.txt` / `server-debug.log`:
  - `[AxinClaimsRules] Loading extension: ...`
  - o `[AxinClaimsRules] No rule extensions detected.`
