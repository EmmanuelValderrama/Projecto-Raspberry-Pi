**Plan de implementación de una nube personal en una Raspberry Pi**  
*Nextcloud, Immich, WireGuard, páginas web, proxy inverso, HTTPS, copias de seguridad y servicios opcionales.*  
**DOCUMENTO DE TRABAJO**  
**Uso previsto:** utilizar este documento como plan de referencia para ejecutar el proyecto por fases con apoyo de un agente de IA.  
**Regla de ejecución:** avanzar en orden, comprobar cada fase y no dar una tarea por terminada sin verificar su resultado. Las acciones destructivas, los cambios de red y la exposición de servicios a Internet requieren revisión cuidadosa antes de ejecutarse.  
Alcance: Raspberry Pi 4 o 5, Raspberry Pi OS de 64 bits, almacenamiento SSD y servicios organizados mediante Docker Compose.  
**Cómo usar este plan**  
Esta guía está pensada para alguien que nunca ha montado un servidor. Cada fase depende de la anterior, así que **síguelas en orden** y no te saltes la «Comprobación» del final de cada una. Si algo falla, casi siempre es porque una fase previa quedó a medias.  
Convenciones:  
- Los bloques de código se ejecutan **en la Raspberry** (por SSH), salvo que diga lo contrario.  
- Donde veas `192.168.1.50` pon la IP de tu Pi; donde veas `minube.duckdns.org` pon tu dominio; `TU_USUARIO` es tu usuario de Linux.  
- Las contraseñas se generan con `openssl rand -base64 24` y se guardan en un gestor de contraseñas (Bitwarden, KeePass...). Nunca las reutilices.  
- Los comandos con `sudo` te piden la contraseña de tu usuario.  
***Instrucciones para el agente***  
- Actúa como administrador de sistemas Linux y arquitecto de software. Explica qué hará cada cambio y por qué, con instrucciones adecuadas para Ubuntu.  
- Avanza por fases en el orden indicado. Antes de empezar una fase, revisa los resultados de la fase anterior y confirma que se cumplen sus criterios de aceptación.  
- Inspecciona el hardware, las versiones, las direcciones IP, los puertos y los servicios existentes antes de recomendar comandos concretos. No inventes valores para sustituir los marcadores como IP_DE_LA_LAPTOP o NOMBRE_DEL_MODELO.  
- Pregunta por un dato que falte cuando sea necesario para evitar una configuración incorrecta  
- Antes de modificar servicios existentes en la Raspberry Pi, Nginx Proxy Manager, Docker, DuckDNS o el router, identifica la configuración actual y propone una copia de seguridad o un procedimiento de reversión.  
- No elimines contenedores, volúmenes, redes Docker, certificados, reglas de firewall ni archivos de configuración existentes sin explicar el impacto y obtener autorización explícita.  
- No incluyas API Keys, contraseñas ni secretos en JavaScript del navegador, repositorios Git, capturas de pantalla o ejemplos compartidos. Los secretos se guardan en el servidor.  
- Los votos y comentarios de feedback deben guardarse vinculados a cada respuesta. No cambies automáticamente los pesos del modelo a partir de votos: cualquier mejora debe pasar por revisión, evaluación y posibilidad de volver a una versión anterior.  
- Para cada fase, presenta los comandos por bloques pequeños paso por paso, explica qué resultado se espera y pide o analiza la salida antes de continuar cuando pueda existir riesgo de afectar el sistema.  
- Al finalizar una fase, registra qué se hizo, qué falta, qué pruebas pasaron y cualquier cambio realizado respecto de este plan.  
**Mapa general: qué vas a construir**  
```  
                          INTERNET  
                              |  
                   Router (reenvío de puertos)  
          +-------------------+--------------------+  
      80/443 TCP          51820 UDP          3478 TCP/UDP (opcional)  
          |                   |                    |  
          v                   v                    v  
    Proxy inverso         WireGuard             coturn  
    (Nginx Proxy          (PiVPN)               (Nextcloud Talk)  
     Manager)  
          |  
          | reparte según el nombre  
    +-----+------------------+--------------------+  
    v                        v                    v  
  cloud.minube...        fotos.minube...      blog.minube...  
  Nextcloud :8080        Immich :2283         Webs (nginx) :8081+  
   
```  
Servicios y direcciones finales:  
- **Nextcloud** (tu Google Drive): `https://cloud.minube.duckdns.org`, puerto interno 8080.  
- **Immich** (tu Google Fotos): `https://fotos.minube.duckdns.org`, puerto interno 2283.  
- **PiVPN / WireGuard** (tu VPN): UDP 51820.  
- **Nginx Proxy Manager** (el panel del proxy): `http://192.168.1.50:81`, **solo desde tu red o la VPN**.  
- **Tus webs**: `https://blog.minube.duckdns.org` (o tu dominio propio), puertos internos 8081 en adelante.  
- **IDE web Code Server** (opcional): `http://192.168.1.50:8443` desde tu red o por VPN. También puedes publicarlo con HTTPS como `https://code.minube.duckdns.org` siguiendo el Anexo E.  
Principios de seguridad que seguiremos en toda la guía:  
**1.** Solo se abren 80, 443 y 51820 (y 3478 si quieres videollamadas).  
**2.** El SSH (22) y los paneles de administración (81 del proxy, etc.) **nunca** se reenvían: solo se usan desde tu red de casa o con la VPN activada.  
**3.** Contraseñas únicas y verificación en dos pasos (2FA) en Nextcloud e Immich.  
**4.** Todo se actualiza con regularidad.  
**5.** Copias de seguridad fuera de la Pi (una Pi sola es un único punto de fallo).  
**Ruta completa (índice de fases)**  
- **Fase 0**: arquitectura general y preparación (IP, dominio, puertos, prueba de CGNAT).  
- **Fase 1**: qué comprar y qué hacer cuando llega la Raspberry.  
- **Fase 2**: instalar el sistema operativo.  
- **Fase 3**: configuración básica del sistema.  
- **Fase 4**: Docker y Docker Compose.  
- **Fase 5**: dominio (DuckDNS) y reenvío de puertos en el router.  
- **Fase 6**: VPN con PiVPN (WireGuard) y cómo usarla.  
- **Fase 7**: proxy inverso con HTTPS (Nginx Proxy Manager) y cómo usarlo.  
- **Fase 8**: Nextcloud: instalación y tutorial de uso.  
- **Fase 9**: Immich: instalación y tutorial de uso.  
- **Fase 10**: páginas web propias: instalación y tutorial.  
- **Fase 11**: copias de seguridad (incluye una copia extra en TeraBox).  
- **Fase 12**: seguridad final.  
- **Fase 13**: mantenimiento, actualizaciones, protección contra apagones (UPS) y arranque automático.  
- **Fase 14**: problemas frecuentes.  
- **Anexos**: plan B si tienes CGNAT, hoja de comandos, checklist final, una IA local opcional (Anexo D) y un IDE web de código abierto opcional (Anexo E).  
**FASE 0: Arquitectura general y preparación**  
Antes de ejecutar un solo comando, asegúrate de cumplir estos requisitos en tu servidor Linux (Debian/Ubuntu; en la Raspberry usaremos Raspberry Pi OS, que es Debian). Aquí solo entiendes **qué** necesitas y por qué; el «cómo» paso a paso llega en las fases siguientes.  
**0.1 IP estática local**  
Tu servidor debe tener siempre la misma IP dentro de tu red (por ejemplo `192.168.1.50`). El motivo: el router reenvía los puertos hacia una IP concreta; si la Pi recibe otra IP un día, todos los servicios dejan de ser alcanzables.  
La forma más segura es una **reserva DHCP** en el router (el router siempre le da la misma IP a la Pi, identificada por su MAC). Se hace en la Fase 3.  
**0.2 Dominio propio o DDNS apuntando a tu IP pública**  
Tu IP pública (la que ve internet) normalmente **cambia** cada cierto tiempo. Por eso necesitas un nombre que siempre apunte a ella:  
- **DuckDNS** (gratis, sin tarjeta): te da `minube.duckdns.org`. Además, cualquier subdominio de tu nombre (`cloud.minube.duckdns.org`, `fotos.minube.duckdns.org`...) resuelve a la misma IP, lo que nos sirve para separar servicios. Es la opción que usa esta guía.  
**0.3 Puertos abiertos en tu router**  
Redirige estos puertos a la IP local de tu servidor:  
- **80/TCP y 443/TCP**: para el proxy inverso y los certificados SSL. Let's Encrypt usa el 80 para comprobar que el dominio es tuyo.  
- **51820/UDP**: para el túnel VPN de WireGuard.  
- **3478/TCP y 3478/UDP** (opcional): solo si usarás videollamadas con Nextcloud Talk (ver Fase 8).  
Puertos que **NO** debes abrir jamás: 22 (SSH), 81 (panel del proxy), 8080, 2283, 8081, 8443 y similares. Esos solo se usan dentro de tu red o a través de la VPN. El puerto 8443 de Code Server no se reenvía en el router.  
**Cómo redirigir los puertos, paso a paso**  
Cada router usa nombres distintos para esta función («Port Forwarding», «Virtual Server», «Redirección de puertos», «NAT», «Servidores virtuales»), pero todos piden los mismos datos: puerto externo, protocolo, IP interna y puerto interno. El procedimiento general es este:  
**1.** Averigua la IP local definitiva de la Pi (por ejemplo `192.168.1.50`) y asegúrate de que no cambiará: harás la reserva DHCP en la Fase 3. Si todavía no tienes la Pi, puedes volver a este paso en la Fase 5; lo importante es que las reglas apunten a la IP definitiva.  
**2.** Entra al panel de tu router desde un equipo conectado a tu red. La dirección suele ser `192.168.1.1` o `192.168.0.1`, y el usuario y la contraseña están en la etiqueta del router (o te los dio tu operador).  
**3.** Busca la sección de reenvío de puertos. Suele estar en «Avanzado», «NAT» o «Firewall», con nombres como «Port Forwarding», «Virtual Server» o «Redirección de puertos».  
**4.** Crea una regla por cada servicio. Estos son los valores para esta guía:  
  
|  |  |  |  |  |  
| - | - | - | - | - |  
| **Nombre** |  **Puerto externo** |  **Protocolo** |  **IP interna** |  **Puerto interno** |  
| HTTP |  80 |  TCP |  192.168.1.50 |  80 |  
| HTTPS |  443 |  TCP |  192.168.1.50 |  443 |  
| WireGuard |  51820 |  UDP |  192.168.1.50 |  51820 |  
| Nextcloud Talk (opcional) |  3478 |  TCP y UDP |  192.168.1.50 |  3478 |  
  
   
Si tu router no permite seleccionar TCP y UDP en una misma regla, crea dos reglas para el 3478. Si el 80 o el 443 ya están ocupados por el panel de administración del router, cambia el puerto de ese panel o usa el desafío DNS de Let's Encrypt en la Fase 7.8.  
**5.** Guarda y aplica los cambios. Algunos routers reinician solos; otros piden confirmar o reiniciar manualmente. Vuelve a entrar y comprueba que las reglas quedaron activas.  
**6.** Prueba desde **fuera** de tu red: apaga el Wi-Fi del celular (usa datos móviles) y abre `https://canyouseeme.org` para comprobar el puerto 80. Si el 80 y el 443 todavía no responden, es normal: el proxy inverso se instala en la Fase 7. El 51820/UDP debe funcionar cuando termines la Fase 6. No pruebes desde un equipo de tu casa: muchos routers no admiten «NAT loopback» y el fallo sería una falsa alarma.  
**Advertencias:**  
- No pongas la Pi en la **DMZ** del router. Eso expone todos sus puertos, no solo los tres que necesitas.  
- No actives **UPnP** para que las aplicaciones abran puertos por su cuenta. Las reglas deben ser manuales y conocidas.  
- Si tu router está detrás de otro router o módem (doble NAT), tendrás que reenviar los puertos en los dos o poner el primero en modo puente. Compruébalo con la prueba de CGNAT de la sección 0.4.  
- Si el router de tu operador no permite reenviar puertos, pide acceso o una IP pública a tu operador; si no es posible, usa el Plan B del Anexo A.  
**0.4 Prueba obligatoria: ¿tu operador usa CGNAT?**  
Muchos operadores residenciales (en Colombia es frecuente) comparten una IP pública entre varios clientes. Si es tu caso, **abrir puertos en tu router no sirve de nada** y esta arquitectura no funcionaría tal cual. Compruébalo antes de gastar horas:  
**1.** Entra al panel de tu router (suele ser `192.168.1.1` o `192.168.0.1`) y busca la **IP WAN** o «IP de Internet».  
**2.** Desde cualquier equipo de tu red abre `https://ifconfig.me`: esa es tu IP pública vista desde fuera.  
**3.** Compara:  
- **Son iguales**: tienes IP pública. Perfecto (aunque puede ser dinámica; para eso es el DDNS).  
- **Son distintas**, o la IP WAN del router empieza por `100.64` a `100.127`, `10.`, `172.16` a `172.31` o `192.168`: tienes CGNAT.  
Si tienes CGNAT tienes dos caminos: (a) llamar a tu operador y pedir una **IP pública** (algunos la dan gratis o con costo adicional), o (b) usar el **Plan B del Anexo A** (Tailscale para el acceso privado y Cloudflare Tunnel para las webs públicas). Con el plan B las Fases 5 y 7 cambian, pero el resto de la guía sirve igual.  
**0.5 Hoja de datos (anótala antes de seguir)**  
Rellena esta hoja con tus datos. Algunos solo los tendrás en fases posteriores; la columna «Cómo obtenerlo» indica dónde conseguirlos. Los valores entre paréntesis son ejemplos de la guía, no los tuyos. Guarda una copia en tu gestor de contraseñas. Para el inventario completo del proyecto (hardware, servicios, copias y mantenimiento), usa [`HOJA_DE_DATOS.md`](HOJA_DE_DATOS.md).  
  
|  |  |  |  
| - | - | - |  
| **Dato** |  **Cómo obtenerlo** |  **Tu valor** |  
| IP local de la Pi |  En la Pi encendida: `hostname -I` (toma la primera dirección). Si aún no la tienes, elige una libre fuera del rango DHCP del router, compruébala con `ping -c 3 192.168.1.50` (en Windows: `ping -n 3 192.168.1.50`) y confírmala en la lista de clientes del router. La fijarás con una reserva DHCP en la Fase 3.3 (ejemplo: `192.168.1.50`). |  `________` |  
| IP del router |  Es la puerta de enlace de tu red. Linux: `ip route show default`. Windows: `ipconfig` y busca «Puerta de enlace predeterminada». macOS: `netstat -nr` y busca la línea `default`. También suele estar en la etiqueta del router (ejemplo: `192.168.1.1`). |  `________` |  
| MAC de la Pi |  En la Pi: `ip link show eth0` y copia lo que aparece después de `link/ether` (si usas Wi-Fi, `wlan0`). También aparece en la lista de clientes DHCP del router. La necesitas para la reserva DHCP de la Fase 3.3. |  `________` |  
| Dominio DuckDNS |  Se crea en la Fase 5.1: entra a `duckdns.org`, inicia sesión con Google o GitHub, escribe el subdominio que quieras y pulsa «add domain» (ejemplo: `minube.duckdns.org`). |  `________` |  
| Token de DuckDNS |  Aparece en la parte superior de `duckdns.org` cuando inicias sesión. Cópialo al gestor de contraseñas; lo usarás en el script de la Fase 5.2. |  `________` |  
| Usuario de Linux |  Lo eliges al grabar Raspberry Pi OS con Imager (Fase 2.3, «editar ajustes»): minúsculas, sin espacios ni acentos; evita `pi`, `admin` y `root` (ejemplo: `emmanuel`). |  `________` |  
| Usuario y contraseña del router |  Están en la etiqueta del router o te los dio tu operador. Si los cambiaste y no los recuerdas, resetea el router antes de configurar puertos y anota los nuevos. |  `________` |  
| Gestor de contraseñas |  Instala Bitwarden (en la nube) o KeePassXC (local) en tu computador y celular, crea la bóveda y protege la contraseña maestra con una frase larga. Genera contraseñas con `openssl rand -base64 24`. |  `________` |  
  
   
**Comprobación de la Fase 0**  
- Sé qué IP local tendrá la Pi.  
- Probé si tengo CGNAT y sé qué camino seguir.  
- Tengo acceso al panel de mi router (usuario y contraseña del router).  
- Entiendo qué puertos se abren y cuáles nunca.  
**FASE 1: Qué comprar y qué hacer cuando llega la Raspberry**  
**1.1 Lista de compra**  
- **Raspberry Pi 5 o Pi 4** con **4 GB de RAM como mínimo**; 8 GB es lo recomendable porque Nextcloud, Immich y su base de datos conviven en la misma máquina.  
- **Fuente de alimentación oficial** (Pi 5: 27 W USB-C; Pi 4: 15 W). Una fuente floja causa reinicios y corrupción de datos, es el error más común.  
- **Refrigeración**: disipador y ventilador o una caja con ventilación activa (el servidor trabaja 24/7).  
- **SSD** de 256 GB a 1 TB o más según tus fotos y archivos, más una caja/adaptador **USB 3.0 a SATA** (o una carcasa NVMe a USB si prefieres NVMe; la Pi 5 también admite NVMe con una placa HAT). Evita adaptadores muy baratos.  
- **Cable Ethernet** (Cat5e o Cat6). Mejor que el Wi-Fi para un servidor.  
- **Disco duro USB externo** (1 TB o más) para las copias de seguridad.  
- Opcional: microSD de 16 GB (solo para rescatar la Pi si algo falla) y un **UPS** pequeño para que un apagón no corrompa el disco (muy recomendable: ver la sección 13.8).  
Regla de oro: **los datos viven en el SSD, no en una tarjeta microSD**. Las SD se desgastan y fallan con escrituras constantes.  
**1.2 Cuando llega la caja: armado paso a paso**  
**1.** Saca la placa de la bolsa antiestática y sujétala por los bordes.  
**2.** Pega el disipador sobre el procesador y los chips (si la caja trae uno propio, sigue su manual).  
**3.** Monta la placa en la caja y, si lleva ventilador, conéctalo al conector de ventilador de la placa (Pi 5) o al GPIO según el manual.  
**4.** Conecta el SSD por el adaptador a un puerto **USB 3.0 (azul)**.  
**5.** Conecta el cable Ethernet entre la Pi y el router.  
**6. Lo último**: conecta la fuente. No conectes la corriente antes de tener todo lo demás puesto.  
**1.3 Dónde ponerla**  
En un lugar ventilado, cerca del router, sin sol directo ni humedad, y sin cubrirla. Un servidor encendido todo el día se calienta; la temperatura sana está por debajo de 70 C.  
**1.4 Regla para apagar**  
Nunca desconectes la corriente a lo bruto. Apaga con `sudo shutdown -h now` y espera a que se apaguen las luces. Para reiniciar usa `sudo reboot`.  
**FASE 2: Instalar el sistema operativo**  
El sistema se escribe en el SSD con el programa oficial **Raspberry Pi Imager**.  
**2.1 Descargar el Imager**  
Desde `raspberrypi.com/software` instala **Raspberry Pi Imager** en tu computador (Windows, Mac o Linux).  
**2.2 Grabar el sistema en el SSD**  
**1.** Conecta el SSD (con su adaptador) a tu computador. **Todo lo que tenga se borrará.**  
**2.** Abre el Imager y elige:  
- **Dispositivo**: tu modelo (Pi 4 o Pi 5).  
- **Sistema operativo**: Raspberry Pi OS (other) y luego **Raspberry Pi OS Lite (64-bit)**. Lite no trae escritorio: ahorra RAM y es lo correcto para un servidor.  
- **Almacenamiento**: el SSD. Revisa dos veces que no sea otro disco.  
**3.** En la pantalla de personalización (editar ajustes) configura:  
- **Nombre del equipo**: `nube`.  
- **Usuario y contraseña**: un usuario tuyo (no uses `pi` ni `admin`) y una contraseña fuerte.  
- **Wi-Fi**: déjalo vacío, usaremos Ethernet.  
- **Zona horaria**: `America/Bogota` y teclado `latam` (o el tuyo).  
- **Servicios, SSH**: habilitar SSH con contraseña (luego pasaremos a llaves).  
**4.** Pulsa Escribir y espera. Al terminar, expulsa el SSD de forma segura.  

