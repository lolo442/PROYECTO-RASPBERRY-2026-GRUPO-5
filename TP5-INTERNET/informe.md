[← Volver](../README.md)

# Entrega 5: Raspberry Pi como router con Bluetooth Tethering

![Raspberry Pi como router](media/router.jpg)

## Integrantes del Grupo 5

- Lorenzo Palacios
- Benjamin Fasioli
- Octavio Paez
- Ramiro Cardo
- Sebastian Weiss

## Objetivo

Manteniendo activa la configuración del servidor DHCP de la entrega anterior, incorporar a la Raspberry Pi 3 B+ la capacidad de acceder a Internet a través de su interfaz Bluetooth, utilizando un celular que comparte su conexión mediante Bluetooth tethering.

Además, la Raspberry Pi debe redirigir el tráfico entre la interfaz Ethernet, conectada al switch donde se encuentran los clientes de la red local, y la interfaz Bluetooth (`bnep0`), que da salida a Internet, tal como lo haría un router hogareño.

## Entorno de trabajo

| Elemento | Información |
|---|---|
| Modelo de Raspberry Pi | **Raspberry Pi 3 B+** |
| Sistema operativo de la Raspberry Pi | **Raspberry Pi OS Lite** |
| Administrador de red | **NetworkManager** (`nmcli`) |
| Conexión a Internet (uplink) | **Bluetooth tethering desde un celular Samsung** (interfaz `bnep0`) |
| Interfaz de la red local (hacia el switch) | `eth0` — `192.168.5.1/24` |
| Servidor DHCP | **isc-dhcp-server** (configurado en la entrega anterior) |
| Nombre del usuario de la Raspberry Pi | **grupo-05** |

La interfaz `wlan0` no se utiliza ni se modifica en esta actividad.

## Materiales y recursos utilizados

- Raspberry Pi 3 B+ con tarjeta microSD y Raspberry Pi OS instalado.
- Celular con plan de datos y función de compartir conexión por Bluetooth.
- Switch, cables Ethernet y una computadora cliente conectada al switch.
- Monitor, teclado y cable HDMI (o acceso por SSH).
- Herramienta `nmcli` de NetworkManager y paquetes `bluez` e `iptables-persistent`.
- Servidor DHCP de la entrega anterior.

## Definiciones

**Router:** es un dispositivo que conecta redes distintas y reenvía paquetes entre ellas. En esta actividad, la Raspberry Pi conecta la red local (Ethernet) con Internet (Bluetooth).

**Bluetooth tethering:** es la función de un celular que permite compartir su conexión de datos móviles con otros dispositivos mediante Bluetooth.

**PAN (Personal Area Network):** es el perfil de Bluetooth que permite crear una red de área personal entre dispositivos. El celular actúa como **NAP** (*Network Access Point*), el que ofrece el acceso a la red, y la Raspberry Pi como **PANU** (*PAN User*), el que la utiliza.

**`bnep0`:** es la interfaz de red virtual que aparece en Linux cuando se establece una conexión PAN por Bluetooth. Funciona como el "cable" por el que llega Internet a la Raspberry Pi.

**NetworkManager:** es el servicio que administra las conexiones de red en Raspberry Pi OS. Se maneja con `nmcli` (línea de comandos).

**Reenvío de paquetes (IP forwarding):** es la capacidad del kernel de Linux de pasar paquetes de una interfaz de red a otra. Sin esta opción, el equipo no puede actuar como router.

**NAT (Network Address Translation) / MASQUERADE:** es una técnica que reemplaza la dirección IP privada de origen de los paquetes por la dirección IP de la interfaz de salida, permitiendo que varios dispositivos compartan una única conexión a Internet.

**iptables:** es la herramienta de Linux que permite definir reglas de filtrado y traducción de paquetes (firewall y NAT).

**DHCP (Dynamic Host Configuration Protocol):** es el protocolo que asigna automáticamente a los dispositivos una dirección IP, la puerta de enlace y los servidores DNS.

**DNS (Domain Name System):** es el sistema que traduce nombres de dominio (como `google.com`) a direcciones IP.

**Switch:** es un dispositivo que conecta varios equipos de una red local por cable Ethernet.

## Procedimiento

### 1. Verificación de las interfaces

Comprobamos el estado inicial de las interfaces de red:

```bash
ip a
```

Debe aparecer `eth0`; todavía no existe `bnep0`.

![Estado inicial de las interfaces](media/paso1.png)

### 2. Instalación de los paquetes necesarios

```bash
sudo apt install bluez iptables-persistent
```

