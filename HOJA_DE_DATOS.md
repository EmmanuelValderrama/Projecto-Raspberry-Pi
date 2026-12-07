# Hoja de datos del proyecto

Plantilla para reunir en un solo lugar los datos de tu instalación: hardware, red, dominios, servicios, copias de seguridad y mantenimiento. Rellénala a medida que avanzas por el plan.

> **Importante: no guardes secretos aquí.** No escribas contraseñas, tokens ni claves API. Anota solo **dónde están guardados** (por ejemplo, «Bitwarden → Nube → Router»). Si rellenas este archivo con datos sensibles, no lo subas a un repositorio público: añádelo a `.gitignore` o guárdalo fuera del repositorio.

**Convenciones:** sustituye `________` por tus datos. Los valores entre paréntesis son ejemplos. Actualiza la hoja al terminar cada fase.

## Resumen

| Dato | Valor |
|---|---|
| Fecha de inicio | ________ |
| Fase actual | ________ |
| Estado | ________ |
| Última actualización | ________ |
| Plan de referencia | [Plan de implementación](Plan_de_implementacion_de_nube_personal_en_Raspberry_Pi.md) |

## 1. Hardware

| Componente | Modelo / capacidad | N.º de serie o identificador | Compra / garantía | Notas |
|---|---|---|---|---|
| Raspberry Pi | ________ (Pi 4 / Pi 5) | ________ | ________ | ________ |
| RAM | ________ GB | — | — | ________ |
| Medio de arranque (SSD o microSD) | ________ GB / marca | ________ | ________ | SSD USB recomendado; microSD solo para pruebas |
| Adaptador o carcasa | ________ | ________ | ________ | USB 3.0 / NVMe |
| Fuente de alimentación | ________ W | ________ | ________ | Oficial |
| Refrigeración | ________ | ________ | ________ | ________ |
| Cable Ethernet | ________ | — | — | Cat5e / Cat6 |
| Disco de copias | ________ TB / marca | ________ | ________ | ________ |
| UPS (opcional) | ________ | ________ | ________ | ________ |
| MicroSD de rescate | ________ GB | ________ | ________ | Opcional |

## 2. Red local

| Dato | Valor | Notas |
|---|---|---|
| Proveedor de internet | ________ | ________ |
| Router: marca y modelo | ________ | ________ |
| IP del router | `________` | Ejemplo: `192.168.1.1` |
| URL del panel del router | `http://________` | ________ |
| Usuario del router (ubicación) | ________ | En el gestor de contraseñas |
| Contraseña del router (ubicación) | ________ | En el gestor de contraseñas |
| Subred y máscara | `________ / ________` | Ejemplo: `192.168.1.0/24` |
| Rango DHCP | `________` a `________` | El margen que reparte el router |
| IP reservada de la Pi | `________` | Ejemplo: `192.168.1.50` |
| MAC Ethernet de la Pi | `________` | `ip link show eth0` |
| Hostname de la Pi | `________` | Ejemplo: `nube` |
| IP pública actual | `________` | Puede cambiar; la actualiza DuckDNS |
| ¿CGNAT? | Sí / No | Fecha de la prueba: ________ |
| DNS de la red | `________` | Normalmente el router |

### 2.1 Reenvío de puertos

| Servicio | Puerto externo | Protocolo | IP interna | Puerto interno | Activo | Notas |
|---|---|---|---|---|---|---|
| HTTP | 80 | TCP | `________` | 80 | Sí / No | Let's Encrypt |
| HTTPS | 443 | TCP | `________` | 443 | Sí / No | Proxy inverso |
| WireGuard | 51820 | UDP | `________` | 51820 | Sí / No | VPN |
| Nextcloud Talk (opcional) | 3478 | TCP y UDP | `________` | 3478 | Sí / No | coturn |

### 2.2 Acceso a la Pi

| Dato | Valor | Notas |
|---|---|---|
| Usuario de Linux | `________` | El que elegiste en Imager |
| Contraseña (ubicación) | ________ | En el gestor de contraseñas |
| Ruta de la clave SSH pública | `________` | `~/.ssh/id_ed25519.pub` |
| Puerto SSH | `22` | Solo LAN o VPN |
| Fecha de la última conexión | ________ | ________ |