**2.3 Primer arranque**  
**1.** Conecta el SSD a la Pi (puerto USB 3.0 azul) y asegúrate de que el Ethernet está conectado.  
**2.** Enciende la Pi conectando la fuente.  
**3.** Espera unos 2 a 3 minutos: el primer arranque expande el sistema y configura el usuario.  
Si la Pi no arranca desde el SSD: arranca una vez con una microSD con Raspberry Pi OS, ejecuta `sudo raspi-config`, ve a Advanced Options, Boot Order, USB Boot, y vuelve a intentar sin la SD.  
**2.4 Encontrar la IP de la Pi**

La Pi obtiene su IP por DHCP, así que todavía puede cambiar en cada reinicio. La reserva para que sea siempre la misma se hace en la Fase 3.3. Por ahora solo necesitas descubrir la IP actual y comprobar que responde.

**Método 1: lista de dispositivos del router (el más fiable)**

**1.** Entra al panel del router con la IP y las credenciales de la hoja de datos (0.5).

**2.** Busca una sección llamada «Dispositivos conectados», «Clientes DHCP», «LAN» o «Lista de clientes».

**3.** Localiza el equipo llamado `nube` (el nombre que pusiste en Imager). Si no aparece con ese nombre, compara la **MAC de la Pi** anotada en 0.5: es el dato que no cambia.

**4.** Anota su IP, por ejemplo `192.168.1.50`.

**Método 2: el nombre `nube.local` (mDNS)**

Raspberry Pi OS responde en la red local al nombre que le diste en Imager, terminado en `.local`. Desde el terminal de tu computador:

```bash
ping nube.local
```

La salida incluye la IP de la Pi (entre paréntesis o corchetes):

```text
PING nube.local (192.168.1.50): 56 data bytes
```

Si responde, esa es la IP que buscas. Si en Imager usaste otro nombre, prueba `TU_NOMBRE.local`.

Si sale «no se pudo encontrar el host» o «could not find host», no es un error grave: algunos Windows y algunas redes no resuelven mDNS. Pasa al método 1 o al 3. `nube.local` solo funciona dentro de la red local; a través de la VPN usa la IP.

**Método 3: tabla ARP o escaneo de la red**

La tabla ARP relaciona las IP con las MAC de los equipos con los que tu computador ya habló.

**1.** Fuerza el descubrimiento con un ping al broadcast de tu red (ajusta la dirección a tu red):

```bash
ping -c 3 192.168.1.255
```

En Windows: `ping -n 3 192.168.1.255`.

**2.** Consulta la tabla:

```bash
arp -a
```

En Linux también puedes usar `ip neigh`.

**3.** Busca la línea cuya MAC coincida con la de la Pi. La primera columna es su IP.

**Método 4: directamente en la Pi (si tienes monitor y teclado)**

Conecta un monitor por HDMI y un teclado, inicia sesión y ejecuta:

```bash
hostname -I
```

La primera dirección que aparece es la IP de la Pi. Es el método más directo y no depende del router ni de mDNS.

**Comprobación y siguientes pasos**

- Desde tu computador, `ping 192.168.1.50` (con tu IP) debe responder.
- Anota la IP en la hoja de datos (0.5).
- En la Fase 3.3 crearás la reserva DHCP para que no cambie.
- Con la IP confirmada, continúa en 2.5 para entrar por SSH.

**Si no encuentras la Pi**

- Revisa que el cable Ethernet esté bien conectado en la Pi y en el router, y que los LEDs del puerto parpadeen.
- Espera 2 o 3 minutos tras encenderla: el primer arranque es lento.
- Desactiva la VPN del computador mientras buscas la IP local.
- Asegúrate de que el computador y la Pi están en la misma red; las redes de invitados suelen aislar los dispositivos.
- Si nada funciona, usa el método 4 (monitor y teclado).

**2.5 Conectarte por SSH**  
Desde el terminal de tu computador (en Windows 10/11 abre PowerShell o Windows Terminal; en Mac o Linux, el Terminal):  
```  
ssh TU_USUARIO@nube.local  
   
```  
Si `nube.local` no funciona, usa la IP: `ssh TU_USUARIO@192.168.1.50`. La primera vez te pregunta si confías en el servidor: escribe `yes`. Luego escribe tu contraseña (no se ve al teclear).  
**Comprobación de la Fase 2**  
- Ves un prompt como `TU_USUARIO@nube:~ $`.  
- `hostname -I` te muestra una IP de tu red.  
- `cat /etc/os-release` indica Debian.  
**FASE 3: Configuración básica del sistema**  
**3.1 Actualizar todo**  
```  
sudo apt update && sudo apt full-upgrade -y  
 sudo reboot  
   
```  
Espera un minuto y vuelve a entrar por SSH.  
**3.2 Zona horaria y datos básicos**  
```  
sudo timedatectl set-timezone America/Bogota  
 timedatectl  
 vcgencmd measure_temp  
 df -h /  
 free -h  
   
```  
Verás la hora correcta, la temperatura de la CPU, el espacio libre del disco y la RAM.  
**3.3 IP fija: reserva DHCP en el router**

La Pi necesita una IP que no cambie: el router reenvía los puertos a una IP concreta y las direcciones internas de los servicios la usan. La forma recomendada es una **reserva DHCP**: el router sigue entregando la IP por DHCP, pero siempre la misma a la MAC de la Pi. Así no configuras una IP fija dentro de la Pi y evitas conflictos si algún día cambias de red.

**1. Averigua la MAC de la Pi**

En la Pi, con el cable Ethernet conectado:

```bash
ip link show eth0
```

Busca la línea que empieza por `link/ether`. La MAC es el valor siguiente, por ejemplo:

```text
link/ether dc:a6:32:12:34:56 brd ff:ff:ff:ff:ff:ff
```

Copia solo `dc:a6:32:12:34:56` y anótala en la hoja de datos (0.5). Si `eth0` no existe, ejecuta `ip link` y usa el nombre de tu interfaz Ethernet (puede ser `end0`). Si usas Wi-Fi (no recomendado), la interfaz es `wlan0`.

**2. Elige la IP**

Usa una dirección de la misma red que el router. Si el router es `192.168.1.1`, una elección habitual es `192.168.1.50`. Debe cumplir:

- Estar dentro de la subred (en una red `/24` como la del ejemplo, los tres primeros números deben coincidir con los del router).
- No ser la IP del router ni la de otro equipo.
- Si el router lo permite, estar **fuera del rango DHCP** (el margen de direcciones que reparte automáticamente), para que no se la asigne a otro dispositivo. Si solo permite reservar dentro del rango, la reserva igualmente evita que se repita.
- No usar la dirección de red (`.0`) ni la de broadcast (`.255`) en una red `/24`, ni la del router.

**3. Crea la reserva en el router**

Entra al panel del router y busca una sección con alguno de estos nombres: «Reserva DHCP», «DHCP estático», «Address Reservation», «Asignación de IP» o «Clientes DHCP». El procedimiento cambia según la marca, pero suele pedir:

- **Dirección MAC**: la que copiaste en el paso 1.
- **IP**: la que elegiste, por ejemplo `192.168.1.50`.
- **Nombre o comentario**: `nube` (opcional, para reconocerla).
- **Estado**: activado.

Guarda y aplica los cambios. Algunos routers piden reiniciar; otros aplican la reserva cuando el dispositivo renueva la conexión.

**4. Renueva la IP y comprueba**

Reinicia la Pi:

```bash
sudo reboot
```

Cuando vuelva, entra por SSH y ejecuta:

```bash
hostname -I
ip addr show eth0
```

Debe aparecer la IP reservada. También puedes comprobarlo desde tu computador con `ping 192.168.1.50` y en la lista de clientes del router.

**5. Anota la IP y continúa**

Actualiza la hoja de datos (0.5) con la IP definitiva. A partir de ahora se usa en el reenvío de puertos, en Nginx Proxy Manager y en los archivos `docker-compose.yml`.

**Si algo no funciona**

- **La Pi sigue con otra IP:** comprueba que la MAC esté bien copiada, sin espacios ni caracteres de más. Borra la reserva, reinicia el router y la Pi, y vuelve a crearla.
- **La IP está ocupada por otro equipo:** elige otra dirección y actualiza la reserva.
- **Cambiaste de router o de red:** la reserva se queda en el router viejo; vuelve a crearla en el nuevo.
- **No encuentras la opción:** algunos routers de operador la tienen bloqueada. Como alternativa puedes configurar una IP fija dentro de la Pi, pero es menos flexible; si lo haces, no mantengas también una reserva DHCP para la misma dirección.

**No hagas esto:** no configures una IP fija en la Pi y una reserva DHCP a la vez. Usa solo una de las dos formas; la reserva en el router es la recomendada.