- `bluez`: pila Bluetooth de Linux, incluye `bluetoothctl`.
- `iptables-persistent`: guarda las reglas de `iptables` para restaurarlas en cada reinicio. Si pregunta por guardar las reglas actuales, se puede responder que sí.


### 3. Emparejamiento del celular con la Raspberry Pi

Ingresamos a la consola de Bluetooth:

```bash
bluetoothctl
```

Y ejecutamos:

```text
power on
agent on
scan on
pair XX:XX:XX:XX:XX:XX
trust XX:XX:XX:XX:XX:XX
exit
```

`scan on` permite identificar la MAC del celular, `pair` lo empareja (hay que aceptar el código en ambos dispositivos) y `trust` lo marca como confiable. `XX:XX:XX:XX:XX:XX` se reemplaza por la MAC real del celular.

![Emparejamiento con bluetoothctl](media/paso3.png)
![Emparejamiento con bluetoothctl](media/paso3b.png)
![Emparejamiento con bluetoothctl](media/paso3c.png)
![Emparejamiento con bluetoothctl](media/paso3d.png)

### 4. Activación del tethering en el celular

En el celular activamos **Anclaje a red Bluetooth** (*Compartir conexión por Bluetooth*). Al hacerlo, NetworkManager crea automáticamente la conexión correspondiente en la Raspberry Pi. Para ver su nombre ejecutamos:

```bash
nmcli connection show
```

Usamos ese nombre (`NOMBRE_CONEXION_BT`) en los pasos siguientes.

![Conexión Bluetooth creada automáticamente](media/paso4.png)

### 5. Configuración de la conexión para obtener IP por DHCP

```bash
sudo nmcli connection modify "NOMBRE_CONEXION_BT" ipv4.method auto ipv4.addresses "" ipv4.gateway ""
```

Configura la conexión para que el celular asigne la IP y la puerta de enlace por DHCP, y elimina cualquier valor fijo que hubiera quedado. Si la conexión conserva una IP o gateway manual, entra en conflicto con el DHCP del celular y falla al asignar la dirección.

![Configuración DHCP de la conexión Bluetooth](media/paso5.png)

### 6. Activación de la conexión Bluetooth

```bash
sudo nmcli connection up "NOMBRE_CONEXION_BT"
```

NetworkManager se conecta al celular, crea la interfaz `bnep0` y solicita la IP por DHCP.

![Activación de la conexión Bluetooth](media/paso6.png)

### 7. Verificación de la IP de bnep0

```bash
ip -4 addr show bnep0
```

Debe aparecer una línea `inet` con la IP asignada por el celular (en un Samsung, una dirección privada de clase A `10.x.x.x`).

![Verificación de bnep0](media/paso7.png)

### 8. Prueba de Internet por Bluetooth

```bash
ping -c 4 -I bnep0 8.8.8.8
```

`-c 4` envía 4 paquetes, `-I bnep0` fuerza la salida por Bluetooth y `8.8.8.8` es el DNS público de Google. Si hay respuestas, la Raspberry Pi tiene Internet por Bluetooth.

![Ping por bnep0](media/paso8.png)

### 9. Reconexión automática del Bluetooth

```bash
sudo nmcli connection modify "NOMBRE_CONEXION_BT" connection.autoconnect yes connection.autoconnect-retries 0
```

La conexión se activa sola al detectar el celular y reintenta de forma indefinida (`0`) si se corta, sin necesidad de scripts ni servicios adicionales.

![Autoconexión Bluetooth](media/paso9.png)

### 10. Habilitación del reenvío de paquetes (archivo de configuración)

```bash
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-forward.conf
```

Escribe `net.ipv4.ip_forward=1` en `/etc/sysctl.d/99-forward.conf`, para que el reenvío se mantenga después de reiniciar.

![Archivo de reenvío de paquetes](media/paso10.png)

### 11. Habilitación del reenvío de paquetes (aplicación)

```bash
sudo sysctl --system
```

Recarga la configuración del kernel sin reiniciar. Se puede comprobar con `cat /proc/sys/net/ipv4/ip_forward`, que debe devolver `1`.

### 12. Regla de NAT (MASQUERADE)

```bash
sudo iptables -t nat -A POSTROUTING -o bnep0 -j MASQUERADE
```

- `-t nat -A POSTROUTING`: agrega la regla en la tabla de NAT, justo antes de que el paquete salga.
- `-o bnep0`: aplica a los paquetes que salen por Bluetooth.
- `-j MASQUERADE`: reemplaza la IP de origen por la de `bnep0`.

