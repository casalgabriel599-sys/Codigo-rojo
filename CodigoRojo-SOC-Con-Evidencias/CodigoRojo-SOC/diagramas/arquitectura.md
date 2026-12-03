# Arquitectura del laboratorio

[← Volver al inicio](../README.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Diagrama lógico observado

Ubuntu Desktop aloja los contenedores. Windows Server 2022 envía eventos a Wazuh. La red observada utiliza direcciones privadas; el tipo exacto de red VMware no fue acreditado mediante captura de configuración. FortiGate no se implementó.

```mermaid
flowchart LR
  W[Windows Server 2022] --> A[Wazuh Agent 001]
  S[Sysmon y FIM] --> A
  subgraph U[Ubuntu Desktop - Docker]
    M[Wazuh Manager] --> I[Wazuh Indexer] --> D[Wazuh Dashboard]
    G[GLPI] --> B[MariaDB]
    O[ModSecurity / Juice Shop]
    N[Suricata]
    C[Cowrie]
  end
  A -->|Eventos| M
```

| Equipo | IP observada | Función |
| --- | --- | --- |
| Ubuntu Desktop | 172.16.69.129 | SOC y contenedores |
| Windows Server 2022 | 172.16.69.136 | Endpoint monitoreado |

La presencia de contenedores adicionales no demuestra su integración con Wazuh.

### EV-01. Direccionamiento de Ubuntu

La interfaz de red de Ubuntu muestra la dirección 172.16.69.129/24 y las interfaces virtuales de Docker.

![Direccionamiento de Ubuntu](../evidencias/infraestructura/ip-ubuntu.png)

### EV-02. Contenedores en ejecución

Docker muestra Wazuh 4.9.2, GLPI, MariaDB, ModSecurity, Juice Shop, Suricata y Cowrie, además de la instancia de restauración.

![Contenedores en ejecución](../evidencias/infraestructura/estado-contenedores.png)

### EV-04. Servicios escuchando

Inventario de sockets del host. Permite revisar exposición y servicios; no acredita cierre de puertos.

![Servicios escuchando](../evidencias/infraestructura/servicios-escuchando.png)
