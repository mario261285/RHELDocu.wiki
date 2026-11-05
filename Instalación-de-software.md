# GESTIÓN DE PAQUETES Y REPOSITORIOS EN RHEL

## 1. Registro del Sistema y Gestión de Suscripciones

Antes de aprovisionar software en un entorno RHEL corporativo, el sistema debe estar correctamente registrado en Red Hat Customer Portal o en un servidor Satellite local para validar los derechos de soporte y acceso a repositorios oficiales.

### Comandos de Registro y Suscripción

* **Registro del Sistema:**
    ```bash
    sudo subscription-manager register --username labex
    ```
    > **[NOTA]** Este comando solicitará de forma interactiva la contraseña asociada al usuario `labex`. En entornos automatizados (CI/CD o Ansible), se recomienda sustituir el uso de credenciales interactivas por *Activation Keys* mediante el flag `--activationkey=<KEY>` y `--org=<ORG_ID>`.

* **Verificación de Suscripciones Consumidas:**
    Identifica los *pools* de suscripción asignados actualmente al host.
    ```bash
    sudo subscription-manager list --consumed
    ```

* **Suscripciones Disponibles:**
    Lista las suscripciones compatibles con la arquitectura del sistema que aún no han sido asignadas.
    ```bash
    sudo subscription-manager list --available
    ```

---

## 2. Auditoría y Consulta de Paquetes a Bajo Nivel (RPM)

El gestor de paquetes `rpm` se utiliza de forma exclusiva para realizar consultas directas sobre la base de datos local del sistema (`/var/lib/rpm`) sin resolver dependencias ni interactuar con repositorios remotos.

### Matriz de Comandos de Inspección RPM

| Comando | Tipo de Consulta | Aplicación Práctica |
| :--- | :--- | :--- |
| `rpm -qa` `dnf list installed \| sort` | **Query All** | Lista la totalidad de los paquetes instalados en el sistema operativo. |
| `rpm -qf /etc/yum.repos.d` | **Query File** | Determina qué paquete instaló o es dueño de un archivo o directorio específico. |
| `rpm -qi dnf` | **Query Info** | Extrae los metadatos de un paquete instalado (versión, arquitectura, firma digital, fecha de instalación). |
| `rpm -ql dnf \| head -n 10` | **Query List** | Muestra las rutas absolutas de los archivos instalados por el paquete (limitado a las primeras 10 líneas). |
| `rpm -qc openssh-clients` | **Query Configuration** | Filtra e identifica únicamente los archivos de configuración (`.conf`, `.policy`, etc.) asociados al paquete. |
| `rpm -q --changelog audit \| head -n 5` | **Query Changelog** | Expone el historial de modificaciones, vulnerabilidades corregidas (CVEs) y parches aplicados por el vendor. |

---

## 3. Gestión del Ciclo de Vida del Software con DNF

`DNF` (Dandified YUM) es el gestor de paquetes por defecto en entornos Enterprise modernos. A diferencia de RPM, calcula de forma automática el árbol de dependencias e interactúa con los repositorios configurados.

### Flujo Operativo: Inspección, Instalación y Eliminación

Para gestionar componentes del servidor web (ej. Apache HTTP Server), se aplican los siguientes comandos secuenciales:

1.  **Búsqueda por patrones:**
    ```bash
    sudo dnf list 'http*'
    ```

2.  **Búsqueda extendida por descripción:**
    Analiza tanto el nombre del paquete como su descripción corta en la base de datos de metadatos.
    ```bash
    sudo dnf search all 'web server'
    ```

3.  **Inspección de metadatos antes de la instalación:**
    ```bash
    sudo dnf info httpd
    ```

4.  **Instalación desatendida:**
    ```bash
    sudo dnf install httpd -y
    ```
    > **[¡ATENCIÓN!]** El uso del flag `-y` automatiza la aceptación de firmas de llaves GPG y descargas. No se recomienda su uso en producción sin antes haber validado el impacto de las dependencias concurrentes en un entorno de Stage.

5.  **Verificación pos-instalación en la base de datos local:**
    ```bash
    rpm -q httpd
    ```

6.  **Eliminación del paquete:**
    ```bash
    sudo dnf remove httpd -y
    ```
---

## 4. Administración y Configuración de Repositorios

La configuración de orígenes de software se gestiona centralizadamente a través de archivos `.repo` en el directorio `/etc/yum.repos.d/`.

### Comandos de Gestión de Canales

* **Auditoría de Repositorios:**
    Lista todos los repositorios configurados, indicando su estado (habilitado/deshabilitado).
    ```bash
    sudo dnf repolist all
    ```

* **Habilitación de Repositorios Técnicos/Debug:**
    ```bash
    sudo dnf config-manager --enable rhel-9-server-debug-rpms
    ```

* **Deshabilitación de Repositorios (Reducción de Superficie de Ataque):**
    ```bash
    sudo dnf config-manager --disable rhel-9-for-x86_64-appstream-rpms
    ```

* **Inyección de Repositorios de Terceros (EPEL 9 Enterprise Linux):**
    ```bash
    sudo dnf config-manager --add-repo="[https://dl.fedoraproject.org/pub/epel/9/Everything/x86_64/](https://dl.fedoraproject.org/pub/epel/9/Everything/x86_64/)"
    ```
    > **[SEGURIDAD]** Al añadir repositorios externos como EPEL, es crítico verificar que la directiva `gpgcheck=1` esté configurada en el archivo `.repo` resultante para evitar la ejecución de código binario no firmado por una entidad de confianza.

* **sudo dnf clean all && sudo dnf makecache**: Tras deshabilitar o agregar repositorios, es una buena práctica ejecutar

---

## 5. Auditoría y Rollback de Cambios (Historial de DNF)

DNF mantiene un registro transaccional indexado en `/var/lib/dnf/history`. Esto permite auditar las acciones realizadas por los administradores y revertir operaciones si es necesario.

* **Listar el Historial de Transacciones:**
    ```bash
    sudo dnf history
    ```

* **Inspeccionar una Transacción Específica (Ej: ID 2):**
    Muestra qué paquetes se instalaron, actualizaron o eliminaron en dicho evento, junto con el usuario que ejecutó la acción.
    ```bash
    sudo dnf history info 2
    ```

* **Reversión de la Transacción (Rollback):**
    ```bash
    sudo dnf history undo 2 -y
    ```
    > **[¡CRÍTICO!]** La operación `history undo` intentará revertir el estado exacto del sistema previo a la transacción. Si la transacción implicó la eliminación de librerías base compartidas o si los repositorios originales ya no están disponibles, este comando puede romper dependencias críticas del sistema operativo o corromper archivos de configuración personalizados. Ejecutar con extrema precaución.

