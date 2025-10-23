# Comandos básicos de Shell

## Historial y búsqueda rápida
- **Ctrl+R**: Busca comandos previos en el historial de la shell. Pulsa varias veces para avanzar hacia atrás en el historial.
- **!comando**: Ejecuta el último comando que empiece con "comando".

## Enlaces simbólicos

### Enlaces duros (Hard link)
- `ln original.txt enlace.txt`
- Apuntan al mismo número de inodo. No hay diferencia entre el archivo original y el enlace.
- Si borras el archivo original, el enlace duro sigue accediendo a los datos.
- **Restricciones**: Solo se puede crear enlaces duros entre archivos, y dentro del mismo sistema de archivos.

### Enlaces simbólicos (Soft link)
- `ln -s original.txt enlace.txt`
- Apuntan a la ruta del archivo original, como los accesos directos en Windows.
- Si el archivo original cambia de nombre o de ubicación, el enlace simbólico se rompe.
- Se pueden crear enlaces simbólicos para directorios y entre distintos sistemas de archivos.

## Sustitución de comandos

- Usar la salida de un comando dentro de otro: `$(comando)`
  - Ejemplo:  
    ```bash
    echo "Hay $(ls data | wc -l) archivos en el directorio data."
    ```
- Para evitar la expansión, usar comillas simples o el carácter de escape:
  - Ejemplo:  
    ```bash
    echo 'Hay $(ls data | wc -l) archivos en el directorio data.'
    echo "\$MY_DIR"
    ```

## Manual de comandos (man)
- `/palabra`: Busca la palabra dentro del manual.
- `N`: Busca la siguiente coincidencia.
- `Shift+N`: Busca la anterior coincidencia.
- `man -k "acción"`: Busca comandos relacionados con una palabra clave.
  - Ejemplo:  
    ```
    man -k memory
    ```
    Resultado:  
    ```
    free (1), pmap (1), vmstat (8)
    ```

## Tuberías y redirecciones

- `> archivo 2>&1`: Redirige la salida estándar y los errores al mismo archivo.
  - Ejemplo:  
    ```
    find ~/project /root -name "current_datetime.txt" > combined_output.log 2>&1
    ```
- `&>`: Forma abreviada en Bash para redirigir stdout y stderr.
- Comandos útiles en tuberías:
  - `sort`: Ordena líneas.
  - `uniq`: Elimina duplicados consecutivos.
  - `tee`: Envía la salida estándar a la pantalla y a un archivo.
    - Ejemplo:  
      ```
      ls -l | tee ls_output.txt
      tee -a ls_output.txt   # Append, en vez de sobrescribir
      ```