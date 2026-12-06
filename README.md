# Auditoría de Actualizaciones con Triggers en SQL Server

| Autor |
| :--- |
| **Solano Pino Matías Manuel** |

---

Proyecto desarrollado como solución al reto de **Triggers en SQL Server**. Permite respaldar de forma automática los datos anteriores a cada `UPDATE` realizado en la tabla `alumnos` hacia una tabla histórica `[backup]` mediante la tabla virtual `deleted`, garantizando trazabilidad de fecha y hora. Incluye el script SQL completo, datos de prueba y consultas de verificación.

---

## Requisitos Cumplidos

- [x] Creación de las tablas `alumnos` y `[backup]` con un mínimo de 5 campos cada una (6 y 8 campos respectivamente).
- [x] Implementación de un Trigger (`tr_backup_alumnos_update`) disparado automáticamente ante eventos `UPDATE`.
- [x] Captura de los datos anteriores a la modificación mediante la tabla lógica `deleted` de SQL Server.
- [x] Juego de datos de prueba e instrucciones de validación (`SELECT` antes y después de actualizar).
- [x] Script SQL completo, estructurado e idempotente (reinicia la base de datos si ya existe).

---

## Estructura de la Base de Datos

El script crea la base de datos `RetoTrigger_DB` con dos tablas principales:

### 1. Tabla `dbo.alumnos` (Tabla Principal)
Almacena la información vigente de los estudiantes (6 campos):

```sql
CREATE TABLE dbo.alumnos (
    id_alumno INT IDENTITY(1,1) NOT NULL PRIMARY KEY,
    nombre NVARCHAR(50) NOT NULL,
    apellido NVARCHAR(50) NOT NULL,
    email NVARCHAR(100) NOT NULL,
    carrera NVARCHAR(80) NOT NULL,
    promedio DECIMAL(4, 2) NOT NULL
);
```

### 2. Tabla `dbo.[backup]` (Tabla de Auditoría)
Almacena el historial de estados previos cada vez que un registro de `alumnos` es actualizado (8 campos). *(Se encierra entre corchetes `[backup]` debido a que `BACKUP` es una palabra reservada en T-SQL).*

```sql
CREATE TABLE dbo.[backup] (
    id_backup INT IDENTITY(1,1) NOT NULL PRIMARY KEY,
    id_alumno INT NOT NULL,
    nombre_anterior NVARCHAR(50) NOT NULL,
    apellido_anterior NVARCHAR(50) NOT NULL,
    email_anterior NVARCHAR(100) NOT NULL,
    carrera_anterior NVARCHAR(80) NOT NULL,
    promedio_anterior DECIMAL(4, 2) NOT NULL,
    fecha_modificacion DATETIME NOT NULL DEFAULT GETDATE()
);
```

---

## Explicación de las Partes Clave del Código

### 1. Reinicio seguro y creación de la base de datos
```sql
IF DB_ID('RetoTrigger_DB') IS NOT NULL
BEGIN
    ALTER DATABASE [RetoTrigger_DB] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
    DROP DATABASE [RetoTrigger_DB];
END
GO
CREATE DATABASE [RetoTrigger_DB];
```
* Verifica si la base de datos ya existe con `DB_ID(...)`.
* Si existe, expulsa conexiones activas (`SINGLE_USER WITH ROLLBACK IMMEDIATE`) y la elimina para que el script pueda ejecutarse varias veces sin fallos.

### 2. Trigger `AFTER UPDATE` y tabla virtual `deleted`
```sql
CREATE TRIGGER dbo.tr_backup_alumnos_update
ON dbo.alumnos
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;

    INSERT INTO dbo.[backup] (
        id_alumno, nombre_anterior, apellido_anterior,
        email_anterior, carrera_anterior, promedio_anterior
    )
    SELECT
        d.id_alumno, d.nombre, d.apellido,
        d.email, d.carrera, d.promedio
    FROM deleted d;
END;
```
* **`AFTER UPDATE`:** Se dispara automáticamente justo después de que se modifica una fila en `dbo.alumnos`.
* **`SET NOCOUNT ON`:** Evita que SQL Server devuelva mensajes extra de conteo de filas afectadas dentro del trigger.
* **Tabla `deleted`:** En T-SQL no existe `OLD`. Durante un `UPDATE`, SQL Server guarda en `deleted` los valores originales de las filas antes del cambio. Usar `INSERT INTO ... SELECT ... FROM deleted` permite auditar tanto un registro como varios registros actualizados a la vez.

### 3. Pruebas y validación
```sql
-- Inserción de datos iniciales
INSERT INTO dbo.alumnos (nombre, apellido, email, carrera, promedio)
VALUES 
    ('Carlos', 'Mendoza', 'carlos@uni.edu', 'Ingeniería de Sistemas', 15.50),
    ('Lucía', 'Fernández', 'lucia@uni.edu', 'Arquitectura', 17.20),
    ('Mateo', 'Rojas', 'mateo@uni.edu', 'Administración', 14.00);

-- Actualización para disparar el Trigger
UPDATE dbo.alumnos
SET carrera = 'Ingeniería de Software', promedio = 16.80
WHERE id_alumno = 1;

-- Verificación de resultados
SELECT * FROM dbo.alumnos ORDER BY id_alumno;
SELECT * FROM dbo.[backup] ORDER BY id_backup;
```

---


## Resultado Esperado

* **En `dbo.alumnos`:** El registro `1` refleja su nueva carrera (*Ingeniería de Software*) y nuevo promedio (`16.80`).
* **En `dbo.[backup]`:** Se inserta automáticamente un registro conservando su carrera original (*Ingeniería de Sistemas*), su promedio previo (`15.50`) y la marca de tiempo (`fecha_modificacion`).