## 3. Dominio y DNS

| Dato | Valor | Notas |
|---|---|---|
| Proveedor de DNS | DuckDNS / otro | ________ |
| Dominio o subdominio | `________` | Ejemplo: `minube.duckdns.org` |
| Token de DuckDNS (ubicación) | ________ | En el gestor; no pegar aquí |
| Fecha de creación | ________ | ________ |
| Script de actualización | `________` | Ejemplo: `~/duckdns/duck.sh` |
| Tarea cron | `________` | Cada 5 minutos |
| Última comprobación | ________ | `getent hosts ________` |
| Dominio propio (opcional) | `________` | Registrador: ________ |
| Registros DNS | ________ | A / CNAME / DNS only |

## 4. VPN (PiVPN / WireGuard)

| Dato | Valor | Notas |
|---|---|---|
| Fecha de instalación | ________ | Fase 6 |
| Puerto y protocolo | `51820/UDP` | ________ |
| Subred de la VPN | `________` | Ejemplo: `10.8.0.0/24` |
| DNS de la VPN | `________` | ________ |
| Clientes creados | ________ | Nombre y dispositivo |
| Archivos de configuración | `________` | `~/configs/` o similar |
| Última prueba desde fuera | ________ | Handshake correcto |

## 5. Proxy inverso y HTTPS

| Dato | Valor | Notas |
|---|---|---|
| URL del panel | `http://________:81` | Solo LAN o VPN |
| Email de administración | ________ | NPM |
| Contraseña de NPM (ubicación) | ________ | En el gestor |
| Versión de NPM | ________ | ________ |
| Certificado | Let's Encrypt / comodín / otro | Caduca: ________ |
| Access Lists | ________ | ________ |

### 5.1 Proxy Hosts

| Subdominio | Destino interno | SSL | Access List | Notas |
|---|---|---|---|---|
| `cloud.________` | `http://________:8080` | Sí / No | ________ | Nextcloud |
| `fotos.________` | `http://________:2283` | Sí / No | ________ | Immich |
| `musica.________` | `http://________:4533` | Sí / No | ________ | Navidrome |
| `blog.________` | `http://________:8081` | Sí / No | ________ | Web |
| `code.________` (opcional) | `http://________:8443` | Sí / No | ________ | Code Server |
| ________ | ________ | ________ | ________ | ________ |

## 6. Servicios e inventario

### 6.1 Servicios

| Servicio | Contenedores | Carpeta compose | Datos / volúmenes | Notas |
|---|---|---|---|---|
| Nginx Proxy Manager | `npm` | `/srv/docker/npm` | `data`, `letsencrypt` | ________ |
| Nextcloud | `nextcloud-app`, `nextcloud-db`, `nextcloud-redis` | `/srv/docker/nextcloud` | `html`, `db`, `.env` | ________ |
| Immich | `immich-server`, `immich-machine-learning`, `database`, `redis` | `/srv/docker/immich` | `library`, `postgres`, `.env` | ________ |
| Navidrome | `navidrome` | `/srv/docker/navidrome` | `data`, `backups`, `/srv/musica` | Música propia |
| Web(s) | `web-________` | `/srv/docker/web` | `/srv/www/________` | ________ |
| Code Server (opcional) | `code-server` | `/srv/docker/code-server` | `config`, `local`, `projects` | ________ |
| Ollama + Open WebUI (opcional) | `ollama`, `open-webui` | `/srv/docker/ia` | `ollama`, `open-webui` | ________ |
| coturn (opcional) | `coturn` | `/srv/docker/coturn` | — | ________ |

### 6.2 Accesos y URLs

| Servicio | URL interna | URL externa | Usuario admin | Contraseña en |
|---|---|---|---|---|
| Nginx Proxy Manager | `http://________:81` | — | ________ | ________ |
| Nextcloud | `http://________:8080` | `https://cloud.________` | ________ | ________ |
| Immich | `http://________:2283` | `https://fotos.________` | ________ | ________ |
| Navidrome | `http://________:4533` | `https://musica.________` | ________ | ________ |
| Web(s) | `http://________:8081` | `https://blog.________` | — | — |
| Code Server (opcional) | `http://________:8443` | — | `coder` | ________ |
| Ollama + Open WebUI (opcional) | `http://________:8090` | — | ________ | ________ |
| coturn (opcional) | `________:3478` | — | — | ________ |

