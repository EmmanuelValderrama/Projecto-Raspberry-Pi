**Plan de implementación de una nube personal en una Raspberry Pi**  
*Nextcloud, Immich, Navidrome, WireGuard, páginas web, proxy inverso, HTTPS, copias de seguridad y servicios opcionales.*  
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
   +-----+------------------+--------------------+-------------------+  
   v                        v                    v                   v  
  cloud.minube...        fotos.minube...      musica.minube...    blog.minube...  
  Nextcloud :8080        Immich :2283         Navidrome :4533     Webs (nginx) :8081+  
   
```  
Servicios y direcciones finales:  
- **Nextcloud** (tu Google Drive): `https://cloud.minube.duckdns.org`, puerto interno 8080.  
- **Immich** (tu Google Fotos): `https://fotos.minube.duckdns.org`, puerto interno 2283.  
- **Navidrome** (tu Spotify, solo con tu música): `https://musica.minube.duckdns.org`, puerto interno 4533.  
- **PiVPN / WireGuard** (tu VPN): UDP 51820.  
- **Nginx Proxy Manager** (el panel del proxy): `http://192.168.1.50:81`, **solo desde tu red o la VPN**.  
- **Tus webs**: `https://blog.minube.duckdns.org` (o tu dominio propio), puertos internos 8081 en adelante.  
- **IDE web Code Server** (opcional): `http://192.168.1.50:8443` desde tu red o por VPN. También puedes publicarlo con HTTPS como `https://code.minube.duckdns.org` siguiendo el Anexo E.  
Principios de seguridad que seguiremos en toda la guía:  
**1.** Solo se abren 80, 443 y 51820 (y 3478 si quieres videollamadas).  
**2.** El SSH (22) y los paneles de administración (81 del proxy, etc.) **nunca** se reenvían: solo se usan desde tu red de casa o con la VPN activada.  
**3.** Contraseñas únicas y verificación en dos pasos (2FA) en Nextcloud e Immich. Navidrome no tiene 2FA: protégelo con una contraseña fuerte y, si lo publicas, con HTTPS.  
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
- **Fase 10**: Navidrome: tu música, una alternativa a Spotify.  
- **Fase 11**: páginas web propias: instalación y tutorial.  
- **Fase 12**: copias de seguridad (incluye una copia extra en TeraBox).  
- **Fase 13**: seguridad final.  
- **Fase 14**: mantenimiento, actualizaciones, protección contra apagones (UPS) y arranque automático.  
- **Fase 15**: problemas frecuentes.  
- **Anexos**: plan B si tienes CGNAT, hoja de comandos, checklist final, una IA local opcional (Anexo D), un IDE web de código abierto opcional (Anexo E) y administración web de Docker con Portainer (Anexo F).  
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
Puertos que **NO** debes abrir jamás: 22 (SSH), 81 (panel del proxy), 8080, 2283, 4533, 8081, 8443 y similares. Esos solo se usan dentro de tu red o a través de la VPN. El puerto 8443 de Code Server no se reenvía en el router.  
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
| Usuario de Linux |  Lo eliges al grabar Raspberry Pi OS con Imager (Fase 2.2, «editar ajustes»): minúsculas, sin espacios ni acentos; evita `pi`, `admin` y `root` (ejemplo: `emmanuel`). |  `________` |  
| Usuario y contraseña del router |  Están en la etiqueta del router o te los dio tu operador. Si los cambiaste y no los recuerdas, resetea el router antes de configurar puertos y anota los nuevos. |  `________` |  
| Gestor de contraseñas |  Instala Bitwarden (en la nube) o KeePassXC (local) en tu computador y celular, crea la bóveda y protege la contraseña maestra con una frase larga. Genera contraseñas con `openssl rand -base64 24`. |  `________` |  
  
   
**Comprobación de la Fase 0**  
- Sé qué IP local tendrá la Pi.  
- Probé si tengo CGNAT y sé qué camino seguir.  
- Tengo acceso al panel de mi router (usuario y contraseña del router).  
- Entiendo qué puertos se abren y cuáles nunca.  
**FASE 1: Qué comprar y qué hacer cuando llega la Raspberry**  
**1.1 Lista de compra**  
- **Raspberry Pi 5 o Pi 4** con **4 GB de RAM como mínimo**; 8 GB es lo recomendable porque Nextcloud, Immich, Navidrome y sus bases de datos conviven en la misma máquina.  
- **Fuente de alimentación oficial** (Pi 5: 27 W USB-C; Pi 4: 15 W). Una fuente floja causa reinicios y corrupción de datos, es el error más común.  
- **Refrigeración**: disipador y ventilador o una caja con ventilación activa (el servidor trabaja 24/7).  
- **SSD** de 256 GB a 1 TB o más según tus fotos, archivos y música, más una caja/adaptador **USB 3.0 a SATA** (o una carcasa NVMe a USB si prefieres NVMe; la Pi 5 también admite NVMe con una placa HAT). Evita adaptadores muy baratos.  
- **Cable Ethernet** (Cat5e o Cat6). Mejor que el Wi-Fi para un servidor.  
- **Disco duro USB externo** (1 TB o más) para las copias de seguridad.  
- Opcional: microSD de 16 GB (solo para rescatar la Pi si algo falla) y un **UPS** pequeño para que un apagón no corrompa el disco (muy recomendable: ver la sección 14.8).  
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

El sistema se escribe con el programa oficial **Raspberry Pi Imager**. Puedes hacerlo en una **microSD** o en un **SSD conectado por USB**. Las dos rutas se explican completas por separado: elige una y síguela hasta el final.

**Cuál elegir**

| Ruta | Ventajas | Inconvenientes | Cuándo usarla |
|---|---|---|---|
| **microSD** | Sencilla y barata; no necesitas adaptador USB. | Más lenta y se desgasta con las escrituras de un servidor 24/7. | Para probar, aprender o si aún no tienes el SSD. |
| **SSD USB** | Más rápido, duradero y adecuado para Nextcloud, Immich, Navidrome y copias. | Necesitas una caja o adaptador USB 3.0. | Para la nube final; es la opción recomendada. |

En la ruta B se usa un **SSD conectado por USB**. Un pendrive USB normal también puede servir para probar (los pasos son los mismos), pero se desgasta como una microSD; para un servidor encendido todo el día, usa SSD.

La recomendación de la Fase 1 sigue valiendo: **los datos importantes viven en el SSD**. Si empiezas con microSD, úsala para instalar y probar, y pasa al SSD antes de guardar fotos, documentos o bases de datos. Si aún no hay datos, lo más limpio es repetir la ruta B desde cero.

**2.1 Descargar el Imager**

Desde `raspberrypi.com/software` instala **Raspberry Pi Imager** en tu computador (Windows, Mac o Linux). No lo instales en la Pi: se ejecuta en el computador que escribe la tarjeta o el SSD.

**2.2 Grabar el sistema: microSD o SSD USB**

**Ruta A: instalar en microSD**

**1.** Conecta la microSD a tu computador con un lector. **Se borrará todo lo que tenga.** Retira otras tarjetas o discos USB para no confundirte.

**2.** Abre Raspberry Pi Imager.

**3.** En **Dispositivo**, elige tu modelo (Pi 4 o Pi 5).

**4.** En **Sistema operativo**, elige **Raspberry Pi OS (other)** → **Raspberry Pi OS Lite (64-bit)**. Lite no trae escritorio: ahorra RAM y es lo correcto para un servidor.

**5.** En **Almacenamiento**, elige la microSD. Comprueba la capacidad y el nombre; no elijas otro disco.

**6.** Pulsa **Editar ajustes** (o el engranaje) y configura:

- **Nombre del equipo**: `nube`.
- **Usuario y contraseña**: un usuario tuyo, en minúsculas y sin espacios; no uses `pi`, `admin` ni `root`. Usa una contraseña fuerte.
- **Wi-Fi**: déjalo vacío; usaremos Ethernet.
- **Zona horaria**: `America/Bogota` (o la tuya) y teclado `latam` (o el tuyo).
- **SSH**: activa «Habilitar SSH» con contraseña. En la Fase 3 pasaremos a llaves.

**7.** Pulsa **Escribir** y espera. Si Imager ofrece **Verificar**, acéptalo. Al terminar, expulsa la microSD de forma segura.

**8.** Mete la microSD en la Pi **sin el SSD conectado**, conecta el Ethernet y la fuente. El primer arranque se explica en 2.3.

**Nota sobre la microSD:** usa una tarjeta de calidad, preferiblemente «high endurance» o A2, de 16 GB o más. Las tarjetas corrientes se desgastan con un servidor que escribe logs y bases de datos. Si vas a quedarte con SD, haz copias frecuentes y no la uses para Immich o Nextcloud a largo plazo. Si ya tienes datos en la microSD, haz una copia antes de pasarte al SSD y no la borres hasta comprobar que el SSD arranca.

**Ruta B: instalar en SSD USB (recomendada)**

**1.** Conecta el SSD a tu computador con su caja o adaptador USB 3.0. **Se borrará todo lo que tenga.** Desconecta otros discos USB para evitar elegir el equivocado.

**2.** Abre Raspberry Pi Imager.

**3.** En **Dispositivo**, elige tu modelo (Pi 4 o Pi 5).

**4.** En **Sistema operativo**, elige **Raspberry Pi OS (other)** → **Raspberry Pi OS Lite (64-bit)**.

**5.** En **Almacenamiento**, elige el SSD. Revisa dos veces la capacidad y el modelo: es el paso donde más se borra el disco equivocado.

**6.** Pulsa **Editar ajustes** (o el engranaje) y configura:

- **Nombre del equipo**: `nube`.
- **Usuario y contraseña**: un usuario tuyo, en minúsculas y sin espacios; no uses `pi`, `admin` ni `root`. Usa una contraseña fuerte.
- **Wi-Fi**: déjalo vacío; usaremos Ethernet.
- **Zona horaria**: `America/Bogota` (o la tuya) y teclado `latam` (o el tuyo).
- **SSH**: activa «Habilitar SSH» con contraseña. En la Fase 3 pasaremos a llaves.

**7.** Pulsa **Escribir** y espera. Si Imager ofrece **Verificar**, acéptalo. Al terminar, expulsa el SSD de forma segura.

**8.** Conecta el SSD al puerto **USB 3.0 azul** de la Pi **sin una microSD insertada**. Evita hubs sin alimentación y adaptadores muy baratos. Conecta el Ethernet y luego la fuente.

**9.** Espera 2-3 minutos y continúa en 2.3.

**Si la Pi no arranca desde el SSD**

La Pi 4 y la Pi 5 pueden arrancar por USB, pero la Pi 4 a veces necesita cambiar el orden de arranque. Si al encender solo ves la pantalla arcoíris o no aparece nada:

**1.** Apaga la Pi.

**2.** Graba Raspberry Pi OS en una microSD con Imager (sirve una instalación normal; solo la usarás para entrar). Necesitas una microSD para este ajuste; si no tienes, consigue una de 8 GB o más.

**3.** Arranca desde la microSD y abre una terminal.

**4.** Ejecuta `sudo raspi-config`.

**5.** Ve a **Advanced Options → Boot Order**. En la Pi 4 elige **USB Boot**; en la Pi 5 la opción puede llamarse **NVMe/USB Boot** o mostrar solo prioridad NVMe/SD.

**6.** Guarda, reinicia, apaga, retira la microSD y deja solo el SSD.

**7.** Enciende de nuevo. Si `raspi-config` no muestra una opción de USB, actualiza el firmware con `sudo rpi-eeprom-update -a`, reinicia y vuelve a intentarlo. En la Pi 5, si no hay microSD insertada, suele arrancar del USB automáticamente.

**8.** En la Pi 5 usa la fuente oficial de 27 W (5 V 5 A): con una fuente de 3 A, el arranque por USB puede quedar deshabilitado.

**2.3 Primer arranque**

