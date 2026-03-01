# Global Defaults (GlobalConfig.json)

Archivo: `VintagestoryData/ModConfig/AxinClaimsRules/GlobalConfig.json`

Este archivo define los **defaults globales** (si un claim no tiene reglas definidas en `ClaimsRegistry.json`).

## Defaults relevantes (v0.6.6.4)

- `defaults.fireSpread.enabled` (por defecto `false`)
- `defaults.fireIgnition.*` (por defecto `true` en enabled y sub-opciones)

Ejemplo de estructura:

```json
{
  "version": "0.3.0",
  "defaults": {
    "fireSpread": {
      "enabled": false
    },
    "fireIgnition": {
      "enabled": true,
      "allowTorches": true,
      "allowFirepit": true,
      "allowCharcoalPit": true,
      "allowFirestarterOnBlocks": true
    }
  }
}
```

> Importante  
> Aunque `fireIgnition` existe como regla y flag, en v0.6.6.4 no se detectó un patch de gameplay que lo aplique.
