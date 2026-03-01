# Permissions

AxinClaimsRules controla permisos por comando usando `Config.json`:

- `commandPrivileges` — privilegio requerido por subcomando.
- `commandPrivilegeAllowPlayers` — allowlist para “abrir” comandos `controlserver` a jugadores concretos.

## Privilegios típicos (Vintage Story)

- `chat` → jugadores normales
- `controlserver` → admins/operadores

## Regla de evaluación (resumen)

1) Si el comando NO requiere `controlserver` → se chequea el privilegio normal.
2) Si requiere `controlserver`:
   - Si el jugador tiene `controlserver` → OK
   - Si NO lo tiene → solo OK si está allowlisted.

## Allowlist por comando y por flag

Puedes allowlistear por:
- Comando (ej: `"tp"`)
- Flag específico (ej: `"flagfireSpread.enabled"`)

Ejemplo:
```json
{
  "commandPrivileges": {
    "tp": "controlserver",
    "flag": "controlserver"
  },
  "commandPrivilegeAllowPlayers": {
    "tp": "Moderador1/Moderador2",
    "flagfireSpread.enabled": "Moderador1"
  }
}
```