**1.** Conecta **solo el medio que elegiste**: la microSD en su ranura o el SSD en un puerto USB 3.0 azul. Deja el otro desconectado para que la Pi no arranque del medio equivocado.

**2.** Conecta el cable Ethernet entre la Pi y el router.

**3.** Conecta la fuente y espera 2-3 minutos. El primer arranque expande el sistema, genera claves y configura el usuario. Puede quedarse en negro o mostrar texto: es normal.

**4.** No apagues la Pi durante el primer arranque. Cuando termine, estará en la red; búscala en 2.4.

**Si no arranca**

- **Con microSD:** comprueba que está bien insertada, vuelve a grabarla y prueba otra tarjeta. Revisa también la fuente de alimentación.
- **Con SSD:** confirma que está en un puerto USB 3.0 azul y que el adaptador es compatible. Si la Pi 4 no lo detecta, sigue el apartado «Si la Pi no arranca desde el SSD».
- **Sin monitor:** no pasa nada. Si los LEDs de la placa o del Ethernet parpadean y el router la ve en la lista de clientes, probablemente ya arrancó. Espera unos minutos y pasa a 2.4.
- **Con monitor:** si ves la pantalla arcoíris, suele ser alimentación insuficiente o medio mal grabado. Revisa la fuente oficial y vuelve a escribir el sistema.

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
- `findmnt /` muestra el medio de arranque: `mmcblk0p2` si es microSD, `sda2` si es SSD USB o `nvme0n1p2` si es NVMe. Si no coincide con el que elegiste, apaga y retira el otro medio.  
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

Un **contenedor** es un programa ya empaquetado y en ejecución. Una **imagen** es la plantilla de la que se crea el contenedor. **Docker Compose** lee un archivo `docker-compose.yml` y crea, configura y arranca todos los servicios que describes en él. Cada servicio del plan tendrá su propia carpeta con su `docker-compose.yml` y sus datos al lado: así, copiar esa carpeta es copiar el servicio completo.

**No ejecutes todos los comandos de esta sección seguidos.** Es una chuleta para consultar durante el resto del plan. Primero entiende qué hace cada uno y luego haz la práctica guiada del final.

**Dos grupos de comandos**

- **Compose** (`docker compose ...`): solo afectan a los servicios del `docker-compose.yml` de la carpeta en la que estás. Debes ejecutarlos dentro de esa carpeta, o indicar el archivo con `-f /ruta/docker-compose.yml`.
- **Generales** (`docker ...`): funcionan desde cualquier carpeta y afectan a todo Docker.

**Comandos de Compose**

| Comando | Qué hace | Cuándo lo usarás |
|---|---|---|
| `docker compose up -d` | Crea y arranca en segundo plano los contenedores del archivo. | Al instalar un servicio o después de cambiar su `docker-compose.yml`. |
| `docker compose ps` | Muestra el estado de los servicios de esa carpeta. | Para comprobar si están `running` o `restarting`. |
| `docker compose logs -f` | Muestra los registros en vivo. `Ctrl+C` sale de los logs, pero **no** detiene el servicio. | Cuando un servicio no arranca o da errores. |
| `docker compose restart` | Reinicia los contenedores sin borrarlos. | Tras cambiar una variable o un archivo de configuración. |
| `docker compose down` | Detiene y elimina los contenedores y la red de ese archivo. Los datos en carpetas se conservan. | Para desmontar un servicio o rehacerlo. |
| `docker compose pull` | Descarga la última versión de las imágenes. | Antes de actualizar. Después ejecuta `docker compose up -d`. |
| `docker compose config` | Comprueba el YAML y muestra la configuración final. | Si `up` falla por un error de sintaxis o indentación. |

Aclaraciones que evitan errores:

- `up -d` **no** actualiza una imagen que ya tienes descargada. Para actualizar de verdad: `docker compose pull` y luego `docker compose up -d`. Si quieres hacerlo en un solo paso: `docker compose up -d --pull always`.
- `down` no borra los datos que están en carpetas del host (los montajes `./algo:/ruta`). Sí elimina los contenedores y la red. `down -v` sí borra los **volúmenes** (datos que no estén en carpetas del host); no lo uses salvo que quieras borrar esos datos.
- `restart` no vuelve a leer un `docker-compose.yml` modificado. Para aplicar cambios usa `up -d`.
- El `-d` significa «en segundo plano». Sin `-d`, los logs ocupan la terminal y el servicio se detiene al cerrarla.
- En YAML la indentación es con **espacios**, nunca tabuladores. Si hay un error raro, ejecuta `docker compose config`.

**Comandos generales**

| Comando | Qué hace | Cuándo lo usarás |
|---|---|---|
| `docker ps` | Lista los contenedores en ejecución. | Para ver qué está activo y con qué nombres. |
| `docker ps -a` | Lista también los detenidos. | Para averiguar por qué un contenedor desapareció o se reinicia. |
| `docker stats` | Muestra CPU, RAM y red de cada contenedor en vivo. `Ctrl+C` sale. | Para detectar un servicio que consume demasiado. |
| `docker logs NOMBRE` | Muestra los logs de un contenedor concreto. | Cuando conoces el nombre y no estás en su carpeta. |
| `docker exec -it NOMBRE sh` | Abre una terminal dentro del contenedor. Escribe `exit` para salir. | Para inspeccionar archivos o probar una conexión. |
| `docker system df` | Muestra cuánto espacio usan imágenes, contenedores y volúmenes. | Cuando el SSD empiece a llenarse. |
| `docker image prune -f` | Borra imágenes huérfanas (las que ya no tienen etiqueta). No toca los datos ni los volúmenes. | Para liberar espacio con seguridad. |

No uses `docker system prune -a` a la ligera: borra contenedores detenidos, redes e imágenes que no estén en uso. Puede ser útil, pero revisa antes qué va a eliminar.

**Práctica guiada (5 minutos)**

Vas a crear un servicio de prueba, verlo funcionar y destruirlo. No afecta a nada de `/srv`.

**1.** Crea una carpeta temporal y el archivo:

```bash
mkdir -p ~/docker-test && cd ~/docker-test
nano docker-compose.yml
```

**2.** Pega este contenido:

```yaml
services:
  web:
    image: nginx:alpine
    container_name: prueba-nginx
    ports:
      - "8089:80"
    restart: unless-stopped
```

**3.** Levántalo y comprueba el estado:

```bash
docker compose up -d
docker compose ps
```

Debe aparecer `prueba-nginx` como `running`.

**4.** Abre la página de prueba:

```bash
curl http://localhost:8089
```

Verás el HTML de bienvenida de Nginx. Si el puerto 8089 está ocupado, cambia `"8089:80"` por otro, por ejemplo `"8099:80"`.

**5.** Mira los logs sin quedarte bloqueado:

```bash
docker compose logs --tail=20
```

**6.** Entra al contenedor, mira un archivo y sal:

```bash
docker exec -it prueba-nginx sh
ls /usr/share/nginx/html
exit
```

**7.** Reinícialo y luego desmóntalo:

```bash
docker compose restart
docker compose down
docker ps -a
```

Tras `down`, `prueba-nginx` ya no debe aparecer. Borra la carpeta de prueba:

```bash
cd ~ && rm -rf ~/docker-test
```

**Ideas clave para el resto del plan**

- `restart: unless-stopped` hace que el servicio arranque solo cuando enciendas la Pi, salvo que lo hayas detenido a propósito.
- Los datos importantes se guardan en carpetas del host mediante montajes como `./data:/config`. Por eso borrar y recrear un contenedor no borra tus archivos.
- Cada servicio vive en su carpeta dentro de `/srv/docker`. Entra en ella antes de ejecutar comandos de Compose.
- Si un contenedor se reinicia en bucle, mira `docker compose logs --tail=100` y `docker compose config` antes de tocar nada.
- Los nombres de contenedor (`container_name`) son los que usarás en `docker exec` y en los diagnósticos.

**4.4 Estructura de carpetas que vamos a crear**  
```  
/srv/docker/  
   npm/          proxy inverso (Fase 7)  
   nextcloud/    tu Drive (Fase 8)  
   immich/       tus fotos (Fase 9)  
   navidrome/     tu música (Fase 10)  
   web/          contenedores de tus webs (Fase 11)  
   code-server/  IDE web de código abierto (Anexo E)  
 /srv/www/       archivos HTML de tus webs  
 /srv/musica/    tu biblioteca de música  
   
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

En la Pi, crea la carpeta y abre el archivo:

```bash
mkdir -p ~/duckdns && cd ~/duckdns
nano duck.sh
```

Pega estas dos líneas (cambia `minube` por tu nombre, solo el nombre sin `.duckdns.org`, y `TU_TOKEN` por tu token):

```bash
#!/bin/bash
echo url="https://www.duckdns.org/update?domains=minube&token=TU_TOKEN&ip=" | curl -k -o ~/duckdns/duck.log -K -
```

La primera línea (`#!/bin/bash`) le dice a cron con qué programa ejecutar el script. La segunda es la actualización propiamente dicha.

Guarda en nano con `Ctrl+O`, Enter y `Ctrl+X`. Luego haz el script ejecutable, ejecútalo una vez y revisa el resultado:

```bash
chmod 700 duck.sh
./duck.sh
cat duck.log
```

El archivo debe decir `OK`. Si dice `KO`, revisa el nombre y el token.

**5.3 Ejecutarlo automáticamente cada 5 minutos**

DuckDNS solo actualiza tu IP cuando alguien se la envía. El script `duck.sh` hace ese trabajo una vez; el **cron** lo repite cada 5 minutos para que, si tu IP pública cambia, el dominio se actualice solo.

**1. Abre tu crontab**

```bash
crontab -e
```

La primera vez te preguntará qué editor usar. Elige **nano** (suele ser la opción 1). Si se abre `vi` por error, pulsa `Esc`, escribe `:q!` y Enter; luego ejecuta `EDITOR=nano crontab -e`.

**2. Añade la tarea al final**

Averigua la ruta absoluta de tu carpeta personal:

```bash
echo $HOME
```

Supongamos que devuelve `/home/pi`. Añade esta línea al final del archivo, sustituyendo `TU_USUARIO` por tu usuario real:

```text
*/5 * * * * /home/TU_USUARIO/duckdns/duck.sh >/dev/null 2>&1
```

Los cinco primeros campos son minuto, hora, día del mes, mes y día de la semana. `*/5` en el campo de los minutos significa «cada 5 minutos». La ruta debe ser **absoluta**; no uses `~` ni rutas relativas, porque cron no se ejecuta desde tu carpeta.

**3. Guarda y comprueba que quedó escrita**

En nano: `Ctrl+O`, Enter para confirmar y `Ctrl+X` para salir. Al salir, cron instala el archivo. Si hay un error de sintaxis, te avisa.

Comprueba que la línea está ahí:

```bash
crontab -l
```

Debe aparecer tu tarea. Esto confirma que está guardada, pero **todavía no confirma que se haya ejecutado**.

**4. Comprueba que se ejecuta de verdad**

El script escribe `duck.log` cada vez que corre. Compara la hora del archivo con la hora actual:

```bash
date
ls -l ~/duckdns/duck.log
```

Espera 5 o 6 minutos y repite. La hora de modificación de `duck.log` debe haber cambiado. Si el archivo aún no existe, espera la primera ejecución; se creará entonces. También puedes ver el contenido:

```bash
cat ~/duckdns/duck.log
```

Debe decir `OK`. Si quieres probar el script sin esperar, ejecútalo a mano:

```bash
~/duckdns/duck.sh
cat ~/duckdns/duck.log
```

**5. Si no se ejecuta**

