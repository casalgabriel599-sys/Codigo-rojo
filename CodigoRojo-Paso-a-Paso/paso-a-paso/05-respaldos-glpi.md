# 05. Respaldo y recuperación de GLPI

[Inicio de la guía](README.md) · [Anterior](04-inventario-glpi.md) · [Siguiente](06-recuperacion-windows.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Paso 18. Identificar los servicios GLPI

En Ubuntu, consultar los contenedores existentes:

```bash
sudo docker ps --filter name=glpi
```

La evidencia muestra GLPI, MariaDB y un contenedor independiente de restauración. No se debe restaurar encima de la base original.

![Contenedores GLPI y de restauración](capturas/recuperacion/contenedores-glpi.png)

*Contenedores GLPI y de restauración.*
## Paso 19. Localizar las copias de seguridad

La captura muestra el directorio `~/wazuh-docker/backups/`. Consultar los archivos sin modificarlos:

```bash
cd ~/wazuh-docker/backups
ls -lh
```

Se observan `glpi-database.sql`, `glpi-database-volume.tar.gz` y `SHA256SUMS.txt`.

![Archivos de respaldo GLPI](capturas/recuperacion/respaldos-glpi.png)

*Archivos de respaldo GLPI.*
## Paso 20. Verificar la integridad SHA-256

Desde la misma carpeta:

```bash
sha256sum -c SHA256SUMS.txt
```

La captura del manifiesto muestra dos hashes y la verificación devuelve `OK` para ambos archivos.

![Manifiesto SHA-256 de los respaldos](capturas/recuperacion/hashes-glpi.png)

*Manifiesto SHA-256 de los respaldos.*
![Verificación de integridad satisfactoria](capturas/recuperacion/integridad-glpi.png)

*Verificación de integridad satisfactoria.*
## Paso 21. Comprobar la exportación SQL

La evidencia muestra la cabecera y la marca de finalización del volcado MariaDB. Esto apoya la comprobación de la exportación, pero no sustituye una restauración de prueba.

![Cabecera y final del respaldo SQL](capturas/recuperacion/verificacion-sql.png)

*Cabecera y final del respaldo SQL.*
## Paso 22. Verificar la restauración aislada

La captura muestra el listado de tablas de la base restaurada. El comando original de acceso contenía una credencial; se conserva oculto. No se recibió la configuración original de restauración, por lo que no se afirma reproducibilidad completa.

![Tablas de la base de restauración](capturas/recuperacion/tablas-restauradas.png)

*Tablas de la base de restauración.*
## Paso 23. Comprobar registros recuperados

| Categoría | Cantidad observada |
| --- | ---: |
| Entidades | 1 |
| Usuarios | 5 |
| Computadoras | 2 |
| Software | 7 |

![Recuento de registros de la base restaurada](capturas/recuperacion/registros-restaurados.png)

*Recuento de registros de la base restaurada.*
Los resultados demuestran una restauración de prueba con registros consultables. No acreditan una comparación exhaustiva con la base de origen ni el tiempo de recuperación.

---

[Inicio de la guía](README.md) · [Anterior](04-inventario-glpi.md) · [Siguiente](06-recuperacion-windows.md)
