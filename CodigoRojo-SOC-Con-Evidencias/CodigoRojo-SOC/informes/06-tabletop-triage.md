# Simulacro, triage y resultados

[← Volver al inicio](../README.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Triage de alertas individuales

| Regla | Nivel | Interpretación | Decisión propuesta |
| --- | ---: | --- | --- |
| 100100 | 10 | Fallos de autenticación | Revisar contexto de acceso |
| 100101 | 12 | Actividad sobre instantáneas | Revisar proceso y protección de respaldos |
| 100102 | 12 | Cambios masivos en archivos señuelo | Correlacionar FIM y actividad del endpoint |

Se documentan tres alertas individuales; las siete restantes del mínimo de diez deben añadirse con sus registros. El panel agregado no sustituye al triage individual.

## Métricas

| Indicador | Resultado | Estado |
| --- | --- | --- |
| Tres precursores | Tres reglas con alertas | Acreditado por capturas |
| Detección en menos de 5 minutos | Sin hora de inicio correlacionada | No medido |
| MTTD | Sin tiempos de inicio/detección | No medido |
| MTTR | Sin tiempos de detección/recuperación | No medido |
| RTO | Sin objetivo temporal confirmado ni cronometraje | No medido |
| Respuesta activa | Sin registro de ejecución | No acreditada |
| Tabletop | Sin acta firmada ni línea temporal completa | Pendiente |

## Recuperación GLPI y Windows

Se observa una base GLPI restaurada en un contenedor de prueba, con tablas y registros accesibles. Se observan tres archivos de texto recuperados en Windows con nombres y tamaños coincidentes. La recuperación de archivos no demuestra restauración completa del servicio clínico ni un RTO medido.

### EV-18. Contenedores GLPI

GLPI, MariaDB y un contenedor independiente de restauración en ejecución.

![Contenedores GLPI](../evidencias/recuperacion/contenedores-glpi.png)

### EV-19. Archivos de respaldo

Exportación SQL, archivo comprimido del volumen y manifiesto SHA256SUMS.txt.

![Archivos de respaldo](../evidencias/recuperacion/respaldos-glpi.png)

### EV-21. Verificación de integridad

La comprobación SHA-256 devuelve OK para ambos respaldos de GLPI.

![Verificación de integridad](../evidencias/recuperacion/integridad-glpi.png)

### EV-22. Verificación de respaldo SQL

Cabecera y final del volcado MariaDB de GLPI; aparece la marca de finalización.

![Verificación de respaldo SQL](../evidencias/recuperacion/verificacion-sql.png)

### EV-23. Tablas recuperadas

Listado de tablas de la base de restauración GLPI. Se ocultó la línea de comando con credenciales.

![Tablas recuperadas](../evidencias/recuperacion/tablas-restauradas.png)

### EV-24. Registros recuperados

Consulta sobre la base restaurada: 1 entidad, 5 usuarios, 2 computadoras y 7 registros de software. Se ocultó la línea de comando con credenciales.

![Registros recuperados](../evidencias/recuperacion/registros-restaurados.png)

### EV-25. Archivos de prueba Windows

Directorio señuelo con tres archivos de texto de prueba y una carpeta de simulación.

![Archivos de prueba Windows](../evidencias/recuperacion/archivos-prueba.png)

### EV-26. Respaldo Windows

Copia de los tres archivos de prueba: Administración, Laboratorio y Paciente.

![Respaldo Windows](../evidencias/recuperacion/respaldo-windows.png)

### EV-27. Archivos restaurados Windows

Directorio de recuperación con los tres archivos y tamaños coincidentes con el respaldo.

![Archivos restaurados Windows](../evidencias/recuperacion/archivos-restaurados.png)

### EV-28. SHA-256 de respaldo Windows

Se muestran hashes de tres archivos del respaldo. No hay captura de comparación de hashes con los archivos restaurados.

![SHA-256 de respaldo Windows](../evidencias/recuperacion/hashes-windows.png)