- **`crontab -l` no muestra la línea:** no se guardó, o la guardaste con `sudo` en el crontab de otro usuario. Ejecuta `crontab -e` sin `sudo`, con tu usuario normal.
- **La ruta no existe:** comprueba con `ls -l /home/TU_USUARIO/duckdns/duck.sh`. Debe aparecer el archivo. Si tu usuario no es `pi`, usa el que devolvió `echo $HOME`.
- **El script no es ejecutable:** `chmod 700 ~/duckdns/duck.sh`.
- **El archivo tiene saltos de línea de Windows:** `sed -i 's/\r$//' ~/duckdns/duck.sh`.
- **El servicio cron está parado:** `systemctl status cron` debe decir `active (running)`. Si no, `sudo systemctl enable --now cron`.
- **Quieres ver los errores:** cambia temporalmente `>/dev/null 2>&1` por `>> /home/TU_USUARIO/duckdns/cron.log 2>&1`, guarda y revisa ese archivo con `cat`. Así verás qué falla. Cuando termines, vuelve a dejar `>/dev/null 2>&1`.
- **DuckDNS responde `KO`:** el nombre o el token están mal. Ejecuta el script a mano y revisa `duck.log`; corrige `minube` o `TU_TOKEN` en `duck.sh`.

**6. Entiende qué significa `>/dev/null 2>&1`**

Envía la salida normal y los errores a la basura. Es lo normal en una tarea que se repite cada 5 minutos: evita que cron te llene el correo. No afecta al archivo `duck.log`, que lo escribe el propio script. Si algo falla, usa el truco del punto 5 para ver los errores.

No hace falta reiniciar nada: el cron recoge el cambio al guardar. La tarea se ejecutará en el siguiente múltiplo de 5 minutos (por ejemplo, si son las 10:03, a las 10:05).

**5.4 Verificar que el nombre apunta a tu IP**  
```  
curl ifconfig.me ; echo  
 getent hosts minube.duckdns.org  
 getent hosts cloud.minube.duckdns.org  
   
```  
La primera línea es tu IP pública; las otras dos deben mostrar **esa misma IP**.  
**5.5 Reenvío de puertos en el router**

El reenvío de puertos es lo que permite que Internet llegue a tu Pi. Solo abriremos lo mínimo: **80/TCP** y **443/TCP** para el proxy inverso y **51820/UDP** para WireGuard. Todo lo demás (SSH, paneles, bases de datos, Nextcloud, Immich, Navidrome) queda cerrado y solo se alcanza desde la red local o por la VPN.

**Antes de empezar**

- La Pi debe tener ya su **reserva DHCP** (Fase 3.3) y una IP conocida, por ejemplo `192.168.1.50`. Si la IP cambia, las reglas dejan de funcionar.
- Debes haber hecho la **prueba de CGNAT** (0.4). Si tu operador usa CGNAT, el reenvío no funcionará: pasa al Anexo A.
- Ten a mano el usuario y la contraseña del router (hoja de datos, 0.5).
- Comprueba que el router no está usando los puertos 80 o 443 para su propio panel remoto. Si es así, cámbialo o desactívalo; si no puedes, tendrás que usar el desafío DNS de Let's Encrypt (7.8) y renunciar al 80.

**Qué te va a pedir el router**

| Campo (puede llamarse...) | Qué poner |
|---|---|
| Nombre / Servicio | `HTTP-nube`, `HTTPS-nube`, `WireGuard-nube` |
| Puerto externo / WAN / Servicio | 80, 443 o 51820, según la regla |
| Puerto interno / LAN / Local | El mismo: 80, 443 o 51820 |
| IP interna / Destino / Servidor | `192.168.1.50` (tu IP reservada) |
| Protocolo | TCP para 80 y 443; UDP para 51820; TCP y UDP para 3478 |
| Origen / Source | Cualquiera (`Any`), si te lo pregunta |
| Estado | Activado / Enabled |

**Las reglas que debes crear**

| Nombre | Puerto externo | Protocolo | IP interna | Puerto interno | Para qué |
|---|---|---|---|---|---|
| HTTP | 80 | TCP | 192.168.1.50 | 80 | Validar el dominio y redirigir a HTTPS |
| HTTPS | 443 | TCP | 192.168.1.50 | 443 | Tus servicios con candado |
| WireGuard | 51820 | UDP | 192.168.1.50 | 51820 | VPN |
| Nextcloud Talk (opcional) | 3478 | TCP y UDP | 192.168.1.50 | 3478 | Videollamadas |

Si tu router no permite elegir TCP y UDP en la misma regla, crea dos reglas para el 3478.

**Paso a paso**

**1.** Entra al panel del router desde un equipo de tu red. La dirección suele ser `192.168.1.1` o `192.168.0.1`.

**2.** Busca la sección de reenvío. Los nombres cambian: «Port Forwarding», «Reenvío de puertos», «Virtual Server», «Servidores virtuales», «NAT» o «Redirección de puertos». No es lo mismo que «Port Triggering» (disparo de puertos), que no sirve para este caso.

**3.** Crea la regla **HTTP**: nombre, puerto externo 80, IP interna `192.168.1.50`, puerto interno 80, protocolo TCP, origen cualquiera, activada.

**4.** Repite con **HTTPS** (443/TCP) y **WireGuard** (51820/UDP). Si vas a usar Talk, añade el 3478.

**5.** Guarda y aplica. Algunos routers piden reiniciar; espera a que vuelva y entra de nuevo.

**6.** Verifica que las cuatro reglas (o tres, si no usas Talk) aparecen **activadas** y apuntan a la IP correcta. Si el router permite ver un resumen, compruébalo ahí.

**7.** Anota las reglas en [`HOJA_DE_DATOS.md`](HOJA_DE_DATOS.md), sección 2.1, con fecha. Si algún día cambias de router, te ahorrará reconstruirlas de memoria.

**Cómo comprobar que funciona (y por qué ahora puede fallar)**

En esta fase todavía no hay ningún servicio escuchando en los puertos 80 y 443: Nginx Proxy Manager se instala en la Fase 7. Por eso, si pruebas ahora desde Internet, es normal que la conexión falle o dé timeout. No significa que hayas hecho algo mal.

Lo que sí puedes comprobar ahora:

```bash
# La Pi responde en la red local
ping -c 3 192.168.1.50

# Nadie escucha todavía en 80/443 (salvo que ya hayas instalado NPM)
sudo ss -tlnp | grep -E ':80|:443'
```

Cuando termines la **Fase 6**, prueba la VPN desde **datos móviles** (no desde el Wi-Fi de casa): conecta el cliente WireGuard y comprueba que `sudo wg show` en la Pi muestra un handshake reciente. Cuando termines la **Fase 7**, prueba `https://cloud.minube.duckdns.org` también desde datos móviles. Ahí sí debe abrir con candado.

No pruebes desde un equipo conectado a tu propia red: muchos routers no permiten «NAT loopback» y el fallo sería una falsa alarma.

**Si desde fuera no abre**

- **¿La IP pública del router coincide con la que ves en `ifconfig.me`?** Si no, tienes CGNAT o doble NAT. Revisa 0.4 y el Anexo A.
- **¿La regla apunta a la IP correcta?** Si la Pi cambió de IP, la regla queda huérfana. Confirma con `hostname -I` y con la reserva DHCP.
- **¿El protocolo es el correcto?** WireGuard es **UDP**, no TCP. Es el error más común.
- **¿El puerto 80 o 443 ya está ocupado por otra regla?** Un puerto externo solo puede apuntar a un equipo. Borra o desactiva la regla vieja.
- **¿El operador bloquea el 80?** Algunos lo hacen. En ese caso, el desafío HTTP de Let's Encrypt fallará; usa el desafío DNS (7.8) y conserva el 443 para HTTPS.
- **¿El router tiene un firewall propio?** Algunos piden abrir el puerto también en «Firewall» o «Security». Si existe esa opción, crea la regla allí.
- **¿Reiniciaste el router y se perdieron las reglas?** Vuelve a aplicarlas y guarda la configuración; algunos modelos necesitan exportar la configuración para que persista.
- **¿Estás probando desde dentro de casa?** Es el caso típico de hairpin NAT. Usa datos móviles o la IP local.

**Hairpin NAT o NAT loopback**

Desde dentro de tu red, es posible que `https://cloud.minube.duckdns.org` no abra aunque el reenvío esté bien: el router no sabe «dar la vuelta» y volver a entrar por el 443. Soluciones:

- Prueba desde datos móviles.
- Desde casa, usa `http://192.168.1.50:8080` (Nextcloud) o la IP local que corresponda.
- Si tu router tiene una opción «NAT loopback», «NAT reflection» o «Hairpin NAT», actívala.

**Doble NAT y CGNAT**

- **Doble NAT:** hay dos routers en cadena (por ejemplo, el módem del operador y tu router). Debes reenviar los puertos en los dos, o poner el primero en **modo puente** para que solo mande el segundo. Si no, el tráfico se queda en el primer router.
- **CGNAT:** tu router no tiene una IP pública real, sino una dirección privada compartida. Ningún reenvío funcionará. El Anexo A explica las alternativas (Cloudflare Tunnel o Tailscale).

**Seguridad**

- Abre **solo** 80/TCP, 443/TCP y 51820/UDP. Si usas Talk, añade 3478/TCP y 3478/UDP.
- **Nunca** reenvíes 22 (SSH), 81 (panel de NPM), 8080 (Nextcloud), 2283 (Immich), 8081 (webs) ni 8443 (Code Server). Esos servicios se usan por la VPN o desde la red local.
- No pongas la Pi en la **DMZ**. La DMZ abre todos los puertos del equipo.
- No actives **UPnP** para que las aplicaciones abran puertos solas. Las reglas deben ser manuales y conocidas.
- Cambia la contraseña por defecto del router y desactiva la administración remota desde Internet si no la usas.
- Mantén el firmware del router actualizado.

**Lista de comprobación de 5.5**

- [ ] 80/TCP apunta a `192.168.1.50:80`.
- [ ] 443/TCP apunta a `192.168.1.50:443`.
- [ ] 51820/UDP apunta a `192.168.1.50:51820`.
- [ ] 3478/TCP y UDP solo si usarás Nextcloud Talk.
- [ ] No hay reglas para 22, 81, 8080, 2283, 4533, 8081 ni 8443.
- [ ] DMZ y UPnP desactivados.
- [ ] Reglas anotadas en la hoja de datos.
- [ ] Prueba real pendiente para la Fase 7 (o para la Fase 6 en el caso de WireGuard).

**Comprobación de la Fase 5**  
- `cat ~/duckdns/duck.log` dice `OK`.  
- `crontab -l` muestra la tarea de DuckDNS y `duck.log` se actualiza cada 5 minutos.  
- `getent hosts cloud.minube.duckdns.org` devuelve tu IP pública.  
- Las reglas de reenvío existen, están activadas y apuntan a la IP correcta.  
- La prueba real de 80/443 se hace en la Fase 7; la de WireGuard, en la Fase 6.  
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
**4.** Antes de ejecutar la importación, **pide a tu agente de IA que consulte el README de immich-go** en `https://github.com/simulot/immich-go`. La sintaxis cambia entre versiones y un comando copiado de un tutorial antiguo puede fallar o subir las fotos sin metadatos. Si el agente no tiene acceso a Internet, debe pedirte que le pegues el README (o el enlace) y confirmar la sintaxis de la versión que tienes instalada; no debe inventar los parámetros. No confundas este README con el de este proyecto: aquí hace falta el de **immich-go**.

**Instrucción para el agente:** si estás ayudando con este paso, pide al usuario el README de immich-go (o el enlace) y confirma la sintaxis de la versión instalada antes de proponer el comando. No supongas la versión ni inventes parámetros.

Comprueba la versión y la ayuda integrada:

```bash
immich-go --version
immich-go upload from-google-photos --help
```

Con la sintaxis confirmada para tu versión, ejecuta desde la carpeta donde están los ZIP:

```bash
immich-go upload from-google-photos \
  --server=https://fotos.minube.duckdns.org \
  --api-key=TU_CLAVE \
  takeout-*.zip
```

