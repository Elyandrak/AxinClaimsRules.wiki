# Flags

Los **flags** son reglas por *claim* que puedes cambiar de 3 maneras:

1) **Desde el chat (clicable)** con `/ac flags` (recomendado).
2) **Por comando** con `/ac flag <alias> <flag> true|false`.
3) **Editando el archivo** `ClaimsRegistry.json` (manual/avanzado) + `/ac reload`.

---

## Editar flags desde el chat (clicable)

Ejecuta dentro de un claim:

```
/ac flags
```

El mod mostrará cada flag con su valor y dos opciones **clicables** (`true` / `false`).  
Al hacer click, ejecuta internamente el cambio equivalente a `/ac flag ...`.

<div align="center">
  <img src="<img width="2048" height="1365" alt="flags-clickable" src="https://github.com/user-attachments/assets/9a12aa8d-dff5-4a17-9132-8b26805d4cd5" />" alt="Flags clicables en chat" width="900" />
</div>

### Requisitos
- Estar dentro de un claim.
- Tener permisos (ver [[Permissions]]).
- Si editaste JSON a mano, usa `/ac reload`.

---

## Editar flags por comando

Cambiar un flag específico:

```
/ac flag <aliasZona> <flag> true
/ac flag <aliasZona> <flag> false
```

Ejemplos:

```
/ac flag ExampleYandrack4 fireSpread.enabled false
/ac flag ExampleYandrack4 allowTorches false
```

> Tip: si no recuerdas alias/zonas, usa `/ac list` para verlos.

---

## Editar flags desde archivos (ClaimsRegistry.json)

Ruta:
`VintagestoryData/ModConfig/AxinClaimsRules/ClaimsRegistry.json`

Ahí encontrarás la entrada del claim (por `axinClaimId`) con su bloque de reglas (`claimRules`).  
Después de editar:
1) guarda el JSON válido
2) ejecuta `/ac reload` (o su alias configurado)

Ver formato: [[Registry Format]].

---

## Lista de flags (CORE)

| Flag | Tipo | Qué hace |
|---|---|---|
| `fireSpread.enabled` | bool | Permite/bloquea **propagación** del fuego dentro del claim |
| `fireIgnition.enabled` | bool | Control de ignición (según módulos/addons instalados) |
| `allowTorches` | bool | Sub-flag de ignición |
| `allowFirepit` | bool | Sub-flag de ignición |
| `allowCharcoalPit` | bool | Sub-flag de ignición |
| `allowFirestarterOnBlocks` | bool | Sub-flag de ignición |

---

## Cómo se aplican (enforce)

- **fireSpread.enabled**: cuando está en `false`, el mod bloquea la propagación de fuego dentro del claim.
- **fireIgnition / sub-flags**: se gestionan en UI/registry y pueden ser aplicadas por módulos/addons según tu setup.

Si estás usando un addon que añade flags nuevos, documenta/consulta su página en [[Addons & Extensions]].
