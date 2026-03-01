# Folders & Ordering

El mod te permite organizar claims en **carpetas** y controlar el **orden** del listado, con:

- **UI clicable desde el chat** (recomendado).
- Comandos manuales (`/ac folder ...`, `/ac claim up/down ...`).
- Persistencia en `ClaimsRegistry.json`.

---

## UI clicable desde el chat

### Ver lista de claims y carpetas

```
/ac list
```

El chat mostrará secciones tipo:
- `[Folders]` → lista de carpetas
- `[Outside]` → claims sin carpeta
- Filas de claims con botones: `^[Up]` `v[Down]` y acciones como **Add to folder** / **Sacar**

---

## Añadir un claim a una carpeta (clicando)

1) Ejecuta:
```
/ac list
```

2) En la fila del claim, haz click en **[Add to folder]**  
3) Se abrirá un selector de carpetas → haz click en el nombre de la carpeta  
4) El claim pasará a verse como `Carpeta/Alias`

<div align="center">
  <img width="645" height="247" alt="folders-add-to-folder" src="https://github.com/user-attachments/assets/9a0c0e29-6e33-4dd6-8ba0-91416e4b9cf3" />
</div>

> Si no tienes carpetas todavía, crea una:
```
/ac folder add <NombreCarpeta>
```

---

## Sacar un claim de una carpeta (volver a Outside)

Cuando un claim está dentro de una carpeta, en el listado aparece el botón **[Sacar]**.

1) Ejecuta:
```
/ac list
```

2) En la fila del claim dentro de carpeta, haz click en **[Sacar]**  
3) El claim vuelve a **Outside**

<div align="center">
  <img width="655" height="252" alt="folders-outside-sacar" src="https://github.com/user-attachments/assets/e4b05157-b86c-4242-82d2-95ea35b22556" />
</div>

---

## Subir y bajar la posición (orden) con Up / Down

En cada fila del listado verás:
- `^[Up]` → sube el claim una posición
- `v[Down]` → baja el claim una posición

Esto afecta el orden persistente:
- `outsideOrder` (para Outside)
- `folderOrders[NombreCarpeta]` (para dentro de carpeta)

<div align="center">
  <img width="680" height="241" alt="folders-updown-list" src="https://github.com/user-attachments/assets/7c0bd54c-2a02-416f-af88-153d8801ac6d" />
</div>

> Tip: para mover varias posiciones, clicas Up/Down varias veces.  
> Si tu lista es larga, `/ac list` está paginado.

---

## Comandos manuales (alternativa a la UI)

### Crear y reordenar carpetas
```
/ac folder add <folderName>
/ac folder up <folderName>
/ac folder down <folderName>
```

### Asignar y extraer (sin UI)
```
/ac folder assign <folderName> <alias>
/ac claim extract <folder/alias>
```

### Reordenar claims (sin UI)
```
/ac claim up <aliasOrFolder/alias>
/ac claim down <aliasOrFolder/alias>
```

---

## Persistencia en JSON

Todo se guarda en:
`VintagestoryData/ModConfig/AxinClaimsRules/ClaimsRegistry.json`

- `foldersOrder`
- `outsideOrder`
- `folderOrders`

Después de editar a mano, ejecuta:
```
/ac reload
```

Ver detalles: [[Registry Format]].

