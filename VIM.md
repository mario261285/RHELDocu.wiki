# VIM — Atajos y comandos útiles

## Modos principales
- **Normal**: Navegación y comandos (por defecto al abrir VIM).
- **Insert**: Para escribir texto (`i`, `I`, `a`, `A`, `o`, `O`).
- **Visual**: Selección de texto (`v` para modo visual, `V` para líneas completas, `Ctrl+v` para selección por bloque/columna).
- **Command-line**: Para ejecutar comandos (`:`).

## Acciones comunes
- `y`: Copiar (yank).
- `d`: Cortar (delete).
- `p`: Pegar después del cursor.
- `P`: Pegar antes del cursor.
- `u`: Deshacer el último cambio.
- `Ctrl+r`: Rehacer.
- `v`: Selección visual por carácter.
- `V`: Selección visual por línea.
- `Ctrl+v`: Selección visual por bloque/columna.
- `x`: Eliminar carácter bajo el cursor.
- `r`: Reemplazar el carácter bajo el cursor.

## Navegación básica
- `h`, `j`, `k`, `l`: Izquierda, abajo, arriba, derecha.
- `gg`: Ir al inicio del archivo.
- `G`: Ir al final.
- `0`: Ir al inicio de la línea.
- `$`: Ir al final de la línea.
- `w`: Saltar al inicio de la siguiente palabra.
- `b`: Saltar al inicio de la palabra anterior.
- `e`: Ir al final de la palabra actual.

## Edición rápida
- `dd`: Borrar línea actual.
- `yy`: Copiar línea actual.
- `cc`: Cambiar línea actual.
- `xp`: Intercambiar el carácter bajo el cursor por el siguiente.
- `J`: Unir la línea actual con la siguiente.
- `o`: Insertar línea nueva debajo.
- `O`: Insertar línea nueva arriba.
- `>>`: Indentar línea.
- `<<`: Desindentar línea.

## Buscar y reemplazar
- `/palabra`: Buscar "palabra" hacia adelante.
- `?palabra`: Buscar "palabra" hacia atrás.
- `n`: Siguiente coincidencia.
- `N`: Coincidencia anterior.
- `:%s/viejo/nuevo/g`: Reemplaza "viejo" por "nuevo" en todo el archivo.
- `:noh`: Elimina el resaltado de búsqueda.

## Archivos y buffers
- `:w`: Guardar archivo.
- `:q`: Salir de VIM.
- `:wq` o `ZZ`: Guardar y salir.
- `:q!`: Salir sin guardar.
- `:e archivo.txt`: Abrir archivo nuevo.
- `:ls`: Listar buffers abiertos.
- `:bN`: Cambiar al buffer N.
- `:bn` / `:bp`: Siguiente/anterior buffer.

## Ventanas y pestañas
- `:split` o `:sp`: Divide la ventana horizontalmente.
- `:vsplit` o `:vsp`: Divide la ventana verticalmente.
- `Ctrl+w w`: Cambia entre ventanas.
- `Ctrl+w c`: Cierra vista ventanas.
- `:term`: Abre terminal en ventana dividida.
-- `exit`: Sale de la terminal 
- `:tabnew archivo.txt`: Abre archivo en una pestaña nueva.
- `gt` / `gT`: Siguiente/anterior pestaña.

## Macros
- `qa`: Empieza a grabar macro en registro "a".
- (Realiza acciones...)
- `q`: Termina la grabación.
- `@a`: Ejecuta la macro grabada en "a".
- `@@`: Ejecuta la última macro usada.