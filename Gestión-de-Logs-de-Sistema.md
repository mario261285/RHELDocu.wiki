# Gestión de Registros del Sistema (Logs)

En Red Hat, los registros se gestionan mediante dos sistemas que colaboran entre sí: **rsyslog** (archivos de texto) y **systemd-journald** (diario binario).

## 1. Archivos de Log Tradicionales (`/var/log/`)
Estos archivos almacenan mensajes en texto plano y son rotados automáticamente.

| Archivo | Descripción |
| :--- | :--- |
| `/var/log/messages` | Mensajes generales del sistema (excluye auth, mail, cron).  |
| `/var/log/secure` | Eventos de seguridad, autenticación y uso de `sudo`.  |
| `/var/log/maillog` | Actividad del servidor de correo.  |
| `/var/log/cron` | Registro de tareas programadas.  |
| `/var/log/boot.log` | Mensajes de consola durante el arranque (no syslog).  |

###  Clasificación Syslog
*   **Facilities (Origen):** `kern`, `user`, `mail`, `daemon`, `auth`, `cron`, etc.
*   **Priorities (Gravedad):**
    1. `emerg` (Sistema inutilizable)
    2. `alert`
    3. `crit`
    4. `err`
    5. `warning`
    6. `notice`
    7. `info`
    8. `debug` (Depuración)

### Rotación de Logs (`logrotate`)
Para evitar que los logs llenen el disco, `logrotate` los renombra (ej. `messages-20260430`) y descarta los más antiguos tras un periodo (usualmente 4 semanas).

---

## 2. El Diario de Systemd (`journalctl`)
`journalctl` permite consultar el diario binario, que incluye metadatos avanzados.

### Comandos de consulta rápidos
*   `journalctl -n 5`: Ver las últimas 5 entradas.
*   `journalctl -f`: Seguir los logs en tiempo real. 
*   `journalctl -p err`: Filtrar solo por errores.
*   `journalctl -u sshd.service`: Ver logs de una unidad específica.
*   `journalctl --since today`: Logs desde las 00:00 de hoy.
*   `journalctl --since "-1 hour"`: Logs de la última hora.
*   `journalctl -n 1 -o verbose`: Ver todos los metadatos de una entrada (PID, UID, etc.).
*   `journalctl _SYSTEMD_UNIT=sshd.service _PID=<PID_NUMBER>`: Ver por metadatos obtenidos del comando anterior
*   `journalctl --list-boots`: Muestra los logs por arranque
*   `journalctl -b`: Lista los logs en el arranque ID que se le indique

###  Configuración de Persistencia
Archivo de configuración: `/etc/systemd/journald.conf`

| Valor de `Storage` | Comportamiento |
| :--- | :--- |
| `persistent` | Guarda en `/var/log/journal/` (persiste al reiniciar). 💾 |
| `volatile` | Guarda en `/run/log/journal/` (se pierde al reiniciar). 💨 |
| `auto` | (Por defecto) Usa disco si el directorio existe, si no, usa RAM. |
| `none` | No almacena nada, solo reenvía. |

> **Nota:** Puedes limitar el tamaño y periodos de rentención con SystemMaxUse, SystemKeepFree, SystemMaxFileSize y MaxRetentionSec..

---

##  3. Generación Manual (`logger`)
Útil para scripts o pruebas de conectividad de logs.
*   `logger "Mensaje de prueba"`: Envía un log a `/var/log/messages`.
*   `logger -p local7.notice "Log para boot.log"`: Envía con prioridad específica.