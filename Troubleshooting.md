# Troubleshooting

## `/ac` no existe

- Verifica que el ZIP está en `VintagestoryData/Mods/`
- Revisa logs del servidor:
  - Debe aparecer `/axinclaim REGISTERED (alias /ac).`

## “Players only”

Los comandos están pensados para ser ejecutados por un jugador (caller player).

## “No tienes privilegios...”

Edita `Config.json`:
- `commandPrivileges` para bajar/elevar permisos
- `commandPrivilegeAllowPlayers` para allowlistear jugadores

Ver: [[Permissions]]

## No se crean archivos en ModConfig

- El servidor necesita permisos de escritura en `VintagestoryData/ModConfig/`
- Si el JSON está corrupto, el mod puede fallar al cargarlo. Revisa formato.

## Fire spread sigue propagándose dentro de un claim

1) Entra al claim y ejecuta:
   - `/ac flags`
2) Asegúrate de que `fireSpread.enabled=false`
3) Recarga:
   - `/ac reload`

Si necesitas logs:
- Activa `debugFireSpreadLog=true` en `Config.json` (ojo: rate-limited pero puede generar logs).
