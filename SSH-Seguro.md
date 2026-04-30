# 🔐 Cliente SSH

Esta guía detalla los comandos y configuraciones esenciales para administrar conexiones SSH de forma segura, incluyendo la autenticación por claves, el uso del agente SSH y la fortificación del servidor.

## 🚀 1. Conexión Básica y Ejecución Remota

Puedes conectarte a un servidor para obtener una terminal interactiva o simplemente enviar un comando para que se ejecute y devuelva el resultado.

* `ssh usuario@servidor`: Abre una sesión interactiva.
* `ssh labex@localhost hostname`: Ejecuta el comando `hostname` en el servidor remoto y devuelve la salida a tu terminal local sin abrir una sesión interactiva.

## 🔑 2. Autenticación mediante Claves (Key-based Auth)
Es el método más seguro para conectarse, sustituyendo a las contraseñas tradicionales.

### Generación de Claves
* `ssh-keygen`: Genera un par de claves por defecto (usualmente RSA) en la ruta ~/.ssh.
  * **`id_rsa`**: Tu clave **privada** (Nunca debe compartirse. Permisos recomendados: `600`).
  * **`id_rsa.pub`**: Tu clave **pública** (La que copias a los servidores).
* **[Recomendación]** `ssh-keygen -t ed25519`: Crea una clave usando el algoritmo Ed25519, que es más moderno, rápido y seguro que RSA.
* `ssh-keygen -f ~/.ssh/id_rsa_passphrase`: Genera un par de claves con un nombre personalizado.

### Copiar la Clave Pública al Servidor
Para poder iniciar sesión sin contraseña, el servidor remoto debe conocer tu clave pública. Esto la añade automáticamente al archivo `~/.ssh/authorized_keys` del servidor.

* `ssh-copy-id labex@localhost`: Copia la clave por defecto.
* `ssh-copy-id -i ~/.ssh/id_rsa_passphrase.pub labex@localhost`: Copia una clave pública específica.
* `ssh -i ~/.ssh/id_rsa_passphrase labex@localhost`: Inicia sesión usando una clave privada específica.

## 🧠 3. SSH Agent (Gestión de Passphrases)
Si proteges tu clave privada con una contraseña (passphrase), el Agente SSH la guarda en memoria durante tu sesión actual para que no tengas que escribirla cada vez.

* `eval "$(ssh-agent)"`: Inicia el agente SSH en segundo plano.
* `ssh-add ~/.ssh/id_rsa_passphrase`: Añade una clave privada al agente (te pedirá la passphrase una sola vez).
* `ssh-add -l`: Lista las huellas (fingerprints) de todas las claves actualmente cargadas en el agente.
* `ssh-add -D`: Elimina todas las claves cargadas en el agente (útil si te alejas de tu equipo).
* `ssh-agent -k`: Detiene (mata) el proceso del agente SSH.

## 🛡️ 4. Gestión de Hosts Conocidos (Known Hosts)
SSH guarda la identidad de los servidores a los que te conectas para evitar ataques de intermediario (Man-in-the-Middle).

* `cat ~/.ssh/known_hosts`: Muestra los servidores en los que confías y sus firmas criptográficas.
* `ssh-keygen -R localhost`: Elimina un host específico de tu archivo `known_hosts`. **Muy útil** cuando reinstalas un servidor o cambia su IP y obtienes el error *"WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!"*.

## 🛠️ 5. Troubleshooting (Resolución de Problemas)
Cuando una conexión falla, SSH permite aumentar el nivel de detalle (verbosidad) para ver exactamente dónde se interrumpe la negociación.

* `ssh -p 2222 labex@localhost`: Conecta a un puerto específico (si el servidor no usa el 22 por defecto).
* `ssh -v labex@localhost`: Modo verboso nivel 1 (Muestra el progreso de la conexión).
* `ssh -vv labex@localhost`: Modo verboso nivel 2 (Útil para ver problemas en la negociación de claves).
* `ssh -vvv labex@localhost`: Modo verboso nivel 3 (Máximo detalle, muestra todo el tráfico de red y autenticación a bajo nivel).

## ⚙️ 6. Archivos de Configuración

### Configuración del Cliente (`~/.ssh/config`)
Permite crear "alias" para no tener que escribir IPs, puertos y rutas de claves largas cada vez.
* **Comando:** `nano ~/.ssh/config`
* **Ejemplo de configuración:**
  ```ssh-config
  Host miservidor
      HostName 192.168.1.50
      User labex
      Port 2222
      IdentityFile ~/.ssh/id_rsa_passphrase

# Servidor SSH

## 1. Ficheros de configuración

* **/etc/ssh/sshd_config**: Es el archivo donde se define la seguridad del servidor que recibe las conexiones. Tras editarlo, siempre debes reiniciar el servicio: 
  * `sudo systemctl restart sshd`

## 2. Configuraciones Recomendadas de Seguridad (Hardening)

```sshd-config
# Cambiar el puerto por defecto para evitar escaneos automáticos (bots)
Port 2222

# Deshabilitar el acceso directo con el usuario root (¡Muy importante!)
PermitRootLogin no

# Deshabilitar la autenticación por contraseña (Obliga a usar claves SSH)
PasswordAuthentication no

# Limitar los usuarios que pueden conectarse por SSH
AllowUsers labex admin
