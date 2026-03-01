# Commands

> Root command: `/ac` (configurable en `Alias.json`)

Puedes ejecutar `/ac` sin argumentos para ver ayuda.

---

## Tabla rápida

| Comando | Uso | Para qué sirve |
|---|---|---|
| `/ac id` | Dentro de un claim | Registra el claim actual, asegura alias y TP por defecto |
| `/ac list` | `[/ac list] [folder|page] [page]` | Lista claims registrados, Outside + carpetas |
| `/ac flags` | `[/ac flags] [page]` | Muestra flags efectivos del claim actual (UI clicable) |
| `/ac flag` | `[/ac flag] (alias) (flag) (true|false)` | Cambia un flag en un claim (admin/allowlist) |
| `/ac claims export` | Exporta claims del mundo | Merge no destructivo hacia `ClaimsRegistry.json` |
| `/ac settp` | Dentro de un claim | Guarda TP (posición del jugador) para el claim |
| `/ac tp <alias>` | | Teleporta al TP guardado del claim por alias |
| `/ac reload` / `/ac refresh` | | Recarga config/registry/lang desde disco |

---

## `/ac id`

- Requiere estar dentro de un claim.
- Registra claim + asegura alias.
- Crea TP por defecto la primera vez (centro/posición).

Ejemplo:
```
/ac id
```

---

## `/ac claims export`

Exporta los claims del mundo hacia `ClaimsRegistry.json`, **sin pisar** reglas/aliases ya editados (merge).

```
/ac claims export
```

Relacionado con `Config.json`:
- `exportTraderClaims`
- `purgeGhostCustomMessageClaims`

---

## `/ac list`

> UI clicable: el listado muestra botones (Up/Down, Add to folder, Sacar) para ordenar y mover.

Sintaxis:
```
/ac list
/ac list 2
/ac list Folders 1
/ac list MyFolder 3
```

Notas:
- La UI se pagina (pensada para chat).
- Usa `Outside` para claims sin carpeta.
- Incluye botones clicables para ordenar y mover.

---

## `/ac flags`

> UI clicable: muestra flags con opciones `true/false` clicables.

Muestra flags efectivos del claim actual y permite togglear con links clicables.

```
/ac flags
/ac flags 2
```

---

## `/ac flag`

Muestra ayuda (paginada) si faltan argumentos:
```
/ac flag
/ac flag 2
```

Cambia un flag:
```
/ac flag <aliasZona> <flag> true
/ac flag <aliasZona> <flag> false
```

Flags soportados:
- `fireSpread.enabled`
- `fireIgnition.enabled`
- `allowTorches`
- `allowFirepit`
- `allowCharcoalPit`
- `allowFirestarterOnBlocks`

---

## Comandos internos de UI (carpetas/orden)

Estos comandos suelen dispararse desde botones de `/ac list`,
pero también pueden usarse manualmente.

- [[Folders & Ordering]]
- [[Teleport]]
