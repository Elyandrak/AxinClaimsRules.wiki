# Flags

Los **flags** son reglas por *claim* que puedes cambiar de 3 maneras:

1) **Desde el chat (clicable)** con `/ac flags` (recomendado).
2) **Por comando** con `/ac flag <alias> <flag> true|false`.
3) **Editando el archivo** `ClaimsRegistry.json` (manual/avanzado) + `/ac reload`.

---

## Editar flags desde el chat (clicable)

Ejecuta dentro de un claim:

/ac flags

El mod te mostrará cada flag con su valor y dos opciones **clicables** (`true` / `false`).
Al hacer click, el mod ejecuta internamente el cambio equivalente a `/ac flag ...`.

> 📸 Imagen 
<img width="1027" height="475" alt="Captura de pantalla 2026-03-01 184919" src="https://github.com/user-attachments/assets/4583be77-2d07-4712-ba68-c821f7a4a1b9" />
<div align="center">
  <img src="PEGA_AQUI_URL_IMAGEN_FLAGS" alt="Flags clicables en chat" width="900" />
</div>

### Qué necesitas para que funcione
- Estar dentro de un claim (o apuntar a un claim por alias cuando uses `/ac flag`).
- Tener permisos (ver [[Permissions]]).
- Si cambiaste algo en JSON manualmente, usa `/ac reload`.

---

## Editar flags por comando

Cambiar un flag específico:
