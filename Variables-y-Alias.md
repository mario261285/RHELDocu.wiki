# Variables y Alias en Shell

## Listar variables
- `set`: Muestra todas las variables y funciones de la shell.
- `env`: Muestra variables de entorno (visibles por procesos hijos).
- `declare -p`: Muestra detalles sobre variables (tipos, exportación, etc.).

## Tipos de variables
- **Variables locales**: Solo existen en el shell/terminal donde se definen. Ejemplo:
  ```bash
  VAR="valor"
  ```
- **Variables de entorno**: Se exportan a procesos hijos. Ejemplo:
  ```bash
  export PATH
  ```
- **Variables de solo lectura**: No se pueden modificar tras definirlas.
  ```bash
  readonly MI_VAR="solo_lectura"
  ```

## Crear y borrar variables
- `export EDITOR=vim`: Crea variable de entorno.
- `export -n EDITOR`: Quita exportación, pasa a ser variable local.
- `unset EDITOR`: Borra completamente la variable.
- Definir varias variables en una línea:
  ```bash
  VAR1=uno VAR2=dos comando
  ```

## Variables especiales en Bash
- `$?`: Código de salida del último comando.
- `$$`: PID del shell actual.
- `$!`: PID del último proceso ejecutado en segundo plano.
- `$0`: Nombre del script actual.
- `$1`, `$2`, ...: Argumentos pasados al script/función.
- `$@`: Todos los argumentos como lista.
- `$*`: Todos los argumentos como una sola palabra.

## Expansión de variables
- `${VAR}`: Expande el valor de la variable.
- `${VAR:-valor}`: Usa "valor" si VAR no está definida.
- `${VAR:=valor}`: Asigna "valor" a VAR si no está definida.
- `${VAR:+valor}`: Usa "valor" solo si VAR está definida.
- `${#VAR}`: Longitud del valor de VAR.

## Variables en scripts
- Para leer entrada del usuario:
  ```bash
  read -p "Introduce tu nombre: " NOMBRE
  echo "Hola, $NOMBRE"
  ```
- Para usar variables en scripts:
  ```bash
  #!/bin/bash
  LOGDIR="/var/log"
  echo "Archivos en $LOGDIR:"
  ls "$LOGDIR"
  ```

## Modificar el PATH y otros entornos
- Añadir directorio al PATH temporalmente:
  ```bash
  export PATH=$PATH:/usr/local/bin
  ```
- Cambiar el prompt (`PS1`) del shell:
  ```bash
  export PS1="\u@\h:\w \$ "
  ```

## Alias
- `alias ll='ls -l'`: Crea alias.
- `alias`: Lista todos los alias definidos.
- `unalias ll`: Borra el alias "ll".
- Alias con parámetros (función):
  ```bash
  mkcd() { mkdir -p "$1" && cd "$1"; }
  ```

## Persistencia de variables y alias
- Variables y alias definidos en la terminal solo duran la sesión.
- Para que sean permanentes, añadir a `~/.bashrc`, `~/.bash_profile` o `/etc/profile` (global).
  ```bash
  # ~/.bashrc
  export HISTSIZE=5000
  alias grep='grep --color=auto'
  ```

## Variables relacionadas con la administración
- `HISTSIZE` y `HISTFILESIZE`: Número de comandos guardados en el historial.
- `HISTCONTROL`: Controla si se guardan comandos repetidos o con espacios.
  - Ejemplo: `export HISTCONTROL=ignoredups:ignorespace`
- `TMOUT`: Desconexión automática tras X segundos de inactividad en la shell.
  - Ejemplo: `export TMOUT=600`  # 10 minutos
- `MAIL`: Ruta al archivo de correo de sistema para el usuario.
- `LANG`, `LC_ALL`, `LC_TIME`, etc.: Controlan idioma y formato de fechas.

## Ejemplo práctico de variables en administración
```bash
# Script para revisar espacio libre y alertar si es bajo
DISK=$(df / | tail -1 | awk '{print $4}')
LIMIT=100000
if [ "$DISK" -lt "$LIMIT" ]; then
  echo "¡Espacio en disco bajo en /!"
fi
```