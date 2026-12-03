# 02. Wazuh, Sysmon y agente Windows

[Inicio de la guía](README.md) · [Anterior](01-infraestructura.md) · [Siguiente](03-deteccion.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Paso 5. Verificar el agente Windows

Abrir Wazuh Dashboard dentro del laboratorio y entrar en la sección **Endpoints**. Seleccionar el agente `win-server-2022`.

| Campo | Resultado observado |
| --- | --- |
| ID | 001 |
| Sistema | Windows Server 2022 Standard Evaluation |
| Versión del agente | 4.9.2 |
| Estado | Active |

![Agente Windows activo en Wazuh](capturas/deteccion/agente-windows.png)

*Agente Windows activo en Wazuh.*
## Paso 6. Revisar la telemetría de Windows

Como comprobación adicional, en PowerShell se puede consultar el estado de los servicios sin modificar el sistema:

```powershell
Get-Service -Name WazuhSvc,Sysmon,Sysmon64 -ErrorAction SilentlyContinue
Get-WinEvent -ListLog 'Microsoft-Windows-Sysmon/Operational' -ErrorAction SilentlyContinue
```

Estos comandos son recomendaciones de verificación; no corresponden a una captura de instalación. La evidencia de Sysmon y FIM aparece en las alertas del siguiente apartado.

## Paso 7. Consultar el dashboard

Abrir **Threat Hunting** y seleccionar el agente Windows. Revisar el intervalo de las últimas 24 horas y los contadores.

| Métrica | Valor observado |
| --- | ---: |
| Alertas totales | 301 |
| Alertas de nivel 12 o superior | 37 |
| Fallos de autenticación | 7 |
| Autenticaciones exitosas | 43 |

![Resumen de alertas de las últimas 24 horas](capturas/deteccion/dashboard-alertas.png)

*Resumen de alertas de las últimas 24 horas.*
Los contadores representan eventos del panel; no implican 301 incidentes distintos.

---

[Inicio de la guía](README.md) · [Anterior](01-infraestructura.md) · [Siguiente](03-deteccion.md)
