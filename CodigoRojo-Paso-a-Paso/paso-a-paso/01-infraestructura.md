# 01. Infraestructura y servicios

[Inicio de la guía](README.md) · [Siguiente](02-wazuh-sysmon.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Paso 1. Identificar el entorno

El laboratorio utiliza Ubuntu Desktop como servidor de monitoreo y Windows Server 2022 como endpoint. No se implementó FortiGate. El tipo de red virtual no está confirmado.

En Ubuntu, estos comandos permiten consultar la versión y el direccionamiento sin cambiar la configuración:

```bash
cat /etc/os-release
ip addr
```

**Resultado observado:** la interfaz de Ubuntu tiene la dirección privada `172.16.69.129/24`. El agente Windows aparece con `172.16.69.136` en Wazuh.

![Direccionamiento de Ubuntu](capturas/infraestructura/ip-ubuntu.png)

*Direccionamiento de Ubuntu.*
## Paso 2. Comprobar los contenedores

Desde Ubuntu, listar los servicios que ya están instalados:

```bash
sudo docker ps
sudo docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

Se observan Wazuh Manager, Indexer y Dashboard 4.9.2, GLPI, MariaDB y contenedores adicionales de ModSecurity, Juice Shop, Suricata y Cowrie. Su presencia no prueba que todos estén integrados al SIEM.

![Estado de contenedores](capturas/infraestructura/estado-contenedores.png)

*Estado de contenedores.*
![Servicios de seguridad](capturas/infraestructura/contenedores-seguridad.png)

*Servicios de seguridad.*
## Paso 3. Consultar Docker Compose

Desde el directorio de Compose del laboratorio, la consulta de estado es:

```bash
sudo docker compose ps
```

Si el despliegue utiliza un archivo de variables específico, debe emplearse el original del equipo de forma privada. No se recibió el archivo Compose ni el entorno original, por lo que estos pasos verifican una instalación existente, no la reconstruyen desde cero.

![Estado de servicios Compose](capturas/infraestructura/docker-compose.png)

*Estado de servicios Compose.*
## Paso 4. Revisar los servicios locales

```bash
sudo ss -tulnp
```

La captura documenta sockets en escucha. Revisar que los servicios administrativos estén restringidos al laboratorio; no exponer servicios vulnerables a Internet.

![Servicios escuchando en Ubuntu](capturas/infraestructura/servicios-escuchando.png)

*Servicios escuchando en Ubuntu.*

---

[Inicio de la guía](README.md) · [Siguiente](02-wazuh-sysmon.md)