**3.4 Carpetas de trabajo**  
```  
sudo mkdir -p /srv/docker /srv/www  
 sudo chown -R $USER:$USER /srv  
   
```  
Todo nuestro trabajo vivirá en `/srv`. Si usas un segundo disco para datos, fórmatelo (`sudo mkfs.ext4 /dev/sdX1`, que borra todo), averigua su UUID con `lsblk -f`, crea el punto de montaje y añade a `/etc/fstab` una línea como `UUID=TU-UUID /srv ext4 defaults,noatime,nofail 0 2`, y prueba con `sudo mount -a`.  
**3.5 Entrar con llaves SSH (más seguro que contraseña)**  
En **tu computador** (no en la Pi):  
```  
ssh-keygen -t ed25519  
 ssh-copy-id TU_USUARIO@192.168.1.50  
   
```  
En Windows puedes usar Git Bash (trae `ssh-copy-id`) o pegar el contenido de tu archivo `id_ed25519.pub` en `~/.ssh/authorized_keys` de la Pi. Abre **otra** terminal y comprueba que entras sin contraseña. Solo entonces, en la Pi, desactiva la contraseña:  
```  
echo 'PasswordAuthentication no' | sudo tee /etc/ssh/sshd_config.d/00-solo-llaves.conf  
 sudo systemctl restart ssh  
   
```  
No cierres tu sesión actual hasta confirmar desde otra ventana que sigues entrando; si te equivocas, perderías el acceso.  
**3.6 Actualizaciones automáticas de seguridad**  
```  
sudo apt install unattended-upgrades -y  
 sudo dpkg-reconfigure -plow unattended-upgrades  
   
```  
Responde Sí. Esto instala parches de seguridad del sistema sin que tengas que acordarte.  
**Comprobación de la Fase 3**  
- `hostname -I` siempre te da `192.168.1.50` (aunque reinicies).  
- Entras por SSH con llave.  
- `sudo apt update` no da errores.  
- Existen `/srv/docker` y `/srv/www` y son tuyas (`ls -ld /srv/docker`).  
**FASE 4: Docker y Docker Compose**  
**4.1 Instalar**  
```  
curl -fsSL https://get.docker.com | sh  
 sudo usermod -aG docker $USER  
   
```  
Cierra la sesión SSH y vuelve a entrar para que el cambio de grupo se aplique.  
**4.2 Verificar**  
```  
docker --version  
 docker compose version  
 docker run --rm hello-world  
   
```  
Si ves el mensaje «Hello from Docker!», está listo.  
**4.3 Mini tutorial de Docker (lo que usarás todos los días)**  
Un **contenedor** es un programa ya empaquetado. Una **imagen** es la plantilla de la que se crea. **Docker Compose** lee un archivo `docker-compose.yml` y levanta todos los contenedores que describe. Cada servicio tendrá su carpeta con su `docker-compose.yml` y, junto a él, una carpeta con sus datos: así, copiando esa carpeta, copias todo.  
Comandos de Compose (se ejecutan dentro de la carpeta del servicio):  
```  
docker compose up -d        # crear e iniciar en segundo plano  
 docker compose ps           # ver estado  
 docker compose logs -f      # ver el registro en vivo (Ctrl+C para salir)  
 docker compose restart      # reiniciar  
 docker compose down         # detener y eliminar contenedores (los datos se conservan)  
 docker compose pull         # descargar versiones nuevas de las imágenes  
   
```  
Comandos generales:  
```  
docker ps                   # contenedores en ejecución  
 docker stats                # CPU y RAM de cada contenedor en vivo  
 docker exec -it NOMBRE sh   # abrir una terminal dentro de un contenedor  
 docker system df            # espacio que usa Docker  
 docker image prune -f       # borrar imágenes viejas sin uso  
   
```  
Ideas clave: `restart: unless-stopped` hace que los servicios arranquen solos tras un apagón; los datos persisten porque los guardamos en carpetas del host (por ejemplo `./data`), así borrar un contenedor no borra tus archivos.  
**4.4 Estructura de carpetas que vamos a crear**  
```  
/srv/docker/  
   npm/          proxy inverso (Fase 7)  
   nextcloud/    tu Drive (Fase 8)  
   immich/       tus fotos (Fase 9)  
   web/          contenedores de tus webs (Fase 10)  
   code-server/  IDE web de código abierto (Anexo E)  
 /srv/www/       archivos HTML de tus webs  
   
```  
**Comprobación de la Fase 4**  
- `docker run --rm hello-world` funciona sin `sudo`.  
- `docker compose version` muestra una versión.  
**FASE 5: Dominio (DuckDNS) y reenvío de puertos en el router**  
**5.1 Crear tu dominio gratuito**  
**1.** Entra a `duckdns.org` e inicia sesión con una cuenta (Google, GitHub, etc.).  
**2.** En el campo «sub domain» escribe el nombre que quieras (por ejemplo `minube`) y pulsa «add domain». Obtienes `minube.duckdns.org`.  
**3.** Copia tu **token** (aparece arriba en la página) y guárdalo en tu gestor de contraseñas.  
Desde ya, `cloud.minube.duckdns.org`, `fotos.minube.duckdns.org` y cualquier otro subdominio de tu nombre apuntan a la misma IP. No tienes que crear nada más.  
**5.2 Script que mantiene la IP actualizada**  
En la Pi:  
```  
mkdir -p ~/duckdns && cd ~/duckdns  
 nano duck.sh  
   
```  
Pega esta única línea (cambia `minube` por tu nombre, solo el nombre sin `.duckdns.org`, y `TU_TOKEN` por tu token):  
```  
echo url='https://www.duckdns.org/update?domains=minube&token=TU_TOKEN&ip=' | curl -k -o ~/duckdns/duck.log -K -  
   
```  
Guarda en nano con Ctrl+O, Enter, y sal con Ctrl+X. Luego:  
```  
chmod 700 duck.sh  
 ./duck.sh  
 cat duck.log  
   
```  
El archivo debe decir `OK`. Si dice `KO`, revisa el nombre y el token.  
**5.3 Ejecutarlo automáticamente cada 5 minutos**  
```  
crontab -e  
   
```  
Si te pregunta el editor, elige nano. Añade al final:  
```  
*/5 * * * * ~/duckdns/duck.sh >/dev/null 2>&1  
   
```  
Guarda y comprueba con `crontab -l`.  
**5.4 Verificar que el nombre apunta a tu IP**  
```  
curl ifconfig.me ; echo  
 getent hosts minube.duckdns.org  
 getent hosts cloud.minube.duckdns.org  
   
```  
La primera línea es tu IP pública; las otras dos deben mostrar **esa misma IP**.  
**5.5 Reenvío de puertos en el router**  
Entra al panel del router y busca «Reenvío de puertos», «Port Forwarding», «Virtual Server» o «NAT» (el nombre depende de la marca). Crea estas reglas, todas hacia la IP de la Pi (`192.168.1.50`):  
- **HTTP**: puerto externo 80, puerto interno 80, protocolo TCP.  
- **HTTPS**: puerto externo 443, puerto interno 443, protocolo TCP.  
- **WireGuard**: puerto externo 51820, puerto interno 51820, protocolo **UDP**.  
- **Nextcloud Talk (opcional)**: puerto 3478, protocolos TCP y UDP.  
Buenas prácticas: no uses la función «DMZ» (expone todo el equipo), no abras el 22 ni el 81, y guarda/aplica los cambios (algunos routers reinician).  
Nota sobre el «hairpin NAT»: algunos routers no permiten que, estando dentro de casa, abras `https://cloud.minube.duckdns.org` (el router no «da la vuelta»). Si te pasa, desde casa usa la IP local, o activa la opción «NAT loopback / NAT reflection» si tu router la tiene.  
**Comprobación de la Fase 5**  
- `cat ~/duckdns/duck.log` dice `OK`.  
- `getent hosts cloud.minube.duckdns.org` devuelve tu IP pública.  
- Las reglas de reenvío existen y apuntan a la IP correcta.  
- La prueba real de los puertos se hace en la Fase 7, cuando haya algo escuchando.  
**FASE 6: VPN con PiVPN (WireGuard)**  
**6.1 Para qué sirve**  
La VPN te permite, desde cualquier lugar, entrar a tu red de casa como si estuvieras allí: administrar la Pi por SSH, abrir el panel del proxy (puerto 81), o usar tus servicios en una red Wi-Fi pública con el tráfico cifrado. **PiVPN** es un instalador guiado que configura WireGuard (rápido y liviano) en pocos minutos.  
**6.2 Instalar**  
```  
curl -L https://install.pivpn.io | bash  
   
```  
El instalador muestra pantallas azules. Responde así:  
- **Reserva DHCP**: Sí (ya la hicimos en la Fase 3).  
- **Usuario local**: el tuyo (`TU_USUARIO`).  
- **VPN a instalar**: **WireGuard**.  
- **Puerto**: `51820` (el predeterminado).  
- **Servidor DNS para los clientes**: el que prefieras (Cloudflare o Quad9 son buenas opciones).  
- **IP pública o entrada DNS**: elige **DNS Entry** y escribe `minube.duckdns.org` (así la VPN sigue funcionando cuando tu IP cambie).  
- **Actualizaciones automáticas de seguridad**: Sí.  
- **Reiniciar al final**: Sí.  
Las pantallas pueden variar un poco entre versiones; si tu versión de Raspberry Pi OS es muy reciente, confirma en `pivpn.io` que el instalador la soporta.  
**6.3 Verificar que quedó funcionando**  
```  
sudo systemctl status wg-quick@wg0  
 sudo wg show  
 pivpn -d  
   
```  
El servicio debe aparecer como `active`. `pivpn -d` ejecuta un diagnóstico completo.  
**6.4 Crear el cliente del celular**  
```  
pivpn add  
   
```  
Escribe un nombre sencillo, por ejemplo `celular`. Luego muestra el código QR:  
```  
pivpn -qr  
   
```  
En el celular instala la app **WireGuard** (Play Store o App Store), pulsa el botón «+», elige «Escanear código QR», ponle un nombre al túnel y actívalo.  
**6.5 Crear el cliente de tu computador**  
```  
pivpn add  
   
```  
Nombre: `portatil`. PiVPN genera el archivo `~/configs/portatil.conf`. Cópialo a tu computador (comando ejecutado **en tu computador**):  
```  
scp TU_USUARIO@192.168.1.50:~/configs/portatil.conf .  
   
```  
Instala WireGuard en tu computador (wireguard.com/install), abre la app, elige «Importar túnel(es) desde archivo» y selecciona `portatil.conf`. Después borra el archivo copiado de lugares inseguros: contiene tu clave privada.  
**6.6 Probar desde fuera de casa**  
**1.** En el celular, **apaga el Wi-Fi** (usa datos móviles).  
**2.** Activa el túnel en la app WireGuard.  
**3.** En la Pi ejecuta `pivpn -c`: debe listar el cliente conectado con un «handshake» reciente.  
**4.** Cuando tengas el proxy (Fase 7), desde el celular con la VPN activa abre `http://192.168.1.50:81`: si ves el panel, la VPN llega a tu red.  
Si nunca aparece el handshake: revisa que el puerto UDP 51820 esté reenviado, que `minube.duckdns.org` resuelva a tu IP pública y que no tengas CGNAT (Fase 0).  
**6.7 Túnel completo o solo tu red de casa**  
Por defecto, mientras la VPN está activa **todo** el tráfico del celular pasa por tu casa (usa tu velocidad de subida del hogar). Si solo quieres llegar a tus servicios y navegar normal por tu operador, edita el túnel en la app WireGuard y cambia `AllowedIPs` a solo tus redes:  
```  
AllowedIPs = 192.168.1.0/24, 10.X.Y.0/24  
   
```  
La red de la VPN (`10.X.Y.0`) la ves con `grep Address /etc/wireguard/wg0.conf` en la Pi (es la dirección con su máscara, cambia el último número a `0`). También puedes quitar la línea `DNS =` del túnel si solo usas la VPN para llegar a casa.  
**6.8 Tutorial de uso diario de PiVPN**  
```  
pivpn add        # crear un cliente nuevo (uno por dispositivo)  
 pivpn -qr        # mostrar el QR de un cliente  
 pivpn list       # listar todos los clientes  
 pivpn -c         # ver quién está conectado ahora  
 pivpn off        # desactivar un cliente temporalmente  
 pivpn on         # reactivarlo  
 pivpn remove     # borrar un cliente (por ejemplo, celular perdido)  
 pivpn -bk        # copia de seguridad de la configuración de la VPN  
 pivpn -d         # diagnóstico si algo falla  
 pivpn -up        # actualizar PiVPN  
   
```  
Buenas prácticas: crea **un cliente por dispositivo**; si pierdes un dispositivo, elimina su cliente con `pivpn remove` el mismo día; y recuerda que la VPN solo te protege mientras esté activada.  
**Comprobación de la Fase 6**  
- `sudo systemctl status wg-quick@wg0` muestra `active`.  
- Con datos móviles y el túnel activo, `pivpn -c` muestra tu celular conectado.  
- Tienes al menos dos clientes (celular y computador) creados.  
**FASE 7: Proxy inverso con HTTPS (Nginx Proxy Manager)**  
**7.1 Qué hace y por qué lo usamos**  
Solo hay un puerto 443 en tu casa, pero tendrás varios servicios. El proxy inverso recibe todas las visitas y mira a qué nombre vienen: `cloud...` va a Nextcloud, `fotos...` a Immich, `blog...` a tu web. Además pide y renueva solo los certificados SSL gratuitos de Let's Encrypt, y es lo que pone el candado de HTTPS. **Nginx Proxy Manager (NPM)** hace todo esto desde una interfaz web, sin editar archivos de configuración.  
**7.2 Instalar**  
```  
mkdir -p /srv/docker/npm && cd /srv/docker/npm  
 nano docker-compose.yml  
   
```  
Pega:  
```  
services:  
   npm:  
     image: jc21/nginx-proxy-manager:latest  
     container_name: npm  
     restart: unless-stopped  
     ports:  
       - 80:80  
       - 443:443  
       - 81:81  
     volumes:  
       - ./data:/data  
       - ./letsencrypt:/etc/letsencrypt  
   
```  
Iniciar y revisar:  
```  
docker compose up -d  
 docker compose ps  
   
```  
**7.3 Primer acceso al panel**  
Desde un equipo de tu red de casa (o con la VPN activada) abre `http://192.168.1.50:81`.  
- En versiones antiguas las credenciales iniciales son `admin@example.com` y `changeme`, y el sistema te obliga a cambiarlas.  
- En versiones recientes te pide crear el usuario administrador la primera vez.  
Usa tu correo real (Let's Encrypt lo usa para avisos) y una contraseña única y larga. **Nunca reenvíes el puerto 81** en el router: el panel solo se abre desde casa o por VPN.  
**7.4 Recorrido por el panel**  
- **Dashboard**: resumen de hosts y certificados.  
- **Hosts → Proxy Hosts**: aquí vive todo; cada fila es un nombre que redirige a un servicio.  
- **Hosts → Redirection Hosts**: redirige un nombre a otro (por ejemplo, `www` al dominio principal).  
- **Hosts → Streams**: reenvía puertos TCP/UDP crudos (rara vez necesario).  
- **Hosts → 404 Hosts**: página de «no existe» para nombres sin servicio.  
- **Access Lists**: listas de acceso (usuario y contraseña o restricción por IP) que puedes poner delante de un host.  
- **SSL Certificates**: certificados creados, sus fechas y renovaciones.  
- **Users, Audit Log y Settings**: usuarios del panel, historial de cambios y ajustes.  
**7.5 Crear un Proxy Host (receta que repetirás en las Fases 8, 9, 10 y en el Anexo E)**  
**1.** Ve a **Hosts → Proxy Hosts → Add Proxy Host**.  
**2.** Pestaña **Details**:  
- **Domain Names**: el nombre completo, por ejemplo `cloud.minube.duckdns.org`.  
- **Scheme**: `http`.  
- **Forward Hostname / IP**: `192.168.1.50`.  
- **Forward Port**: el puerto del servicio (Nextcloud 8080, Immich 2283, webs 8081 en adelante).  
- Activa **Block Common Exploits** y **Websockets Support**. Deja **Cache Assets** apagado.  
**3.** Pestaña **SSL**:  
- **SSL Certificate**: «Request a new SSL Certificate».  
- Activa **Force SSL** y **HTTP/2 Support**.  
- Escribe tu correo y acepta los términos de Let's Encrypt.  
- Activa **HSTS** solo cuando ya hayas comprobado que el sitio abre bien por HTTPS.  
**4.** Pulsa **Save**. NPM pide el certificado (tarda unos segundos) y deja el sitio publicado.  
Requisitos para que el certificado se emita: el nombre debe resolver a tu IP pública, el puerto 80 debe llegar a la Pi y el servicio de destino debe estar funcionando.  
**7.6 Prueba de punta a punta (antes de instalar nada más)**  
Vamos a verificar DNS, puertos y certificados con un servicio de juguete. En la Pi:  
```  
docker run -d --name whoami --restart unless-stopped -p 9000:80 traefik/whoami  
   
```  
En NPM crea un Proxy Host con nombre `test.minube.duckdns.org`, destino `192.168.1.50` puerto `9000`, con certificado SSL y Force SSL (receta 7.5). Luego, **desde tu celular con datos móviles y la VPN apagada**, abre `https://test.minube.duckdns.org`. Debes ver una página de texto con datos de la petición y el candado de HTTPS.  
Si funciona, tu dominio, el reenvío de puertos 80/443 y los certificados están bien. Límpialo:  
```  
docker rm -f whoami  
   
```  
Y borra el Proxy Host de prueba en NPM (menú de tres puntos, Delete).  
**7.7 Access Lists (opcional pero útil)**  
En **Access Lists → Add Access List** crea una lista con usuario y contraseña (o con un rango de IP permitido). Después, en un Proxy Host, pestaña Details, elige esa lista en «Access List». Sirve para proteger herramientas que no tienen login propio.  
**7.8 Certificado comodín (opcional)**  
Si prefieres un solo certificado `*.minube.duckdns.org` para todos tus subdominios, en **SSL Certificates → Add SSL Certificate** elige Let's Encrypt, escribe `minube.duckdns.org` y `*.minube.duckdns.org`, activa «Use a DNS Challenge», elige el proveedor **DuckDNS** y pega tu token. Es útil si tu operador bloquea el puerto 80 o si no quieres emitir un certificado por cada subdominio.  
**Comprobación de la Fase 7**  
- Entras al panel en `http://192.168.1.50:81` desde casa o por VPN.  
- El Proxy Host de prueba abrió con candado HTTPS desde datos móviles.  
- Eliminaste el contenedor `whoami` y su host de prueba.  
- El puerto 81 **no** está reenviado en el router.  
**FASE 8: Nextcloud (tu Google Drive)**  
**8.1 Qué es**  
Nextcloud es tu nube privada: guarda y sincroniza archivos entre computador y celular, los comparte con enlaces, y además ofrece calendario, contactos, notas, tareas y chat. Aquí lo usaremos como reemplazo de Google Drive. Para fotos usaremos Immich (Fase 9), que es mucho mejor en eso.  
La instalación lleva cuatro piezas: la aplicación (`nextcloud:apache`), una base de datos (MariaDB), una caché (Redis) y el proxy que ya instalaste.  
**8.2 Preparar carpeta y contraseñas**  
```  
mkdir -p /srv/docker/nextcloud && cd /srv/docker/nextcloud  
 openssl rand -hex 24  
 openssl rand -hex 24  
 openssl rand -hex 24  
 openssl rand -hex 24  
   
```  
El comando `openssl` lo ejecutaste cuatro veces: obtienes cuatro contraseñas distintas (usamos formato hexadecimal para evitar caracteres raros). Ahora crea el archivo de variables:  
```  
nano .env  
   
 DB_ROOT_PASSWORD=PEGA_LA_PRIMERA  
 DB_PASSWORD=PEGA_LA_SEGUNDA  
 REDIS_PASSWORD=PEGA_LA_TERCERA  
 NC_ADMIN_USER=elige_un_nombre_de_admin  
 NC_ADMIN_PASSWORD=PEGA_LA_CUARTA  
 NC_DOMAIN=cloud.minube.duckdns.org  
   
```  
No uses `admin` como usuario administrador; elige un nombre menos obvio. Guarda estas contraseñas en tu gestor.  
**8.3 El archivo docker-compose.yml**  
```  
nano docker-compose.yml  
   
 services:  
   db:  
     image: mariadb:11  
     container_name: nextcloud-db  
     restart: unless-stopped  
     command: --transaction-isolation=READ-COMMITTED --log-bin=binlog --binlog-format=ROW  
     volumes:  
       - ./db:/var/lib/mysql  
     environment:  
       - MARIADB_ROOT_PASSWORD=${DB_ROOT_PASSWORD}  
       - MARIADB_DATABASE=nextcloud  
       - MARIADB_USER=nextcloud  
       - MARIADB_PASSWORD=${DB_PASSWORD}  
   
   redis:  
     image: redis:alpine  
     container_name: nextcloud-redis  
     restart: unless-stopped  
     command: redis-server --requirepass ${REDIS_PASSWORD}  
   
   app:  
     image: nextcloud:apache  
     container_name: nextcloud-app  
     restart: unless-stopped  
     depends_on:  
       - db  
       - redis  
     ports:  
       - 8080:80  
     volumes:  
       - ./html:/var/www/html  
     environment:  
       - MYSQL_HOST=db  
       - MYSQL_DATABASE=nextcloud  
       - MYSQL_USER=nextcloud  
       - MYSQL_PASSWORD=${DB_PASSWORD}  
       - REDIS_HOST=redis  
       - REDIS_HOST_PASSWORD=${REDIS_PASSWORD}  
       - NEXTCLOUD_ADMIN_USER=${NC_ADMIN_USER}  
       - NEXTCLOUD_ADMIN_PASSWORD=${NC_ADMIN_PASSWORD}  
       - NEXTCLOUD_TRUSTED_DOMAINS=${NC_DOMAIN} 192.168.1.50  
       - TRUSTED_PROXIES=172.16.0.0/12 192.168.1.50  
       - OVERWRITEPROTOCOL=https  
       - OVERWRITEHOST=${NC_DOMAIN}  
       - OVERWRITECLIURL=https://${NC_DOMAIN}  
       - PHP_MEMORY_LIMIT=1024M  
       - PHP_UPLOAD_LIMIT=10G  
   
```  
Qué hace cada parte: el puerto `8080` es por donde el proxy llega a Nextcloud; `./html` guarda la aplicación **y tus archivos** (carpeta `data` dentro); `./db` guarda la base de datos; las variables `TRUSTED_PROXIES` y `OVERWRITE*` le dicen a Nextcloud que está detrás de un proxy con HTTPS. Cambia `192.168.1.50` si tu IP es otra.  
**8.4 Iniciar**  
```  
docker compose up -d  
 docker compose logs -f app  
   
```  
La primera vez tarda varios minutos en una Pi (crea la base de datos y los archivos). Cuando el registro deje de moverse y veas que Apache arrancó, pulsa Ctrl+C. Comprueba con `docker compose ps`: los tres contenedores deben estar `running`.  
**8.5 Publicarlo con el proxy**  
En Nginx Proxy Manager (`http://192.168.1.50:81`) crea el Proxy Host con la receta de la sección 7.5:  
- **Domain Names**: `cloud.minube.duckdns.org`.  
- **Scheme** `http`, **Forward Hostname / IP** `192.168.1.50`, **Forward Port** `8080`.  
- Activa **Block Common Exploits** y **Websockets Support**.  
- Pestaña **SSL**: certificado nuevo, **Force SSL**, **HTTP/2**, **HSTS**.  
- Pestaña **Advanced**, en «Custom Nginx Configuration», pega esto (permite subir archivos grandes y arregla la sincronización de calendario y contactos):  
```  
client_max_body_size 10G;  
 client_body_buffer_size 512k;  
 proxy_request_buffering off;  
 proxy_read_timeout 3600s;  
 proxy_send_timeout 3600s;  
 location = /.well-known/carddav { return 301 $scheme://$host/remote.php/dav; }  
 location = /.well-known/caldav { return 301 $scheme://$host/remote.php/dav; }  
   
```  
Guarda y abre `https://cloud.minube.duckdns.org`. Debes ver la pantalla de inicio de sesión de Nextcloud con candado. Entra con el usuario y la contraseña de tu archivo `.env`.  
**8.6 Ajustes obligatorios después de instalar**  
Ejecuta en la Pi:  
```  
docker exec -u www-data nextcloud-app php occ background:cron  
 docker exec -u www-data nextcloud-app php occ config:system:set default_phone_region --value=CO  
 docker exec -u www-data nextcloud-app php occ config:system:set maintenance_window_start --type=integer --value=3  
 docker exec -u www-data nextcloud-app php occ maintenance:repair --include-expensive  
   
```  
Y programa las tareas de fondo de Nextcloud en el cron de tu usuario:  
```  
crontab -e  
   
```  
Añade al final:  
```  
*/5 * * * * docker exec -u www-data nextcloud-app php -f /var/www/html/cron.php  
   
```  
En la web, abre **Configuración de administración → Resumen (Overview)**. Ahí Nextcloud lista avisos de seguridad y rendimiento; tras estos ajustes deberían quedar pocos o ninguno.  
**8.7 Seguridad de la cuenta**  
**1.** Crea un usuario normal para tu día a día: **Usuarios → Nuevo usuario**. Reserva la cuenta de administrador para administrar.  
**2.** Activa la verificación en dos pasos: en el menú de tu avatar entra a **Aplicaciones**, busca «Two-Factor TOTP Provider» y actívala. Luego ve a **Configuración personal → Seguridad**, activa «TOTP», escanea el QR con una app (Aegis, Google Authenticator, Authy) y **guarda los códigos de respaldo**.  
**3.** Repite la verificación en dos pasos para cada usuario.  
**4.** Nextcloud trae protección contra ataques de fuerza bruta incorporada; no la desactives.  
**8.8 Tutorial de uso de Nextcloud**  
**Recorrido por la interfaz.** Arriba tienes el menú de aplicaciones: **Archivos** (tu Drive), **Actividad** (historial), y las aplicaciones que instales (Calendario, Contactos, Notas...). Arriba a la derecha está tu avatar con **Configuración personal** (sesiones, seguridad, notificaciones) y, si eres administrador, **Configuración de administración**.  
**Subir y organizar archivos.**  
- Arrastra archivos al navegador, o pulsa el botón «+» y elige «Subir archivos» o «Nueva carpeta».  
- Haz clic en los tres puntos de un archivo para renombrar, mover, copiar, descargar o marcar como favorito.  
- Puedes etiquetar archivos y comentarlos desde la barra lateral de detalles.  
- **Versiones**: en la barra lateral, pestaña Versiones, puedes restaurar una versión anterior de un archivo.  
- **Archivos eliminados**: en la parte inferior izquierda, entra a «Archivos eliminados» para recuperar lo borrado.  
**Compartir.**  
- Con una persona de tu Nextcloud: icono de compartir, escribe su nombre, y elige permisos (solo lectura, editar, volver a compartir).  
- Con cualquiera mediante un **enlace público**: «Compartir enlace», y en los ajustes del enlace pon **contraseña** y **fecha de expiración**.  
- Con «Solicitud de archivos» (si está disponible) puedes recibir archivos de otras personas sin que vean tus carpetas.  
**Cliente de escritorio (sincronizar carpetas).**  
**1.** Descarga el cliente desde `nextcloud.com/install`.  
**2.** Al abrirlo, escribe la dirección `https://cloud.minube.duckdns.org` e inicia sesión (el navegador te pide autorizar).  
**3.** Elige la carpeta local de sincronización y qué carpetas del servidor quieres bajar («sincronización selectiva»).  
**4.** En Windows puedes usar archivos virtuales: ves todo pero solo se descarga lo que abres.  
**App móvil (Android/iOS).** Instala «Nextcloud», agrega la cuenta con la misma dirección. Úsala para ver, subir y compartir documentos. Para las fotos usaremos Immich, así que no actives la subida automática de fotos aquí.  
**Migrar desde Google Drive.**  
**1.** En `takeout.google.com` selecciona solo «Drive» y descarga el paquete.  
**2.** Descomprímelo en tu computador.  
**3.** Copia el contenido a la carpeta sincronizada del cliente de escritorio de Nextcloud (o súbelo por el navegador).  
**4.** Si tienes muchísimos datos, es más rápido copiarlos al directorio de datos del servidor y luego ejecutar `docker exec -u www-data nextcloud-app php occ files:scan --all` para que Nextcloud los reconozca.  
**Calendario y contactos (reemplazan a Google Calendar y Contactos).**  
**1.** En **Aplicaciones**, instala **Calendar** y **Contacts**.  
**2.** Android: instala **DAVx5**, agrega cuenta con la URL `https://cloud.minube.duckdns.org` y tu usuario; sincroniza calendarios y contactos con las apps nativas.  
**3.** iPhone/iPad: Ajustes, Calendario (o Contactos), Cuentas, Agregar cuenta, Otra, «Agregar cuenta CalDAV» (o CardDAV), servidor `cloud.minube.duckdns.org`, tu usuario y contraseña de aplicación.  
**4.** Usa **contraseñas de aplicación** (Configuración personal → Seguridad → Dispositivos y sesiones → «Crear nueva contraseña de aplicación») para cada dispositivo; así no pones tu contraseña real ni se rompe la sincronización cuando activas el 2FA.  
**Otras aplicaciones útiles y livianas:** Notas, Tareas, Deck (tableros tipo Trello), Marcadores, Forms. Evita en una Raspberry las aplicaciones pesadas de inteligencia artificial y reconocimiento de imágenes (Recognize, Memories con reconocimiento facial): consumen mucha CPU y RAM.  
**Edición de documentos en el navegador.** Collabora u OnlyOffice funcionan con contenedores extra, son pesados y no los recomiendo en una Pi. Alternativa práctica: sincroniza con el cliente de escritorio y edita con LibreOffice o Word en tu computador.  
**Usuarios, grupos y cuotas.** En el menú de Usuarios creas cuentas, grupos, y fijas una **cuota** de almacenamiento por usuario.  
**Comandos útiles de administración (**`occ`**).** Todos se ejecutan así: `docker exec -u www-data nextcloud-app php occ COMANDO`.  
- `user:list`: ver usuarios.  
- `user:resetpassword NOMBRE`: restablecer una contraseña.  
- `files:scan --all`: reindexar archivos tras copiarlos manualmente.  
- `maintenance:mode --on` y `--off`: activar o desactivar el modo mantenimiento.  
- `app:list`: aplicaciones instaladas.  
- `status`: versión y estado.  
**8.9 Nextcloud Talk y el puerto 3478 (opcional)**  
**Talk** es el chat y videollamadas de Nextcloud. Instálala desde **Aplicaciones**. Chat y llamadas 1 a 1 suelen funcionar sin nada más. Para llamadas grupales fiables detrás de un router necesitas un servidor TURN (**coturn**), que es el que usa los puertos 3478 que reenviaste. Es la parte más avanzada de la guía; sáltala si no la necesitas.  
```  
mkdir -p /srv/docker/coturn && cd /srv/docker/coturn  
 openssl rand -hex 24  
 nano docker-compose.yml  
   
 services:  
   coturn:  
     image: coturn/coturn:latest  
     container_name: coturn  
     restart: unless-stopped  
     network_mode: host  
     command:  
       - -n  
       - --log-file=stdout  
       - --listening-port=3478  
       - --realm=minube.duckdns.org  
       - --fingerprint  
       - --use-auth-secret  
       - --static-auth-secret=PEGA_EL_SECRETO  
       - --no-cli  
       - --min-port=49160  
       - --max-port=49200  
       - --external-ip=TU_IP_PUBLICA/192.168.1.50  
   
```  
Inícialo con `docker compose up -d`. Tres detalles importantes:  
- Además del 3478 TCP y UDP, debes reenviar en el router el rango **UDP 49160 a 49200** hacia la Pi.  
- `--external-ip` debe tener tu IP pública actual (la de `curl ifconfig.me`); si tu IP cambia, hay que actualizarla y reiniciar el contenedor.  
- En Nextcloud, **Configuración de administración → Talk**: en «Servidores STUN» pon `minube.duckdns.org:3478`; en «Servidores TURN» agrega `minube.duckdns.org:3478`, el secreto que pusiste, y protocolo UDP y TCP.  
**Comprobación de la Fase 8**  
- `https://cloud.minube.duckdns.org` abre con candado desde datos móviles.  
- Puedes subir un archivo y descargarlo desde otro dispositivo.  
- El cliente de escritorio sincroniza una carpeta.  
- El 2FA está activo y guardaste los códigos de respaldo.  
- Configuración de administración → Resumen no muestra errores en rojo.  
**FASE 9: Immich (tus fotos y videos)**  
**9.1 Qué es y qué esperar**  
Immich es el reemplazo más cercano a Google Fotos: copia automática desde el celular, línea de tiempo, mapa, álbumes, búsqueda por texto («perro en la playa»), reconocimiento de caras, recuerdos y álbumes compartidos.  
Tres cosas que debes saber antes de instalarlo:  
- Se desarrolla muy rápido. Antes de cada actualización lee las notas de la versión en su página de GitHub (`github.com/immich-app/immich/releases`) por si hay cambios que exijan acciones manuales.  
- Las funciones de inteligencia artificial (búsqueda inteligente y caras) son lo que más CPU y RAM consume. En una Pi funcionan, pero procesar miles de fotos puede tardar horas o días. Es normal.  
- Necesitas **4 GB de RAM como mínimo**, y 8 GB es lo cómodo si convive con Nextcloud.  
**9.2 Descargar los archivos oficiales**  
Immich publica su `docker-compose.yml` y su archivo de variables en cada versión. Descárgalos así:  
```  
mkdir -p /srv/docker/immich && cd /srv/docker/immich  
 wget -O docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml  
 wget -O .env https://github.com/immich-app/immich/releases/latest/download/example.env  
   
```  
**9.3 Editar las variables**  
```  
openssl rand -hex 16  
 nano .env  
   
```  
Copia la contraseña que generó el primer comando y deja estas líneas así (el resto de las líneas del archivo déjalas como vienen):  
```  
UPLOAD_LOCATION=./library  
 DB_DATA_LOCATION=./postgres  
 TZ=America/Bogota  
 DB_PASSWORD=PEGA_LA_CONTRASEÑA_HEX  
   
```  
Notas:  
- `UPLOAD_LOCATION` es donde se guardan tus fotos y videos originales: `/srv/docker/immich/library`. Aquí crecerá mucho el uso de disco.  
- `DB_DATA_LOCATION` es la base de datos y **debe estar en un disco local** (nunca en una carpeta de red).  
- La contraseña de la base de datos solo debe tener letras y números (por eso usamos hexadecimal).  
- Deja `IMMICH_VERSION` como viene en el archivo (normalmente una versión mayor fija como `v2`): así recibes mejoras menores sin saltar de versión mayor por accidente.  
**9.4 Iniciar**  
```  
docker compose up -d  
 docker compose ps  
 docker compose logs -f  
   
```  
La primera vez descarga varios gigabytes de imágenes, así que puede tardar. Cuando el servidor termine de arrancar (sale algo como «Immich Server is listening»), pulsa Ctrl+C. Deben estar en ejecución cuatro contenedores: el servidor, el de aprendizaje automático, la base de datos y la caché.  
**9.5 Publicarlo con el proxy**  
En Nginx Proxy Manager crea un Proxy Host (receta 7.5):  
- **Domain Names**: `fotos.minube.duckdns.org`.  
- **Scheme** `http`, **Forward Hostname / IP** `192.168.1.50`, **Forward Port** `2283`.  
- Activa **Websockets Support** (Immich lo necesita) y **Block Common Exploits**.  
- Pestaña **SSL**: certificado nuevo, **Force SSL**, **HTTP/2**, **HSTS**.  
- Pestaña **Advanced**:  
```  
client_max_body_size 50000M;  
 proxy_request_buffering off;  
 proxy_read_timeout 600s;  
 proxy_send_timeout 600s;  
 send_timeout 600s;  
   
```  
Abre `https://fotos.minube.duckdns.org`.  
**9.6 Primer ingreso**  
**1.** Pulsa «Comenzar» (Getting Started).  
**2.** Crea la cuenta de administrador (el primer usuario que se registra es el administrador). Usa una contraseña larga y única.  
**3.** Sigue el asistente inicial: tema, idioma, privacidad y plantilla de almacenamiento (puedes dejar los valores por defecto).  
**4.** Crea después, en **Administración → Usuarios**, una cuenta normal por cada persona que usará Immich, para no usar el administrador en el día a día.  
**9.7 App del celular y copia de seguridad automática**  
**1.** Instala **Immich** (Play Store o App Store).  
**2.** En «Server URL» escribe `https://fotos.minube.duckdns.org` e inicia sesión.  
**3.** Pulsa el icono de nube (Copia de seguridad) y elige qué álbumes del teléfono subir: normalmente «Recientes» o «Cámara».  
**4.** Activa la copia de seguridad en primer plano y en segundo plano.  
**5. Android**: en los ajustes del sistema quita la optimización de batería para Immich, o la subida en segundo plano se detendrá.  
**6. iPhone**: activa «Actualización en segundo plano» para Immich; iOS limita lo que puede hacer en segundo plano, así que abre la app de vez en cuando para terminar subidas grandes.  
**7.** La primera subida de toda tu galería puede tardar mucho; déjala conectada al cargador y al Wi-Fi.  
**9.8 Migrar desde Google Fotos**  
**1.** En `takeout.google.com` elige solo «Google Fotos» y descarga los archivos ZIP (pueden ser varios).  
**2.** En Immich: **Configuración de la cuenta → Claves API → Nueva clave**, y copia la clave.  
**3.** En **tu computador** (no en la Pi) instala la herramienta de código abierto **immich-go** (`github.com/simulot/immich-go`), que une cada foto con su archivo de metadatos del Takeout y conserva fechas, lugares y álbumes.  
**4.** Ejecuta algo como esto (la sintaxis cambia entre versiones, confirma en su README):  
```  
immich-go upload from-google-photos --server=https://fotos.minube.duckdns.org --api-key=TU_CLAVE takeout-*.zip  
   
```  
Si no usas immich-go, puedes arrastrar las carpetas directamente a la web de Immich, pero perderás parte de las fechas y los álbumes.  
**9.9 Tutorial de uso de Immich**  
**Recorrido por la interfaz.**  
- **Fotos**: la línea de tiempo con todo en orden cronológico. Desliza la barra lateral para saltar a un año o mes.  
- **Explorar**: personas, lugares y objetos detectados, y categorías como «Recientemente añadidas».  
- **Mapa**: tus fotos con ubicación sobre un mapa.  
- **Álbumes**: tus álbumes propios y los compartidos contigo.  
- **Compartir**: álbumes, enlaces y compartir con tu pareja.  
- **Favoritos, Archivados, Papelera**: favoritos; fotos que quieres ocultar de la línea de tiempo sin borrarlas; y lo eliminado (se conserva 30 días antes de borrarse definitivamente).  
**Álbumes y compartir.**  
**1.** Selecciona fotos manteniendo pulsada una (celular) o con la casilla (web).  
**2.** Elige «Añadir a álbum» y crea uno nuevo.  
**3.** En el álbum, pulsa Compartir. Puedes invitar a un usuario de tu Immich (como lector o editor) o crear un **enlace público**, con opciones de contraseña, fecha de expiración, permitir descarga y permitir subidas.  
**Búsqueda.** Pulsa la lupa y escribe lo que buscas en lenguaje natural («cumpleaños», «montaña», «recibo»). Puedes filtrar por persona, lugar, fecha, tipo de archivo y cámara.  
**Personas.** En Explorar, entra a «Personas». Immich agrupa caras parecidas; ponles nombre, combina grupos duplicados de la misma persona y oculta los que no te interesan. Esto solo aparece cuando termina el procesamiento de caras.  
**Compartir con tu pareja o familia.** En **Configuración de la cuenta → Compartir con pareja** puedes ver mutuamente las fotos de la otra persona dentro de tu línea de tiempo, sin copiarlas.  
**Panel de administración (icono de administración arriba a la derecha).**  
- **Usuarios**: crear, editar y eliminar cuentas, y fijar cuotas de espacio.  
- **Tareas (Jobs)**: colas de trabajo (miniaturas, metadatos, búsqueda inteligente, caras, transcodificación de video). Aquí ves si falta procesar algo y puedes lanzar tareas manualmente.  
- **Configuración**: transcodificación de video, aprendizaje automático, concurrencia de tareas, plantilla de almacenamiento, copias de la base de datos, autenticación, mapa y notificaciones.  
- **Bibliotecas externas**: te permiten que Immich lea una carpeta que ya tengas en la Pi sin copiarla.  
**Ajustes recomendados para una Raspberry.**  
**1.** En **Administración → Configuración → Ajustes de tareas** baja la concurrencia a 1 en las tareas más pesadas (búsqueda inteligente, detección de caras).  
**2.** Para la importación grande inicial, puedes desactivar temporalmente la búsqueda inteligente y las caras (Configuración → Aprendizaje automático), dejar que se suban todas las fotos, y activarlas después para que se procesen sin competir con la subida.  
**3.** Revisa la temperatura con `vcgencmd measure_temp` mientras procesa: si pasa de 80 C, mejora la refrigeración.  
**4.** La transcodificación de video también consume CPU; si tu celular ya guarda videos en un formato compatible, déjala solo para los que lo necesiten.  
**Seguridad.** Immich no es un sitio para dejar con contraseña débil. Al momento de escribir esta guía no incluía verificación en dos pasos propia (revisa si tu versión ya la ofrece; también admite inicio de sesión con OAuth a través de un proveedor de identidad). Si quieres máxima protección, **no publiques Immich en internet**: borra el Proxy Host de `fotos`, y entra solo con la VPN activada a `http://192.168.1.50:2283` (el celular se conecta igual desde la app, con la VPN encendida).  
**Copias de seguridad propias de Immich.** Por defecto Immich guarda copias diarias de su base de datos dentro de `library/backups`. Verifica en **Administración → Configuración** que la copia esté activa. En la Fase 11 copiaremos toda la carpeta `library` a un disco externo.  
**Comprobación de la Fase 9**  
- `https://fotos.minube.duckdns.org` abre con candado.  
- La app del celular inició sesión y subió una foto de prueba.  
- Ves esa foto en la web.  
- Las tareas de **Administración → Tareas** avanzan sin errores.  
- La temperatura de la Pi se mantiene por debajo de 75 C mientras procesa.  
**FASE 10: Tus propias páginas web**  
**10.1 Cómo funciona**  
Cada sitio web que publiques tiene tres piezas:  
**1. Una carpeta** con sus archivos (`/srv/www/nombre`).  
**2. Un contenedor Nginx** muy liviano que sirve esa carpeta en un puerto interno (8081, 8082, 8083...).  
**3. Un Proxy Host** en Nginx Proxy Manager que asocia un nombre (`blog.minube.duckdns.org`) a ese puerto y le pone HTTPS.  
Así puedes alojar tantos sitios como quieras, todos con candado, en la misma Pi.  
**10.2 Crear tu primer sitio**  
```  
mkdir -p /srv/www/blog  
 nano /srv/www/blog/index.html  
   
```  
Pega esta página de ejemplo:  
```  
<!doctype html>  
 <html lang='es'>  
 <head>  
   <meta charset='utf-8'>  
   <meta name='viewport' content='width=device-width, initial-scale=1'>  
   <title>Mi primera web</title>  
   <style>  
     body { font-family: sans-serif; max-width: 40rem; margin: 3rem auto; padding: 0 1rem; }  
   </style>  
 </head>  
 <body>  
   <h1>Hola desde mi Raspberry Pi</h1>  
   <p>Esta página la sirvo yo mismo.</p>  
 </body>  
 </html>  
   
```  
**10.3 Contenedor que sirve el sitio**  
```  
mkdir -p /srv/docker/web && cd /srv/docker/web  
 nano docker-compose.yml  
   
 services:  
   blog:  
     image: nginx:alpine  
     container_name: web-blog  
     restart: unless-stopped  
     ports:  
       - 8081:80  
     volumes:  
       - /srv/www/blog:/usr/share/nginx/html:ro  
   
```  
Inicia y prueba localmente:  
```  
docker compose up -d  
 curl http://localhost:8081  
   
```  
Debes ver el HTML que escribiste. El sufijo `:ro` significa que el contenedor solo puede leer la carpeta (más seguro).  
**10.4 Publicarlo con HTTPS**  
En Nginx Proxy Manager crea un Proxy Host (receta 7.5):  
- **Domain Names**: `blog.minube.duckdns.org`.  
- **Scheme** `http`, **Forward Hostname / IP** `192.168.1.50`, **Forward Port** `8081`.  
- Activa **Block Common Exploits**.  
- Pestaña **SSL**: certificado nuevo, **Force SSL**, **HTTP/2**, **HSTS**.  
Abre `https://blog.minube.duckdns.org` desde tu celular con datos móviles. Ya tienes una web pública.  
**10.5 Cómo subir y editar archivos**  
Opciones, de la más cómoda a la más técnica (todas desde tu red o con la VPN):  
- **FileZilla o WinSCP** (interfaz gráfica): protocolo SFTP, servidor `192.168.1.50`, puerto 22, tu usuario y tu llave o contraseña. Arrastra los archivos a `/srv/www/blog`.  
- **scp desde tu computador**: `scp -r ./mi-web/* TU_USUARIO@192.168.1.50:/srv/www/blog/`.  
- **Visual Studio Code** con la extensión «Remote - SSH»: editas los archivos de la Pi directamente.  
Los cambios se ven al instante; si no, refresca con Ctrl+F5 para saltarte la caché del navegador. No hace falta reiniciar el contenedor.  
Utilidades: `docker logs web-blog` muestra las visitas y errores del sitio; `docker compose restart blog` reinicia ese sitio.  
**10.6 Añadir más sitios**  
Para cada sitio nuevo:  
**1.** Crea su carpeta (`/srv/www/tienda`) con su `index.html`.  
**2.** En `/srv/docker/web/docker-compose.yml` copia el bloque `blog` bajo `services`, y cambia el nombre del servicio, `container_name`, el puerto externo (8082) y la ruta de la carpeta.  
**3.** Ejecuta `docker compose up -d`.  
**4.** Crea su Proxy Host en NPM con un subdominio nuevo (`tienda.minube.duckdns.org`) apuntando al puerto 8082.  
**10.7 Usar tu propio dominio (tudominio.com)**  
**1.** Compra el dominio en un registrador (Cloudflare Registrar, Namecheap, GoDaddy...). Si lo administras con Cloudflare, deja los registros en **DNS only** (nube gris).  
**2.** Para subdominios como `www.tudominio.com`, crea un registro **CNAME** hacia `minube.duckdns.org`: así sigue tu IP automáticamente.  
**3.** Para el dominio raíz (`tudominio.com`) usa un registro **A** con tu IP pública y mantenla al día con un actualizador DDNS. Con Cloudflare puedes usar este contenedor (crea un token de API con permiso «Zone → DNS → Edit» limitado a tu dominio):  
```  
services:  
   cloudflare-ddns:  
     image: favonia/cloudflare-ddns:latest  
     container_name: cloudflare-ddns  
     restart: unless-stopped  
     network_mode: host  
     environment:  
       - CLOUDFLARE_API_TOKEN=TU_TOKEN  
       - DOMAINS=tudominio.com  
       - PROXIED=false  
   
```  
**4.** En NPM crea un Proxy Host con el nombre de tu dominio nuevo, igual que en la sección 10.4.  
**10.8 Webs con programación o gestores de contenido**  
El patrón es siempre el mismo: la aplicación corre en un contenedor, publica un puerto interno y NPM lo conecta a un nombre con HTTPS. Esto sirve para WordPress (con su base de datos MariaDB), una aplicación Node o Python, un servidor de documentación, etc. Si usas un generador de sitios estáticos (Hugo, Astro, Jekyll, Eleventy), construye el sitio en tu computador y sube la carpeta resultante a `/srv/www/...`: es la opción más segura y rápida en una Pi.  
**10.9 Seguridad de tus webs**  
- Todo por HTTPS (ya lo fuerza el proxy).  
- Un sitio estático casi no tiene superficie de ataque; un WordPress o una aplicación con formularios y login sí, y exige actualizarlo siempre.  
- Nunca subas contraseñas, claves ni archivos `.env` a la carpeta de un sitio.  
- Mantén las imágenes de Docker al día (Fase 13).  
**Comprobación de la Fase 10**  
- `curl http://localhost:8081` devuelve tu HTML.  
- `https://blog.minube.duckdns.org` abre con candado desde datos móviles.  
- Sabes subir un archivo nuevo por SFTP o `scp` y ves el cambio.  
**FASE 11: Copias de seguridad**  
Las copias son lo más importante de toda la guía: una Pi puede fallar, un SSD puede morir, un error tuyo puede borrar datos. Sin copia, tus fotos y archivos no están a salvo. La regla **3-2-1** dice: 3 copias de tus datos, en 2 tipos de medios distintos, y 1 copia fuera de casa.  
Nuestra estrategia: **restic** (programa de copias cifradas e incrementales) copiando todo a un **disco USB externo** cada noche, y opcionalmente a la nube cifrada.  
**11.1 Preparar el disco de copias**  
Conecta el disco USB externo a la Pi. Averigua su nombre:  
```  
lsblk -f  
   
```  
Supongamos que es `/dev/sdb1`. **Esto borra todo el disco** (comprueba dos veces que es el correcto):  
```  
sudo mkfs.ext4 -L backup /dev/sdb1  
 sudo mkdir -p /mnt/backup  
 sudo blkid /dev/sdb1  
   
```  
Copia el `UUID` que aparece y añade el montaje automático:  
```  
echo 'UUID=TU-UUID /mnt/backup ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab  
 sudo mount -a  
 df -h /mnt/backup  
   
```  
El disco de copias debe ser **más grande que tus datos** (ideal: el doble, para guardar varias versiones).  
**11.2 Instalar restic y crear el repositorio**  
```  
sudo apt install restic -y  
 sudo sh -c 'openssl rand -base64 32 > /root/.restic-pass && chmod 600 /root/.restic-pass'  
 sudo cat /root/.restic-pass  
 sudo restic init --repo /mnt/backup/restic --password-file /root/.restic-pass  
   
```  
El tercer comando muestra la contraseña del repositorio: **guárdala en tu gestor de contraseñas**. Sin ella no podrás restaurar nada.  
**11.3 El script de copia**  
```  
sudo nano /usr/local/bin/backup-nube.sh  
   
 #!/bin/bash  
 set -e  
 export RESTIC_REPOSITORY=/mnt/backup/restic  
 export RESTIC_PASSWORD_FILE=/root/.restic-pass  
   
 # Pase lo que pase, al terminar se desactiva el modo mantenimiento de Nextcloud  
 trap 'docker exec -u www-data nextcloud-app php occ maintenance:mode --off' EXIT  
   
 docker exec -u www-data nextcloud-app php occ maintenance:mode --on  
 docker exec nextcloud-db sh -c 'mariadb-dump -u root -p$MARIADB_ROOT_PASSWORD --single-transaction nextcloud' > /srv/docker/nextcloud/nextcloud-db.sql  
   
 restic backup /srv/docker /srv/www --exclude /srv/docker/nextcloud/db --exclude /srv/docker/immich/postgres  
 restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune  
   
```  
Qué copia y por qué:  
- `/srv/docker` incluye tus archivos de Nextcloud, las fotos de Immich (`library`), la configuración de cada servicio y los datos del proxy (certificados incluidos).  
- `/srv/www` incluye tus páginas web.  
- Se excluyen las carpetas internas de las bases de datos (`db` y `postgres`), porque copiarlas «en caliente» puede dejarlas corruptas. En su lugar se guarda un volcado de la base de datos de Nextcloud (`nextcloud-db.sql`) y, para Immich, las copias de su base de datos que ya genera en `library/backups`.  
- Nextcloud pasa unos minutos en modo mantenimiento durante la copia, por eso se programa de madrugada.  
- `restic forget` conserva 7 copias diarias, 4 semanales y 6 mensuales, y borra las demás para ahorrar espacio.  
Hazlo ejecutable y pruébalo una vez a mano:  
```  
sudo chmod +x /usr/local/bin/backup-nube.sh  
 sudo /usr/local/bin/backup-nube.sh  
   
```  
La primera copia puede tardar mucho (copia todo); las siguientes solo copian lo que cambió.  
**11.4 Programarla cada noche**  
```  
sudo crontab -e  
   
```  
Añade:  
```  
0 3 * * * /usr/local/bin/backup-nube.sh >> /var/log/backup-nube.log 2>&1  
   
```  
**11.5 Verificar y restaurar (haz esta prueba una vez)**  
Lista las copias y comprueba su integridad:  
```  
sudo restic -r /mnt/backup/restic --password-file /root/.restic-pass snapshots  
 sudo restic -r /mnt/backup/restic --password-file /root/.restic-pass check  
   
```  
Restaurar un archivo o carpeta a un lugar temporal:  
```  
sudo restic -r /mnt/backup/restic --password-file /root/.restic-pass restore latest --target /tmp/restauracion --include /srv/www  
 ls /tmp/restauracion  
   
```  
Restaurar la base de datos de Nextcloud desde el volcado:  
```  
docker exec -i nextcloud-db sh -c 'mariadb -u root -p$MARIADB_ROOT_PASSWORD nextcloud' < /srv/docker/nextcloud/nextcloud-db.sql  
   
```  
Si pierdes la Pi entera: instala el sistema y Docker (Fases 2 a 4), conecta el disco de copias, restaura `/srv` con restic, y en cada carpeta de servicio ejecuta `docker compose up -d`. En Nextcloud, importa antes el volcado de la base de datos; en Immich, usa su función de restaurar copia desde `library/backups`. **Una copia que nunca has probado restaurar no es una copia.**  
**11.6 La copia fuera de casa (opcional, muy recomendable)**  
Para cumplir el «1 fuera de casa», restic puede copiar cifrado a un servicio externo (Backblaze B2, S3, otro servidor por SFTP). Como los datos salen cifrados, el proveedor no puede leerlos. Es la protección contra incendio, robo o un fallo eléctrico que dañe la Pi y el disco a la vez. Consulta la documentación de restic (`restic.readthedocs.io`) para el repositorio que elijas y programa un segundo `restic backup` hacia él. Si quieres usar TeraBox como copia adicional, mira la sección 11.8 (no es oficial, así que no debe ser tu única copia fuera de casa).  
**11.7 Copias de la VPN**  
Ejecuta `pivpn -bk` de vez en cuando y guarda el resultado en un lugar seguro: contiene la configuración de WireGuard y tus clientes.  
**11.8 Copia extra en TeraBox (opcional, no oficial)**  
TeraBox no ofrece una API oficial ni programa para Linux en la Pi, así que esto funciona con una versión **modificada** de rclone que se autentica con la cookie de tu sesión. Es una solución válida como copia **adicional**, pero frágil: la cookie caduca y el código lo mantienen terceros. **No la uses como única copia fuera de casa**; sigue siendo recomendable el disco USB (11.1) y, si puedes, un servicio con soporte oficial (11.6).  
Para no depender de TeraBox, la estrategia es: restic sigue guardando todo en el disco USB (como hasta ahora) y, al terminar, rclone **replica esa carpeta ya cifrada** a TeraBox. Así restic nunca trabaja directamente sobre un servicio inestable, y TeraBox solo recibe datos cifrados.  
**Paso 1: instalar rclone con soporte TeraBox.** El rclone oficial no incluye TeraBox. Existen versiones modificadas, por ejemplo el proyecto `gulp79/rclone-extra` en GitHub, que añade un backend `terabox`. Descarga solo desde la página oficial del proyecto el binario para tu Pi (Linux `arm64`; compruébalo con `uname -m`, debe decir `aarch64`) o compílalo siguiendo su README, y colócalo en el sistema:  
```  
uname -m  
 sudo install -m 755 ./rclone /usr/local/bin/rclone  
 rclone version  
   
```  
Es software de terceros que correrá como administrador y verá tu cookie: instálalo solo de su fuente oficial.  
**Antes de seguir, confirma que existe una versión para tu Pi** (Linux `arm64`, es decir, Raspberry Pi OS de 64 bits) en la página de Releases del proyecto. No se pudo verificar al escribir esta guía y esas versiones modificadas cambian con el tiempo. Si no hay binario para `arm64`, tendrás que compilarlo desde el código fuente siguiendo su README o dejar TeraBox de lado: la copia en el disco USB de la sección 11.1 no depende de esto.  
**Paso 2: configurar el remoto como administrador** (el cron de copias corre como root, así que su configuración debe estar en la cuenta de root):  
```  
sudo rclone config  
   
```  
Elige «n» (nuevo remoto), ponle el nombre `terabox`, elige el tipo `terabox` y pega tu cookie. Para obtenerla: inicia sesión en TeraBox desde el navegador, abre las herramientas de desarrollo (F12), pestaña «Red» (Network), refresca la página, elige una petición a `www.terabox.com` y copia el valor completo del encabezado `Cookie`. La cookie equivale a una contraseña de tu cuenta: no la compartas. Comprueba y protege el archivo:  
```  
sudo rclone lsd terabox:  
 sudo chmod 600 /root/.config/rclone/rclone.conf  
   
```  
**Paso 3: primera subida a mano** (puede tardar mucho, déjala terminar):  
```  
sudo rclone mkdir terabox:copias-nube  
 sudo rclone sync /mnt/backup/restic terabox:copias-nube --transfers 2 -P  
   
```  
Revisa antes que tu cuota de TeraBox alcance para el tamaño de tu repositorio (`sudo du -sh /mnt/backup/restic`). Si se corta a medias, repite el comando: continúa donde quedó.  
**Paso 4: automatizarlo.** Edita el script de la sección 11.3 (`sudo nano /usr/local/bin/backup-nube.sh`) y añade **al final**:  
```  
# Copia extra a TeraBox (no oficial). Si falla, avisa pero no rompe la copia local.  
 # Primero se saca Nextcloud del modo mantenimiento: la subida puede tardar horas.  
 docker exec -u www-data nextcloud-app php occ maintenance:mode --off  
 rclone sync /mnt/backup/restic terabox:copias-nube --transfers 2 --log-file /var/log/backup-terabox.log --log-level INFO || echo "AVISO: falló la copia a TeraBox el $(date)" >> /var/log/backup-nube.log  
   
```  
Dos detalles importantes: el bloque va después de `restic forget --prune` para no copiar mientras restic modifica el repositorio; y, como el script usa `set -e`, si el disco de copias no estuviera montado el script se detiene antes y **no** se borra nada en TeraBox.  
**Paso 5: cuando la cookie caduque.** El síntoma es un error de autenticación en `/var/log/backup-terabox.log` o el aviso en `/var/log/backup-nube.log`. Vuelve a copiar la cookie del navegador y actualízala con `sudo rclone config` (editar el remoto `terabox`). Una vez al mes, comprueba con `sudo rclone lsd terabox:` que sigue valiendo.  
**Paso 6: prueba de restauración desde TeraBox** (hazla una vez; una copia que nunca restauraste no es una copia):  
```  
sudo rclone copy terabox:copias-nube /mnt/backup/restic-desde-terabox --transfers 2 -P  
 sudo restic -r /mnt/backup/restic-desde-terabox --password-file /root/.restic-pass snapshots  
   
```  
Sin la contraseña del repositorio restic (Fase 11.2) esa copia es inútil: confirma que está en tu gestor de contraseñas.  
**Comprobación de la Fase 11**  
- `restic snapshots` muestra al menos una copia.  
- Probaste restaurar un archivo a `/tmp/restauracion`.  
- La contraseña de restic está en tu gestor de contraseñas.  
- El cron nocturno está programado y `/var/log/backup-nube.log` no muestra errores.  
- (Si usas TeraBox) `sudo rclone lsd terabox:` responde y `/var/log/backup-terabox.log` no muestra errores.  
**FASE 12: Seguridad final**  
Hasta aquí todo funciona. Esta fase lo endurece y verifica que desde internet solo se vea lo que debe verse.  
**12.1 Firewall (UFW) para lo que corre directamente en la Pi**  
UFW protege el SSH y WireGuard, que corren directamente en la Pi. **No protege los puertos que publica Docker** (8080, 2283, 81, 8081...): Docker los gestiona por su cuenta y se salta las reglas de UFW. Para esos puertos, incluidos los 8443 de Code Server, tu protección real es que el router **no los reenvía** (Fase 5.5). Aun así, UFW es una capa útil.  
Haz esto con **dos sesiones SSH abiertas** (si te equivocas, la otra te salva):  
```  
sudo apt install ufw -y  
 sudo ufw default deny incoming  
 sudo ufw default allow outgoing  
 sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp  
 sudo ufw allow 80/tcp  
 sudo ufw allow 443/tcp  
 sudo ufw allow 51820/udp  
 sudo ufw allow in on wg0  
 sudo ufw route allow in on wg0 out on eth0  
 sudo ufw enable  
 sudo ufw status verbose  
   
```  
Qué hace cada bloque: el SSH solo se acepta desde tu red de casa; 80 y 443 son para el proxy; 51820/UDP es la VPN; las dos reglas con `wg0` dejan que los clientes de la VPN lleguen a la Pi y a tu red. Si tu Pi usa `end0` en lugar de `eth0` (versiones nuevas del sistema), compruébalo con `ip link` y cambia el nombre.  
Si usas Nextcloud Talk con coturn (Fase 8.9), que corre en modo `host`, añade también:  
```  
sudo ufw allow 3478  
 sudo ufw allow 49160:49200/udp  
   
```  
Prueba la VPN desde el celular con datos móviles. Si algo deja de funcionar y sospechas del firewall, `sudo ufw disable` lo apaga para confirmarlo.  
**12.2 Comprobar desde fuera qué puertos están abiertos**  
Desde una red **distinta a la de tu casa** (datos móviles compartidos a un computador, o la red de un amigo), usa un escáner de puertos en línea o `nmap` sobre tu dominio:  
```  
nmap -Pn -p 22,80,81,443,2283,8080,8081,8443,51820 minube.duckdns.org  
   
```  
Resultado esperado: 80 y 443 abiertos. El 51820 aparecerá como «filtrado» o «abierto|filtrado» porque es UDP (para UDP `nmap` necesita `-sU` y sudo, y aun así es poco fiable; la prueba real de la VPN es el handshake de la Fase 6.6). Los puertos 22, 81, 2283, 8080, 8081 y 8443 deben aparecer **cerrados o filtrados**. Si publicaste Code Server mediante NPM, desde internet solo debe verse el 443 del proxy, nunca el 8443 directo. Si alguno aparece abierto, revisa las reglas del router y elimina el reenvío.  
**12.3 Endurecer el acceso**  
- **SSH**: ya tienes solo llaves (Fase 3.5). No reenvíes nunca el 22.  
- **Contraseñas únicas**: cada servicio con su contraseña, todas en el gestor.  
- **2FA** activo en Nextcloud (Fase 8.7). Immich también permite activarlo desde la configuración de tu cuenta si tu versión lo ofrece.  
- **Cuentas separadas**: administrador para administrar, usuario normal para el día a día.  
- **Registro de cambios**: en NPM, **Audit Log** muestra quién cambió qué.  
- **Archivos** `.env`: contienen tus contraseñas. Protégelos: `chmod 600 /srv/docker/nextcloud/.env /srv/docker/immich/.env`.  
**12.4 Revisar registros de vez en cuando**  
```  
sudo journalctl -p err -b          # errores del sistema desde el último arranque  
 sudo journalctl -u ssh --since today  
 cd /srv/docker/nextcloud && docker compose logs --tail 100 app  
   
```  
Señales de alarma: muchos intentos fallidos de inicio de sesión que no son tuyos, clientes de la VPN que no reconoces en `pivpn list`, o certificados o hosts en NPM que no creaste.  
**12.5 Si sospechas que alguien entró**  
**1.** Desconecta la Pi de la red (quita el cable Ethernet).  
**2.** Cambia las contraseñas de Nextcloud, Immich, NPM, tu router y DuckDNS (genera un token nuevo).  
**3.** Elimina todos los clientes de la VPN con `pivpn remove` y créalos de nuevo.  
**4.** Si no estás seguro de qué se tocó, reinstala desde cero (Fases 2 a 4) y restaura los datos con restic (Fase 11).  
**Comprobación de la Fase 12**  
- `sudo ufw status` muestra las reglas y está activo.  
- Desde fuera de casa solo responden 80 y 443.  
- La VPN sigue conectando con el firewall activo.  
- Los `.env` tienen permisos `600`.  
- 2FA activo en Nextcloud.  
**FASE 13: Mantenimiento y actualizaciones**  
Un servidor que no se actualiza se convierte con el tiempo en un riesgo. La buena noticia: son 15 minutos al mes.  
**13.1 Rutina recomendada**  
- **Cada semana** (1 minuto): abre tus servicios y comprueba que responden; revisa que el cron de copias dejó la copia de anoche (`tail /var/log/backup-nube.log`).  
- **Cada mes** (15 minutos): actualiza el sistema y las imágenes de Docker (13.2 y 13.3) y revisa espacio y temperatura (13.4).  
- **Cada 3 a 6 meses**: prueba restaurar un archivo desde restic (Fase 11.5), revisa tus clientes de VPN y comprueba el UPS (13.8).  
**13.2 Actualizar el sistema**  
```  
sudo apt update && sudo apt full-upgrade -y  
 sudo apt autoremove -y  
   
```  
Si se actualizó el núcleo, reinicia con `sudo reboot`. Los servicios con `restart: unless-stopped` arrancan solos.  
**13.3 Actualizar los contenedores**  
**Antes de actualizar, asegúrate de tener una copia reciente** (`sudo /usr/local/bin/backup-nube.sh`). El patrón es el mismo para cada servicio, dentro de su carpeta:  
```  
cd /srv/docker/npm && docker compose pull && docker compose up -d  
 cd /srv/docker/nextcloud && docker compose pull && docker compose up -d  
 cd /srv/docker/immich && docker compose pull && docker compose up -d  
 cd /srv/docker/web && docker compose pull && docker compose up -d  
 docker image prune -f  
   
```  
Reglas por servicio:  
- **Nextcloud**: solo sube **una versión mayor cada vez** (por ejemplo, de la 30 a la 31, no de la 30 a la 32). La imagen `nextcloud:apache` sin número salta a la última mayor; para controlarlo, fija la versión en el compose (`nextcloud:31-apache`, por ejemplo) y súbela de una en una. Tras actualizar, mira **Configuración de administración → Resumen**.  
- **Immich**: antes de actualizar, lee las notas de la versión en `github.com/immich-app/immich/releases`. Si cambió el `docker-compose.yml` oficial, vuelve a descargarlo (Fase 9.2) **conservando tu** `.env`.  
- **Nginx Proxy Manager y webs**: suelen actualizarse sin pasos extra.  
- **PiVPN**: `pivpn -up`.  
Si algo falla después de actualizar: `docker compose logs --tail 100` y, si hace falta, vuelve a la versión anterior fijando su etiqueta en el compose.  
**13.4 Vigilar la salud de la Pi**  
```  
vcgencmd measure_temp       # debe estar por debajo de unos 70 °C  
 vcgencmd get_throttled      # 0x0 = todo bien; otro valor = subvoltaje o sobrecalentamiento  
 df -h /                     # espacio libre  
 free -h                     # RAM libre  
 docker stats --no-stream    # qué contenedor consume más  
   
```  
Si `get_throttled` no devuelve `0x0`, casi siempre es la fuente de alimentación o la refrigeración (Fase 1.1).  
**13.5 Salud del SSD**  
```  
sudo apt install smartmontools -y  
 sudo smartctl -a /dev/sda  
   
```  
Con algunos adaptadores USB necesitas `-d sat` (`sudo smartctl -a -d sat /dev/sda`). Fíjate en el estado general («PASSED») y en sectores reubicados o desgaste. Si el adaptador no entrega datos SMART, no es un problema grave, pero ten las copias al día.  
**13.6 Certificados y dominio**  
NPM renueva solos los certificados de Let's Encrypt. Una vez al mes entra a **SSL Certificates** y confirma que ninguno está por vencer. Si falla la renovación, casi siempre es porque el puerto 80 dejó de llegar a la Pi o el dominio ya no apunta a tu IP (revisa `~/duckdns/duck.log`).  
**13.7 Apagar y encender**  
Para apagar: `sudo shutdown -h now` y espera a que el LED verde deje de parpadear antes de quitar la corriente (Fase 1.4). Para reiniciar: `sudo reboot`. Tras un apagón, todo arranca solo; compruébalo con `docker ps`.  
**13.8 Protección contra apagones (UPS y apagado automático)**  
Un corte de luz es el peor enemigo de un servidor casero: si la Pi se apaga de golpe mientras escribe, puede corromper el sistema de archivos del SSD y las bases de datos de Nextcloud (MariaDB) e Immich (PostgreSQL). Normalmente se recuperan solas, pero no hay garantía. La defensa son cuatro capas:  
**1. Mínimo, si aún no puedes comprar un UPS**: un protector contra picos de tensión o un regulador de voltaje. Protege de sobretensiones al volver la luz, pero **no** evita que la Pi se apague en un corte.  
**2. Recomendado: un UPS** (fuente con batería) que mantenga la Pi encendida unos minutos.  
**3. Apagado ordenado automático**: la Pi detecta que está en batería y se apaga sola antes de que se agote (con NUT, abajo).  
**4. Que vuelva a encenderse sola** cuando regrese la luz.  
**Qué comprar.** Un UPS «línea interactiva» de 600 a 1000 VA con **puerto USB de datos** (el cable USB es lo que permite que la Pi sepa que se fue la luz). Antes de comprar, comprueba que tu modelo aparece en la lista de equipos compatibles con NUT (`networkupstools.org/stable-hardware-list.html`). Una Pi con su SSD consume poco (del orden de 10 a 25 W), así que un UPS pequeño suele aguantar de decenas de minutos a un par de horas según el modelo y el estado de la batería. Las baterías duran entre 3 y 5 años: cámbiala cuando el UPS lo avise o pierda autonomía.  
**Qué conectar.** La fuente de la Pi, el SSD si tiene su propia alimentación, el disco de copias y también el **router y el módem/ONT**. Si el router queda sin luz, la Pi sigue encendida pero tus servicios no se ven desde fuera. No conectes cargas grandes (aire acondicionado, impresoras láser, calentadores).  
Alternativa solo para la Pi: existen placas UPS tipo HAT para Raspberry Pi, pero protegen únicamente la Pi (no el router ni los discos externos), así que un UPS normal suele ser mejor opción.  
**Apagado automático con NUT.** Conecta el cable USB del UPS a la Pi y comprueba que lo detecta:  
```  
lsusb  
 sudo apt install nut -y  
 sudo nut-scanner -U  
   
```  
`nut-scanner` muestra el controlador que corresponde a tu UPS (casi siempre `usbhid-ups`). Edita estos archivos con `sudo nano`:  
`/etc/nut/nut.conf`:  
```  
MODE=standalone  
   
```  
`/etc/nut/ups.conf` (añade al final):  
```  
[miups]  
     driver = usbhid-ups  
     port = auto  
     desc = "UPS de la Pi"  
   
```  
`/etc/nut/upsd.users` (genera la contraseña con `openssl rand -hex 16` y guárdala en tu gestor):  
```  
[monitor]  
     password = PEGA_LA_CONTRASEÑA  
     upsmon primary  
   
```  
`/etc/nut/upsmon.conf` (añade o ajusta estas líneas):  
```  
MONITOR miups@localhost 1 monitor PEGA_LA_CONTRASEÑA primary  
 SHUTDOWNCMD "/sbin/shutdown -h +0"  
   
```  
(Si tu versión de NUT es antigua y no acepta `primary`, usa `master` en las dos líneas.) Reinicia y comprueba:  
```  
sudo chmod 640 /etc/nut/upsd.users /etc/nut/upsmon.conf  
 sudo reboot  
 upsc miups  
 upsc miups ups.status  
   
```  
`ups.status` debe decir `OL` (con luz). Si quieres que la Pi se apague antes de que la batería esté casi vacía, algunos modelos aceptan una línea `override.battery.charge.low = 40` en `ups.conf`; no todos la soportan.  
**Prueba real (hazla una vez).** Con la Pi encendida y una copia reciente hecha, desenchufa el UPS de la pared. Comprueba que `upsc miups ups.status` cambia a `OB` (en batería) y que el registro de NUT lo anota (`sudo journalctl -u nut-monitor -f`). Para probar el apagado completo, deja que la batería baje hasta el umbral: la Pi debe apagarse sola y de forma limpia.  
**Que arranque sola al volver la luz.** Tras el apagado ordenado, el UPS debe cortar su salida y volver a darla cuando regrese la luz; NUT lo hace con la mayoría de modelos USB. Si en tu prueba la Pi se queda apagada, desconecta y vuelve a conectar su alimentación y revisa en el manual del UPS la opción de reinicio automático. No lo des por hecho: pruébalo. Y para que, una vez encendida, todo se reconfigure solo (servicios, dominio, VPN y copias), sigue con la sección 13.9.  
**Después de cualquier apagón** (con o sin UPS):  
```  
docker ps  
 vcgencmd get_throttled  
 df -h /  
 cd /srv/docker/nextcloud && docker compose logs --tail 50 app  
 sudo /usr/local/bin/backup-nube.sh  
   
```  
Si algún servicio no levantó, mira la sección «Tras un apagón algo no arrancó» de la Fase 14.  
**13.9 Arranque automático: que todo se reconfigure solo al volver la luz**  
**Aviso:** este script y su servicio están escritos para esta guía y no se probaron en una Pi real. Pruébalos con un reinicio (Paso 5) antes de fiarte de ellos y revisa `/var/log/post-arranque.log`.  
Cuando regresa la luz, la Pi arranca, pero eso no basta: el router también se está reiniciando (y puede tardar más que la Pi), tu IP pública puede haber cambiado, una copia pudo quedar a medias y Nextcloud pudo quedarse en modo mantenimiento. Esta sección deja todo preparado para que la Pi lo resuelva sola, sin que tengas que entrar por SSH.  
Si apagaste la Pi tú mismo con `shutdown`, no arranca hasta quitar y volver a poner la corriente: es lo normal. Esto es para cuando vuelve la luz.  
**Paso 1: lo que ya funciona solo (comprobarlo).**  
- Los servicios de Docker usan `restart: unless-stopped` (Fase 4), así que arrancan al encender. Comprueba que Docker arranca con el sistema: `systemctl is-enabled docker` debe decir `enabled`.  
- Si la Pi arranca antes que el router, espera: el sistema reintenta pedir la IP hasta que el router responda. El script de abajo también espera hasta 5 minutos a tener internet.  
- Los discos extra usan `nofail` en `/etc/fstab` (Fases 3.4 y 11.1), así que un disco que tarde o falte no bloquea el arranque.  
**Paso 2: que Docker espere al disco de datos.** Solo importa si montaste `/srv` en un disco aparte (Fase 3.4). Sin esto, tras un corte Docker podría arrancar antes de que el disco esté montado y crear carpetas vacías en su lugar. Es inofensivo si `/srv` está en el mismo disco del sistema:  
```  
sudo mkdir -p /etc/systemd/system/docker.service.d  
 printf '[Unit]\nRequiresMountsFor=/srv\n' | sudo tee /etc/systemd/system/docker.service.d/espera-srv.conf  
 sudo systemctl daemon-reload  
   
```  
**Paso 3: el script de arranque.**  
```  
sudo nano /usr/local/bin/post-arranque.sh  
   
```  
Cambia `TU_USUARIO` por tu usuario de Linux:  
```  
#!/bin/bash  
 LOG=/var/log/post-arranque.log  
 exec >> "$LOG" 2>&1  
 echo "=== Arranque: $(date) ==="  
   
 # 1. Esperar a tener internet (hasta 5 minutos): el router puede tardar más que la Pi  
 for i in $(seq 1 60); do  
   ping -c1 -W2 1.1.1.1 >/dev/null 2>&1 && break  
   sleep 5  
 done  
   
 # 2. Actualizar DuckDNS: tras un apagón la IP pública puede haber cambiado  
 runuser -l TU_USUARIO -c '~/duckdns/duck.sh; cat ~/duckdns/duck.log; echo'  
   
 # 3. Esperar a Docker y levantar cada servicio (si ya está en marcha, no hace nada)  
 until systemctl is-active --quiet docker; do sleep 3; done  
 for d in npm nextcloud immich web coturn; do  
   if [ -f /srv/docker/$d/docker-compose.yml ]; then  
     (cd /srv/docker/$d && docker compose up -d)  
   fi  
 done  
   
 # 4. Dar tiempo a que arranquen las bases de datos  
 sleep 60  
   
 # 5. Si el corte pilló una copia a medias: salir del modo mantenimiento y quitar bloqueos viejos de restic  
 docker exec -u www-data nextcloud-app php occ maintenance:mode --off  
 if mountpoint -q /mnt/backup; then  
   restic -r /mnt/backup/restic --password-file /root/.restic-pass unlock  
 fi  
   
 # 6. Asegurar la VPN  
 systemctl is-active --quiet wg-quick@wg0 || systemctl restart wg-quick@wg0  
   
 # 7. Resumen para revisar después  
 docker ps --format '{{.Names}}: {{.Status}}'  
 vcgencmd get_throttled  
 echo "=== Fin ==="  
   
```  
Qué hace cada parte: espera internet; renueva tu dirección en DuckDNS (si no, tus servicios dejarían de abrirse hasta el siguiente cron); levanta todos los contenedores; saca a Nextcloud del modo mantenimiento si el corte lo dejó atascado; quita el bloqueo que restic deja si se cortó la luz en plena copia (si no, la copia de esa noche fallaría); y comprueba que la VPN está activa. `restic unlock` solo elimina bloqueos viejos, no toca los datos.  
**Paso 4: ejecutarlo en cada arranque.**  
```  
sudo chmod +x /usr/local/bin/post-arranque.sh  
 sudo nano /etc/systemd/system/post-arranque.service  
   
 [Unit]  
 Description=Tareas tras arrancar la Pi (nube personal)  
 After=network-online.target docker.service  
 Wants=network-online.target  
   
 [Service]  
 Type=oneshot  
 ExecStart=/usr/local/bin/post-arranque.sh  
 RemainAfterExit=yes  
   
 [Install]  
 WantedBy=multi-user.target  
   
 sudo systemctl daemon-reload  
 sudo systemctl enable post-arranque.service  
   
```  
**Paso 5: probarlo.** Reinicia (`sudo reboot`), espera unos minutos y revisa:  
```  
cat /var/log/post-arranque.log  
 sudo systemctl status post-arranque.service  
   
```  
Debes ver la respuesta `OK` de DuckDNS y todos los contenedores con estado `Up`. La prueba definitiva es la del UPS (13.8): desenchufa el UPS, deja que la Pi se apague, vuelve a conectarlo y comprueba que, sin tocar nada, tus servicios abren de nuevo desde datos móviles.  
**Dos casos que el script no cubre.**  
- Si usas **coturn** (Nextcloud Talk, Fase 8.9), su `--external-ip` es fijo: si tu IP pública cambió, hay que actualizarla a mano en su `docker-compose.yml` y reiniciar el contenedor.  
- Si usas **TeraBox** (Fase 11.8), la cookie caduca por su cuenta; un apagón no la afecta, pero comprueba que sigue valiendo.  
**Comprobación de la Fase 13**  
- Sistema actualizado y sin paquetes pendientes.  
- Imágenes de Docker actualizadas y servicios funcionando.  
- Temperatura normal y `get_throttled` en `0x0`.  
- Tienes anotado en tu calendario el recordatorio mensual.  
- La Pi y el router están en un UPS (o al menos en un protector de picos) y `upsc miups ups.status` responde `OL`.  
- Probaste desenchufar el UPS y la Pi se apagó sola de forma limpia.  
- Tras `sudo reboot`, `/var/log/post-arranque.log` muestra DuckDNS en `OK` y todos los contenedores `Up`.  
**FASE 14: Problemas frecuentes**  
Antes de nada: casi todo se resuelve mirando los registros del servicio (`docker compose logs --tail 100`) y comprobando qué fase previa quedó a medias.  
**No puedo entrar por SSH**  
- Comprueba que la Pi está encendida y con el cable conectado: `ping 192.168.1.50`.  
- Si no responde, mira en el panel del router qué IP tiene (¿perdió la reserva DHCP?).  
- Si responde el ping pero rechaza el SSH desde otra red: es normal, el SSH solo funciona desde casa o con la VPN activa.  
- Si cambiaste a «solo llaves» y no entra, usa el computador donde copiaste la llave. Como último recurso, saca el SSD, conéctalo a otro Linux y quita el archivo `/etc/ssh/sshd_config.d/00-solo-llaves.conf`.  
**La Pi se reinicia sola, va lenta o se cuelga**  
- `vcgencmd get_throttled` distinto de `0x0`: fuente insuficiente o temperatura alta. Usa la fuente oficial y mejora la refrigeración.  
- `free -h` muy bajo: demasiados servicios para tu RAM. Immich con IA es el más pesado; reduce la concurrencia de trabajos en **Administración → Configuración de trabajos**.  
- Disco lento o errores: revisa el cable y el adaptador USB del SSD (`sudo dmesg | tail -50`).  
**El certificado SSL no se emite en NPM**  
- Comprueba que el nombre resuelve a tu IP pública: `getent hosts cloud.minube.duckdns.org` (Fase 5.4).  
- Comprueba que el puerto 80 llega a la Pi (reenvío en el router) y que **no tienes CGNAT** (Fase 0.4).  
- Comprueba que el servicio de destino está funcionando antes de pedir el certificado.  
- Si falla repetidamente, espera un rato: Let's Encrypt limita los intentos fallidos. Mientras tanto, la alternativa es el certificado comodín con DNS Challenge (Fase 7.8).  
**«502 Bad Gateway» al abrir un sitio**  
NPM no consigue hablar con el servicio. Revisa: que el contenedor esté levantado (`docker compose ps`), que el puerto en el Proxy Host sea el correcto (Nextcloud 8080, Immich 2283, webs 8081+), que el esquema sea `http` y que la IP de destino sea la de la Pi.  
**Nextcloud: «Acceso mediante un dominio no confiable»**  
Falta el dominio en la lista de confianza. Añádelo:  
```  
docker exec -u www-data nextcloud-app php occ config:system:set trusted_domains 3 --value=cloud.minube.duckdns.org  
   
```  
(Cambia el número `3` por uno libre; mira los existentes con `docker exec -u www-data nextcloud-app php occ config:system:get trusted_domains`.)  
**Nextcloud: se queda en «modo mantenimiento»**  
```  
docker exec -u www-data nextcloud-app php occ maintenance:mode --off  
   
```  
Suele pasar si una actualización o una copia se interrumpió.  
**Nextcloud: fallan las subidas de archivos grandes**  
Comprueba que pegaste el bloque de la pestaña **Advanced** del Proxy Host (Fase 8.5) y que `PHP_UPLOAD_LIMIT` está en el compose. Tras cambiar el compose: `docker compose up -d`.  
**Immich: no sube fotos en segundo plano**  
- Android: quita la optimización de batería para la app.  
- iPhone: activa «Actualización en segundo plano» y abre la app de vez en cuando.  
- Comprueba que la URL del servidor es `https://fotos.minube.duckdns.org` y que el celular tiene conexión.  
**Immich: la búsqueda inteligente o las caras tardan mucho**  
Es normal en una Pi: procesa miles de fotos poco a poco. Déjala trabajar; puedes ver el avance en **Administración → Trabajos**. Si el contenedor de aprendizaje automático se reinicia sin parar, mira `docker compose logs immich-machine-learning` y `docker stats`: probablemente falta RAM.  
**La VPN no conecta (sin «handshake»)**  
**1.** `sudo systemctl status wg-quick@wg0` debe estar `active`.  
**2.** El reenvío del puerto **UDP** 51820 debe existir en el router.  
**3.** `getent hosts minube.duckdns.org` debe dar tu IP pública actual.  
**4.** Descarta CGNAT (Fase 0.4).  
**5.** Si activaste UFW, comprueba `sudo ufw status` y las reglas con `wg0`.  
**6.** `pivpn -d` ejecuta un diagnóstico completo.  
**Desde casa no abre mi dominio, pero desde fuera sí**  
Es el «hairpin NAT» (Fase 5.5). Activa «NAT loopback / reflection» en el router, o desde casa usa la IP local (`http://192.168.1.50:8080`, por ejemplo) o activa la VPN.  
**La IP pública cambió y el dominio dejó de funcionar**  
Mira `cat ~/duckdns/duck.log`: debe decir `OK`. Si dice `KO`, revisa el nombre y el token. Comprueba que el cron existe (`crontab -l`) y ejecuta `~/duckdns/duck.sh` a mano.  
**Mi web muestra 403 o 404**  
- 404: el archivo principal debe llamarse exactamente `index.html` y estar en la carpeta que montaste en el compose.  
- 403: problema de permisos. Arréglalo con `chmod -R a+rX /srv/www/blog`.  
- Comprueba que montaste la carpeta correcta: `docker inspect web-blog | grep -A3 Mounts`.  
**El disco se llena**  
```  
df -h /  
 sudo du -sh /srv/docker/* /srv/www 2>/dev/null  
 docker system df  
 docker image prune -f  
   
```  
Lo que más crece es la librería de Immich y los archivos de Nextcloud. Si el SSD se queda corto, es momento de uno más grande (clona o restaura con restic).  
**Tras un apagón algo no arrancó**  
Si todavía no tienes UPS, mira la sección 13.8 para que no se repita.  
```  
docker ps -a  
 cd /srv/docker/SERVICIO && docker compose up -d  
 sudo dmesg | grep -i -E 'error|fail|ext4'  
   
```  
Si el sistema de archivos muestra errores, apaga la Pi y revisa el SSD (`sudo fsck -f /dev/sdXN` con el disco desmontado, desde otro Linux si es el disco del sistema).  
**ANEXO A: Plan B si tienes CGNAT**  
Si en la Fase 0.4 descubriste que tu operador comparte la IP pública, abrir puertos no funciona. Tienes tres caminos:  
**1. Pedir una IP pública a tu operador** (algunos la ofrecen gratis o con un costo mensual). Si la consigues, sigue la guía normal.  
**2. Tailscale** para el acceso privado (tu Drive, tus fotos y el SSH, solo para ti y tu gente).  
**3. Cloudflare Tunnel** para publicar páginas web a todo el mundo.  
Con el plan B **no usas** PiVPN (Fase 6) ni el reenvío de puertos (Fase 5.5): Tailscale hace de VPN y el túnel de Cloudflare hace de puerta de entrada. Lo demás (Docker, Nextcloud, Immich, webs, copias) sirve igual.  
**A.1 Tailscale: tu red privada sin abrir puertos**  
En la Pi:  
```  
curl -fsSL https://tailscale.com/install.sh | sh  
 sudo tailscale up  
   
```  
Abre el enlace que muestra para iniciar sesión. Instala la app de Tailscale en tu celular y en tu computador y entra con la **misma cuenta**. Ahora cada dispositivo tiene una IP del tipo `100.x.y.z` y se ven entre sí desde cualquier red.  
Para ver la IP de la Pi en Tailscale: `tailscale ip -4`.  
Para llegar a toda tu red de casa (no solo a la Pi), puedes anunciarla como subred: `sudo tailscale up --advertise-routes=192.168.1.0/24` y aprobar la ruta en el panel de administración de Tailscale (`login.tailscale.com`). Revisa la documentación de Tailscale para la activación del reenvío de IP.  
**A.2 HTTPS en tus servicios privados sin abrir el 80**  
Idea: tu nombre DuckDNS puede apuntar a la IP de **Tailscale** de la Pi. Así `cloud.minube.duckdns.org` y `fotos.minube.duckdns.org` solo funcionan para quienes tengan Tailscale activo, y puedes emitir certificados válidos con **DNS Challenge** (Fase 7.8), que no necesita puertos abiertos.  
**1. No** programes el cron de DuckDNS de la Fase 5.3 (pondría tu IP pública, que no sirve).  
**2.** Fija el nombre a la IP de Tailscale de la Pi:  
```  
curl 'https://www.duckdns.org/update?domains=minube&token=TU_TOKEN&ip=100.X.Y.Z'  
   
```  
**3.** En NPM, crea el certificado comodín con DNS Challenge de DuckDNS (Fase 7.8) y úsalo en tus Proxy Hosts.  
**4.** Instala Nextcloud (Fase 8) e Immich (Fase 9) igual que en la guía. Los usuarios entran por `https://cloud.minube.duckdns.org` y `https://fotos.minube.duckdns.org` **con Tailscale activo**. La app de Immich del celular funciona igual con esa URL.  
**A.3 Cloudflare Tunnel: páginas web públicas**  
Para que tus **webs** sean públicas sin abrir puertos, necesitas un **dominio propio** gestionado en Cloudflare (DuckDNS no sirve para esto). Úsalo solo para webs, no para fotos ni para archivos pesados: las condiciones de uso de Cloudflare restringen el tráfico de archivos grandes y vídeo por su proxy.  
**1.** En el panel de Cloudflare, entra a **Zero Trust → Networks → Tunnels** (el nombre del menú puede variar) y crea un túnel. Copia el **token**.  
**2.** En la Pi:  
```  
mkdir -p /srv/docker/cloudflared && cd /srv/docker/cloudflared  
 nano docker-compose.yml  
   
 services:  
   cloudflared:  
     image: cloudflare/cloudflared:latest  
     container_name: cloudflared  
     restart: unless-stopped  
     network_mode: host  
     command: tunnel --no-autoupdate run --token PEGA_EL_TOKEN  
   
 docker compose up -d  
 docker compose logs -f  
   
```  
**3.** De vuelta en el panel del túnel, añade un **Public Hostname**: dominio `blog.tudominio.com`, servicio `http://localhost:8081`. Cloudflare crea el registro DNS y pone el HTTPS.  
Con esto tu web queda pública sin NPM, sin certificados que renovar y sin puertos abiertos. Mantén el token como una contraseña: quien lo tenga puede conectar un túnel a tu cuenta.  
**ANEXO B: Hoja de comandos**  
**Sistema**  
```  
sudo apt update && sudo apt full-upgrade -y   # actualizar todo  
 sudo reboot                                    # reiniciar  
 sudo shutdown -h now                           # apagar  
 vcgencmd measure_temp                          # temperatura  
 vcgencmd get_throttled                         # 0x0 = sin problemas de energía  
 df -h /   ;   free -h                          # disco y RAM  
 hostname -I                                    # IP local  
 curl ifconfig.me ; echo                        # IP pública  
 sudo journalctl -p err -b                      # errores del arranque actual  
   
```  
**Docker (dentro de la carpeta del servicio)**  
```  
docker compose up -d       # iniciar  
 docker compose ps          # estado  
 docker compose logs -f     # registros en vivo  
 docker compose restart     # reiniciar  
 docker compose down        # detener (datos se conservan)  
 docker compose pull        # bajar versiones nuevas  
 docker ps                  # todos los contenedores en ejecución  
 docker stats               # CPU y RAM en vivo  
 docker system df           # espacio de Docker  
 docker image prune -f      # borrar imágenes sin uso  
   
```  
**Carpetas y servicios**  
```  
/srv/docker/npm        -> proxy, panel en http://192.168.1.50:81  
 /srv/docker/nextcloud  -> Drive, puerto 8080, https://cloud.minube.duckdns.org  
 /srv/docker/immich     -> fotos, puerto 2283, https://fotos.minube.duckdns.org  
 /srv/docker/web        -> contenedores de webs, puertos 8081+  
 /srv/docker/code-server -> IDE web, puerto 8443, Anexo E  
 /srv/www/<sitio>       -> archivos de cada web  
 /srv/docker/coturn     -> TURN para Talk (opcional)  
   
```  
**PiVPN**  
```  
pivpn add      # crear cliente  
 pivpn -qr      # mostrar QR  
 pivpn list     # listar clientes  
 pivpn -c       # ver conectados  
 pivpn off      # desactivar un cliente  
 pivpn on       # reactivarlo  
 pivpn remove   # borrar un cliente  
 pivpn -bk      # copia de seguridad de la VPN  
 pivpn -d       # diagnóstico  
 pivpn -up      # actualizar PiVPN  
   
```  
**Nextcloud (occ)**  
```  
docker exec -u www-data nextcloud-app php occ status  
 docker exec -u www-data nextcloud-app php occ maintenance:mode --on  
 docker exec -u www-data nextcloud-app php occ maintenance:mode --off  
 docker exec -u www-data nextcloud-app php occ files:scan --all  
 docker exec -u www-data nextcloud-app php occ maintenance:repair --include-expensive  
 docker exec -u www-data nextcloud-app php occ config:system:get trusted_domains  
   
```  
**Copias (restic)**  
```  
sudo /usr/local/bin/backup-nube.sh  
 sudo restic -r /mnt/backup/restic --password-file /root/.restic-pass snapshots  
 sudo restic -r /mnt/backup/restic --password-file /root/.restic-pass check  
 sudo restic -r /mnt/backup/restic --password-file /root/.restic-pass restore latest --target /tmp/restauracion --include /srv/www  
 tail /var/log/backup-nube.log  
   
```  
**UPS y TeraBox**  
```  
upsc miups                       # estado completo del UPS  
 upsc miups ups.status            # OL = con luz, OB = en batería, LB = batería baja  
 upsc miups battery.charge        # % de batería  
 sudo rclone lsd terabox:         # comprobar que la cookie de TeraBox sigue valiendo  
 sudo rclone sync /mnt/backup/restic terabox:copias-nube -P  
 tail /var/log/backup-terabox.log  
 cat /var/log/post-arranque.log   # qué hizo la Pi al arrancar tras un apagón  
 sudo systemctl status post-arranque.service  
   
```  
**Firewall y red**  
```  
sudo ufw status verbose  
 sudo ufw disable                              # apagar para descartar problemas  
 getent hosts cloud.minube.duckdns.org         # ¿apunta a mi IP?  
 cat ~/duckdns/duck.log                        # debe decir OK  
 crontab -l                                    # tareas del usuario  
 sudo crontab -l                               # tareas de root (copias)  
   
```  
**Puertos de un vistazo**  
- Abiertos en el router: 80/TCP, 443/TCP, 51820/UDP y, si usas Talk, 3478 TCP/UDP y 49160 a 49200/UDP.  
- Nunca reenviar: 22, 81, 8080, 2283, 8081, 8443 y similares.  
**ANEXO C: Checklist final**  
Revisa que todo esto esté en verde antes de dar la guía por terminada.  
**Base**  
- La Pi arranca desde el SSD, con fuente oficial y buena refrigeración.  
- IP fija (`hostname -I` siempre igual) y entrada por SSH con llave.  
- Docker funciona sin `sudo` y las carpetas `/srv/docker` y `/srv/www` existen.  
- La Pi y el router están en un UPS (o al menos en un protector de picos) y el apagado automático está probado.  
- Tras un reinicio, la Pi levanta sola todos los servicios y actualiza DuckDNS (`/var/log/post-arranque.log`).  
**Red y acceso**  
- Descartado el CGNAT (o aplicado el Plan B del Anexo A).  
- DuckDNS responde `OK` y los subdominios apuntan a tu IP.  
- En el router solo están reenviados 80, 443, 51820/UDP (y 3478 si usas Talk).  
- La VPN conecta desde datos móviles (`pivpn -c` muestra el cliente).  
**Servicios**  
- `https://cloud.minube.duckdns.org` abre con candado y puedes subir y bajar archivos.  
- `https://fotos.minube.duckdns.org` abre con candado y el celular sube fotos solo.  
- `https://blog.minube.duckdns.org` abre con candado desde datos móviles.  
- Nextcloud, Immich y NPM tienen administrador y usuario normal separados.  
**Seguridad**  
- 2FA activo en Nextcloud y códigos de respaldo guardados.  
- Puertos 22, 81, 2283, 8080, 8081 y 8443 cerrados desde fuera.  
- `sudo ufw status` activo y los `.env` con permisos `600`.  
- Contraseñas únicas en el gestor.  
**Copias y mantenimiento**  
- `restic snapshots` muestra copias recientes.  
- Probaste restaurar un archivo y la contraseña de restic está guardada aparte.  
- Hay (o planeas) una copia fuera de casa.  
- (Opcional) La copia extra a TeraBox funciona y probaste restaurar desde ella.  
- Recordatorio mensual para actualizar sistema e imágenes.  
Si todo está marcado, tu nube personal está lista: tu propio Drive, tus propias fotos, tus webs y tu VPN, funcionando en una Raspberry Pi.  
**ANEXO D: IA local en la Raspberry Pi (opcional)**  
Este anexo es **opcional** y no forma parte del checklist final. Sirve para montar un asistente de IA que corre en tu propia Pi: sin enviar tus textos a ningún servicio externo y sin depender de internet. Antes de empezar, conviene tener claras las expectativas.  
**D.1 Qué esperar de verdad**  
Una Raspberry Pi no tiene tarjeta gráfica: la IA corre en el procesador. Por eso solo caben modelos **pequeños** (de 1 a 4 mil millones de parámetros, «1B a 4B») comprimidos (cuantizados). Referencias aproximadas en una Pi 5:  
- Modelos de 1B: responden con fluidez aceptable (del orden de 10 a 15 palabras por segundo).  
- Modelos de 3B a 4B: más capaces, pero cada respuesta puede tardar varios segundos o decenas de segundos.  
- Modelos de 7B: caben en una Pi 5 de 8 GB, pero van muy lentos (unas 2 palabras por segundo) y dejan la Pi casi sin memoria para lo demás.  
Es útil para resúmenes cortos, respuestas simples, redactar borradores, clasificar texto y consultas privadas. **No esperes** el nivel de los asistentes grandes en la nube: se equivoca más, entiende peor las instrucciones largas y su español es más limitado. Las cifras cambian con cada modelo y versión, así que trátalas como orden de magnitud.  
**D.2 Requisitos y advertencia de recursos**  
- **Pi 5 con 8 GB de RAM** como mínimo recomendado. Con 4 GB solo caben modelos muy pequeños (menos de 1B) y, junto a Nextcloud e Immich, es mejor no intentarlo.  
- La IA **compite por RAM y CPU** con Nextcloud e Immich (el aprendizaje automático de Immich ya es pesado). Si ambos trabajan a la vez, todo se vuelve lento.  
- Los modelos se guardan en el SSD (nunca en una microSD) y ocupan de 1 a varios GB cada uno.  
Para cuidar la Pi: tener cargado **un solo modelo a la vez**, descargarlo de la memoria cuando no se usa, evitar usarla mientras Immich procesa muchas fotos, y vigilar con `free -h`, `docker stats` y `vcgencmd measure_temp` (Fase 13.4).  
**D.3 Instalación con Docker (Ollama + Open WebUI)**  
**Ollama** es el programa que ejecuta los modelos; **Open WebUI** es una página web tipo chat para usarlos.  
```  
mkdir -p /srv/docker/ia && cd /srv/docker/ia  
 nano docker-compose.yml  
   
 services:  
   ollama:  
     image: ollama/ollama:latest  
     container_name: ollama  
     restart: unless-stopped  
     volumes:  
       - ./ollama:/root/.ollama  
     environment:  
       - OLLAMA_KEEP_ALIVE=5m  
       - OLLAMA_MAX_LOADED_MODELS=1  
       - OLLAMA_NUM_PARALLEL=1  
   
   open-webui:  
     image: ghcr.io/open-webui/open-webui:main  
     container_name: open-webui  
     restart: unless-stopped  
     depends_on:  
       - ollama  
     ports:  
       - 8090:8080  
     volumes:  
       - ./open-webui:/app/backend/data  
     environment:  
       - OLLAMA_BASE_URL=http://ollama:11434  
   
```  
Detalles importantes:  
- Open WebUI usa el puerto **8090** del host porque el 8080 ya lo ocupa Nextcloud.  
- Ollama **no publica ningún puerto**: solo Open WebUI puede hablar con él, dentro de la red de Docker. Así nadie más puede usar tu IA sin pasar por el login.  
- `OLLAMA_KEEP_ALIVE=5m` libera el modelo de la memoria a los 5 minutos sin uso; `OLLAMA_MAX_LOADED_MODELS=1` y `OLLAMA_NUM_PARALLEL=1` evitan que se carguen varios a la vez.  
Inicia y descarga un primer modelo:  
```  
docker compose up -d  
 docker compose ps  
 docker exec -it ollama ollama pull llama3.2:1b  
   
```  
La primera descarga puede tardar según tu internet. Cuando termine, comprueba que responde:  
```  
docker exec -it ollama ollama run llama3.2:1b  
   
```  
Escribe una pregunta; sal con `/bye`.  
**D.4 Qué modelos probar**  
- `llama3.2:1b`: el más rápido, buen punto de partida.  
- `llama3.2:3b` o `qwen2.5:3b`: mejor calidad, más lentos. Cómodos en 8 GB.  
- Más pequeños, para pruebas rápidas: `qwen2.5:0.5b`.  
Los nombres y las versiones cambian a menudo: mira la lista actual en `ollama.com/library` y **prueba cuál responde mejor en español** con las preguntas que realmente usarás. Que un modelo genere texto rápido no significa que responda bien.  
**D.5 Primer ingreso y uso básico**  
**1.** Desde un equipo de tu red de casa (o con la VPN) abre `http://192.168.1.50:8090`.  
**2.** Crea la cuenta: **el primer usuario que se registra es el administrador**. Usa una contraseña larga y única, y guárdala en tu gestor.  
**3.** Cuando ya tengas tu cuenta, entra al panel de administración (ajustes generales) y **desactiva el registro de usuarios nuevos**. El nombre exacto del menú cambia entre versiones.  
**4.** En el chat, elige el modelo arriba y escribe. Una conversación nueva por cada tema funciona mejor: cuanto más largo el historial, más lenta la respuesta.  
**5.** Prompts cortos y concretos funcionan mejor en modelos pequeños. Si un modelo se pierde, pídele una sola cosa a la vez.  
**D.6 Acceso desde fuera de casa**  
Lo más seguro es **no publicarla** y usarla solo por la **VPN** (Fase 6): con la VPN activa abres la misma dirección `http://192.168.1.50:8090` desde el celular o el portátil. No hace falta tocar el router.  
Si prefieres un nombre con HTTPS (por ejemplo `ia.minube.duckdns.org`), crea un Proxy Host en NPM (receta 7.5) hacia `192.168.1.50`, puerto `8090`, con **Websockets Support** activado y, en la pestaña Advanced:  
```  
proxy_read_timeout 600s;  
 proxy_send_timeout 600s;  
   
```  
Los tiempos largos son necesarios porque las respuestas son lentas. Si lo publicas, protégelo además con una **Access List** (Fase 7.7) y no dejes abierto el registro de usuarios. Sé consciente de que estás exponiendo a internet una aplicación que consume mucha CPU: cualquiera que consiga entrar puede dejar tu Pi lenta.  
**D.7 Importante: excluir los modelos de las copias**  
Los modelos pesan varios GB y se pueden volver a descargar. Si no los excluyes, restic los copiará cada noche y los subirá también a TeraBox si usas la sección 11.8. Añade la exclusión al script de copia:  
```  
sudo sed -i 's|--exclude /srv/docker/immich/postgres|--exclude /srv/docker/immich/postgres --exclude /srv/docker/ia/ollama|' /usr/local/bin/backup-nube.sh  
 grep 'restic backup' /usr/local/bin/backup-nube.sh  
   
```  
La segunda línea debe mostrar la exclusión de `/srv/docker/ia/ollama`. La carpeta `/srv/docker/ia/open-webui` **sí** se copia: guarda tus usuarios y conversaciones y es pequeña.  
Para volver a tener los modelos tras restaurar: `docker compose up -d` y `ollama pull` de nuevo.  
**D.8 Mantenimiento**  
```  
cd /srv/docker/ia && docker compose pull && docker compose up -d   # actualizar  
 docker exec ollama ollama list                                      # modelos descargados  
 docker exec ollama ollama ps                                        # modelo cargado en memoria  
 docker exec ollama ollama rm llama3.2:1b                            # borrar un modelo  
 docker image prune -f  
   
```  
Revisa las notas de versión de Open WebUI antes de actualizar, porque cambia rápido. Y si ya no quieres la IA: `docker compose down` y borra `/srv/docker/ia`.  
**D.9 Si necesitas más potencia**  
- **Aceleradores para la Pi** (placas AI HAT y similares): existen, pero la mayoría están pensadas para visión por computador (reconocer objetos en imágenes), no para chatbots. Verifica que soporten modelos de lenguaje antes de comprar.  
- **Usar otro computador con tarjeta gráfica como servidor de IA** y dejar la Pi solo como portal: instala Ollama en ese equipo (configurado para escuchar en la red local con `OLLAMA_HOST=0.0.0.0`) y en el compose de la Pi quita el contenedor `ollama` y cambia `OLLAMA_BASE_URL` a `http://IP_DEL_PC:11434`. Ollama no trae contraseña: mantenlo solo dentro de tu red o de la VPN, nunca lo reenvíes en el router.  
**Comprobación del Anexo D**  
- `docker compose ps` muestra `ollama` y `open-webui` en ejecución.  
- `ollama list` muestra al menos un modelo y responde en español de forma aceptable.  
- Creaste tu cuenta de administrador y desactivaste el registro de nuevos usuarios.  
- El puerto 11434 **no** está publicado ni reenviado en el router.  
- La exclusión `/srv/docker/ia/ollama` está en el script de copias.  
- `free -h` y la temperatura se mantienen normales mientras usas la IA y Nextcloud e Immich siguen respondiendo.\\  
**ANEXO E: IDE de código abierto en el navegador con Code Server (opcional)**  
Este anexo instala **Code Server**, un entorno de desarrollo basado en Visual Studio Code que funciona desde el navegador. Puedes editar archivos, abrir una terminal, trabajar con Git e instalar extensiones sin tener que instalar el editor en cada computador. El servidor y tus proyectos permanecen en la Raspberry Pi.  
Code Server es un proyecto de código abierto. No es el Visual Studio Code de escritorio ejecutándose por control remoto, y no todas las extensiones del Marketplace de Microsoft son compatibles. Usa el registro de extensiones que ofrece Code Server y comprueba la compatibilidad de cada extensión.  
Este anexo es opcional y no cambia las Fases 0 a 14. Está pensado para una sola persona y proyectos pequeños o medianos. La Pi comparte CPU y RAM entre todos los servicios: compilar proyectos grandes o ejecutar muchos servidores de desarrollo a la vez puede ralentizar Nextcloud, Immich y el resto de la nube.  
**E.1 Requisitos y dirección**  
- Haber completado las Fases 0 a 7, especialmente Docker, WireGuard y Nginx Proxy Manager.  
- Raspberry Pi OS de 64 bits. Compruébalo con `uname -m`: en una Pi ARM64 debe aparecer `aarch64`. La imagen oficial de Code Server publicada en GHCR dispone de arquitectura `arm64`; no uses esta imagen oficial en una instalación de 32 bits (`armv7l`).  
- Se recomienda una Pi 5 con 8 GB de RAM si también ejecutas Immich y Nextcloud. Con 4 GB, úsalo con proyectos ligeros y evita compilar mientras Immich procesa fotos.  
La dirección local será `http://192.168.1.50:8443`. El puerto 8443 solo se publica en la red local de la Pi: **no lo reenvíes en el router**. Para entrar desde fuera de casa, activa WireGuard y usa la misma dirección.  
**E.2 Crear las carpetas persistentes**  
En la Pi:  
```  
uname -m  
 sudo mkdir -p /srv/docker/code-server/config  
 sudo mkdir -p /srv/docker/code-server/local  
 sudo mkdir -p /srv/docker/code-server/projects  
 sudo chown -R 1000:1000 /srv/docker/code-server  
   
```  
La imagen oficial ejecuta Code Server con el usuario `coder` (UID 1000). Por eso damos la propiedad de estas carpetas a ese usuario dentro del contenedor. Las tres carpetas tienen funciones distintas:  
- `config`: configuración y contraseña de Code Server.  
- `local`: extensiones, preferencias y datos del editor.  
- `projects`: tus proyectos y archivos de código. Es la carpeta que debes abrir desde el editor.  
**E.3 Crear la contraseña y el archivo de configuración**  
Genera una contraseña larga. El formato hexadecimal evita caracteres que puedan confundirse con la sintaxis YAML:  
```  
cd /srv/docker/code-server  
 openssl rand -hex 32  
 nano config/config.yaml  
   
```  
Pega el resultado del comando en `password`:  
```  
bind-addr: 0.0.0.0:8080  
 auth: password  
 password: "PEGA_LA_CONTRASEÑA_GENERADA"  
 cert: false  
   
```  
Guarda el archivo y limita sus permisos:  
```  
sudo chown 1000:1000 /srv/docker/code-server/config/config.yaml  
 sudo chmod 600 /srv/docker/code-server/config/config.yaml  
   
```  
`auth: password` mantiene activa la autenticación propia de Code Server. `cert: false` es correcto porque, si publicas el servicio, el HTTPS lo terminará Nginx Proxy Manager. No cambies `auth` a `none`.  
**E.4 Instalar el contenedor con Docker Compose**  
Crea el archivo:  
```  
cd /srv/docker/code-server  
 nano docker-compose.yml  
   
```  
Pega:  
```  
services:  
   code-server:  
     image: ghcr.io/coder/code-server:4.146.0  
     container_name: code-server  
     restart: unless-stopped  
     ports:  
       - "8443:8080"  
     volumes:  
       - ./config:/home/coder/.config/code-server  
       - ./local:/home/coder/.local  
       - ./projects:/home/coder/project  
   
```  
La versión `4.146.0` corresponde a la versión publicada que se comprobó al actualizar esta guía (5 de diciembre de 2026). Antes de instalarla en otra fecha, revisa las versiones disponibles y confirma que la imagen elegida siga ofreciendo `linux/arm64`. Evita cambiar a `latest` sin revisar las notas de la versión.  
Inicia el servicio:  
```  
docker compose config  
 docker compose up -d  
 docker compose ps  
 docker logs --tail 50 code-server  
 docker exec code-server id  
   
```  
El contenedor debe aparecer en ejecución. El comando `id` permite comprobar el usuario con el que está trabajando. Si cambias la imagen por una que use otro UID/GID, ajusta la propiedad de las carpetas antes de iniciar.  
**E.5 Primer acceso y uso del editor**  
Desde un computador conectado a tu red de casa abre:  
`http://192.168.1.50:8443`  
Escribe la contraseña que guardaste en `config/config.yaml`. Después:  
**1.** Abre **File → Open Folder** y selecciona `/home/coder/project`. Esa ruta corresponde a `/srv/docker/code-server/projects` en la Raspberry.  
**2.** Usa el explorador de archivos de la izquierda para crear carpetas y archivos. Los cambios se guardan directamente en el SSD de la Pi.  
**3.** Abre la terminal integrada desde **Terminal → New Terminal**. La terminal ejecuta comandos dentro del contenedor, no en el sistema principal de la Raspberry.  
**4.** Abre **Extensions** (Ctrl+Shift+X) para buscar e instalar extensiones compatibles. Algunas extensiones pueden no estar disponibles o no funcionar en Code Server.  
**5.** Git está incluido en la imagen oficial. Para configurar el autor de tus commits, abre la terminal y ejecuta:  
```  
git config --global user.name "TU_NOMBRE"  
 git config --global user.email "TU_CORREO"  
   
```  
Puedes clonar repositorios públicos o privados en la carpeta de proyectos. Si usas claves SSH para GitHub o GitLab, guárdalas en un volumen persistente protegido; no confíes en que los archivos guardados solo dentro del contenedor sobrevivirán a su recreación.  
**Importante sobre los lenguajes:** el editor no instala automáticamente todos los compiladores e intérpretes. Para ejecutar Python, Node.js, Java, C/C++ u otro lenguaje, ese runtime debe estar instalado en el contenedor o en otro equipo al que tengas acceso. Si necesitas varios runtimes, crea una imagen personalizada con un `Dockerfile` y vuelve a construirla cuando quieras actualizarla. No instales herramientas solo dentro de un contenedor temporal esperando que sobrevivan a una recreación.  
**E.6 Herramientas de programación adicionales (opcional)**  
Si quieres ejecutar proyectos Python, Node.js y C/C++ dentro de la terminal integrada, puedes crear una imagen personalizada. Este paso instala herramientas adicionales y ocupa más espacio en disco. Si solo quieres editar archivos HTML, CSS, JavaScript o código que ejecutarás en otro equipo, puedes saltarlo.  
En `/srv/docker/code-server`, crea un archivo llamado `Dockerfile`:  
```  
nano Dockerfile  
   
```  
Pega:  
```  
FROM ghcr.io/coder/code-server:4.146.0  
   
 USER root  
 RUN apt-get update \  
     && apt-get install -y --no-install-recommends \  
        python3 python3-pip python3-venv \  
        nodejs npm \  
        build-essential \  
     && rm -rf /var/lib/apt/lists/*  
 USER coder  
   
```  
En `docker-compose.yml`, dentro del servicio `code-server`, reemplaza la línea `image: ghcr.io/coder/code-server:4.146.0` por estas dos líneas:  
```  
    build: .  
     image: minube-code-server:personalizado  
   
```  
Construye la imagen e inicia el contenedor:  
```  
docker compose build --pull  
 docker compose up -d  
 docker compose ps  
   
```  
Comprueba los runtimes:  
```  
docker exec -it code-server python3 --version  
 docker exec -it code-server node --version  
 docker exec -it code-server npm --version  
 gcc --version  
   
```  
El último comando debe ejecutarse dentro de la terminal de Code Server, o con `docker exec -it code-server gcc --version` desde la Pi. Para proyectos Python, crea un entorno virtual dentro de cada proyecto y actívalo antes de instalar paquetes:  
```  
cd /home/coder/project  
 python3 -m venv .venv  
 source .venv/bin/activate  
 python -m pip install NOMBRE_DEL_PAQUETE  
   
```  
Para proyectos Node.js, usa `npm init -y` en la carpeta del proyecto. Los paquetes instalados dentro de un entorno virtual o en la carpeta del proyecto permanecen en `projects` y entran en la copia de seguridad.  
Cuando quieras actualizar la versión base de esta imagen personalizada, cambia la versión en el `Dockerfile`, revisa las notas de la versión y vuelve a ejecutar `docker compose build --pull && docker compose up -d`.  
**E.7 Acceso desde fuera de casa mediante WireGuard**  
La opción recomendada es mantener Code Server privado:  
**1.** En el celular o portátil, activa el perfil WireGuard creado en la Fase 6.  
**2.** Abre `http://192.168.1.50:8443` en el navegador.  
**3.** Inicia sesión con la contraseña de Code Server.  
No necesitas crear reglas nuevas en el router. WireGuard ya permite llegar a la IP local de la Pi. Si usas Tailscale como Plan B por CGNAT, entra usando la IP de la Pi que tengas disponible a través de esa red privada.  
**E.8 Publicarlo opcionalmente con HTTPS mediante Nginx Proxy Manager**  
Haz esto solo si necesitas acceder al IDE sin activar la VPN. Al hacerlo, la página de inicio de sesión queda expuesta a internet, así que mantén la contraseña de Code Server y añade una segunda capa de autenticación con una **Access List** de NPM (Fase 7.7). La documentación oficial advierte que no debe exponerse Code Server a internet sin autenticación y cifrado.  
En NPM (`http://192.168.1.50:81`) crea un Proxy Host usando la receta 7.5 y estos datos:  
- **Domain Names**: `code.minube.duckdns.org`.  
- **Scheme**: `http`.  
- **Forward Hostname / IP**: `192.168.1.50`.  
- **Forward Port**: `8443`.  
- Activa **Block Common Exploits** y **Websockets Support**. Deja **Cache Assets** apagado.  
- En la pestaña **SSL**, solicita un certificado nuevo, activa **Force SSL** y **HTTP/2 Support**. Activa HSTS solo después de comprobar que el dominio abre bien por HTTPS.  
- En **Access List**, selecciona la lista de acceso que creaste con la sección 7.7. Mantén también la contraseña propia de Code Server.  
En la pestaña **Advanced** puedes añadir:  
```  
proxy_read_timeout 3600s;  
 proxy_send_timeout 3600s;  
   
```  
Guarda y prueba `https://code.minube.duckdns.org` desde datos móviles. WebSockets debe estar activado para que el editor y la terminal se comuniquen correctamente con el servidor.  
No abras ni reenvíes el puerto 8443 en el router. Desde internet el tráfico debe entrar por los puertos 80/443 que ya usa NPM, y NPM debe enviar las peticiones al puerto 8443 de la red local. Si no necesitas acceso público, no crees este Proxy Host: usa WireGuard.  
**E.9 Copias de seguridad y restauración**  
No tienes que modificar `/usr/local/bin/backup-nube.sh`. El script de la Fase 11 ya copia `/srv/docker` completo y solo excluye las bases de datos de Nextcloud e Immich. Por tanto, incluirá:  
- tus proyectos de `/srv/docker/code-server/projects`;  
- la configuración y contraseña de Code Server;  
- las extensiones y preferencias guardadas en `/srv/docker/code-server/local`;  
- el `Dockerfile` y el `docker-compose.yml`, si los creaste.  
La contraseña del IDE queda dentro de un archivo de configuración. Como el repositorio restic está cifrado, conserva la contraseña del repositorio fuera de la Pi y protege el disco de copias (Fase 11.2). No excluyas `/srv/docker/code-server` del respaldo.  
Si necesitas restaurarlo, recupera `/srv/docker/code-server` desde restic, devuelve la propiedad de las carpetas al UID 1000 y levanta el servicio:  
```  
sudo chown -R 1000:1000 /srv/docker/code-server  
 cd /srv/docker/code-server  
 docker compose up -d  
   
```  
Si usabas el `Dockerfile` personalizado, ejecuta `docker compose build --pull` antes de `docker compose up -d`.  
**E.10 Mantenimiento, cambio de contraseña y eliminación**  
Para revisar y actualizar el contenedor que usa la imagen oficial sin personalizar:  
```  
cd /srv/docker/code-server  
 docker compose ps  
 docker compose logs --tail 100 code-server  
 docker compose pull  
 docker compose up -d  
   
```  
Si usas el `Dockerfile` personalizado, actualiza la versión base en ese archivo y reconstruye la imagen con `docker compose build --pull` en lugar de limitarte a descargar la imagen.  
Para cambiar la contraseña, edita `config/config.yaml`, cambia el valor de `password`, guarda el archivo con permisos `600` y reinicia:  
```  
sudo chmod 600 /srv/docker/code-server/config/config.yaml  
 cd /srv/docker/code-server  
 docker compose restart  
   
```  
Para detener el servicio sin borrar tus proyectos:  
```  
cd /srv/docker/code-server  
 docker compose down  
   
```  
Si decides eliminarlo definitivamente, primero guarda una copia de tus proyectos. Después de `docker compose down`, borrar `/srv/docker/code-server` elimina también proyectos, extensiones, configuración y contraseña:  
```  
sudo rm -rf /srv/docker/code-server  
   
```  
**Comprobación del Anexo E**  
- `uname -m` muestra `aarch64` y Docker pudo descargar la imagen ARM64.  
- `docker compose ps` muestra `code-server` en ejecución.  
- Puedes iniciar sesión en `http://192.168.1.50:8443` desde la red local.  
- Abriste `/home/coder/project` y creaste un archivo de prueba que sigue ahí después de reiniciar el contenedor.  
- Desde fuera de casa puedes entrar con WireGuard activado.  
- Si publicaste `code.minube.duckdns.org`, HTTPS funciona, WebSockets está activo y la Access List protege el acceso.  
- El puerto 8443 no está reenviado en el router.  
- La copia restic incluye `/srv/docker/code-server` y probaste recuperar un proyecto.  
