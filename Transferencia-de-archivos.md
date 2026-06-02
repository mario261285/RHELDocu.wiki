# Transferencia de archivos en Red Hat Enterprise Linux

---

## 1. `tar` — Archivado y compresión

`tar` es la herramienta estándar para empaquetar ficheros y directorios en un único archivo, con soporte opcional de compresión.

### Operaciones básicas

| Acción | Flag | Descripción |
|--------|------|-------------|
| Crear  | `-c` | Crea un nuevo archivo |
| Listar | `-t` | Lista el contenido sin extraer |
| Extraer | `-x` | Extrae el contenido |
| Fichero | `-f` | Especifica el nombre del archivo |
| Verbose | `-v` | Muestra los ficheros procesados |

```bash
# Crear archivo
tar -cvf fichero.tar /ruta/origen

# Listar contenido
tar -tvf fichero.tar

# Extraer (en el directorio actual)
tar -xvf fichero.tar

# ⚠️ Extraer conservando permisos originales
tar -xvpf fichero.tar

# Extraer en un directorio específico
tar -xvf fichero.tar -C /ruta/destino
```

> **Nota sobre `-p`:** Imprescindible al restaurar backups o mover ficheros entre sistemas para que no se pierdan los permisos de los archivos originales.

### Algoritmos de compresión

| Flag | Algoritmo | Extensión | Velocidad | Ratio |
|------|-----------|-----------|-----------|-------|
| `-z` / `--gzip`  | gzip  | `.tar.gz` / `.tgz`  | ⚡ Rápido  | Medio |
| `-j` / `--bzip2` | bzip2 | `.tar.bz2` / `.tbz` | 🐢 Lento   | Bueno |
| `-J` / `--xz`    | xz    | `.tar.xz` / `.txz`  | 🐢🐢 Muy lento | Excelente |
| `-a` / `--auto-compress` | Auto | Detecta por extensión | — | — |

```bash
# Crear con gzip (más habitual)
tar -czvf fichero.tar.gz /ruta/origen

# Crear con bzip2
tar -cjvf fichero.tar.bz2 /ruta/origen

# Crear con xz (mejor compresión)
tar -cJvf fichero.tar.xz /ruta/origen

# Extraer cualquier formato comprimido en directorio específico
tar -xzvf fichero.tar.gz -C /ruta/destino
tar -xjvf fichero.tar.bz2 -C /ruta/destino
tar -xJvf fichero.tar.xz -C /ruta/destino

# Con detección automática del compresor por extensión
tar -xavf fichero.tar.gz -C /ruta/destino
```

---

## 2. `sftp` — Transferencia segura interactiva

`sftp` (SSH File Transfer Protocol) permite transferir ficheros de forma interactiva sobre una conexión SSH cifrada. Es el **protocolo recomendado por Red Hat** para transferencias seguras.

### Conexión

```bash
sftp usuario@host
sftp -P 2222 usuario@host   # Puerto SSH no estándar
```

### Comandos dentro de la sesión sftp

| Comando | Descripción |
|---------|-------------|
| `pwd`   | Directorio actual en el sistema **remoto** |
| `lpwd`  | Directorio actual en el sistema **local** |
| `ls`    | Listar ficheros **remotos** |
| `lls`   | Listar ficheros **locales** |
| `cd <dir>` | Cambiar directorio **remoto** |
| `lcd <dir>` | Cambiar directorio **local** |
| `put <fichero>` | Subir fichero local → remoto |
| `put -r <dir>` | Subir directorio recursivamente |
| `get <fichero>` | Descargar fichero remoto → local |
| `get -r <dir>` | Descargar directorio recursivamente |
| `mkdir <dir>` | Crear directorio remoto |
| `rm <fichero>` | Eliminar fichero remoto |
| `exit` / `bye` | Cerrar sesión sftp |

```bash
# Ejemplo de sesión
sftp usuario@servidor
sftp> cd /var/backups
sftp> put backup_local.tar.gz
sftp> get informe_remoto.tar.gz
sftp> bye
```

### Modo no interactivo (batch)

Útil para scripts y automatización:

```bash
sftp -b fichero_comandos.txt usuario@servidor
```

---

## 3. `scp` — Copia segura (⚠️ Deprecado en RHEL 9+)

