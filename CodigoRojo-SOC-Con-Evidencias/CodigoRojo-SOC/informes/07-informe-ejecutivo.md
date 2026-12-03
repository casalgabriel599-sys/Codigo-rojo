# Informe ejecutivo

[← Volver al inicio](../README.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

Código Rojo evalúa la detección y recuperación frente al riesgo de ransomware de la Clínica Santa Lucía, en un laboratorio académico.

## Resultados

- Wazuh 4.9.2 recibe eventos de un agente Windows Server 2022 activo.
- Se observan tres reglas personalizadas con alertas de autenticación, instantáneas y cambios de archivos.
- El panel de 24 horas registra 301 alertas, de las cuales 37 tienen nivel 12 o superior.
- GLPI registra dos equipos y siete entradas de software. La base restaurada contiene una entidad, cinco usuarios, dos equipos y siete registros de software.
- Los dos respaldos GLPI superaron la verificación SHA-256. Tres archivos de prueba de Windows aparecen en el directorio de recuperación.

## Limitaciones y recomendaciones

Se utilizó Ubuntu Desktop y no se implementó FortiGate. No se aportaron mediciones iniciales y finales de postura, evidencia de respuesta activa, acta de tabletop, adquisición volátil ni cronometraje suficiente para MTTD, MTTR o RTO. Se recomienda completar estos controles, conservar los originales de las evidencias, verificar hashes de los archivos restaurados y proteger el acceso al repositorio.

## Conclusión

La evidencia confirma visibilidad sobre el endpoint y recuperación de datos de prueba. No acredita el cumplimiento integral del núcleo común ni de todas las metas de tiempo y contención. Las mejoras pendientes deben evaluarse antes de afirmar que el riesgo está controlado.
