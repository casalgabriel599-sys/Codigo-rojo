# Inventario de activos y análisis de riesgos

[← Volver al inicio](../README.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Inventario de activos

La matriz siguiente asigna criticidad propuesta al escenario ficticio. Los registros reales de GLPI se documentan al final.

| Activo | Tipo | Criticidad propuesta | Justificación |
| :--- | :--- | :---: | :--- |
| Expedientes médicos | Información | Crítica | Contienen información sensible. |
| Copias de seguridad | Información | Crítica | Permiten recuperar los datos. |
| Servidor de archivos | Infraestructura | Alta | Mantiene disponibles los documentos. |
| Ubuntu Desktop | Sistema operativo | Alta | Plataforma de trabajo del laboratorio. |
| Wazuh | Software | Alta | Centraliza y analiza eventos. |
| Sysmon | Software | Alta | Aporta registros del endpoint. |
| Equipos administrativos | Hardware | Media | Apoyan las operaciones de la clínica. |

### Tríada CIA

- **Confidencialidad:** evitar accesos no autorizados a los expedientes.
- **Integridad:** preservar la exactitud de la información y detectar cambios indebidos.
- **Disponibilidad:** mantener accesibles los servicios y recuperar los datos cuando sea necesario.

## Análisis de riesgos

La siguiente tabla contiene una valoración preliminar del escenario. Los niveles deberán revisarse de acuerdo con los hallazgos del laboratorio.

| Riesgo | Consecuencia | Nivel propuesto |
| :--- | :--- | :---: |
| Ransomware | Interrupción de servicios | Crítico |
| Pérdida de respaldos | Dificultad para recuperar datos | Crítico |
| Accesos no autorizados | Exposición de información | Alto |
| Cambios indebidos de archivos | Pérdida de integridad | Alto |
| Software desactualizado | Exposición a vulnerabilidades | Alto |
| Configuración insegura | Incremento de la superficie de riesgo | Alto |



## Inventario observado en GLPI

| Categoría | Resultado |
| --- | --- |
| Entidad | Clínica Santa Lucía |
| Equipos | WIN-SRV22 y UBU-SOC |
| Software | 7 registros |
| Dispositivos de red | 4 registros |
| Base de datos | GLPI-Database activa |

No se confirma que el inventario se haya generado automáticamente mediante dos agentes GLPI.

### EV-13. Entidad GLPI

Registro de la entidad Clínica Santa Lucía.

![Entidad GLPI](../evidencias/inventario/entidad.png)

### EV-14. Inventario de equipos

Dos equipos registrados en GLPI: WIN-SRV22 y UBU-SOC. No demuestra que ambos tengan un agente GLPI instalado.

![Inventario de equipos](../evidencias/inventario/equipos.png)

### EV-15. Inventario de software

Siete entradas: Wazuh, GLPI, MariaDB, Suricata, ModSecurity, Cowrie y OWASP Juice Shop.

![Inventario de software](../evidencias/inventario/software.png)

### EV-16. Dispositivos de red

Cuatro registros activos en GLPI: Gateway-VMnet8, IDS-Suricata, WAF-ModSecurity y Honeypot-Cowrie.

![Dispositivos de red](../evidencias/inventario/dispositivos-red.png)

### EV-17. Registro de base de datos

GLPI muestra una entrada GLPI-Database activa; el indicador de respaldo de la ficha figura en No.

![Registro de base de datos](../evidencias/inventario/base-datos.png)
