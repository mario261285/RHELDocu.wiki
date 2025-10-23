# Procesos en Linux

## Estados de los procesos

- **R (Running)**: En ejecución o listo para ejecutarse en CPU.
- **S (Sleeping)**: Esperando un evento (sueño interrumpible).
- **D (Uninterruptible Sleep)**: Esperando operaciones de I/O (no puede ser interrumpido fácilmente).
- **T (Stopped)**: Detenido (por señal o suspensión, por ejemplo, con `Ctrl+Z`).
- **Z (Zombie)**: Proceso terminado, pero su padre aún no ha recogido su estado de salida.
- **X (Dead)**: Proceso terminado (raro en sistemas modernos).

---

## Visualización de procesos

- `ps aux`: Muestra todos los procesos activos con formato BSD (útil para ver información detallada).
- `ps -ef`: Muestra procesos en formato extendido (incluye PPID, útil para scripts y administración).
- `ps --forest`: Muestra los procesos en forma de árbol, visualizando jerarquía padre-hijo.
- `top`: Monitor en tiempo real de procesos, ordenados por uso de CPU.

### Campos importantes en `top` y `ps`
- **PID**: ID del proceso.
- **USER**: Propietario del proceso.
- **PR**: Prioridad.
- **NI**: Valor "nice" (más bajo = mayor prioridad).
- **VIRT/RES/SHR**: Memoria virtual, residente y compartida.
- **S**: Estado del proceso.
- **%CPU/%MEM**: Uso de CPU y memoria.
- **TIME+**: Tiempo total de CPU usado.
- **COMMAND**: Comando ejecutado.

#### Atajos útiles en `top`
- `Shift+P`: Ordenar por uso de CPU.
- `Shift+M`: Ordenar por uso de memoria.
- `Shift+T`: Ordenar por tiempo de ejecución.
- `u usuario`: Filtrar por usuario.
- `s 1`: Cambiar intervalo de actualización a 1 segundo.
- `k`: Mata procesos desde la interfaz de `top` (introducir PID).

---

## Control de procesos: foreground y background

- `comando &`: Ejecuta el comando en segundo plano.
- `jobs`: Lista los procesos que están en background en la shell actual.
- `fg %n`: Trae el job `n` al primer plano.
- `bg %n`: Continúa el job `n` en segundo plano.
- `Ctrl+Z`: Suspende el proceso en primer plano (lo envía a background en estado detenido).
- `kill PID`: Envía una señal al proceso para finalizarlo (por defecto SIGTERM).
- `kill -9 PID`: Fuerza la terminación inmediata (SIGKILL).
- `kill -l`: Lista todas las señales disponibles.
- `disown`: Elimina un job del control de la shell (no aparecerá en `jobs`).

---

## Prioridad y carga del sistema

- `nice`: Ejecuta procesos con prioridad ajustada.
  - Ejemplo: `nice -n 10 comando`
- `renice`: Cambia la prioridad de un proceso ya en ejecución.
  - Ejemplo: `renice -n -10 -p PID` (más negativo, más prioridad).
- La carga de CPU se interpreta respecto al número de núcleos:
  - Ejemplo: Si la carga es `4.00` y el sistema tiene `4` CPUs, está al 100%. Si supera el número de CPUs, hay procesos esperando para ejecutarse.

---

## Señales y gestión avanzada

- **SIGTERM (15)**: Parada ordenada (por defecto en `kill`).
- **SIGKILL (9)**: Terminación forzada, el proceso no puede ignorar la señal.
- **SIGHUP (1)**: Recarga configuración (muchos demonios la usan).
- **SIGINT (2)**: Interrupción por usuario (Ctrl+C).
- **SIGSTOP (19)**: Suspende el proceso (Ctrl+Z).
- **SIGCONT (18)**: Continúa un proceso suspendido.
- **SIGUSR1/SIGUSR2**: Señales definidas por el usuario para acciones personalizadas en scripts o demonios.

- `killall nombre`: Mata todos los procesos que coinciden con el nombre.
- `pkill patrón`: Mata procesos por patrón; útil para scripts y administración masiva.
  - Ejemplo: `pkill -u usuario sleep` mata todos los procesos `sleep` del usuario.
  - Ejemplo: `pkill -f my_app` busca en la línea de comando completa.

---

## Monitoreo y diagnóstico de procesos

- `pstree`: Visualiza la jerarquía de procesos en formato árbol.
- `pgrep`: Busca procesos por nombre y devuelve su PID.
- `lsof -p PID`: Lista archivos abiertos por el proceso.
- `strace -p PID`: Muestra las llamadas al sistema de un proceso para depuración avanzada.
- `top`/`htop`/`glances`: Herramientas interactivas para monitoreo en tiempo real.
- `uptime`: Muestra carga del sistema y tiempo activo.

---