> Ajusta los nombres de contenedores y volúmenes a los de tu instalación. La columna «Contraseña en» debe apuntar al gestor, no contener la contraseña.

## 7. Copias de seguridad

| Dato | Valor | Notas |
|---|---|---|
| Herramienta | restic | ________ |
| Disco de copias | `________` | UUID: `________` |
| Punto de montaje | `________` | Ejemplo: `/mnt/backup` |
| Repositorio restic | `________` | Ejemplo: `/mnt/backup/restic` |
| Datos incluidos | `/srv/docker`, `/srv/www`, `/srv/musica` | Incluye la música de Navidrome |
| Contraseña de restic (ubicación) | ________ | Fuera de la Pi |
| Script de copia | `________` | Ejemplo: `/usr/local/bin/backup-nube.sh` |
| Programación | `________` | Cron nocturno |
| Retención | `________` | ________ |
| Registro | `________` | `/var/log/backup-nube.log` |
| Copia remota (TeraBox) | `________` | Remoto: `terabox:copias-nube` |
| Configuración de rclone | `________` | `/root/.config/rclone/rclone.conf` |
| Última copia correcta | ________ | ________ |
| Última prueba de restauración | ________ | Resultado: ________ |

## 8. Seguridad

- [ ] SSH con llave y contraseña desactivada. Fecha: ________
- [ ] UFW activo. Reglas: ________
- [ ] 2FA activo en Nextcloud. Fecha: ________
- [ ] 2FA activo en Immich (si la versión lo permite). Fecha: ________
- [ ] Navidrome con contraseña fuerte (no tiene 2FA). Fecha: ________
- [ ] Solo 80, 443 y 51820 abiertos (y 3478 si hay Talk).
- [ ] Paneles 81, 8080, 2283, 4533, 8081+ y 8443 no reenviados.
- [ ] Secretos solo en el gestor de contraseñas.
- [ ] Copias cifradas y restauración probada.
- [ ] Última revisión de seguridad: ________

## 9. Mantenimiento y cambios

| Fecha | Tarea o cambio | Resultado | Próxima fecha | Notas |
|---|---|---|---|---|
| ________ | ________ | ________ | ________ | ________ |
| ________ | ________ | ________ | ________ | ________ |

### 9.1 Tareas programadas

| Programación | Comando o script | Registro | Notas |
|---|---|---|---|
| `________` | `________` | `________` | ________ |
| `________` | `________` | `________` | ________ |

## 10. Incidencias y decisiones

| Fecha | Fase | Problema o decisión | Solución aplicada | Cómo revertir |
|---|---|---|---|---|
| ________ | ________ | ________ | ________ | ________ |
| ________ | ________ | ________ | ________ | ________ |

## 11. Pendientes

- [ ] Completar la prueba de CGNAT (Fase 0.4).
- [ ] Crear la reserva DHCP (Fase 3.3).
- [ ] Configurar el cron de DuckDNS (Fase 5.3).
- [ ] Crear los Proxy Hosts (Fase 7.5).
- [ ] Activar 2FA en Nextcloud e Immich (Fase 8.7 y 9).
- [ ] Configurar Navidrome y subir música (Fase 10).
- [ ] Programar y probar las copias de seguridad (Fase 12).
- [ ] Revisar el firewall y los puertos desde Internet (Fase 13).
- [ ] Configurar el arranque automático tras un apagón (Fase 14).
- [ ] ________

## 12. Enlaces y contactos

| Recurso | Enlace o dato |
|---|---|
| Plan de implementación | [Abrir](Plan_de_implementacion_de_nube_personal_en_Raspberry_Pi.md) |
| Manual del router | ________ |
| Soporte del operador | ________ |
| DuckDNS | https://www.duckdns.org |
| Nginx Proxy Manager | https://nginxproxymanager.com |
| Nextcloud | https://nextcloud.com |
| Immich | https://immich.app |
| Navidrome | https://www.navidrome.org |
| restic | https://restic.net |
| Gestor de contraseñas | ________ |
