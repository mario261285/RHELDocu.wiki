# Usuarios y Grupos en Linux

## Elevación de privilegios y sudo

- **sudo**: Permite ejecutar comandos como otro usuario, por defecto como root, manteniendo trazabilidad y seguridad.
- `sudo -i`: Abre una shell como root, pero mantiene el entorno del usuario original.
- `/etc/sudoers`: Archivo de configuración de permisos para sudo. Editar siempre con `visudo` para evitar errores de sintaxis.
  - Ejemplo de regla para el grupo wheel:
    ```
    %wheel ALL=(ALL:ALL) ALL
    ```
    Permite a los miembros del grupo `wheel` ejecutar cualquier comando como cualquier usuario y grupo.

### Grupo wheel y administración segura

- El grupo `wheel` es el grupo administrativo tradicional en sistemas Red Hat, CentOS, Fedora y derivados.
- Solo los usuarios en `wheel` pueden usar sudo si así lo define `/etc/sudoers`.
- Para añadir un usuario al grupo wheel:
  ```
  sudo usermod -aG wheel usuario
  ```
- Revisa los miembros del grupo con:
  ```
  getent group wheel
  ```
- En Debian/Ubuntu, el grupo equivalente es `sudo`.

## Archivos de configuración relevantes

- `/etc/passwd`: Contiene información básica de las cuentas, como nombre, UID, GID, directorio home y shell.
- `/etc/group`: Listado de grupos y sus miembros.
- `/etc/shadow`: Contraseñas cifradas y políticas de expiración.  
  - Solo root puede leerlo, añadiendo una capa extra de seguridad respecto a `/etc/passwd`.
  - Campos relevantes por línea:
    - Usuario
    - Hash de la contraseña (por ejemplo, `$6$` indica SHA-512)
    - Fecha del último cambio de contraseña (días desde epoch)
    - Días mínimos/máximos entre cambios
    - Días de aviso antes de expiración
    - Periodo de inactividad antes de bloqueo
    - Fecha de expiración de la cuenta
  - Ejemplo de línea:
    ```
    usuario:$6$randomsalt$encryptedhash:19780:0:99999:7:::
    ```
    Consulta `man 5 shadow` para detalles de los campos.

- `/etc/login.defs`: Configuración global de políticas de cuentas, contraseñas y parámetros por defecto (UID/GID, longitud mínima, etc.).

---

## Gestión de usuarios

- Crear usuario:  
  `useradd usuario`
- Modificar usuario:  
  - Añadir descripción: `usermod -c "Descripción" usuario`
  - Bloquear usuario: `usermod -L usuario`
  - Desbloquear usuario: `usermod -U usuario`
  - Añadir a grupo secundario: `usermod -aG grupo usuario`
  - Cambiar grupo primario: `usermod -g grupo usuario`
- Eliminar usuario:
  - Sin borrar home: `userdel usuario`
  - Borrando home: `userdel -r usuario`
- Cambiar contraseña:  
  `passwd usuario`

---

## Gestión de grupos

- Crear grupo:  
  `groupadd grupo`
- Crear con GID específico:  
  `groupadd -g 2000 testers`
- Cambiar nombre del grupo:  
  `groupmod -n nuevoNombre viejoNombre`
- Cambiar GID:  
  `groupmod -g id grupo`
- Eliminar grupo (si no es primario de ningún usuario):  
  `groupdel grupo`
---
## Políticas de contraseña y seguridad

- `/etc/shadow` almacena la información de políticas de contraseña:
  - Algoritmo de cifrado, sal, hash.
  - Fechas y restricciones de cambio.
- Herramienta principal: `chage`
  - Ver políticas de usuario:  
    `chage -l usuario`
  - Cambiar restricciones:
    ```
    sudo chage -m 7 -M 90 -W 14 -I 30 usuario
    ```
    - `-m`: Días mínimos entre cambios.
    - `-M`: Días máximos sin cambiar contraseña.
    - `-W`: Días de aviso antes de expiración.
    - `-I`: Días de inactividad tras expiración antes de bloqueo.
  - Establecer expiración absoluta:  
    `chage -E fecha usuario`
  - Desactivar expiración:  
    `chage -E -1 usuario`

### Seguridad avanzada

- Usa contraseñas robustas y políticas de expiración.
- Deshabilita (en vez de borrar) cuentas de usuarios inactivos para no perder auditoría.
- Audita regularmente los archivos `/etc/passwd`, `/etc/group` y `/etc/shadow`.
- Revisa los logs de autenticación (`/var/log/secure`, `/var/log/auth.log`) para detectar accesos sospechosos.
---

## Comandos útiles para administración

- Ver usuarios activos:
  ```
  who
  w
  last
  ```
- Ver intentos fallidos de login:
  ```
  faillog
  ```
- Buscar usuarios sin contraseña:
  ```
  awk -F: '($2==""){print $1}' /etc/shadow
  ```
- Listar usuarios bloqueados:
  ```
  passwd -S | grep "L"
  ```