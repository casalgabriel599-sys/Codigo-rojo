# Codigo-rojo SOC
# Código Rojo — Clínica Santa Lucía

**Proyecto final · Técnicas de Seguridad Informática I (EID1067)**  
ITSE · 2026

![ITSE](https://img.shields.io/badge/ITSE-2026-003366?style=for-the-badge)
![Reto](https://img.shields.io/badge/Reto-01-red?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Desktop-E95420?style=for-the-badge)
![Enfoque](https://img.shields.io/badge/Enfoque-Endpoint%20y%20XDR-005571?style=for-the-badge)

---

> **Estado:** Infraestructura y tres reglas de detección documentadas con 28 capturas. Recuperación de archivos de prueba y base GLPI evidenciada. FortiGate no implementado; mediciones y respuesta activa pendientes de acreditar.

## Información académica

| Información | Detalle |
| :--- | :--- |
| Institución | Instituto Técnico Superior Especializado (ITSE) |
| Escuela | Innovación Digital |
| Carrera | Técnico Superior en Ciberseguridad |
| Asignatura | Técnicas de Seguridad Informática I |
| Código | EID1067 |
| Docente | Juan Pablo Zelayandia |
| Grupo | 2026-3C-TSI1-D-CS-4-2 |
| Proyecto final | Código Rojo |
| Reto | 1 — Endpoint y XDR |
| Empresa ficticia | Clínica Santa Lucía |
| Año | 2026 |

## Integrantes

| Integrante | Rol |
| :--- | :--- |
| Gabriel Casal | Por confirmar |
| Integrante 2 | Por confirmar |
| Integrante 3 | Por confirmar |

## Introducción

El proyecto Código Rojo se desarrolla a partir de un escenario ficticio en el que una clínica necesita proteger sus expedientes médicos y garantizar la continuidad de sus servicios frente a posibles incidentes de ransomware.

La propuesta consiste en utilizar herramientas de monitoreo de seguridad para identificar actividades sospechosas en los equipos, analizar las alertas y establecer procedimientos de respuesta y recuperación. El laboratorio utiliza Ubuntu Desktop como parte del entorno de trabajo.

## Resultados comprobados

| Indicador | Resultado observado |
| --- | --- |
| Agentes Wazuh | 1 Windows activo (4.9.2) |
| Reglas personalizadas con alerta | 3: 100100, 100101 y 100102 |
| Alertas en el panel de 24 horas | 301; 37 de nivel 12 o superior |
| Autenticación | 7 fallos y 43 éxitos |
| Inventario GLPI | 2 equipos, 7 registros de software y 4 dispositivos de red |
| Respaldo GLPI | 2 archivos con verificación SHA-256 OK |
| Restauración GLPI | 1 entidad, 5 usuarios, 2 equipos y 7 registros de software |
| Recuperación Windows | 3 archivos de prueba presentes en destino |
| MTTD, MTTR, RTO real y respuesta activa | Sin evidencia suficiente |

![Agente Windows activo](evidencias/deteccion/agente-windows.png)

![Resumen de alertas](evidencias/deteccion/dashboard-alertas.png)

[Ver las 28 evidencias clasificadas](evidencias/README.md).

## Documentación del proyecto

| N.º | Documento | Contenido |
| :---: | :--- | :--- |
| 01 | [Ficha del reto y planificación](informes/01-ficha-reto.md) | Problema, objetivos, alcance, ABR y RACI |
| 02 | [Inventario de activos y análisis de riesgos](informes/02-inventario.md) | Activos, criticidad y riesgos |
| 03 | [Postura de seguridad y reforzamiento](informes/03-postura-hardening.md) | Diez controles y mediciones antes/después |
| 04 | [Plan de respuesta a incidentes y playbook](informes/04-irp-playbook.md) | IRP, comunicación y flujo de respuesta |
| 05 | [Informe forense inicial y cadena de custodia](informes/05-forense.md) | Preservación, hashes y custodia |
| 06 | [Simulacro tabletop, triage y resultados](informes/06-tabletop-triage.md) | Diez alertas, MTTD, MTTR y restauración |
| 07 | [Informe ejecutivo](informes/07-informe-ejecutivo.md) | Resumen para dirección y conclusión |
| 08 | [Cápsula de concienciación](informes/08-concienciacion.md) | Material para capacitación |
| 09 | [Bitácora y lecciones aprendidas](informes/09-bitacora.md) | Registro de actividades y reflexión |
| 10 | [Implementación y validación de controles](informes/10-implementacion.md) | Wazuh, Sysmon, FIM y reglas defensivas |

### Recursos del laboratorio

- [Diagrama de arquitectura](diagramas/arquitectura.md)
- [Evidencias y capturas](evidencias/README.md)
- [Configuraciones](configuraciones/README.md)
- [Scripts defensivos](scripts/README.md)


## Resumen del alcance

El reto 1 se centra en la detección temprana de precursores de ransomware, la respuesta activa y la recuperación. La seguridad perimetral con FortiGate no fue implementada, por lo que este requisito del núcleo común permanece sin cumplir.

## Estado de los entregables

- [ ] Ficha del reto, alcance y matriz RACI aprobados.
- [x] Diagrama lógico e inventario GLPI documentados (criticidad propuesta).
- [ ] Repositorio Git con configuraciones y scripts reales.
- [ ] Evaluación inicial y final de postura.
- [ ] Diez controles priorizados de reforzamiento.
- [x] Tres reglas de detección con alertas visibles.
- [ ] Respuesta activa validada.
- [ ] Plan de respuesta y playbook finalizados.
- [ ] Informe forense, hashes y cadena de custodia.
- [ ] Acta de tabletop con MTTD y MTTR.
- [ ] Informe ejecutivo y lecciones aprendidas.
- [ ] Cápsula de concienciación de cinco minutos.
- [ ] Video de evidencias de cinco a ocho minutos.
- [ ] Publicación en GitHub.
- [ ] Defensa en vivo de veinte minutos y preguntas individuales.

### Rúbrica de evaluación

| Bloque | Criterio | Peso |
| :--- | :--- | ---: |
| Práctica | Núcleo operativo | 15 % |
| Práctica | Controles del reto y validación | 20 % |
| Práctica | Detección y respuesta | 15 % |
| Práctica | Postura y reforzamiento | 10 % |
| Teoría | IRP y playbook | 10 % |
| Teoría | Informes forense y ejecutivo | 10 % |
| Competencias blandas | Comunicación en la defensa | 8 % |
| Competencias blandas | Trabajo en equipo | 6 % |
| Competencias blandas | Bitácora y ética | 6 % |
| **Total** | | **100 %** |

Fuente: guía del docente, páginas 14 y 15. No corresponde a una calificación obtenida.

## Ética profesional

Las actividades de validación se limitan al laboratorio propio y autorizado. No se realizarán pruebas contra Internet, la red del ITSE ni equipos de terceros. Se utilizarán datos ficticios y se protegerá cualquier información sensible incluida en las evidencias.

## Referencias

- Guía de proyectos finales de Técnicas de Seguridad Informática I (EID1067), ITSE, 11 de noviembre de 2026. Reto 1 y sección de entregables.
- [Documentación de Wazuh](https://documentation.wazuh.com/)
- [Microsoft Sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon)
- [Ubuntu](https://ubuntu.com/desktop)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [Docker](https://docs.docker.com/)
- [GitHub Docs](https://docs.github.com/)