- Sustituye `TU_CLAVE` por la clave del paso 2. No la pegues en capturas ni en chats públicos.
- Si el comando pide confirmación, lee qué va a subir antes de aceptar.
- La primera importación puede tardar horas; deja el computador encendido y con buena conexión. Verás el progreso y un resumen al final.
- Si se interrumpe, vuelve a ejecutarlo: Immich compara las huellas de los archivos y no debería duplicar las fotos ya subidas. Si tienes dudas, prueba primero con un ZIP pequeño.
- Si falla con `401` o `403`, la clave API es incorrecta o caducó: crea otra en Immich.
- Si falla con un error de conexión, comprueba el nombre del servidor y que `https://fotos.minube.duckdns.org` abra con candado.
- Si las fechas o los álbumes salen mal, asegúrate de usar los ZIP originales de Takeout, sin descomprimir ni renombrar archivos.

Si no usas immich-go, puedes arrastrar las carpetas directamente a la web de Immich, pero perderás parte de las fechas y los álbumes. Para una biblioteca grande, usa immich-go.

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
**Copias de seguridad propias de Immich.** Por defecto Immich guarda copias diarias de su base de datos dentro de `library/backups`. Verifica en **Administración → Configuración** que la copia esté activa. En la Fase 12 copiaremos toda la carpeta `library` a un disco externo.  
**Comprobación de la Fase 9**  
- `https://fotos.minube.duckdns.org` abre con candado.  
- La app del celular inició sesión y subió una foto de prueba.  
- Ves esa foto en la web.  
- Las tareas de **Administración → Tareas** avanzan sin errores.  
- La temperatura de la Pi se mantiene por debajo de 75 C mientras procesa.  
**FASE 10: Navidrome (tu Spotify)**  
**10.1 Qué es y qué esperar**  
Navidrome es un servidor de música autoalojado: una alternativa a Spotify para **tu propia biblioteca**. Guarda tus canciones en la Pi y te deja escucharlas desde el navegador, el celular o el computador, con listas, favoritos, carátulas y enlaces para compartir. No tiene el catálogo de Spotify ni lo descarga: funciona con música que ya es tuya (CDs copiados, compras digitales, Bandcamp, música libre). Bajar canciones de Spotify o de otros servicios por medios no oficiales va contra sus términos; esta guía no lo cubre.

Qué ofrece:
- Interfaz web, apps para Android/iOS y clientes de escritorio compatibles con **Subsonic/OpenSubsonic**.
- Listas de reproducción, favoritos, radio por internet, scrobbling opcional a Last.fm/ListenBrainz y enlaces públicos.
- Transcodificación al vuelo para ahorrar datos en el celular.
- Es ligero: para una biblioteca doméstica consume del orden de 100-300 MB de RAM. La CPU sube solo cuando convierte formatos para un cliente.

Lo que no hace: no graba audio, no elimina archivos, no organiza la música por sí solo y no corrige etiquetas. Eso se hace antes de copiar la música, con un editor de etiquetas.

**10.2 Prepara la música y las etiquetas**  
Navidrome ordena por las **etiquetas** de cada archivo (artista, álbum, título, pista, año), no por el nombre de las carpetas. Si las etiquetas están mal, verás álbumes duplicados o desordenados.
- Formatos habituales: FLAC, MP3, AAC/M4A, OGG/Opus y WAV. FLAC suena igual que el original pero ocupa más; MP3/AAC ahorran espacio.
- Para una biblioteca grande, usa esta estructura: `/srv/musica/Artista/Álbum/01 - Título.flac`.
- Cada álbum debería tener una carátula `cover.jpg` (o la imagen incrustada en los archivos).
- Para corregir etiquetas: **MusicBrainz Picard** (gratis, multiplataforma) o **Mp3tag** (Windows). Revisa que el artista del álbum y el artista de la pista no estén intercambiados.
- Evita archivos sueltos con nombres como `track01.mp3` sin etiquetas: Navidrome los mostrará como «Unknown Artist».

**10.3 Crear las carpetas y dar permisos**  
```
sudo mkdir -p /srv/docker/navidrome/data /srv/docker/navidrome/backups /srv/musica
sudo chown -R TU_USUARIO:TU_USUARIO /srv/docker/navidrome /srv/musica
id -u
id -g
```
Anota los dos números que devuelven `id -u` e `id -g` (normalmente `1000` y `1000`). El contenedor se ejecutará con ese UID/GID para poder escribir en `data` y `backups` y leer `/srv/musica`. Si tu usuario no es el 1000, cambia el valor en el compose del paso siguiente.

Si la música está en un disco externo, móntalo en `/srv/musica` y añade la línea correspondiente a `/etc/fstab` con `nofail` (igual que en la Fase 12.1 para el disco de copias). No guardes la música solo en la microSD.

**10.4 Crear el docker-compose.yml**  
```
cd /srv/docker/navidrome
nano docker-compose.yml
```
Contenido:
```yaml
services:
  navidrome:
    image: navidrome/navidrome:latest
    container_name: navidrome
    user: "1000:1000"
    ports:
      - "4533:4533"
    restart: unless-stopped
    environment:
      ND_LOGLEVEL: info
      ND_SCANNER_SCHEDULE: "@every 1h"
      ND_SESSIONTIMEOUT: 24h
      ND_ENABLEINSIGHTSCOLLECTOR: "false"
      ND_ENFORCENONROOTUSER: "true"
      ND_BACKUP_PATH: /backup
      ND_BACKUP_SCHEDULE: "30 2 * * *"
      ND_BACKUP_COUNT: 7
    volumes:
      - "./data:/data"
      - "./backups:/backup"
      - "/srv/musica:/music:ro"
```
Qué hace cada línea:
- `user`: el UID/GID del paso 10.3. No uses `PUID`/`PGID`: la imagen oficial los ignora.
- `4533:4533`: el puerto de Navidrome. Queda en la red local y **no se reenvía** en el router; el acceso exterior va por el proxy (10.6) o por la VPN.
- `/data`: base de datos, usuarios, listas y caché. Debe ser escribible.
- `/backup`: copias automáticas de la base de datos que Navidrome hace a las 2:30 y conserva 7. Restic las recogerá después (Fase 12).
- `/music:ro`: tu biblioteca, montada en solo lectura. Navidrome nunca la modifica.
- `ND_ENABLEINSIGHTSCOLLECTOR: "false"`: desactiva la recolección anónima de estadísticas.
- `ND_ENFORCENONROOTUSER: "true"`: si el contenedor arrancara como root, se detendría. Es una red de seguridad para no ejecutarlo nunca como root.
- `ND_SCANNER_SCHEDULE`: reescanea la biblioteca cada hora, además de vigilar cambios. Si tu Pi va justa, puedes subirlo a `@every 6h` o quitarlo.

**10.5 Iniciar y crear el administrador**  
```
docker compose up -d
docker compose ps
docker compose logs -f
```
La primera vez descarga la imagen (es pequeña). Cuando los registros dejen de moverse, pulsa Ctrl+C. Abre en el navegador:
```
http://192.168.1.50:4533
```
La primera pantalla te pide crear el **usuario administrador**. Usa un nombre distinto de `admin` y una contraseña larga y única; guárdala en el gestor. Ese primer usuario es el administrador; después crea cuentas normales para el día a día.

Si la página no abre:
- `docker compose ps` debe mostrar `navidrome` como `Up`.
- `docker compose logs --tail 100` debe decir que escucha en el puerto 4533.
- Si dice `unable to open database file`, el UID del compose no puede escribir en `data`: corrige el propietario o el `user`.
- Si arranca pero la biblioteca está vacía y en los registros aparece `permission denied`, el contenedor no puede leer `/srv/musica`: revisa permisos y que el volumen esté bien escrito.

**10.6 Publicarlo con HTTPS**  
En Nginx Proxy Manager crea un Proxy Host (la receta está en 7.5):
- **Domain Names**: `musica.minube.duckdns.org`.
- **Scheme** `http`, **Forward Hostname / IP** `192.168.1.50`, **Forward Port** `4533`.
- Activa **Websockets Support** y **Block Common Exploits**.
- Pestaña **SSL**: certificado nuevo, **Force SSL**, **HTTP/2** y **HSTS**.
- Pestaña **Advanced**:
```
client_max_body_size 20M;
proxy_read_timeout 300s;
proxy_send_timeout 300s;
```
Abre `https://musica.minube.duckdns.org` y comprueba que aparece la pantalla de inicio de sesión con candado. El puerto 4533 sigue sin reenviarse en el router: solo el proxy (443) llega desde fuera.

Si prefieres no publicarlo en Internet, **no crees este Proxy Host** y entra con la VPN activada a `http://192.168.1.50:4533`. Las apps del celular también funcionan así, con la VPN encendida; es la opción más privada.

**10.7 Usuarios, biblioteca y primeros ajustes**  
**1.** Entra como administrador. En el menú de tu cuenta entra a **Admin** (o **Administration**).
**2.** En **Users**, crea una cuenta normal para ti y otra para cada persona que vaya a escuchar música. No uses la cuenta administradora a diario.
**3.** En tu perfil, abre **Personal Settings** para elegir el idioma y el tema. En **Admin** revisa las opciones de la biblioteca y del escáner; no cambies la carpeta de música, que ya está montada en `/music`.
**4.** La primera exploración de la biblioteca arranca sola. Si acabas de copiar música, busca el botón para escanear la biblioteca en la administración (o reinicia el contenedor con `docker compose restart`) para forzar un escaneo.
**5.** No hay que configurar nada especial en las apps: cualquier cliente compatible con Subsonic usa la misma URL, usuario y contraseña.

**10.8 Copiar tu música a la Pi**  
Desde Linux o macOS, con `rsync` (sustituye el usuario y la ruta):
```
rsync -av --progress ~/Música/ TU_USUARIO@192.168.1.50:/srv/musica/
```
Desde Windows, la forma más cómoda es **WinSCP** (SFTP al puerto 22, usuario `TU_USUARIO`, arrastrar las carpetas a `/srv/musica`). También puedes usar `scp` desde PowerShell:
```
scp -r "C:\Users\TU_USUARIO\Music" TU_USUARIO@192.168.1.50:/srv/musica/
```
Después de copiar, comprueba permisos y espacio:
```
ls -lh /srv/musica
df -h /srv/musica
```
Si copiaste con `sudo`, devuelve la propiedad a tu usuario:
```
sudo chown -R TU_USUARIO:TU_USUARIO /srv/musica
```
Navidrome detecta los cambios y escanea; si no, fuerza un escaneo. Para bibliotecas grandes, la primera exploración puede tardar varios minutos y consumir CPU; es normal.

**10.9 Apps y uso diario**  
**Web.** La interfaz de Navidrome ya es un reproductor completo: biblioteca, álbumes, artistas, canciones, listas, favoritos y radio. Arriba tienes el buscador; abajo, el reproductor.
**Android.** Funcionan **Symfonium** (de pago, muy pulido), **Subtracks** (gratis y de código abierto), **Navic** y muchos clientes Subsonic. Busca «Subsonic» en Play Store o F-Droid.
**iPhone/iPad.** **play:Sub** (de pago), **substreamer** (gratis) o **Amperfy** (código abierto). En App Store busca «Subsonic».
**Computador.** **Feishin** (código abierto, Windows/macOS/Linux) o **Supersonic**. También puedes usar la web.
**Configuración en la app:**
- **Servidor**: `https://musica.minube.duckdns.org` (o `http://192.168.1.50:4533` si usas solo VPN).
- **Usuario y contraseña**: los de tu cuenta normal, no la de administrador.
- Algunas apps piden «Subsonic URL» o «Server URL»; no añadas `/music` ni barras extra.
- Activa **descargas sin conexión** para los álbumes que quieras llevar en el celular.
- En datos móviles, limita la calidad (por ejemplo 192-256 kbps) para no gastar el plan; Navidrome convierte el FLAC al vuelo.
**Listas y favoritos.** En la web, pulsa el corazón para favoritos y usa **+** para añadir a una lista. Las listas se sincronizan con las apps compatibles.
**Compartir.** En el menú de un álbum o lista, elige **Share** para crear un enlace público con caducidad. Si no quieres que cualquiera con el enlace escuche tu música, no lo compartas o desactiva las descargas.
**Scrobbling (opcional).** En tu perfil, abre **Personal Settings** y activa Last.fm o ListenBrainz para registrar lo que escuchas. No es necesario.