> **⚠️ Advertencia oficial de Red Hat:** Según el [Red Hat Customer Portal (access.redhat.com)](https://access.redhat.com/articles/5284081), SCP tiene un historial de vulnerabilidades de seguridad documentadas (CVE-2018-2068, CVE-2019-6111, CVE-2020-15778). **Red Hat no recomienda usar SCP en nuevas aplicaciones o scripts.** La alternativa recomendada es **SFTP** o **rsync sobre SSH**.
>
> Según la [documentación oficial de RHEL 9 y RHEL 10](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/securing_networks/assembly_using-secure-communications-between-two-systems-with-openssh_securing-networks), en RHEL 9+ el protocolo subyacente de `scp` ha sido reemplazado por SFTP por defecto. Si se necesita el protocolo SCP legacy por compatibilidad, usar el flag `-O`.

### Sintaxis (uso legacy o compatibilidad)

```bash
# Subir fichero local a remoto
scp fichero.txt usuario@servidor:/ruta/destino/

# Descargar fichero remoto a local
scp usuario@servidor:/ruta/fichero.txt /ruta/local/

# Copiar directorio completo (recursivo)
scp -r /directorio/ usuario@servidor:/ruta/destino/

# Puerto SSH no estándar
scp -P 2222 fichero.txt usuario@servidor:/ruta/

# Forzar protocolo SCP legacy en RHEL 9+ (compatibilidad)
scp -O fichero.txt usuario@servidor:/ruta/
```

---

## 4. `rsync` — Sincronización eficiente de ficheros

`rsync` es la herramienta más potente para sincronización de ficheros, tanto local como remota. Su ventaja clave es la **transferencia incremental**: solo copia los bloques que han cambiado, no el fichero completo.

> **Instalación en RHEL:** `dnf install rsync`

### Flags principales

| Flag | Descripción |
|------|-------------|
| `-a` / `--archive` | Modo archivo: equivale a `-rlptgoD`. Preserva permisos, timestamps, propietario, grupo, enlaces simbólicos y ficheros de dispositivo. **Recomendado para la mayoría de casos.** |
| `-v` / `--verbose` | Muestra detalles de la transferencia |
| `-z` / `--compress` | Comprime los datos en tránsito (útil en enlaces lentos) |
| `-h` / `--human-readable` | Muestra tamaños en formato legible (KB, MB, GB) |
| `-n` / `--dry-run` | Simulación: muestra qué haría sin ejecutarlo. **Siempre recomendable antes de la primera ejecución real.** |
| `-P` | Equivale a `--partial --progress`: mantiene ficheros parciales y muestra progreso |
| `--delete` | Elimina en el destino los ficheros que ya no existen en el origen |
| `--exclude=<patrón>` | Excluye ficheros/directorios que coincidan con el patrón |
| `-e ssh` | Usa SSH como transporte (por defecto en transferencias remotas) |

### Ejemplos

```bash
# Sincronización local con simulación previa (dry-run)
rsync -avhn origen/ destino/

# Sincronización local real
rsync -avh origen/ destino/

# ⚠️ Diferencia crítica: trailing slash en el origen
rsync -avh origen/  destino/   # Copia el CONTENIDO de origen dentro de destino
rsync -avh origen   destino/   # Copia el DIRECTORIO origen dentro de destino

# Sincronización remota sobre SSH
rsync -avhz origen/ usuario@servidor:/ruta/destino/

# Con puerto SSH no estándar
rsync -avhz -e "ssh -p 2222" origen/ usuario@servidor:/ruta/destino/

# Sincronización remota con clave SSH específica
rsync -avhz -e "ssh -i ~/.ssh/id_ed25519" origen/ usuario@servidor:/ruta/destino/

# Eliminar en destino lo que ya no existe en origen (espejo exacto)
rsync -avh --delete origen/ destino/

# Excluir directorios o patrones
rsync -avh --exclude='*.log' --exclude='tmp/' origen/ destino/

# Ver progreso de cada fichero
rsync -avhP origen/ destino/
```

### Comportamiento incremental

Al ejecutar rsync por segunda vez sobre el mismo destino, **solo transfiere los cambios** (ficheros nuevos o modificados). Esto lo hace ideal para backups recurrentes y sincronización de datos voluminosos.

### Consideraciones SELinux en RHEL

Según la [documentación oficial de Red Hat (RHEL 7)](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/selinux_users_and_administrators_guide/chap-managing_confined_services-rsync), si se utiliza el **demonio rsync** (`rsyncd`) para compartir directorios, SELinux requiere que los ficheros compartidos tengan el tipo `public_content_t`:

```bash
# Etiquetar directorio para rsync daemon
semanage fcontext -a -t public_content_t "/ruta/compartida(/.*)?"
restorecon -Rv /ruta/compartida
```

> Esto no aplica a rsync sobre SSH, que no requiere configuración SELinux adicional.

---

## Resumen comparativo

| Herramienta | Caso de uso | Remoto | Incremental | Estado en RHEL 9+ |
|-------------|-------------|--------|-------------|-------------------|
| `tar` | Empaquetado/backup local | No (sin pipes) | No | ✅ Activo |
| `sftp` | Transferencia interactiva segura | ✅ | No | ✅ Recomendado |
| `scp` | Copia rápida puntual | ✅ | No | ⚠️ Deprecado |
| `rsync` | Sincronización y backups eficientes | ✅ (sobre SSH) | ✅ | ✅ Recomendado |