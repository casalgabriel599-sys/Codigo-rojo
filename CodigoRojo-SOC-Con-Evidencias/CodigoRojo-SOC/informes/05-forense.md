# Informe forense inicial y cadena de custodia

[← Volver al inicio](../README.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Hallazgos disponibles

Las capturas de Wazuh contienen eventos de Windows, Sysmon y FIM. Los respaldos GLPI disponen de hashes SHA-256 verificados. No se recibió evidencia volátil, archivos EVTX, JSON original de alertas ni acta de adquisición; el informe forense sigue siendo parcial.

## Registro de recepción de capturas

Se calculó SHA-256 sobre las copias incluidas en este repositorio. Estos hashes acreditan la integridad de las copias desde su incorporación, no una cadena de custodia histórica. Los responsables, horas de adquisición y transferencias requieren confirmación del equipo.

[Manifiesto SHA-256 de las capturas](../evidencias/SHA256SUMS.txt).

| Evidencia | Origen | Custodio / fecha de adquisición |
| --- | --- | --- |
| EV-09 a EV-11 | Wazuh | Pendiente de confirmar |
| EV-19 a EV-24 | Ubuntu / GLPI | Pendiente de confirmar |
| EV-25 a EV-28 | Windows | Pendiente de confirmar |

## Integridad de respaldos

### EV-20. Hashes de respaldos

Manifiesto SHA-256 de los dos archivos de respaldo de GLPI.

![Hashes de respaldos](../evidencias/recuperacion/hashes-glpi.png)

### EV-21. Verificación de integridad

La comprobación SHA-256 devuelve OK para ambos respaldos de GLPI.

![Verificación de integridad](../evidencias/recuperacion/integridad-glpi.png)

### EV-28. SHA-256 de respaldo Windows

Se muestran hashes de tres archivos del respaldo. No hay captura de comparación de hashes con los archivos restaurados.

![SHA-256 de respaldo Windows](../evidencias/recuperacion/hashes-windows.png)


No se comparan los hashes de los archivos Windows restaurados con los del respaldo porque dicha comparación no fue adjuntada. Las dos imágenes con credenciales se publican como copias redactadas; no se deben confundir con los originales.