**10.10 Copias, seguridad y actualización**  
- **Base de datos**: `/srv/docker/navidrome/data`. Navidrome hace una copia diaria consistente de su base de datos en `/srv/docker/navidrome/backups` (2:30, conserva 7). El script de restic de la Fase 12 copia `/srv/docker` salvo la caché regenerable (`data/cache`), así que incluye la base de datos y sus copias. Para restaurar una copia, detén el servicio con `docker compose stop`, ejecuta `docker compose run --rm navidrome backup restore --backup-file NOMBRE.db` y vuelve a arrancarlo con `docker compose start`. Nunca lo hagas con el contenedor en marcha.
- **Música**: `/srv/musica`. El script de la Fase 12 también la incluye. Si tu biblioteca es enorme y puedes recuperarla de otra copia, puedes excluirla del restic para ahorrar espacio, pero entonces no estará protegida por esta nube.
- **Actualizar**: `cd /srv/docker/navidrome && docker compose pull && docker compose up -d`. La base de datos se migra sola; haz una copia antes si la actualización cambia de versión mayor. Revisa las notas en `github.com/navidrome/navidrome/releases`.
- **Seguridad**: Navidrome no tiene 2FA nativo. Usa una contraseña única y larga, HTTPS y, si quieres máxima privacidad, no lo publiques y accede por VPN. No reenvíes el puerto 4533. El límite de intentos de login viene activado por defecto (`ND_AUTHREQUESTLIMIT`); no lo desactives. Opcional: antes del primer arranque puedes definir `ND_PASSWORDENCRYPTIONKEY` con una frase larga y única (guardada en el gestor); si la cambias después, las contraseñas existentes dejarán de funcionar.
- **Legal**: usa música que hayas comprado o que tenga licencia libre. No descargues catálogos de Spotify ni de otros servicios con herramientas no oficiales.

**Comprobación de la Fase 10**  
- `https://musica.minube.duckdns.org` abre con candado (o `http://192.168.1.50:4533` con la VPN).
- Creaste el administrador y al menos un usuario normal.
- La biblioteca muestra tus álbumes con carátulas y las canciones suenan en la web.
- Una app del celular inició sesión y descargó un álbum para escucharlo sin conexión.
- `cd /srv/docker/navidrome && docker compose ps` muestra `navidrome` en `Up`.
- La copia diaria de Navidrome existe en `/srv/docker/navidrome/backups` (puede tardar hasta las 2:30; puedes crearla a mano con `docker compose run --rm navidrome backup create`).

**FASE 11: Tus propias páginas web**  
**11.1 Cómo funciona**  
Cada sitio web que publiques tiene tres piezas:  
**1. Una carpeta** con sus archivos (`/srv/www/nombre`).  
**2. Un contenedor Nginx** muy liviano que sirve esa carpeta en un puerto interno (8081, 8082, 8083...).  
**3. Un Proxy Host** en Nginx Proxy Manager que asocia un nombre (`blog.minube.duckdns.org`) a ese puerto y le pone HTTPS.  
Así puedes alojar tantos sitios como quieras, todos con candado, en la misma Pi.  
**11.2 Crear tu primer sitio**  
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
**11.3 Contenedor que sirve el sitio**  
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
**11.4 Publicarlo con HTTPS**  
En Nginx Proxy Manager crea un Proxy Host (receta 7.5):  
- **Domain Names**: `blog.minube.duckdns.org`.  
- **Scheme** `http`, **Forward Hostname / IP** `192.168.1.50`, **Forward Port** `8081`.  
- Activa **Block Common Exploits**.  
- Pestaña **SSL**: certificado nuevo, **Force SSL**, **HTTP/2**, **HSTS**.  
Abre `https://blog.minube.duckdns.org` desde tu celular con datos móviles. Ya tienes una web pública.  
**11.5 Cómo subir y editar archivos**  
Opciones, de la más cómoda a la más técnica (todas desde tu red o con la VPN):  
- **FileZilla o WinSCP** (interfaz gráfica): protocolo SFTP, servidor `192.168.1.50`, puerto 22, tu usuario y tu llave o contraseña. Arrastra los archivos a `/srv/www/blog`.  
- **scp desde tu computador**: `scp -r ./mi-web/* TU_USUARIO@192.168.1.50:/srv/www/blog/`.  
- **Visual Studio Code** con la extensión «Remote - SSH»: editas los archivos de la Pi directamente.  
Los cambios se ven al instante; si no, refresca con Ctrl+F5 para saltarte la caché del navegador. No hace falta reiniciar el contenedor.  
Utilidades: `docker logs web-blog` muestra las visitas y errores del sitio; `docker compose restart blog` reinicia ese sitio.  
**11.6 Añadir más sitios**  
Para cada sitio nuevo:  
**1.** Crea su carpeta (`/srv/www/tienda`) con su `index.html`.  
**2.** En `/srv/docker/web/docker-compose.yml` copia el bloque `blog` bajo `services`, y cambia el nombre del servicio, `container_name`, el puerto externo (8082) y la ruta de la carpeta.  
**3.** Ejecuta `docker compose up -d`.  
**4.** Crea su Proxy Host en NPM con un subdominio nuevo (`tienda.minube.duckdns.org`) apuntando al puerto 8082.  
**11.7 Usar tu propio dominio (tudominio.com)**  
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
**4.** En NPM crea un Proxy Host con el nombre de tu dominio nuevo, igual que en la sección 11.4.  
**11.8 Webs con programación o gestores de contenido**  
El patrón es siempre el mismo: la aplicación corre en un contenedor, publica un puerto interno y NPM lo conecta a un nombre con HTTPS. Esto sirve para WordPress (con su base de datos MariaDB), una aplicación Node o Python, un servidor de documentación, etc. Si usas un generador de sitios estáticos (Hugo, Astro, Jekyll, Eleventy), construye el sitio en tu computador y sube la carpeta resultante a `/srv/www/...`: es la opción más segura y rápida en una Pi.  
**11.9 Seguridad de tus webs**  
- Todo por HTTPS (ya lo fuerza el proxy).  
- Un sitio estático casi no tiene superficie de ataque; un WordPress o una aplicación con formularios y login sí, y exige actualizarlo siempre.  
- Nunca subas contraseñas, claves ni archivos `.env` a la carpeta de un sitio.  
- Mantén las imágenes de Docker al día (Fase 14).  
**Comprobación de la Fase 11**  
- `curl http://localhost:8081` devuelve tu HTML.  
- `https://blog.minube.duckdns.org` abre con candado desde datos móviles.  
- Sabes subir un archivo nuevo por SFTP o `scp` y ves el cambio.  
**FASE 12: Copias de seguridad**  
Las copias son lo más importante de toda la guía: una Pi puede fallar, un SSD puede morir, un error tuyo puede borrar datos. Sin copia, tus fotos, archivos y música no están a salvo. La regla **3-2-1** dice: 3 copias de tus datos, en 2 tipos de medios distintos, y 1 copia fuera de casa.  
Nuestra estrategia: **restic** (programa de copias cifradas e incrementales) copiando todo a un **disco USB externo** cada noche, y opcionalmente a la nube cifrada.  
**12.1 Preparar el disco de copias**  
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
El disco de copias debe ser **más grande que tus datos** (fotos, archivos y música; ideal: el doble, para guardar varias versiones).  
**12.2 Instalar restic y crear el repositorio**  
```  
sudo apt install restic -y  
 sudo sh -c 'openssl rand -base64 32 > /root/.restic-pass && chmod 600 /root/.restic-pass'  
 sudo cat /root/.restic-pass  
 sudo restic init --repo /mnt/backup/restic --password-file /root/.restic-pass  
   
```  
El tercer comando muestra la contraseña del repositorio: **guárdala en tu gestor de contraseñas**. Sin ella no podrás restaurar nada.  
**12.3 El script de copia**  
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
   
 restic backup /srv/docker /srv/www /srv/musica --exclude /srv/docker/nextcloud/db --exclude /srv/docker/immich/postgres --exclude /srv/docker/navidrome/data/cache  
 restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune  
   
```  
Qué copia y por qué:  
- `/srv/docker` incluye tus archivos de Nextcloud, las fotos de Immich (`library`), los datos de Navidrome (base de datos y copias), la configuración de cada servicio y los datos del proxy (certificados incluidos).  
- `/srv/www` incluye tus páginas web.  
- `/srv/musica` incluye la biblioteca musical de Navidrome. Si es muy grande y puedes recuperarla de otra copia, puedes excluirla, pero entonces no estará protegida por esta nube.  
- Se excluyen las carpetas internas de las bases de datos (`db` y `postgres`), porque copiarlas «en caliente» puede dejarlas corruptas. En su lugar se guarda un volcado de la base de datos de Nextcloud (`nextcloud-db.sql`) y, para Immich, las copias de su base de datos que ya genera en `library/backups`. En Navidrome se excluye solo la caché (`data/cache`), que se puede regenerar; su base de datos tiene además una copia consistente en `backups/` (Fase 10.10).  
- Nextcloud pasa unos minutos en modo mantenimiento durante la copia, por eso se programa de madrugada.  
- `restic forget` conserva 7 copias diarias, 4 semanales y 6 mensuales, y borra las demás para ahorrar espacio.  
Hazlo ejecutable y pruébalo una vez a mano:  
```  
sudo chmod +x /usr/local/bin/backup-nube.sh  
 sudo /usr/local/bin/backup-nube.sh  
   
```  
La primera copia puede tardar mucho (copia todo); las siguientes solo copian lo que cambió.  
**12.4 Programarla cada noche**  
```  
sudo crontab -e  
   
```  
Añade:  
```  
0 3 * * * /usr/local/bin/backup-nube.sh >> /var/log/backup-nube.log 2>&1  
   
```  
**12.5 Verificar y restaurar (haz esta prueba una vez)**  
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
**12.6 La copia fuera de casa (opcional, muy recomendable)**  
Para cumplir el «1 fuera de casa», restic puede copiar cifrado a un servicio externo (Backblaze B2, S3, otro servidor por SFTP). Como los datos salen cifrados, el proveedor no puede leerlos. Es la protección contra incendio, robo o un fallo eléctrico que dañe la Pi y el disco a la vez. Consulta la documentación de restic (`restic.readthedocs.io`) para el repositorio que elijas y programa un segundo `restic backup` hacia él. Si quieres usar TeraBox como copia adicional, mira la sección 12.8 (no es oficial, así que no debe ser tu única copia fuera de casa).  
**12.7 Copias de la VPN**  
Ejecuta `pivpn -bk` de vez en cuando y guarda el resultado en un lugar seguro: contiene la configuración de WireGuard y tus clientes.  
**12.8 Copia extra en TeraBox (opcional, no oficial)**  
TeraBox no ofrece una API oficial ni programa para Linux en la Pi, así que esto funciona con una versión **modificada** de rclone que se autentica con la cookie de tu sesión. Es una solución válida como copia **adicional**, pero frágil: la cookie caduca y el código lo mantienen terceros. **No la uses como única copia fuera de casa**; sigue siendo recomendable el disco USB (12.1) y, si puedes, un servicio con soporte oficial (12.6).  
Para no depender de TeraBox, la estrategia es: restic sigue guardando todo en el disco USB (como hasta ahora) y, al terminar, rclone **replica esa carpeta ya cifrada** a TeraBox. Así restic nunca trabaja directamente sobre un servicio inestable, y TeraBox solo recibe datos cifrados.  
**Paso 1: instalar rclone con soporte TeraBox.** El rclone oficial no incluye TeraBox. Existen versiones modificadas, por ejemplo el proyecto `gulp79/rclone-extra` en GitHub, que añade un backend `terabox`. Descarga solo desde la página oficial del proyecto el binario para tu Pi (Linux `arm64`; compruébalo con `uname -m`, debe decir `aarch64`) o compílalo siguiendo su README, y colócalo en el sistema:  
```  
uname -m  
 sudo install -m 755 ./rclone /usr/local/bin/rclone  
 rclone version  
   
