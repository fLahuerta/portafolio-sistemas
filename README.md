1. **Infraestructura de Servidor Doméstico Seguro (Raspberry Pi 5)**

Despliegue y administración de un servidor doméstico basado en Raspberry Pi 5 (ARM64) con almacenamiento NVMe para garantizar alto rendimiento.
 El objetivo principal fue crear una infraestructura de red robusta que provea bloqueo de publicidad (DNS Sinkhole), almacenamiento privado (Nextcloud) y acceso remoto seguro vía VPN, priorizando la seguridad perimetral y la privacidad de datos.

2. **Arquitectura Técnica**
Hardware: Raspberry Pi 5, SSD NVMe.

SO: Linux (Raspbian/Debian Bookworm).

Red: Configuración de IP estática (192.168.x.x) migrando de NetworkManager a networkd para evitar conflictos con Docker y garantizar estabilidad a nivel de demonio.

Virtualización: Docker y Docker Compose para la orquestación de servicios en contenedores aislados.

3. **Seguridad Implementada (Hardening)**

Como el servidor expone servicios, la seguridad fue la prioridad #1:

Firewall (UFW): Configuración de política "Deny All" (Denegación por defecto). Solo se permiten puertos críticos estrictamente necesarios.

IPS (Fail2Ban): Protección contra fuerza bruta en SSH. Configurado para banear IPs atacantes por 1 hora tras 3 intentos fallidos de autenticación.

VPN (WireGuard): Acceso remoto seguro mediante túnel encriptado, permitiendo gestión y navegación segura (DNS tunneling) desde redes públicas inseguras.

Gestión de permisos: Uso de usuario estándar para la gestión del ciclo de vida de los contenedores, restringiendo el uso interactivo de root.

## 4. Stack de Observabilidad y Alertas (Prometheus + Grafana)

Se ha implementado una solución de monitorización empresarial completa para pasar de un modelo reactivo a uno proactivo:

| Componente | Herramienta | Función en la Infraestructura |
| :--- | :--- | :--- |
| **Recolección** | **Prometheus** | Base de datos de series temporales. Recolecta métricas del sistema (Node Exporter) y contenedores (cAdvisor). |
| **Visualización** | **Grafana** | Dashboards personalizados para visualizar consumo de CPU, RAM, temperatura y tráfico de red en tiempo real e histórico. |
| **Alerting** | **Telegram Bot** | Sistema de notificaciones críticas. Si la CPU supera el umbral de seguridad o un disco se llena, Grafana envía un mensaje instantáneo al móvil del administrador. |
| **Disponibilidad** | **Uptime Kuma** | Monitorización externa tipo "Heartbeat". Vigila que los servicios web respondan correctamente. |

## 5. Servicios Desplegados

Infraestructura orquestada mediante Docker Compose:

| Servicio | Categoría | Detalles Técnicos |
| :--- | :--- | :--- |
| **Pi-hole** | Red/Seguridad | DNS Sinkhole con bloqueo de publicidad. Integrado con Unbound. |
| **Unbound** | Red/Privacidad | Resolver DNS recursivo validando DNSSEC. |
| **Heimdall** | Experiencia Usuario (UX) | Dashboard centralizado para acceso rápido a todos los servicios internos. |
| **Grafana** | Monitorización | Interfaz visual conectada al datasource de Prometheus. |
| **Prometheus** | Monitorización | Scraper de métricas configurado con retención de datos. |
| **Nextcloud** | Almacenamiento | Nube privada con volúmenes en NVMe. |
| **Samba** | Almacenamiento | Protocolo SMB para transferencia rápida en LAN. |
| **WireGuard** | Seguridad | VPN para acceso remoto seguro. |

## 🔌 Gestión y Acceso Remoto
El servidor opera en modalidad **Headless** (sin monitor ni periféricos). La administración se realiza remotamente:
* **SSH:** Para gestión de terminal, actualizaciones y Docker.
* **VNC (RealVNC):** Para acceso al entorno de escritorio gráfico cuando es necesario.
* **Zero Trust:** Ambas conexiones están protegidas dentro de la VPN (WireGuard) para evitar exponer puertos de gestión a Internet.

## 6. Arquitectura DNS y Flujo de Red

El núcleo del proyecto es la gestión centralizada del tráfico DNS para garantizar privacidad y seguridad en toda la LAN, sin necesidad de configurar dispositivos individualmente.

* **Router de Operadora (Movistar):** Configurado para asignar vía DHCP la IP de la Raspberry Pi (`192.168.1.66`) como único servidor DNS a cualquier dispositivo que se conecte a la red (Móviles, IoT, Portátiles).
* **Pi-hole (Filtro):** Recibe las peticiones, bloquea publicidad y rastreadores (Telemetry).
* **Unbound (Resolver Recursivo):** Las peticiones permitidas NO se envían a Google (8.8.8.8) ni a la operadora. La Raspberry Pi contacta directamente con los Servidores Raíz (Root Servers) de internet, garantizando que nadie comercialice con el historial de navegación.


## 🔒 Mejora de Seguridad: Proxy Inverso y SSL
**Fecha de implementación:** 25/01/2026

Se ha migrado la infraestructura para usar **Nginx Proxy Manager**, securizando el acceso externo mediante HTTPS y certificados SSL automáticos.

### 🔄 Cambios en la Infraestructura
1.  **Liberación de Puertos:**
    * El panel de Pi-hole se ha movido del puerto 80 al **8080** para dejar libre la entrada HTTP estándar.
2.  **Proxy Inverso (Nginx):**
    * Gestiona todo el tráfico entrante (puertos 80/443).
    * Redirecciona subdominios (ej: `nubeprivada.duckdns.org`) a sus contenedores correspondientes.
3.  **Nextcloud Seguro:**
    * Se ha eliminado la exposición directa del puerto 8082.
    * Se han añadido los nuevos dominios SSL a la configuración de `trusted_domains`.

### 🛡️ Firewall y Red
* **Router:** Redirección exclusiva de puertos 80 y 443 a la Raspberry Pi.
* **UFW:** Reglas actualizadas para cerrar puertos de servicios internos.

### Visualización de la Infraestructura
**Topología de Red:**
![Diagrama de Topología](img/topologia-red.png)

**Panel de Control Centralizado (Heimdall):**
![Dashboard Heimdall](img/heimdall-nginx.png)