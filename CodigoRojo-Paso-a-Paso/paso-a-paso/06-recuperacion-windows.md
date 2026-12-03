# 06. Recuperación de archivos Windows

[Inicio de la guía](README.md) · [Anterior](05-respaldos-glpi.md) · [Siguiente](07-resultados.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Paso 24. Identificar los archivos señuelo

En Windows, comprobar el directorio de prueba existente:

```powershell
Get-ChildItem 'C:\Senuelo\RTO_Lab'
```

Se observan tres archivos de texto de prueba y un directorio de simulación. No utilizar datos reales de pacientes.

![Directorio de archivos señuelo](capturas/recuperacion/archivos-prueba.png)

*Directorio de archivos señuelo.*
## Paso 25. Verificar las copias

```powershell
Get-ChildItem 'C:\Backup_Senuelo_RTO'
```

El respaldo contiene los tres archivos de Administración, Laboratorio y Paciente.

![Archivos de respaldo Windows](capturas/recuperacion/respaldo-windows.png)

*Archivos de respaldo Windows.*
## Paso 26. Verificar los archivos restaurados

```powershell
Get-ChildItem 'C:\RTO_Recovery_Test'
```

La captura muestra los mismos tres nombres y tamaños que el respaldo. La recuperación se verificó en un directorio independiente.

![Tres archivos restaurados](capturas/recuperacion/archivos-restaurados.png)

*Tres archivos restaurados.*
## Paso 27. Revisar los hashes

```powershell
Get-FileHash 'C:\Backup_Senuelo_RTO\*' -Algorithm SHA256
```

![Hashes de los archivos del respaldo](capturas/recuperacion/hashes-windows.png)

*Hashes de los archivos del respaldo.*
### Comprobación adicional recomendada (no acreditada)

Calcular SHA-256 de los archivos restaurados y comparar cada valor con el respaldo correspondiente. Registrar también la hora de inicio de restauración y la hora de verificación. Los tamaños coincidentes no bastan para probar igualdad de contenido.

---

[Inicio de la guía](README.md) · [Anterior](05-respaldos-glpi.md) · [Siguiente](07-resultados.md)