```  
Es software de terceros que correrá como administrador y verá tu cookie: instálalo solo de su fuente oficial.  
**Antes de seguir, confirma que existe una versión para tu Pi** (Linux `arm64`, es decir, Raspberry Pi OS de 64 bits) en la página de Releases del proyecto. No se pudo verificar al escribir esta guía y esas versiones modificadas cambian con el tiempo. Si no hay binario para `arm64`, tendrás que compilarlo desde el código fuente siguiendo su README o dejar TeraBox de lado: la copia en el disco USB de la sección 12.1 no depende de esto.  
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
**Paso 4: automatizarlo.** Edita el script de la sección 12.3 (`sudo nano /usr/local/bin/backup-nube.sh`) y añade **al final**:  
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
Sin la contraseña del repositorio restic (Fase 12.2) esa copia es inútil: confirma que está en tu gestor de contraseñas.  
**Comprobación de la Fase 12**  
- `restic snapshots` muestra al menos una copia.  
- Probaste restaurar un archivo a `/tmp/restauracion`.  
- La contraseña de restic está en tu gestor de contraseñas.  
- El cron nocturno está programado y `/var/log/backup-nube.log` no muestra errores.  
- (Si usas TeraBox) `sudo rclone lsd terabox:` responde y `/var/log/backup-terabox.log` no muestra errores.  
**FASE 13: Seguridad final**  
Hasta aquí todo funciona. Esta fase lo endurece y verifica que desde internet solo se vea lo que debe verse.  
**13.1 Firewall (UFW) para lo que corre directamente en la Pi**  
UFW protege el SSH y WireGuard, que corren directamente en la Pi. **No protege los puertos que publica Docker** (8080, 2283, 4533, 81, 8081...): Docker los gestiona por su cuenta y se salta las reglas de UFW. Para esos puertos, incluidos los 8443 de Code Server, tu protección real es que el router **no los reenvía** (Fase 5.5). Aun así, UFW es una capa útil.  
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
**13.2 Comprobar desde fuera qué puertos están abiertos**  
Desde una red **distinta a la de tu casa** (datos móviles compartidos a un computador, o la red de un amigo), usa un escáner de puertos en línea o `nmap` sobre tu dominio:  
```  
nmap -Pn -p 22,80,81,443,2283,4533,8080,8081,8443,51820 minube.duckdns.org  
   
```  
Resultado esperado: 80 y 443 abiertos. El 51820 aparecerá como «filtrado» o «abierto|filtrado» porque es UDP (para UDP `nmap` necesita `-sU` y sudo, y aun así es poco fiable; la prueba real de la VPN es el handshake de la Fase 6.6). Los puertos 22, 81, 2283, 4533, 8080, 8081 y 8443 deben aparecer **cerrados o filtrados**. Si publicaste Code Server mediante NPM, desde internet solo debe verse el 443 del proxy, nunca el 8443 directo. Si alguno aparece abierto, revisa las reglas del router y elimina el reenvío.  
**13.3 Endurecer el acceso**  
- **SSH**: ya tienes solo llaves (Fase 3.5). No reenvíes nunca el 22.  
- **Contraseñas únicas**: cada servicio con su contraseña, todas en el gestor.  
- **2FA** activo en Nextcloud (Fase 8.7). Immich también permite activarlo desde la configuración de tu cuenta si tu versión lo ofrece. Navidrome no tiene 2FA nativo: usa una contraseña única y, si quieres máxima protección, accede solo por VPN.  
- **Cuentas separadas**: administrador para administrar, usuario normal para el día a día.  
- **Registro de cambios**: en NPM, **Audit Log** muestra quién cambió qué.  
- **Archivos** `.env`: contienen tus contraseñas. Protégelos: `chmod 600 /srv/docker/nextcloud/.env /srv/docker/immich/.env`.  
**13.4 Revisar registros de vez en cuando**  
```  
sudo journalctl -p err -b          # errores del sistema desde el último arranque  
 sudo journalctl -u ssh --since today  
 cd /srv/docker/nextcloud && docker compose logs --tail 100 app  
   
```  
Señales de alarma: muchos intentos fallidos de inicio de sesión que no son tuyos, clientes de la VPN que no reconoces en `pivpn list`, o certificados o hosts en NPM que no creaste.  
**13.5 Si sospechas que alguien entró**  
**1.** Desconecta la Pi de la red (quita el cable Ethernet).  
**2.** Cambia las contraseñas de Nextcloud, Immich, Navidrome, NPM, tu router y DuckDNS (genera un token nuevo).  
**3.** Elimina todos los clientes de la VPN con `pivpn remove` y créalos de nuevo.  
**4.** Si no estás seguro de qué se tocó, reinstala desde cero (Fases 2 a 4) y restaura los datos con restic (Fase 12).  
**Comprobación de la Fase 13**  
- `sudo ufw status` muestra las reglas y está activo.  
- Desde fuera de casa solo responden 80 y 443.  
- La VPN sigue conectando con el firewall activo.  
- Los `.env` tienen permisos `600`.  
- 2FA activo en Nextcloud.  
**FASE 14: Mantenimiento y actualizaciones**  
Un servidor que no se actualiza se convierte con el tiempo en un riesgo. La buena noticia: son 15 minutos al mes.  
**14.1 Rutina recomendada**  
- **Cada semana** (1 minuto): abre tus servicios y comprueba que responden; revisa que el cron de copias dejó la copia de anoche (`tail /var/log/backup-nube.log`).  
- **Cada mes** (15 minutos): actualiza el sistema y las imágenes de Docker (14.2 y 14.3) y revisa espacio y temperatura (14.4).  
- **Cada 3 a 6 meses**: prueba restaurar un archivo desde restic (Fase 12.5), revisa tus clientes de VPN y comprueba el UPS (14.8).  
**14.2 Actualizar el sistema**  
```  
sudo apt update && sudo apt full-upgrade -y  
 sudo apt autoremove -y  
   
```  
Si se actualizó el núcleo, reinicia con `sudo reboot`. Los servicios con `restart: unless-stopped` arrancan solos.  
**14.3 Actualizar los contenedores**  
**Antes de actualizar, asegúrate de tener una copia reciente** (`sudo /usr/local/bin/backup-nube.sh`). El patrón es el mismo para cada servicio, dentro de su carpeta:  
```  
cd /srv/docker/npm && docker compose pull && docker compose up -d  
 cd /srv/docker/nextcloud && docker compose pull && docker compose up -d  
 cd /srv/docker/immich && docker compose pull && docker compose up -d  
 cd /srv/docker/navidrome && docker compose pull && docker compose up -d  
 cd /srv/docker/web && docker compose pull && docker compose up -d  
 docker image prune -f  
   
```  
Reglas por servicio:  
- **Nextcloud**: solo sube **una versión mayor cada vez** (por ejemplo, de la 30 a la 31, no de la 30 a la 32). La imagen `nextcloud:apache` sin número salta a la última mayor; para controlarlo, fija la versión en el compose (`nextcloud:31-apache`, por ejemplo) y súbela de una en una. Tras actualizar, mira **Configuración de administración → Resumen**.  
- **Immich**: antes de actualizar, lee las notas de la versión en `github.com/immich-app/immich/releases`. Si cambió el `docker-compose.yml` oficial, vuelve a descargarlo (Fase 9.2) **conservando tu** `.env`.  
- **Navidrome**: la base de datos SQLite se migra sola al arrancar. Haz una copia antes (`sudo /usr/local/bin/backup-nube.sh` o `docker compose run --rm navidrome backup create`) y revisa las notas en `github.com/navidrome/navidrome/releases`. Si quieres controlar las versiones, cambia `:latest` por una etiqueta concreta.  
- **Nginx Proxy Manager y webs**: suelen actualizarse sin pasos extra.  
- **PiVPN**: `pivpn -up`.  
Si algo falla después de actualizar: `docker compose logs --tail 100` y, si hace falta, vuelve a la versión anterior fijando su etiqueta en el compose.  
**14.4 Vigilar la salud de la Pi**  
```  
vcgencmd measure_temp       # debe estar por debajo de unos 70 °C  
 vcgencmd get_throttled      # 0x0 = todo bien; otro valor = subvoltaje o sobrecalentamiento  
 df -h /                     # espacio libre  
 free -h                     # RAM libre  
 docker stats --no-stream    # qué contenedor consume más  
   
```  
Si `get_throttled` no devuelve `0x0`, casi siempre es la fuente de alimentación o la refrigeración (Fase 1.1).  
**14.5 Salud del SSD**  
```  
sudo apt install smartmontools -y  
 sudo smartctl -a /dev/sda  
   
```  
Con algunos adaptadores USB necesitas `-d sat` (`sudo smartctl -a -d sat /dev/sda`). Fíjate en el estado general («PASSED») y en sectores reubicados o desgaste. Si el adaptador no entrega datos SMART, no es un problema grave, pero ten las copias al día.  
**14.6 Certificados y dominio**  
NPM renueva solos los certificados de Let's Encrypt. Una vez al mes entra a **SSL Certificates** y confirma que ninguno está por vencer. Si falla la renovación, casi siempre es porque el puerto 80 dejó de llegar a la Pi o el dominio ya no apunta a tu IP (revisa `~/duckdns/duck.log`).  
**14.7 Apagar y encender**  
Para apagar: `sudo shutdown -h now` y espera a que el LED verde deje de parpadear antes de quitar la corriente (Fase 1.4). Para reiniciar: `sudo reboot`. Tras un apagón, todo arranca solo; compruébalo con `docker ps`.  
**14.8 Protección contra apagones (UPS y apagado automático)**  
Un corte de luz es el peor enemigo de un servidor casero: si la Pi se apaga de golpe mientras escribe, puede corromper el sistema de archivos del SSD y las bases de datos de Nextcloud (MariaDB), Immich (PostgreSQL) y Navidrome (SQLite). Normalmente se recuperan solas, pero no hay garantía. La defensa son cuatro capas:  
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
**Que arranque sola al volver la luz.** Tras el apagado ordenado, el UPS debe cortar su salida y volver a darla cuando regrese la luz; NUT lo hace con la mayoría de modelos USB. Si en tu prueba la Pi se queda apagada, desconecta y vuelve a conectar su alimentación y revisa en el manual del UPS la opción de reinicio automático. No lo des por hecho: pruébalo. Y para que, una vez encendida, todo se reconfigure solo (servicios, dominio, VPN y copias), sigue con la sección 14.9.  
**Después de cualquier apagón** (con o sin UPS):  
```  
docker ps  
 vcgencmd get_throttled  
 df -h /  
 cd /srv/docker/nextcloud && docker compose logs --tail 50 app  
 sudo /usr/local/bin/backup-nube.sh  
   
