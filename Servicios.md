# Guía de Gestión de Servicios con Systemd

Esta guía resume los comandos esenciales de `systemctl` para administrar servicios en sistemas basados en Red Hat.

## 🔍 1. Inspección y Estado
Permiten verificar cómo se encuentran los servicios en el sistema.

| Comando | Acción |
| :--- | :--- |
| `systemctl list-unit-files --type=service` | Lista todos los servicios y su estado de instalación. 📑 |
| `systemctl is-active <servicio>` | Comprueba si el servicio está en ejecución. ✅ |
| `systemctl is-enabled <servicio>` | Verifica si el servicio iniciará automáticamente al arrancar. ⚙️ |
| `systemctl is-failed <servicio>` | Indica si el servicio ha fallado. ❌ |

## 🚀 2. Control de Ejecución
Comandos para manejar el ciclo de vida inmediato de un proceso.

* **Recargar configuración:** `sudo systemctl reload <servicio>` (aplica cambios sin detener el proceso).
* **Recargar o reiniciar:** `sudo systemctl reload-or-restart <servicio>` (intenta recargar; si no puede, reinicia).

## 💾 3. Configuración de Arranque (Persistencia)
Controlan qué sucede con el servicio tras un reinicio del servidor.

* **Habilitar:** `sudo systemctl enable <servicio>`
* **Deshabilitar:** `sudo systemctl disable <servicio>`
* **Acción Inmediata + Persistencia:**
  * `sudo systemctl enable --now <servicio>`: Lo habilita e inicia al mismo tiempo. ⚡
  * `sudo systemctl disable --now <servicio>`: Lo para y evita que vuelva a arrancar. 🛑

## 🛠️ 4. Creación y Seguridad
Configuración avanzada de unidades.

* **Crear nuevo servicio:** Crear el archivo en `/etc/systemd/system/mytest.service`. 📝
* **Bloqueo total (Masking):** * `sudo systemctl mask <servicio>`: Evita que el servicio se inicie de cualquier forma (manual o automática). 🔒
  * `sudo systemctl unmask <servicio>`: Quita el bloqueo para permitir su uso normal. 🔓
## 📝 5. Estructura de un Archivo `.service`
Cuando creas un servicio en `/etc/systemd/system/`, el archivo debe seguir una estructura de secciones. Aquí tienes los bloques principales:

###  `[Unit]`
Define los metadatos y las dependencias del servicio.
*  **Description**: Un nombre legible para el servicio. 
* **After**: Indica que este servicio debe iniciar *después* de otro (ej. `network.target`).

### `[Service]`
Define cómo se ejecuta el proceso.
* **ExecStart**: La ruta completa al comando o script que inicia el servicio. 🚀
* **User/Group**: Define con qué permisos se ejecutará. 👤
* **Restart**: Política de reinicio automático (ej. `on-failure`).

### `[Install]`
Define cómo se "habilita" el servicio.
* **WantedBy**: Indica en qué nivel de ejecución debe arrancar (lo común es `multi-user.target`). 🔗

---

### Ejemplo de plantilla básica:
```ini
[Unit]
Description=Mi Servicio de Prueba
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /ruta/a/mi_script.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### 💡 Diferencia entre Simple y Oneshot
Es importante elegir el tipo correcto según el comportamiento del programa:
* **`Type=simple`**: El valor por defecto. Ideal para programas que se quedan abiertos siempre.
* **`Type=oneshot`**: Ideal para scripts que hacen un trabajo y luego se cierran. systemd esperará a que termine antes de arrancar otros servicios que dependan de este.