Sin esta regla, el celular recibiría paquetes con IP de la red local (`192.168.5.x`) que no sabe cómo responder.

![Regla de MASQUERADE](media/paso12.png)

### 13. Reglas de reenvío entre eth0 y bnep0

```bash
sudo iptables -A FORWARD -i eth0 -o bnep0 -j ACCEPT
sudo iptables -A FORWARD -i bnep0 -o eth0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
```

- La primera regla permite que el tráfico de la red local (`eth0`) salga hacia Internet (`bnep0`).
- La segunda permite que vuelvan las respuestas (`bnep0` a `eth0`), aceptando solo paquetes de conexiones ya iniciadas desde la red local. Así, Internet no puede iniciar conexiones hacia la LAN.

![Reglas de FORWARD](media/paso13.png)
![Reglas de FORWARD](media/paso13b.png)

### 14. Guardado de las reglas de iptables

```bash
sudo netfilter-persistent save
```

Guarda las reglas en `/etc/iptables/rules.v4`, desde donde se cargan automáticamente al iniciar el sistema.

![Guardado de reglas](media/paso14.png)

### 15. Prueba de navegación desde un cliente de la red local

Conectamos una computadora al switch, comprobamos que obtuviera una IP `192.168.5.x` del servidor DHCP y, desde ese cliente, ejecutamos:

```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
```

El primer `ping` comprueba la salida a Internet (reenvío y NAT). El segundo comprueba además la resolución de nombres (DNS) y confirma que el cliente navega a través de la Raspberry Pi y su conexión Bluetooth.

![Ping a google.com desde el cliente](media/paso15.png)

## Comprobaciones realizadas

| Comprobación | Procedimiento o comando | Resultado obtenido |
|---|---|---|
| Instalación de los paquetes | `sudo apt install bluez iptables-persistent` | Se instalaron los paquetes necesarios. |
| Emparejamiento del celular | `bluetoothctl` → `pair` y `trust` | El celular quedó emparejado y confiable. |
| Conexión Bluetooth PAN | `nmcli connection up "NOMBRE_CONEXION_BT"` | Apareció la interfaz `bnep0`. |
| IP del uplink | `ip -4 addr show bnep0` | `bnep0` recibió una IP del celular. |
| Internet por Bluetooth | `ping -c 4 -I bnep0 8.8.8.8` | La Raspberry Pi recibió respuestas. |
| Reconexión automática | `connection.autoconnect yes` | NetworkManager restablece la conexión. |
| Reenvío de paquetes | `/etc/sysctl.d/99-forward.conf` y `sudo sysctl --system` | Se habilitó `net.ipv4.ip_forward=1`. |
| NAT y reenvío | Reglas `iptables` (MASQUERADE y 2 de FORWARD) | Se permitió el tráfico entre `eth0` y `bnep0`. |
| Persistencia de reglas | `sudo netfilter-persistent save` | Las reglas se guardaron para el próximo arranque. |
| Navegación del cliente | `ping -c 4 8.8.8.8` y `ping -c 4 google.com` | El cliente tuvo Internet y resolvió nombres. |

## Resultado

Se logró configurar la Raspberry Pi 3 B+ como un router que obtiene Internet a través de Bluetooth tethering desde un celular y lo comparte con los dispositivos de la red local conectados al switch por Ethernet.

El servidor DHCP de la entrega anterior se mantuvo activo. El cliente recibió su configuración desde la Raspberry Pi y pudo salir a Internet y resolver nombres de dominio gracias al reenvío de paquetes y al NAT configurado con `iptables`.

Se observó que la velocidad es baja (del orden de 1 a 2 Mbps), porque el perfil PAN de Bluetooth tiene un ancho de banda muy inferior al de WiFi o Ethernet. Es una limitación del medio y no un error de configuración.

## Conclusión

A través de esta actividad aprendimos a transformar una Raspberry Pi en un router integrando una conexión de entrada por Bluetooth PAN, el reenvío de paquetes del kernel, la traducción de direcciones con NAT y el servidor DHCP existente.

Comprendimos que el funcionamiento del conjunto depende de todos los componentes: sin reenvío no hay enrutamiento, sin NAT los paquetes no vuelven, sin DHCP los clientes no reciben configuración y sin `bnep0` no hay Internet. También aprendimos que una IP o gateway manual olvidado en la conexión Bluetooth entra en conflicto con el DHCP del celular, y que NetworkManager facilita mantener y restablecer el enlace.

De esta manera, logramos cumplir con el objetivo de la actividad y ampliar los servicios de la Raspberry Pi dentro de la infraestructura de red local.
