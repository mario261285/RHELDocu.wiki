# Administración y Configuración de Red

## 1. Inspección y Diagnóstico del Estado de la Red (`iproute2`)

La suite `iproute2` proporciona comandos de bajo nivel para interactuar directamente con el subsistema de red del kernel Linux, reemplazando por completo a las herramientas obsoletas como `ifconfig`, `route` y `arp`.

* `ip link show`: listar todas las interfaces de red disponibles en el sistema.
* `ip addr show eth0`: examinar las direcciones IP de Capa 3 asociadas a una interfaz específica
  * el flag **noprefixroute** junto a la dirección IPv4 asignada.
Significado: Indica que el kernel de Linux no creará de forma automática una ruta de red implícita para el prefijo/subred de esta interfaz.
Motivo: En sistemas RHEL, NetworkManager asume la responsabilidad total de la tabla de enrutamiento. Al añadir esta propiedad, se garantiza que sea NetworkManager el que configure las rutas métricas y de pasarela de forma explícita, evitando conflictos o duplicidades entre el kernel y el demonio de configuración.
* `ip -s link show eth0`: Muestra estadisticas de red
* `ip route`: Tabla de rutas
## 2. Gestión de Dispositivos y Perfiles de Conexión
NetworkManager distingue estrictamente entre dos conceptos:
1. Dispositivo (device): La interfaz de red física o virtual de hardware (ej. eth0, ens33).
2. Conexión (connection): El perfil lógico de configuración que puede aplicarse a un dispositivo. Un mismo dispositivo puede tener múltiples perfiles lógicos creados, pero solo uno activo simultáneamente.
* `nmcli dev status`: resumen rápido de las interfaces de hardware, saber si están bajo el control de NetworkManager y qué perfil tienen asociado
* `nmcli con show`: Para ver el inventario completo de perfiles de configuración almacenados en el sistema
* `sudo nmcli con add con-name static-eth0 type ethernet ifname eth0 ipv4.addresses 172.16.50.200/24 ipv4.gateway 172.16.50.253 ipv4.method manual`: 

|Parámetro | Descripción|
|-- | --|
|con add | Instruye a NetworkManager a añadir un nuevo perfil de conexión al almacenamiento persistente.|
|con-name static-eth0 | Define el nombre descriptivo del perfil lógico de red.|
|type ethernet | Especifica el tipo de tecnología de red (cableada tradicional).|
|ifname eth0 | Vincula de forma preferente este perfil al dispositivo de hardware llamado eth0.|
|ipv4.addresses 172.16.50.200/24 | Asigna la dirección IP estática junto con su máscara de subred en formato CIDR.|
|ipv4.gateway 172.16.50.253 | Establece el router o pasarela de salida para el tráfico fuera de la subred local.|
|ipv4.method manual | Cambia el comportamiento por defecto (DHCP) a estático, obligando al uso de los valores parametrizados.|

* `nmcli con show static-eth1`: todos los parámetros internos de una conexión específica
* `sudo nmcli con up static-eth1`: Activación de un perfil
* `sudo nmcli dev disconnect eth1`: Desactivación limpia de un dispositivo

## 3. Modificación de parametros de red

* `sudo nmcli con mod static-eth1 ipv4.addresses 172.16.50.221/24 ipv4.gateway 172.16.50.253`
* `sudo nmcli dev disconnect eth1 && sudo nmcli con up static-eth1`
* `sudo nmcli con mod static-eth1 **+ipv4.dns** 8.8.8.8`: Añade el DNS sin sobreescribir el parametro anterior. Análogamente se puede usar el operador - (ej. -ipv4.dns 8.8.8.8) para retirar un servidor DNS específico de la lista sin alterar los demás.
* `sudo hostnamectl set-hostname server.labex.example.com`: Cambia el nombre de sistema



