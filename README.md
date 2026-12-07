# Nube personal en Raspberry Pi

Plan de implementación, en español y paso a paso, para montar una nube personal autohospedada en una **Raspberry Pi 4 o 5** con Raspberry Pi OS de 64 bits, SSD y Docker Compose.

La guía está pensada para alguien que nunca ha montado un servidor. Avanza por fases, con una comprobación al final de cada una, y cubre desde la compra del hardware hasta el mantenimiento y las copias de seguridad.

> **Documento de trabajo:** no ejecutes todo de memoria. Avanza en orden y no des una fase por terminada sin verificar su resultado. Las acciones destructivas, los cambios de red y la exposición de servicios a Internet requieren revisión.

📄 **[Abrir el plan completo](Plan_de_implementacion_de_nube_personal_en_Raspberry_Pi.md)**

---

## Qué vas a construir

| Servicio | Para qué | Dirección de ejemplo | Puerto interno |
|---|---|---|---|
| **Nextcloud** | Nube de archivos tipo Google Drive | `https://cloud.minube.duckdns.org` | 8080 |
| **Immich** | Fotos y videos tipo Google Fotos | `https://fotos.minube.duckdns.org` | 2283 |
| **Navidrome** | Tu música tipo Spotify (solo tu biblioteca) | `https://musica.minube.duckdns.org` | 4533 |
| **Nginx Proxy Manager** | Proxy inverso, HTTPS y certificados | `http://192.168.1.50:81` (solo LAN o VPN) | 81 |
| **PiVPN / WireGuard** | VPN para acceder a tu red desde fuera | UDP 51820 | — |
| **Webs propias** | Sitios estáticos servidos con Nginx | `https://blog.minube.duckdns.org` | 8081+ |
| **Code Server** (opcional) | IDE de código en el navegador | `http://192.168.1.50:8443` | 8443 |

Navidrome es una alternativa a Spotify para **tu propia música**: no incluye ni descarga el catálogo de Spotify. Sirve para tu biblioteca de discos comprados, CDs copiados o música con licencia libre.

Arquitectura simplificada:

```text
Internet
   │
   ├── 80/443 TCP ──► Nginx Proxy Manager ──► Nextcloud / Immich / Navidrome / webs
   ├── 51820 UDP ───► WireGuard (PiVPN)
   └── 3478 TCP/UDP ─► coturn (opcional, Nextcloud Talk)
```

Solo se abren los puertos **80, 443 y 51820** (y el 3478 si usarás videollamadas). El SSH y los paneles de administración se usan únicamente desde la red local o con la VPN activada.

---

## Contenido del repositorio

```text
.
├── README.md
├── LICENSE
├── HOJA_DE_DATOS.md
├── cosas para hacer.md
└── Plan_de_implementacion_de_nube_personal_en_Raspberry_Pi.md
```

- **`README.md`**: esta presentación y resumen del proyecto.
- **`LICENSE`**: licencia MIT, que cubre el contenido y los scripts de este repositorio.
- **`HOJA_DE_DATOS.md`**: plantilla para anotar hardware, IPs, dominios, servicios, copias y mantenimiento.
- **`cosas para hacer.md`**: notas y pendientes del proyecto.
- **`Plan_de_implementacion_de_nube_personal_en_Raspberry_Pi.md`**: guía completa, con comandos, archivos `docker-compose.yml`, comprobaciones y anexos.

---

## Requisitos

### Hardware

- Raspberry Pi 4 o 5 con **4 GB de RAM como mínimo** (8 GB recomendable).
- Fuente de alimentación oficial (Pi 5: 27 W USB-C; Pi 4: 15 W).
- Refrigeración: disipador y ventilador o caja con ventilación activa.
- **SSD** de 256 GB a 1 TB o más, con adaptador USB 3.0 a SATA o carcasa NVMe.
- **Alternativa para empezar:** una microSD de calidad (16 GB o más) sirve para instalar y probar; pasa al SSD antes de guardar datos. La Fase 2 explica las dos rutas.
- Cable Ethernet (Cat5e o Cat6).
- Disco USB externo para copias de seguridad.
- Opcional: UPS pequeño y microSD de rescate.

### Software y red

- Raspberry Pi OS Lite de 64 bits.
- Docker y Docker Compose.
- Dominio gratuito en DuckDNS (o un dominio propio).
- Router con reenvío de puertos y una IP pública que no esté bajo CGNAT. Si hay CGNAT, el plan incluye un **Plan B** con Tailscale y Cloudflare Tunnel.
- Gestor de contraseñas (Bitwarden, KeePassXC...).

No necesitas experiencia previa como administrador de sistemas: la guía explica qué hace cada comando y por qué.

---

## Cómo empezar

1. **Lee la Fase 0** del plan: arquitectura, IP local, dominio, puertos y prueba de CGNAT.
2. **Completa la hoja de datos** de la sección 0.5 y amplíala con [`HOJA_DE_DATOS.md`](HOJA_DE_DATOS.md).
3. **Consigue el hardware** siguiendo la Fase 1.
4. **Avanza por las fases en orden**, sin saltarte las secciones «Comprobación».
5. **No expongas paneles de administración a Internet.** Para eso está la VPN.

