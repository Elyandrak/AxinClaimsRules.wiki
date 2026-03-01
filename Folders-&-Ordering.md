# Folders & Ordering

El registry guarda un sistema de organización global:

- `foldersOrder`: lista de carpetas
- `outsideOrder`: orden de aliases fuera de carpetas
- `folderOrders`: orden de aliases dentro de cada carpeta

## Conceptos

- **Outside**: aliases sin prefijo de carpeta (ej: `home1`)
- **En carpeta**: alias con prefijo `Folder/Alias` (ej: `Spawns/home1`)

## Comandos de carpetas

### Crear carpeta
```
/ac folder add <folderName>
```

### Reordenar carpeta
```
/ac folder up <folderName>
/ac folder down <folderName>
```

### Elegir carpeta para un alias (UI)
Muestra un selector (paginado) con todas las carpetas:
```
/ac folder pick <alias>
```

### Asignar alias a carpeta
```
/ac folder assign <folderName> <alias>
```

## Comandos de orden/mover claims (UI)

### Mover un alias arriba/abajo
```
/ac claim up <aliasOrFolder/alias>
/ac claim down <aliasOrFolder/alias>
```

### Selector de carpeta para mover un alias
```
/ac claim pick <aliasOrFolder/alias>
```

### Mover a carpeta
```
/ac claim movetofolder <aliasOrFolder/alias> <folderName>
```

### Sacar de carpeta (extract)
```
/ac claim extract <folder/alias>
```
