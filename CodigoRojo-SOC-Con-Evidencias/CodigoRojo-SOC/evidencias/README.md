# Evidencias del proyecto

[← Volver al inicio](../README.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

Se recibieron 28 capturas. Los identificadores corresponden a este catálogo, no a una cadena de custodia previa. Dos copias tienen la línea de comando ocultada por seguridad; conserva los originales fuera del repositorio.

## Infraestructura

### EV-01. Direccionamiento de Ubuntu

La interfaz de red de Ubuntu muestra la dirección 172.16.69.129/24 y las interfaces virtuales de Docker.

![Direccionamiento de Ubuntu](infraestructura/ip-ubuntu.png)

### EV-02. Contenedores en ejecución

Docker muestra Wazuh 4.9.2, GLPI, MariaDB, ModSecurity, Juice Shop, Suricata y Cowrie, además de la instancia de restauración.

![Contenedores en ejecución](infraestructura/estado-contenedores.png)

### EV-03. Servicios de seguridad

Listado de los contenedores activos y puertos publicados. No prueba por sí solo la integración de cada servicio con el SIEM.

![Servicios de seguridad](infraestructura/contenedores-seguridad.png)

### EV-04. Servicios escuchando

Inventario de sockets del host. Permite revisar exposición y servicios; no acredita cierre de puertos.

![Servicios escuchando](infraestructura/servicios-escuchando.png)

### EV-05. Servicios Docker Compose

Listado de servicios Wazuh y GLPI mediante Compose; los archivos originales de configuración no fueron adjuntados.

![Servicios Docker Compose](infraestructura/docker-compose.png)

## Detección

### EV-06. Agente Windows activo

Wazuh identifica el agente 001 win-server-2022, versión 4.9.2, Windows Server 2022 Standard Evaluation y estado activo.

![Agente Windows activo](deteccion/agente-windows.png)

### EV-07. Resumen de alertas

Panel de las últimas 24 horas: 301 alertas en total, 37 de nivel 12 o superior, 7 fallos y 43 éxitos de autenticación. Los contadores no equivalen a incidentes distintos.

![Resumen de alertas](deteccion/dashboard-alertas.png)

### EV-08. Reglas personalizadas

Captura de las tres reglas locales de detección. Se conserva como evidencia, no como archivo XML exportado.

![Reglas personalizadas](deteccion/reglas-locales.png)

### EV-09. Regla 100100

Alerta por fallos repetidos de autenticación RDP, nivel 10, MITRE T1110.

![Regla 100100](deteccion/regla-100100.png)

### EV-10. Regla 100101

Alerta de Sysmon relacionada con instantáneas de volumen, nivel 12, MITRE T1490. No prueba por sí sola el borrado efectivo de respaldos.

![Regla 100101](deteccion/regla-100101.png)

### EV-11. Regla 100102

Alerta de FIM por cambios masivos de archivos de prueba, nivel 12, MITRE T1486. No acredita cifrado real.

![Regla 100102](deteccion/regla-100102.png)

### EV-12. Validación de laboratorio

Captura de reconocimiento de un servicio RDP en el entorno de pruebas; no acredita intrusión, fuerza bruta exitosa ni contención.

![Validación de laboratorio](deteccion/validacion-rdp.png)

## Inventario GLPI

### EV-13. Entidad GLPI

Registro de la entidad Clínica Santa Lucía.

![Entidad GLPI](inventario/entidad.png)

### EV-14. Inventario de equipos

Dos equipos registrados en GLPI: WIN-SRV22 y UBU-SOC. No demuestra que ambos tengan un agente GLPI instalado.

![Inventario de equipos](inventario/equipos.png)

### EV-15. Inventario de software

Siete entradas: Wazuh, GLPI, MariaDB, Suricata, ModSecurity, Cowrie y OWASP Juice Shop.

![Inventario de software](inventario/software.png)

### EV-16. Dispositivos de red

Cuatro registros activos en GLPI: Gateway-VMnet8, IDS-Suricata, WAF-ModSecurity y Honeypot-Cowrie.

![Dispositivos de red](inventario/dispositivos-red.png)

### EV-17. Registro de base de datos

GLPI muestra una entrada GLPI-Database activa; el indicador de respaldo de la ficha figura en No.

![Registro de base de datos](inventario/base-datos.png)

## Respaldos y recuperación

### EV-18. Contenedores GLPI

GLPI, MariaDB y un contenedor independiente de restauración en ejecución.

![Contenedores GLPI](recuperacion/contenedores-glpi.png)

### EV-19. Archivos de respaldo

Exportación SQL, archivo comprimido del volumen y manifiesto SHA256SUMS.txt.

![Archivos de respaldo](recuperacion/respaldos-glpi.png)

### EV-20. Hashes de respaldos

Manifiesto SHA-256 de los dos archivos de respaldo de GLPI.

![Hashes de respaldos](recuperacion/hashes-glpi.png)

### EV-21. Verificación de integridad

La comprobación SHA-256 devuelve OK para ambos respaldos de GLPI.

![Verificación de integridad](recuperacion/integridad-glpi.png)

### EV-22. Verificación de respaldo SQL

Cabecera y final del volcado MariaDB de GLPI; aparece la marca de finalización.

![Verificación de respaldo SQL](recuperacion/verificacion-sql.png)

### EV-23. Tablas recuperadas

Listado de tablas de la base de restauración GLPI. Se ocultó la línea de comando con credenciales.

![Tablas recuperadas](recuperacion/tablas-restauradas.png)

### EV-24. Registros recuperados

Consulta sobre la base restaurada: 1 entidad, 5 usuarios, 2 computadoras y 7 registros de software. Se ocultó la línea de comando con credenciales.

![Registros recuperados](recuperacion/registros-restaurados.png)

### EV-25. Archivos de prueba Windows

Directorio señuelo con tres archivos de texto de prueba y una carpeta de simulación.

![Archivos de prueba Windows](recuperacion/archivos-prueba.png)

### EV-26. Respaldo Windows

Copia de los tres archivos de prueba: Administración, Laboratorio y Paciente.

![Respaldo Windows](recuperacion/respaldo-windows.png)

### EV-27. Archivos restaurados Windows

Directorio de recuperación con los tres archivos y tamaños coincidentes con el respaldo.

![Archivos restaurados Windows](recuperacion/archivos-restaurados.png)

### EV-28. SHA-256 de respaldo Windows

Se muestran hashes de tres archivos del respaldo. No hay captura de comparación de hashes con los archivos restaurados.

![SHA-256 de respaldo Windows](recuperacion/hashes-windows.png)
