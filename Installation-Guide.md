# Installation Guide

> Objetivo: que el servidor cargue el mod y los jugadores puedan usar `/ac ...`.

## Requisitos

- Vintage Story **1.21.6** (según `modinfo.json`)
- AxinClaimsRules **v0.6.6.4**

## Instalación (Servidor dedicado / Host)

1) Descarga el `.zip` del mod desde VS ModDB (o desde tu release).
2) Copia el ZIP a la carpeta de mods del servidor:
   - Windows (típico): `VintagestoryData/Mods/`
   - Linux (típico): `~/.config/VintagestoryData/Mods/`
3) Reinicia el servidor.
4) Verifica en `server-main.txt` / `server-debug.log` que aparece:
   - `[AxinClaimsRules] Loaded`
   - `/axinclaim REGISTERED (alias /ac).`

## Instalación (Singleplayer)

1) Copia el ZIP a tu `VintagestoryData/Mods/`
2) Inicia el mundo
3) Prueba `/ac`

## Primera ejecución: archivos en ModConfig

Al arrancar por primera vez, el mod crea defaults en:

`VintagestoryData/ModConfig/AxinClaimsRules/`

- `Config.json`
- `GlobalConfig.json`
- `ClaimsRegistry.json`
- `Alias.json`

> Consejo: edita estos archivos con un editor de texto en PC (VSCode).  
> Son JSON y un formato inválido puede romper la carga.

## Actualizar de versión

1) Detén el servidor
2) Reemplaza el ZIP del mod
3) Arranca el servidor
4) Ejecuta:
   - `/ac reload` (o su alias por defecto: `/ac refresh`)

## Desinstalar

1) Detén el servidor
2) Elimina el ZIP del mod de `Mods/`
3) (Opcional) Conserva o elimina: `VintagestoryData/ModConfig/AxinClaimsRules/`  
   - Si lo eliminas, perderás registry/aliases/TP/flags guardados.