```  
Si algún servicio no levantó, mira la sección «Tras un apagón algo no arrancó» de la Fase 15.  
**14.9 Arranque automático: que todo se reconfigure solo al volver la luz**  
**Aviso:** este script y su servicio están escritos para esta guía y no se probaron en una Pi real. Pruébalos con un reinicio (Paso 5) antes de fiarte de ellos y revisa `/var/log/post-arranque.log`.  
Cuando regresa la luz, la Pi arranca, pero eso no basta: el router también se está reiniciando (y puede tardar más que la Pi), tu IP pública puede haber cambiado, una copia pudo quedar a medias y Nextcloud pudo quedarse en modo mantenimiento. Esta sección deja todo preparado para que la Pi lo resuelva sola, sin que tengas que entrar por SSH.  
Si apagaste la Pi tú mismo con `shutdown`, no arranca hasta quitar y volver a poner la corriente: es lo normal. Esto es para cuando vuelve la luz.  
**Paso 1: lo que ya funciona solo (comprobarlo).**  
- Los servicios de Docker usan `restart: unless-stopped` (Fase 4), así que arrancan al encender. Comprueba que Docker arranca con el sistema: `systemctl is-enabled docker` debe decir `enabled`.  
- Si la Pi arranca antes que el router, espera: el sistema reintenta pedir la IP hasta que el router responda. El script de abajo también espera hasta 5 minutos a tener internet.  
- Los discos extra usan `nofail` en `/etc/fstab` (Fases 3.4 y 12.1), así que un disco que tarde o falte no bloquea el arranque.  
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
Debes ver la respuesta `OK` de DuckDNS y todos los contenedores con estado `Up`. La prueba definitiva es la del UPS (14.8): desenchufa el UPS, deja que la Pi se apague, vuelve a conectarlo y comprueba que, sin tocar nada, tus servicios abren de nuevo desde datos móviles.  
**Dos casos que el script no cubre.**  
- Si usas **coturn** (Nextcloud Talk, Fase 8.9), su `--external-ip` es fijo: si tu IP pública cambió, hay que actualizarla a mano en su `docker-compose.yml` y reiniciar el contenedor.  
- Si usas **TeraBox** (Fase 12.8), la cookie caduca por su cuenta; un apagón no la afecta, pero comprueba que sigue valiendo.  
**Comprobación de la Fase 14**  
- Sistema actualizado y sin paquetes pendientes.  
- Imágenes de Docker actualizadas y servicios funcionando.  
- Temperatura normal y `get_throttled` en `0x0`.  
- Tienes anotado en tu calendario el recordatorio mensual.  
- La Pi y el router están en un UPS (o al menos en un protector de picos) y `upsc miups ups.status` responde `OL`.  
- Probaste desenchufar el UPS y la Pi se apagó sola de forma limpia.  
- Tras `sudo reboot`, `/var/log/post-arranque.log` muestra DuckDNS en `OK` y todos los contenedores `Up`.  
**FASE 15: Problemas frecuentes**  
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
NPM no consigue hablar con el servicio. Revisa: que el contenedor esté levantado (`docker compose ps`), que el puerto en el Proxy Host sea el correcto (Nextcloud 8080, Immich 2283, Navidrome 4533, webs 8081+), que el esquema sea `http` y que la IP de destino sea la de la Pi.  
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
**Navidrome: la biblioteca está vacía o no encuentra la música**  
- `cd /srv/docker/navidrome && docker compose logs --tail 100 navidrome`. Si aparece `permission denied`, el contenedor no puede leer `/srv/musica`: `sudo chown -R 1000:1000 /srv/musica` (ajusta al UID/GID de `id -u`/`id -g`) o `sudo chmod -R a+rX /srv/musica`.  
- Confirma el montaje: `docker inspect navidrome | grep -A5 Mounts` debe mostrar `/srv/musica` en `/music`.  
- Fuerza un escaneo: `docker compose restart` o **Scan media library** en la administración.  
- Revisa que los archivos tengan etiquetas y formatos compatibles; un archivo corrupto o un formato raro puede fallar.  
**Navidrome: una canción no suena o se corta**  
- En la web, mira `docker compose logs --tail 100 navidrome`; si hay errores de `ffmpeg`, el archivo puede estar dañado o el formato no es compatible.  
- En el celular, baja la calidad a 192-256 kbps: el FLAC por datos móviles puede cortarse.  
- Si varios clientes convierten audio a la vez, la CPU de la Pi se satura; limita los streams simultáneos.  
**Navidrome: la app no conecta**  
- Usa `https://musica.minube.duckdns.org` (o `http://192.168.1.50:4533` con VPN), sin `/music` al final.  
- Comprueba que el Proxy Host apunta a `192.168.1.50:4533` y que el certificado es válido.  
- Algunas apps piden «usuario» y «contraseña»; usa la cuenta normal, no la de administrador.  
- Si cambiaste la contraseña, vuelve a iniciar sesión en la app.  
**Navidrome: álbumes duplicados o desordenados**  
- Casi siempre son etiquetas inconsistentes: revisa artista del álbum, artista de la pista, álbum y año con MusicBrainz Picard.  
- Evita tener la misma canción en dos carpetas; Navidrome la mostrará dos veces.  
- Después de corregir, fuerza un escaneo completo.  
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
 sudo du -sh /srv/docker/* /srv/www /srv/musica 2>/dev/null  
 docker system df  
 docker image prune -f  
   
```  
Lo que más crece es la librería de Immich, los archivos de Nextcloud y la música de Navidrome. Si el SSD se queda corto, es momento de uno más grande (clona o restaura con restic).  
**Tras un apagón algo no arrancó**  
Si todavía no tienes UPS, mira la sección 14.8 para que no se repita.  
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
Con el plan B **no usas** PiVPN (Fase 6) ni el reenvío de puertos (Fase 5.5): Tailscale hace de VPN y el túnel de Cloudflare hace de puerta de entrada. Lo demás (Docker, Nextcloud, Immich, Navidrome, webs, copias) sirve igual.  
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
**4.** Instala Nextcloud (Fase 8), Immich (Fase 9) y Navidrome (Fase 10) igual que en la guía. Los usuarios entran por `https://cloud.minube.duckdns.org`, `https://fotos.minube.duckdns.org` y `https://musica.minube.duckdns.org` **con Tailscale activo**. La app de Immich del celular funciona igual con esa URL.  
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
 /srv/docker/navidrome -> música, puerto 4533, https://musica.minube.duckdns.org  
 /srv/docker/web        -> contenedores de webs, puertos 8081+  
 /srv/docker/code-server -> IDE web, puerto 8443, Anexo E  
 /srv/www/<sitio>       -> archivos de cada web  
 /srv/musica            -> biblioteca de música de Navidrome  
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
- Nunca reenviar: 22, 81, 8080, 2283, 4533, 8081, 8443 y similares.  
**ANEXO C: Checklist final**  
Revisa que todo esto esté en verde antes de dar la guía por terminada.  
**Base**  
- La Pi arranca desde el SSD, con fuente oficial y buena refrigeración.  
- IP fija (`hostname -I` siempre igual) y entrada por SSH con llave.  
- Docker funciona sin `sudo` y las carpetas `/srv/docker`, `/srv/www` y `/srv/musica` existen.  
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
- `https://musica.minube.duckdns.org` abre con candado y suena un álbum de tu biblioteca.  
- `https://blog.minube.duckdns.org` abre con candado desde datos móviles.  
- Nextcloud, Immich, Navidrome y NPM tienen administrador y usuario normal separados.  
**Seguridad**  
- 2FA activo en Nextcloud y códigos de respaldo guardados.  
- Puertos 22, 81, 2283, 4533, 8080, 8081 y 8443 cerrados desde fuera.  
- `sudo ufw status` activo y los `.env` con permisos `600`.  
- Contraseñas únicas en el gestor.  
**Copias y mantenimiento**  
- `restic snapshots` muestra copias recientes.  
- Probaste restaurar un archivo y la contraseña de restic está guardada aparte.  
- Hay (o planeas) una copia fuera de casa.  
- (Opcional) La copia extra a TeraBox funciona y probaste restaurar desde ella.  
- Recordatorio mensual para actualizar sistema e imágenes.  
Si todo está marcado, tu nube personal está lista: tu propio Drive, tus fotos, tu música, tus webs y tu VPN, funcionando en una Raspberry Pi.  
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
Para cuidar la Pi: tener cargado **un solo modelo a la vez**, descargarlo de la memoria cuando no se usa, evitar usarla mientras Immich procesa muchas fotos, y vigilar con `free -h`, `docker stats` y `vcgencmd measure_temp` (Fase 14.4).  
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
Los modelos pesan varios GB y se pueden volver a descargar. Si no los excluyes, restic los copiará cada noche y los subirá también a TeraBox si usas la sección 12.8. Añade la exclusión al script de copia:  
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
Este anexo es opcional y no cambia las Fases 0 a 15. Está pensado para una sola persona y proyectos pequeños o medianos. La Pi comparte CPU y RAM entre todos los servicios: compilar proyectos grandes o ejecutar muchos servidores de desarrollo a la vez puede ralentizar Nextcloud, Immich, Navidrome y el resto de la nube.  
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
No tienes que modificar `/usr/local/bin/backup-nube.sh`. El script de la Fase 12 ya copia `/srv/docker` completo y solo excluye las bases de datos de Nextcloud e Immich (y la caché de Navidrome, que se regenera). Por tanto, incluirá:  
- tus proyectos de `/srv/docker/code-server/projects`;  
- la configuración y contraseña de Code Server;  
- las extensiones y preferencias guardadas en `/srv/docker/code-server/local`;  
- el `Dockerfile` y el `docker-compose.yml`, si los creaste.  
La contraseña del IDE queda dentro de un archivo de configuración. Como el repositorio restic está cifrado, conserva la contraseña del repositorio fuera de la Pi y protege el disco de copias (Fase 12.2). No excluyas `/srv/docker/code-server` del respaldo.  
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

**ANEXO F: Docker desde el navegador con Portainer (opcional)**  
Este anexo instala **Portainer CE**, un panel web para administrar Docker desde el navegador. Es opcional: la nube funciona sin él y no sustituye a los archivos `docker-compose.yml`. Los compose de `/srv/docker` siguen siendo la fuente de verdad; Portainer sirve para ver el estado, revisar registros, abrir una consola y hacer operaciones del día a día.

**Aviso de seguridad:** Portainer monta el socket de Docker (`/var/run/docker.sock`). Quien pueda entrar al panel puede controlar todos los contenedores y, en la práctica, ejecutar comandos como root en la Pi. Trátalo como una llave maestra: solo desde tu red o con la VPN activada.

**F.1 Qué es y qué puedes hacer**  
Portainer es una aplicación web que habla con el Docker de la Pi. Desde el navegador puedes:
- Ver los **contenedores** en ejecución y parados, con su estado, puertos y consumo.
- Abrir los **logs** de un contenedor y entrar a su **consola**.
- Arrancar, parar y reiniciar contenedores.
- Ver **imágenes**, **volúmenes** y **redes** de Docker.
- Crear y editar **stacks** (proyectos de Docker Compose).
- Consultar **eventos** y cambiar ajustes del panel.

No es Docker Desktop ni un escritorio remoto: es un panel de administración. No necesitas instalar nada en tu computador; funciona en el navegador del celular o del portátil.

**Nota de versión:** a la fecha de esta guía, Portainer CE 2.45 LTS es la línea estable de Community Edition y recibe parches de seguridad hasta mayo de 2027. Portainer 3.x es Kubernetes-first y no tiene edición CE. Para Docker en una Raspberry, 2.45 LTS es suficiente. Si lees esto mucho después, revisa el estado en `portainer.io`.

**F.2 Requisitos y recursos**  
- Haber completado las Fases 0 a 4 (sistema, Docker y carpetas).
- Recomendable: Fases 6 y 7 (VPN y proxy) para entrar desde fuera con seguridad.
- Raspberry Pi OS de 64 bits. Comprueba con `uname -m`: debe decir `aarch64`.
- El puerto **9443** libre. Compruébalo con:
  ```bash
  sudo ss -tlnp | grep 9443
  ```
  Si no devuelve nada, está libre.
- Portainer consume del orden de 100 MB de RAM en reposo. En una Pi de 4 GB con Nextcloud e Immich, cabe, pero vigila `free -h` y `docker stats`.
- No necesita una base de datos externa: guarda su configuración en `/srv/docker/portainer/data`.

**F.3 Instalar Portainer**  
Crea la carpeta y el archivo:
```bash
mkdir -p /srv/docker/portainer
cd /srv/docker/portainer
nano docker-compose.yml
```
Si `/srv` pertenece a root, usa `sudo mkdir -p` y ajusta el propietario como en la Fase 3.4.

Pega:
```yaml
services:
  portainer:
    image: portainer/portainer-ce:lts
    container_name: portainer
    restart: unless-stopped
    ports:
      - "9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/data
    environment:
      - TZ=America/Bogota
```
Qué hace cada parte:
- `ports`: publica el panel en el puerto **9443** con HTTPS. No publiques el 8000 ni el 9000; no los necesitas.
- `/var/run/docker.sock`: es el canal por el que Portainer controla Docker. Es potente y sensible.
- `./data:/data`: guarda usuarios, ajustes y credenciales en `/srv/docker/portainer/data`. Así el script de restic de la Fase 12 lo copia sin cambiar nada.
- `TZ`: pone la hora de Bogotá en los registros. Cámbiala si estás en otra zona.

Inicia y comprueba:
```bash
docker compose up -d
docker compose ps
```
Debe aparecer `portainer` en estado `Up`.

**F.4 Primer acceso**  
Desde un equipo de tu red local, o con la VPN activada, abre:
```text
https://192.168.1.50:9443
```
El certificado es autofirmado; el navegador mostrará un aviso. Acepta la excepción para continuar.

En versiones recientes, Portainer pide un **token de configuración** para crear el primer administrador. Sácalo de los registros:
```bash
docker logs portainer 2>&1 | grep setup_token
```
Copia el valor que aparece después de `setup_token=` y úsalo en la pantalla. Crea el administrador **en los primeros 5 minutos**; si el tiempo expira, reinicia el contenedor y busca el token nuevo:
```bash
docker restart portainer
docker logs portainer 2>&1 | grep setup_token
```
Consejos para la cuenta:
- No uses `admin` como nombre de usuario; elige uno menos obvio.
- Usa una contraseña de al menos 12 caracteres, única, guardada en tu gestor.
- Cuando termine el asistente, elige el entorno **local** y pulsa **Get Started**.
- Si aparece **Edge Compute**, pulsa **Skip**; no lo necesitas para una sola Pi. Si ya está activo, puedes desactivarlo en **Settings → Edge Compute**.

**F.5 Recorrido y uso diario**  
- **Dashboard**: resumen de contenedores, stacks e imágenes.
- **Containers**: lista de contenedores. Al entrar en uno tienes **Logs**, **Inspect**, **Stats**, **Console**, **Restart**, **Stop** y **Remove**.
- **Stacks**: proyectos de Docker Compose. Aquí verás los que Portainer creó; los externos aparecen como «Limited» (ver F.6).
- **Images**: imágenes descargadas. Puedes borrar las que no uses, pero revisa antes.
- **Volumes**: datos persistentes. **No borres un volumen si no sabes qué contiene**: puede ser la base de datos de Nextcloud o las fotos de Immich.
- **Networks**: redes de Docker. Normalmente no hace falta tocarlas.
- **Events**: historial de lo que pasa en Docker.
- **Settings**: autenticación, usuarios, sesiones y otras opciones.

Operaciones típicas:
- Reiniciar Nextcloud: **Containers → nextcloud-app → Restart**.
- Ver por qué un servicio no arranca: **Containers → servicio → Logs**.
- Entrar a una consola: **Containers → servicio → Console** (si la imagen tiene shell).
- Comprobar el consumo: **Containers → servicio → Stats**.
- Actualizar un servicio: no uses **Recreate** a ciegas. Entra por SSH a su carpeta y ejecuta `docker compose pull && docker compose up -d`; luego comprueba en Portainer que quedó `Up`.

**Cuidado con estas acciones:**
- **Remove volume**: borra datos. Úsalo solo si tienes copia y sabes que ese volumen ya no se necesita.
- **Prune**: elimina imágenes, redes o volúmenes sin uso. Puede borrar algo que pensabas reutilizar. Lee siempre el mensaje.
- **Kill**: corta el contenedor de golpe. Prefiere **Stop** o `docker compose down` cuando puedas.

**F.6 Qué pasa con los servicios que ya tienes**  
Portainer descubre los contenedores que ya creaste con Docker Compose, pero **no tiene el archivo compose original** de los stacks creados fuera de él. Por eso, en **Stacks** aparecerán con el aviso «This stack was created outside of Portainer. Control over this stack is limited»:
- Puedes ver los contenedores, arrancarlos, pararlos, reiniciarlos, abrir logs y consola.
- **No puedes editar el `docker-compose.yml`, las variables de entorno ni hacer prune de servicios desde el panel.**
- El stack `portainer` también puede aparecer como «Limited»; es normal, porque Portainer no se gestiona a sí mismo.

No es un error ni hay que borrar nada. La forma de trabajar sigue siendo la misma:
1. Editas el archivo en `/srv/docker/SERVICIO/docker-compose.yml` por SSH.
2. Ejecutas `docker compose up -d` dentro de esa carpeta.
3. Portainer muestra el resultado y te sirve para comprobar estado y logs.

Si algún día quieres que un stack quede gestionado por Portainer, tendrías que recrearlo desde **Stacks → Add stack** con el mismo contenido. Eso puede recrear los contenedores y, si los volúmenes o las rutas no están bien, provocar pérdida de datos. **No lo hagas sin una copia reciente y sin leer la Fase 12.** Para esta guía, lo recomendable es dejar los stacks como están y usar Portainer como panel de control.

Si creas un stack nuevo desde Portainer, su definición vivirá en la base de datos de Portainer (`/srv/docker/portainer/data`) y no en `/srv/docker`. Funciona, pero para no depender del panel guarda también una copia del YAML en `/srv/docker` o usa el flujo normal con archivos.

**F.7 Seguridad**  
- **No reenvíes el puerto 9443 en el router.** El panel debe abrirse solo desde la red local o con WireGuard/Tailscale activos.
- **UFW no filtra los puertos que publica Docker.** Aunque tengas UFW activo, la protección real del 9443 es que el router no lo reenvíe.
- Usa una contraseña larga y única, y un usuario administrador que no sea `admin`.
- En **Settings → Authentication**, revisa la duración de la sesión y el mínimo de contraseña. No desactives la autenticación.
- **Portainer CE no tiene 2FA nativo.** La protección principal es la VPN. Si decides publicarlo con NPM, añade una **Access List** (Fase 7.7) y no lo dejes abierto a Internet; para 2FA real necesitarías un proveedor externo (OAuth/LDAP), que queda fuera de este anexo.
- Desactiva **Edge Compute** si no lo usas.
- Mantén la imagen actualizada y revisa las notas de versión. El socket de Docker es equivalente a root: no instales imágenes ni stacks de sitios que no confíes.

**F.8 Copias y restauración**  
El script de la Fase 12 copia `/srv/docker`, así que incluye `/srv/docker/portainer/data` sin cambios. No tienes que modificar `backup-nube.sh`.

- La base de datos de Portainer es pequeña y se copia en caliente. Si alguna vez no restaura limpia, puedes recrear el contenedor y el usuario: **los servicios de la nube no dependen de Portainer**.
- Si quieres una copia totalmente consistente, detén Portainer antes de una copia manual (`docker compose stop`) y vuelve a levantarlo después (`docker compose up -d`).
- Para restaurar: recupera `/srv/docker/portainer` desde restic, entra en la carpeta y ejecuta `docker compose up -d`. Tus contenedores, volúmenes y stacks de otros servicios siguen intactos.
- Si creaste stacks desde Portainer, sus definiciones están en `data`; la copia las incluye. Aun así, conserva los YAML importantes fuera del panel.

**F.9 Actualizar y eliminar**  
Para actualizar:
```bash
cd /srv/docker/portainer
docker compose pull
docker compose up -d
```
La etiqueta `lts` sigue la línea de soporte a largo plazo. Si prefieres una versión exacta, cambia `:lts` por un número (por ejemplo, `:2.45.2`) y actualízalo a mano cuando quieras.

Para dejar de usar Portainer:
```bash
cd /srv/docker/portainer
docker compose down
```
Eso detiene y elimina solo el contenedor de Portainer; no toca Nextcloud, Immich, NPM ni sus volúmenes. Si además quieres borrar su configuración:
```bash
sudo rm -rf /srv/docker/portainer
```
No ejecutes `docker system prune --volumes` para «limpiar»: puede borrar datos de otros servicios.

**F.10 Alternativa: Dockge (solo si quieres editar compose desde el navegador)**  
Portainer es un panel completo, pero no edita los stacks externos. Si lo que buscas es **editar tus `docker-compose.yml` actuales** desde el navegador, puedes usar **Dockge**, más ligero y centrado en Compose.

Crea `/srv/docker/dockge/docker-compose.yml`:
```yaml
services:
  dockge:
    image: louislam/dockge:1
    container_name: dockge
    restart: unless-stopped
    ports:
      - "5001:5001"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./data:/app/data
      - /srv/docker:/srv/docker
    environment:
      - DOCKGE_STACKS_DIR=/srv/docker
      - PUID=1000
      - PGID=1000
```
Inicia con `docker compose up -d` y abre `http://192.168.1.50:5001` desde la LAN o la VPN. La primera vez te pide crear el usuario administrador.

Detalles importantes:
- Las rutas de los volúmenes deben ser **idénticas dentro y fuera** del contenedor (`/srv/docker:/srv/docker`). Si cambias una, los stacks pueden escribirse en el lugar equivocado.
- `PUID` y `PGID` deben coincidir con tu usuario (`id -u` y `id -g`; normalmente `1000`). Así los archivos que edite Dockge no quedan como root.
- Dockge detecta las carpetas de `/srv/docker` que tengan un compose y las muestra como stacks. Haz una copia con restic antes de la primera prueba y prueba primero con un stack que no sea crítico (por ejemplo, `web`).
- No uses Portainer y Dockge a la vez para editar el mismo stack: pueden pisarse los cambios.
- Dockge no ofrece 2FA en su interfaz. Aplica las mismas reglas: solo LAN/VPN, no reenviar el 5001, contraseña fuerte y revisar el mantenimiento del proyecto.

**Si algo falla**  
- **No abre el panel:** comprueba `docker compose ps`, `docker logs portainer` y que el puerto 9443 no esté ocupado. Desde fuera, confirma que la VPN está activa y que el 9443 no se reenvía.
- **El token de configuración caducó:** `docker restart portainer` y vuelve a buscarlo en los logs. Tienes 5 minutos.
- **Un stack aparece como Limited:** es lo esperado en los stacks creados fuera de Portainer. No lo borres; edita el compose en `/srv/docker`.
- **Dockge no ve un stack:** confirma que la carpeta está dentro de `/srv/docker`, que tiene un `docker-compose.yml` o `compose.yaml` y que las rutas del volumen coinciden.
- **Dockge da errores de permisos:** revisa `PUID`/`PGID` y el propietario de `/srv/docker` (`ls -ld /srv/docker`).

**Comprobación del Anexo F**  
- `docker compose ps` muestra `portainer` en ejecución.
- `https://192.168.1.50:9443` abre desde la LAN o con la VPN, y no desde datos móviles sin VPN.
- El puerto 9443 **no** está reenviado en el router.
- Ves Nextcloud, Immich, NPM y los demás contenedores en **Containers**.
- Puedes abrir los logs y la consola de un contenedor de prueba y reiniciarlo.
- `/srv/docker/portainer/data` existe y está incluido en la copia de restic.
- Entiendes que los stacks creados fuera de Portainer aparecen como «Limited» y que los compose se siguen editando en `/srv/docker`.
- (Si usas Dockge) ves tus stacks, editaste uno de prueba y confirmaste que el cambio se aplica; hiciste copia antes.  
