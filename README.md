# 🛡️ MultiSecureES

**Infraestructura corporativa segura con VPN site-to-site y acceso remoto como servicio gestionado para pymes**

Proyecto intermodular del ciclo formativo de Grado Superior en **Administración de Sistemas Informáticos en Red (ASIR)**.

![OPNsense](https://img.shields.io/badge/Firewall-OPNsense-orange)
![WireGuard](https://img.shields.io/badge/VPN-WireGuard-88171A)
![Active Directory](https://img.shields.io/badge/Directorio-Active%20Directory-0078D4)
![Zabbix](https://img.shields.io/badge/Monitorizaci%C3%B3n-Zabbix-D40000)
![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-3595F9)
![Ansible](https://img.shields.io/badge/Automatizaci%C3%B3n-Ansible-EE0000)
![Coste licencias](https://img.shields.io/badge/Licencias-0%20%E2%82%AC-brightgreen)

---

## 📑 Índice

- [Descripción](#-descripción)
- [Objetivos](#-objetivos)
- [Arquitectura tecnológica](#-arquitectura-tecnológica)
- [Plan de direccionamiento](#-plan-de-direccionamiento)
- [Máquinas virtuales](#-máquinas-virtuales)
- [Requisitos del equipo anfitrión](#-requisitos-del-equipo-anfitrión)
- [Portal de gestión y base de datos](#-portal-de-gestión-y-base-de-datos)
- [Decisiones y puntos críticos](#-decisiones-y-puntos-críticos)
- [Estructura de equipo](#-estructura-de-equipo)
- [Autores](#-autores)

---

## 📖 Descripción

**MultiSecureES** es una empresa ficticia de servicios TI que ofrece a otras pymes una **infraestructura de red corporativa segura como servicio gestionado**:

- Interconexión de sedes mediante VPN
- Acceso remoto para teletrabajadores con MFA
- Publicación segura de servicios (DMZ)
- Gestión centralizada de usuarios
- Monitorización y detección de incidentes
- Copias de seguridad con réplica entre sedes

El entorno que se construye en este proyecto es la **solución tipo** que MultiSecureES desplegaría para un cliente con **una sede central, una sede secundaria y personal en remoto**. Al estar todo automatizado con **Ansible**, el mismo diseño puede replicarse para distintos clientes cambiando únicamente las variables (direccionamiento, usuarios, dominios).

Se priorizan herramientas **libres o de bajo coste, mantenibles, reproducibles y escalables a varios clientes**.

---

## 🎯 Objetivos

| Nº | Objetivo parcial | Fase | Resp. |
| --- | --- | :---: | --- |
| OP1 | Definir requisitos del cliente tipo, diagrama de red y plan de direccionamiento | 1 | Ambos |
| OP2 | Seleccionar y justificar las tecnologías del proyecto | 1 | Ambos |
| OP3 | Montar el entorno virtual con la red «Internet simulada» y las dos sedes | 2 | Alumno 1 |
| OP4 | Configurar los firewalls de ambas sedes con zonas LAN, DMZ y VPN | 2 | Alumno 1 |
| OP5 | Implantar VLANs (usuarios, servidores, DMZ) y enrutamiento entre ellas | 2 | Alumno 1 |
| OP6 | Configurar DNS y DHCP para las redes de ambas sedes | 2 | Alumno 2 |
| OP7 | Establecer la VPN site-to-site entre sedes | 3 | Alumno 1 |
| OP8 | Establecer la VPN de acceso remoto con WireGuard | 3 | Alumno 1 |
| OP9 | Desplegar el directorio (usuarios, grupos, GPO/permisos) | 4 | Alumno 2 |
| OP10 | Vincular la autenticación de la VPN al directorio y añadir MFA (TOTP) | 4 | Ambos |
| OP11 | Configurar el servidor de ficheros con permisos por grupo | 4 | Alumno 2 |
| OP12 | Publicar un servidor web en la DMZ con reglas restrictivas | 4 | Alumno 1 |
| OP13 | Implantar monitorización de sistemas y servicios (Zabbix) | 5 | Alumno 2 |
| OP14 | Implantar detección de incidentes (Wazuh) e IDS/IPS (Suricata) | 5 | Ambos |
| OP15 | Aplicar hardening básico a servidores, firewalls y cliente | 5 | Ambos |
| OP16 | Política de copias con réplica a la sede secundaria | 6 | Alumno 2 |
| OP17 | Automatizar despliegue y configuración con Ansible | 6 | Ambos |
| OP18 | Ejecutar el plan de pruebas y recoger evidencias | 7 | Ambos |
| OP19 | Documentación técnica, manual de usuario, presupuesto y presentación | 7 | Ambos |

> **Mínimo viable:** firewalls + VPN site-to-site + acceso remoto + directorio + servidor web en DMZ, de modo que el proyecto sea funcional aunque el resto de componentes se retrasen.

---

## 🧱 Arquitectura tecnológica

| Ámbito | Tecnología elegida | Alternativa de reserva |
| --- | --- | --- |
| Virtualización | VirtualBox | Proxmox VE |
| Firewall perimetral | OPNsense | pfSense CE |
| VPN site-to-site | WireGuard | IPsec (IKEv2) |
| VPN de acceso remoto | WireGuard + capa de identidad y MFA | OpenVPN con LDAP/RADIUS y TOTP |
| Directorio | Active Directory (Windows Server) | Samba AD |
| Segundo factor | TOTP | Certificados de cliente |
| Servicios de red | DNS, DHCP y carpetas compartidas en el DC; Nginx en la DMZ | Apache / Samba |
| Monitorización | Zabbix | — |
| SIEM / HIDS | Wazuh (versión ligera) | Suricata + Fail2ban con alertas en Zabbix |
| IDS / IPS | Suricata (en OPNsense) | Snort |
| Copias de seguridad | BorgBackup con réplica por SSH | Restic |
| Automatización | Ansible + scripts Bash/PowerShell | — |

### ¿Por qué estas tecnologías?

- **VirtualBox:** en los equipos del instituto no se puede sustituir el sistema operativo ni dedicar un servidor; se instala como aplicación y permite guardar las VM en un disco externo.
- **OPNsense:** ciclo de actualizaciones regular, Suricata y WireGuard integrados y API REST que encaja con Ansible.
- **WireGuard:** máximo rendimiento, configuración sencilla y código reducido, ideal para el túnel entre sedes.
- **Active Directory:** es el directorio que se encuentra en la mayoría de pymes; aporta DNS, Kerberos, GPO y permisos por grupos.
- **TOTP:** MFA sin hardware ni suscripciones.
- **Zabbix:** métricas, plantillas, paneles y alertas en una sola herramienta.
- **Wazuh + Suricata:** detección en equipos y en red, con correlación en un único panel y menor consumo que ELK o Security Onion.
- **BorgBackup:** deduplicación, compresión y cifrado, con réplica simple a la sede secundaria.
- **Ansible:** sin agente, soporta Linux, Windows (WinRM) y OPNsense; convierte el proyecto en un servicio **repetible para varios clientes**.

---

## 🌐 Plan de direccionamiento

| Segmento | Red |
| --- | --- |
| Sede central · Usuarios (VLAN 10) | `192.168.10.0/24` |
| Sede central · Servidores (VLAN 20) | `192.168.20.0/24` |
| Sede central · DMZ (VLAN 30) | `192.168.30.0/24` |
| Sede secundaria · Usuarios | `192.168.40.0/24` |
| Túnel VPN site-to-site | `10.10.10.0/30` |
| VPN de acceso remoto | `10.10.20.0/24` |

Switches, VLANs y routers se simulan mediante redes internas de VirtualBox (una por segmento). La «Internet» es una red de tránsito a la que se conectan las interfaces WAN de ambos firewalls y el cliente remoto.

---

## 💻 Máquinas virtuales

Perfil reducido de **10 VM**, sin entorno gráfico salvo los clientes necesarios para las pruebas.

| VM | Sistema | Sede | vCPU | RAM | Disco | Función |
| --- | --- | --- | :---: | :---: | :---: | --- |
| `FW-Central` | OPNsense | Central | 2 | 2 GB | 8 GB | Firewall, VPN, IDS/IPS y segmentación |
| `FW-Sede2` | OPNsense | Secundaria | 1 | 1 GB | 8 GB | Firewall y VPN site-to-site |
| `DC01` | Windows Server | Central | 2 | 3 GB | 40 GB | AD, DNS, DHCP, NPS y carpetas compartidas |
| `WEB-DMZ` | Debian mínimo | DMZ | 1 | 512 MB | 6 GB | Servidor Nginx |
| `SRV-MON` | Debian mínimo | Central | 2 | 2 GB | 15 GB | Zabbix y nodo de control de Ansible |
| `WAZUH` | Ubuntu Server | Central | 2 | 4 GB | 40 GB | SIEM/HIDS |
| `BACKUP01` | Debian mínimo | Secundaria | 1 | 1 GB | 40 GB | Destino de réplica de copias (Borg) |
| `PC-Central` | Windows 10/11 | Central | 2 | 2 GB | 30 GB | Cliente unido al dominio |
| `PC-Sede2` | Debian | Secundaria | 1 | 1 GB | 10 GB | Cliente de usuario |
| `PC-Remoto` | Debian | Exterior | 1 | 1 GB | 10 GB | Teletrabajador (WireGuard + MFA) y pruebas de escaneo |

Todas encendidas sumarían unos **17,5 GB de RAM**, por lo que se trabaja **por escenarios según la fase**.

### Plan de encendido por fases (equipo de 16 GB)

| Fase | Máquinas activas | RAM aprox. |
| --- | --- | :---: |
| 2 y 3 · Red y VPN | FW-Central, FW-Sede2, PC-Sede2, PC-Remoto | ~5 GB |
| 4 · Servicios y autenticación | FW-Central, FW-Sede2, DC01, WEB-DMZ, PC-Central, PC-Remoto | ~9,5 GB |
| 5 · Seguridad y monitorización | FW-Central, FW-Sede2, WEB-DMZ, SRV-MON, WAZUH, PC-Remoto | ~10,5 GB |
| 6 · Copias y Ansible | FW-Central, FW-Sede2, DC01, WEB-DMZ, SRV-MON, BACKUP01 | ~9,5 GB |
| Demo final | Por bloques con 16 GB; todo encendido con 24 GB o más | — |

---

## 🖥️ Requisitos del equipo anfitrión

- **CPU:** mínimo 4 núcleos / 8 hilos con VT-x / AMD-V activado en la BIOS
- **RAM:** mínimo 16 GB (24 GB o más para encender todo en la demo final)
- **Almacenamiento:** SSD externo USB 3.0 de 256–512 GB para las máquinas
- **Software:** VirtualBox, Git, draw.io

**Medidas de ahorro aplicadas:** Linux sin escritorio, sin VM de «Internet», carpetas compartidas en el DC, Ansible junto a Zabbix, discos dinámicos y clones enlazados desde una plantilla Debian, audio/USB/3D desactivados y Wazuh con pocos agentes.

> **Con solo 8 GB de RAM:** DC01 en modo Core, VM con memoria reducida y Wazuh sustituido por Suricata + Fail2ban con alertas en Zabbix (sin superar ~5 GB de VM encendidas a la vez).

---

## 🗄️ Portal de gestión y base de datos

Aplicación web con la que MultiSecureES administra los servicios que presta a sus clientes.

- Se publica en **WEB-DMZ**.
- Su base de datos **MySQL 8.0** (`multisecurees`) se aloja en **SRV-MON**, junto a la de Zabbix.
- Una única regla de firewall permite el puerto `3306` desde la DMZ hacia ese servidor (ejemplo de segmentación).

**Roles y casos de uso**

| Rol | Puede hacer |
| --- | --- |
| Administrador | Gestionar clientes, usuarios y servicios |
| Técnico | Atender incidencias, copias y conexiones VPN |
| Responsable de la pyme | Ver su cliente, pedir o revocar accesos VPN y consultar copias |
| Usuario remoto | Consultar solo sus propios dispositivos VPN |

Todos inician sesión con segundo factor.

**Base de datos:** 9 tablas que cubren clientes, sedes, usuarios, dispositivos VPN, conexiones, servicios contratados (`cliente_servicio`), incidencias y copias de seguridad. El personal de MultiSecureES se guarda en `usuario` con `id_cliente` nulo.

El script incluye claves primarias y foráneas, restricciones `UNIQUE` y `CHECK`, índices, un usuario de aplicación con privilegios mínimos y datos de ejemplo.

🔐 **Decisiones de seguridad:** las contraseñas se guardan como hash y **la clave privada de WireGuard nunca se almacena**, solo la pública.

📄 **Script SQL:** [Ver script de creación de la base de datos](https://github.com/JuanFarf/PROYECTO/blob/aa216660c11f89d1ed3e3b4f6519077dd8de5859/SCRIPT%20SQL)

---

## ⚠️ Decisiones y puntos críticos

1. **WireGuard autentica claves, no usuarios.** No integra LDAP, RADIUS ni TOTP de forma nativa. Dos caminos:
   - **Camino A (recomendado):** WireGuard con un portal o servicio de identidad que valide usuario del directorio y código TOTP antes de entregar o activar la configuración del cliente.
   - **Camino B (contingencia):** OpenVPN en OPNsense para el acceso remoto (LDAP/RADIUS y TOTP nativos), manteniendo WireGuard para el túnel site-to-site.
2. **Licencias de Windows Server:** las ediciones de evaluación caducan a los 180 días; se planifica la entrega dentro de ese plazo o se solicita licencia académica.
3. **Memoria y disco limitados:** se aplica el perfil reducido y el plan de encendido por fases.
4. **Permisos del centro:** comprobar pronto que la virtualización por hardware está activa, que se puede instalar VirtualBox y que las VM pueden guardarse en un disco externo.

---

## 👥 Estructura de equipo

| Rol | Responsabilidades |
| --- | --- |
| **Alumno 1** | Red y seguridad perimetral |
| **Alumno 2** | Sistemas y servicios |
| **Ambos** | Automatización, pruebas y documentación |

**Colaboración:** repositorio Git con ramas por componente, copias periódicas de configuraciones, snapshots de las VM antes de cambios importantes y cuaderno de bitácora con evidencias (capturas y salidas de comandos).

---

## 💶 Licencias

**Coste de licencias del proyecto: 0 €** (software libre o licencias de evaluación). El coste real de licencias, hardware y horas se detalla en el apartado de presupuesto de la memoria.

---

## ✍️ Autores

- **[Nombre y apellidos del alumno 1]**
- **[Nombre y apellidos del alumno 2]**

**Tutor/a:** [Nombre del profesor/a] · **Centro:** [Nombre del centro] · **Curso:** [Curso académico]
