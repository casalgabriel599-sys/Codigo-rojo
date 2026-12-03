# 04. Inventario de activos con GLPI

[Inicio de la guía](README.md) · [Anterior](03-deteccion.md) · [Siguiente](05-respaldos-glpi.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Paso 13. Registrar la entidad

En GLPI, abrir **Administration → Entities** y revisar el registro de la clínica. La captura muestra la entidad Clínica Santa Lucía.

![Entidad Clínica Santa Lucía](capturas/inventario/entidad.png)

*Entidad Clínica Santa Lucía.*
## Paso 14. Revisar los equipos

En **Assets → Computers**, comprobar los registros WIN-SRV22 y UBU-SOC.

![Dos equipos registrados en GLPI](capturas/inventario/equipos.png)

*Dos equipos registrados en GLPI.*
## Paso 15. Revisar el software

En **Assets → Software**, revisar los siete registros: Wazuh, GLPI, MariaDB, Suricata, ModSecurity, Cowrie y OWASP Juice Shop.

![Inventario de software](capturas/inventario/software.png)

*Inventario de software.*
## Paso 16. Revisar los dispositivos de red

En **Assets → Network devices**, comprobar los cuatro registros de red. Son entradas de inventario y no acreditan por sí mismas dispositivos físicos ni integraciones operativas.

![Dispositivos de red registrados](capturas/inventario/dispositivos-red.png)

*Dispositivos de red registrados.*
## Paso 17. Revisar la base de datos

En **Management → Databases**, comprobar el registro GLPI-Database. El indicador de respaldo de esta ficha muestra No; las capturas del siguiente apartado acreditan respaldos independientes.

![Registro de base de datos](capturas/inventario/base-datos.png)

*Registro de base de datos.*
No se confirmó el despliegue de dos agentes GLPI ni la recolección automática del inventario.

---

[Inicio de la guía](README.md) · [Anterior](03-deteccion.md) · [Siguiente](05-respaldos-glpi.md)
