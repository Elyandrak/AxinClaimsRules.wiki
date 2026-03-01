# Default Configuration (Config.json)

Archivo: `VintagestoryData/ModConfig/AxinClaimsRules/Config.json`

## Campos principales

- `language`: idioma del mod (por defecto `"en"`)
- `commandPrivileges`: privilegio requerido por subcomando (por defecto mezcla `chat` y `controlserver`)
- `commandPrivilegeAllowPlayers`: allowlist por comando (sirve sobre todo para comandos `controlserver`)
- `exportTraderClaims`: si `/ac claims export` incluye claims de traders (por defecto `false`)
- `purgeGhostCustomMessageClaims`: purga claims fantasma (por defecto `true`)
- `uiColorMoveButtons` y `uiColorFolderButtons`: colores usados en UI de chat (hex)

## Ejemplo (mínimo)

```json
{
  "schemaVersion": 5,
  "language": "en",
  "exportTraderClaims": false,
  "purgeGhostCustomMessageClaims": true,
  "uiColorMoveButtons": "#66aaff",
  "uiColorFolderButtons": "#b07a3a",
  "debugFlagCommands": false,
  "debugRegistryNoOpHarness": false,
  "debugFireSpreadLog": false,
  "claimFlightLeaveDelaySeconds": 5,

  "commandPrivileges": {
    "id": "chat",
    "list": "chat",
    "folder": "chat",
    "claim": "chat",
    "flags": "chat",
    "flag": "controlserver",
    "claims": "controlserver",
    "tp": "controlserver",
    "settp": "controlserver",
    "reload": "controlserver"
  },

  "commandPrivilegeAllowPlayers": {
    "reload": "",
    "flag": "",
    "claims": "",
    "tp": ""
  }
}
```

## Cómo funciona la allowlist

Si un comando está en `controlserver`, entonces:

- Admins (con `controlserver`) siempre pueden usarlo.
- Jugadores normales pueden usarlo **solo si** están en allowlist.

La allowlist acepta:
- UID del jugador
- Nombre del jugador
- Separadores: `/ , ; |` o espacios

Ejemplo:

```json
{
  "commandPrivilegeAllowPlayers": {
    "tp": "elYandrack/1234-abcd-uid",
    "flagfireSpread.enabled": "Moderador1/Moderador2"
  }
}
```

> Per-flag allowlist  
> Para `/ac flag` puedes abrir permisos por flag con claves del tipo:  
> `flagfireSpread.enabled`, `flagallowTorches`, etc.
