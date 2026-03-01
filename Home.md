<div align="center">

<img src="portada.png" alt="AxinClaimsRules banner" width="900"/>

# AxinClaimsRules

**Reglas por claim para Vintage Story (server-first)**  
Versión documentada: **v0.6.6.4** · Compatibilidad objetivo: **Vintage Story 1.21.6**
<img width="1536" height="1024" alt="portada" src="https://github.com/user-attachments/assets/b0935cee-945f-4c63-907f-e3ab4a4e3ab3" />


</div>

---

| 🚀 Empezar rápido | 📚 Documentación | ⚙️ Config | 🧯 Soporte |
|---|---|---|---|
| [[Installation Guide]] | [[Commands]] | [[Configuration]] | [[Troubleshooting]] |

---

## Qué hace este mod (según el código v0.6.6.4)

- **Registra claims del mundo** en `ClaimsRegistry.json` (merge no destructivo).
- **Aliases + carpetas + orden** para organizar tus zonas (incluye UI clicable en chat).
- **Flags por claim** (UI clicable): `fireSpread.enabled`, `fireIgnition.enabled`, `allowTorches`, `allowFirepit`, `allowCharcoalPit`, `allowFirestarterOnBlocks`.
- **Enforce real implementado (v0.6.6.4)**: *bloqueo de propagación de fuego* dentro de claims cuando `fireSpread.enabled=false`.
- **TP por claim**: guarda una posición por claim y te permite teletransportarte por alias.
- **Purge opcional** de “claims fantasma” (CustomMessage) y manejo de claims de traders por configuración.

> Nota importante  
> En v0.6.6.4, el patch de gameplay detectado en el código aplica **FireSpread**.  
> Los flags de **FireIgnition** existen, se guardan y se muestran en UI, pero **no se encontró un patch de gameplay** que los aplique (podrían quedar para futuras versiones o addons).

---

## Quick Start (5 minutos)

1) Instala el mod (servidor recomendado): [[Installation Guide]]  
2) Entra al juego y dentro de un claim ejecuta:
   - `/ac id` (registra el claim actual, crea alias y TP por defecto)
3) Exporta todos los claims del mundo al registry:
   - `/ac claims export`
4) Lista y organiza:
   - `/ac list`
5) Revisa/togglea flags:
   - `/ac flags`

---

## Archivos que crea en ModConfig

Ruta: `VintagestoryData/ModConfig/AxinClaimsRules/`

- `Config.json` (idioma + permisos por comando + opciones de limpieza)
- `GlobalConfig.json` (defaults globales)
- `ClaimsRegistry.json` (registro editable: aliases, carpetas, reglas por claim, TP)
- `Alias.json` (alias del root `/ac` y subcomandos)
- `ClaimsOverrides.json` (legacy: deltas por claimId)

---

## Navegación

- [[Commands]] — referencia completa de comandos y ejemplos.
- [[Flags]] — qué significa cada flag y cómo se aplica.
- [[Folders & Ordering]] — carpetas, Outside, y orden manual.
- [[Permissions]] — cómo funciona `commandPrivileges` + allowlist.
- [[Registry Format]] — schema v2 de `ClaimsRegistry.json`.