Los valores como `192.168.1.50`, `minube.duckdns.org` y `TU_USUARIO` son ejemplos: sustitúyelos por los tuyos antes de ejecutar los comandos.

---

## Hoja de datos

[`HOJA_DE_DATOS.md`](HOJA_DE_DATOS.md) es una plantilla para llevar el inventario del proyecto: hardware, red local, reenvío de puertos, dominio, VPN, proxy inverso, servicios, copias de seguridad, seguridad, mantenimiento e incidencias.

> **No guardes contraseñas, tokens ni claves API en ese archivo.** Anota solo dónde están guardadas. Si lo rellenas con datos sensibles, no lo subas a un repositorio público.

---

## Fases del plan

| Fase | Contenido |
|---|---|
| **0** | Arquitectura general, IP, dominio, puertos y prueba de CGNAT |
| **1** | Qué comprar y cómo armar la Raspberry |
| **2** | Instalación de Raspberry Pi OS en microSD o SSD USB |
| **3** | Configuración básica: IP fija, carpetas, SSH con llaves |
| **4** | Docker, Docker Compose y estructura de carpetas |
| **5** | DuckDNS y reenvío de puertos en el router |
| **6** | VPN con PiVPN (WireGuard) y su uso diario |
| **7** | Proxy inverso con HTTPS (Nginx Proxy Manager) |
| **8** | Nextcloud: instalación y tutorial |
| **9** | Immich: instalación y tutorial |
| **10** | Navidrome: tu música, una alternativa a Spotify |
| **11** | Páginas web propias |
| **12** | Copias de seguridad con restic (y copia extra en TeraBox) |
| **13** | Seguridad final: firewall y verificación desde Internet |
| **14** | Mantenimiento, actualizaciones, UPS y arranque automático |
| **15** | Problemas frecuentes y cómo diagnosticarlos |
| **A** | Plan B si tienes CGNAT (Tailscale + Cloudflare Tunnel) |
| **B** | Hoja de comandos útiles |
| **C** | Checklist final |
| **D** | IA local opcional (Ollama + Open WebUI) |
| **E** | IDE web opcional con Code Server |
| **F** | Administración web de Docker con Portainer |

---

## Seguridad

- Abre solo **80/TCP, 443/TCP y 51820/UDP** (y 3478 TCP/UDP si usas Nextcloud Talk).
- **Nunca** reenvíes el 22 (SSH), el 81 (Nginx Proxy Manager), el 8080, el 2283, el 4533, el 8081+ ni el 8443.
- Usa contraseñas únicas y largas, guardadas en un gestor de contraseñas.
- Activa la verificación en dos pasos (2FA) en Nextcloud e Immich. Navidrome no tiene 2FA nativo: protégelo con una contraseña fuerte y, si lo publicas, con HTTPS.
- No guardes secretos, tokens ni contraseñas en Git. Los archivos `.env` viven en el servidor.
- Mantén el sistema y los contenedores actualizados.
- Revisa los comandos destructivos antes de ejecutarlos.

---

## Copias de seguridad

Una sola Raspberry Pi es un único punto de fallo. El plan usa **restic** para copias cifradas y añade una copia remota opcional en TeraBox.

- Guarda la contraseña del repositorio restic **fuera de la Pi**.
- La copia incluye `/srv/docker`, `/srv/www` y `/srv/musica` (la música de Navidrome).
- Programa las copias automáticas y revisa los registros.
- Prueba una restauración de vez en cuando: una copia que nunca has restaurado no es una copia.

---

## Contribuciones

Este es un proyecto personal. Si encuentras un error, quieres proponer una mejora o adaptar el plan a otro hardware, abre un **issue** o un **pull request**.

Si haces un fork, cambia los marcadores de ejemplo (IP, dominio y usuario) por los de tu entorno.

Al enviar una contribución aceptas que se publique bajo la licencia MIT de este repositorio.

---

## Licencia

Este proyecto se publica bajo la **licencia MIT**. Puedes usarlo, copiarlo, modificarlo, distribuirlo y usarlo comercialmente, siempre que conserves el aviso de copyright y el texto de la licencia. Se entrega **sin garantías**.

Consulta [`LICENSE`](LICENSE) para el texto completo.

> Las marcas y nombres de terceros (Raspberry Pi, Nextcloud, Immich, Navidrome, Nginx, Docker, etc.) pertenecen a sus respectivos propietarios. La licencia cubre el contenido de este repositorio, no esos productos ni sus licencias.

---

## Aviso

Los comandos y configuraciones de este plan pueden borrar datos, cambiar la configuración de tu red o exponer servicios a Internet. Ejecútalos bajo tu responsabilidad, revisa cada paso y mantén copias de seguridad antes de hacer cambios importantes.
