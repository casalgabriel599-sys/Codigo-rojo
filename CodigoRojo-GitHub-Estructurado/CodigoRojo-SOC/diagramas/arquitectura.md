# Arquitectura del laboratorio

[← Volver al inicio](../README.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Arquitectura del laboratorio

El siguiente diagrama representa la arquitectura propuesta, adaptada a Ubuntu Desktop y sin FortiGate. La instalación y conectividad de los demás componentes deben confirmarse con las evidencias reales.

```mermaid
flowchart LR
    subgraph WIN[Windows Server 2022]
        S[Sysmon] --> A[Wazuh Agent]
    end
    subgraph UBU[Ubuntu Desktop]
        M[Wazuh Manager] --> I[Wazuh Indexer]
        I --> D[Wazuh Dashboard]
    end
    A -->|Red virtual - eventos| M
    D --> SOC[Analista SOC]
```

### Direccionamiento

| Equipo | Dirección IP real | Función propuesta |
| :--- | :--- | :--- |
| Ubuntu Desktop | Pendiente de verificar | Monitoreo centralizado |
| Windows Server 2022 | Pendiente de verificar | Endpoint monitoreado |
| Equipo anfitrión | Pendiente de verificar | Administración del laboratorio |


