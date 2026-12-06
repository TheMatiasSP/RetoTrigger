# RetoTrigger

# Auditoría de Actualizaciones con Triggers en SQL Server

| Autor |
| :--- |
| **Solano Pino Matías Manuel** |


Proyecto desarrollado como solución al reto de **Triggers en SQL Server**. Permite respaldar de forma automática los datos anteriores a cada `UPDATE` realizado en la tabla `alumnos` hacia una tabla histórica `[backup]` mediante la tabla virtual `deleted`, garantizando trazabilidad de fecha y hora. Incluye el script SQL completo, datos de prueba y consultas de verificación.

---

## 📋 Requisitos Cumplidos

- [x] Creación de las tablas `alumnos` y `[backup]` con un mínimo de 5 campos cada una (6 y 8 campos respectivamente).
- [x] Implementación de un Trigger (`tr_backup_alumnos_update`) disparado automáticamente ante eventos `UPDATE`.
- [x] Captura de los datos anteriores a la modificación mediante la tabla lógica `deleted` de SQL Server.
- [x] Juego de datos de prueba e instrucciones de validación (`SELECT` antes y después de actualizar).
- [x] Script SQL completo, estructurado e idempotente (reinicia la base de datos si ya existe).

---

## Estructura de la Base de Datos

El script crea la base de datos `RetoTrigger_DB` con dos tablas principales:

### 1. Tabla `dbo.alumnos` (Tabla Principal)
Almacena la información vigente de los estudiantes.

| Campo | Tipo de Dato | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id_alumno` | `INT` | `IDENTITY(1,1) PRIMARY KEY` | Identificador único del alumno |
| `nombre` | `NVARCHAR(50)` | `NOT NULL` | Nombre del alumno |
| `apellido` | `NVARCHAR(50)` | `NOT NULL` | Apellido del alumno |
| `email` | `NVARCHAR(100)` | `NOT NULL` | Correo electrónico institucional |
| `carrera` | `NVARCHAR(80)` | `NOT NULL` | Carrera universitaria |
| `promedio` | `DECIMAL(4, 2)` | `NOT NULL` | Promedio académico actual |

### 2. Tabla `dbo.[backup]` (Tabla de Auditoría)
Almacena el historial de estados previos cada vez que un registro de `alumnos` es actualizado. *(Se encierra entre corchetes `[backup]` debido a que `BACKUP` es una palabra reservada en T-SQL).*

| Campo | Tipo de Dato | Restricciones | Descripción |
| :--- | :--- | :--- | :--- |
| `id_backup` | `INT` | `IDENTITY(1,1) PRIMARY KEY` | Identificador único del registro de respaldo |
| `id_alumno` | `INT` | `NOT NULL` | ID del alumno modificado |
| `nombre_anterior` | `NVARCHAR(50)` | `NOT NULL` | Nombre antes del cambio |
| `apellido_anterior` | `NVARCHAR(50)` | `NOT NULL` | Apellido antes del cambio |
| `email_anterior` | `NVARCHAR(100)` | `NOT NULL` | Email antes del cambio |
| `carrera_anterior` | `NVARCHAR(80)` | `NOT NULL` | Carrera antes del cambio |
| `promedio_anterior` | `DECIMAL(4, 2)` | `NOT NULL` | Promedio antes del cambio |
| `fecha_modificacion` | `DATETIME` | `NOT NULL DEFAULT GETDATE()` | Fecha y hora exacta de la actualización |

---

## 🔍 Explicación de las Partes Clave del Código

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

### 2. Tablas `alumnos` y `[backup]`
* **`dbo.alumnos` (6 campos):** Almacena los datos actuales del estudiante (`id_alumno`, `nombre`, `apellido`, `email`, `carrera`, `promedio`).
* **`dbo.[backup]` (8 campos):** Guarda los valores previos al cambio junto con `id_backup` y `fecha_modificacion` (`DEFAULT GETDATE()`). Se escribe entre corchetes `[backup]` porque `BACKUP` es una palabra reservada en SQL Server.

### 3. Trigger `AFTER UPDATE` y tabla virtual `deleted`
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

### 4. Pruebas y validación
* Inserta 3 alumnos iniciales y comprueba con `SELECT` que `[backup]` empieza vacía.
* Ejecuta un `UPDATE` sobre `id_alumno = 1` y vuelve a consultar ambas tablas para verificar que `alumnos` muestra el dato nuevo y `[backup]` conserva el anterior.

---

##  Cómo Ejecutar el Proyecto

1. Abre **SQL Server Management Studio (SSMS)** 
2. Conéctate a tu instancia local o remota de SQL Server.
3. Abre el archivo `.sql` incluido en este repositorio.
4. Ejecuta el script completo presionando `F5` (o ejecútalo por bloques separados por `GO` para observar cada etapa).

---

## 🧪 Caso Práctico de Prueba

El script inserta 3 alumnos iniciales (`Carlos Mendoza`, `Lucía Fernández` y `Mateo Rojas`) y actualiza el registro con `id_alumno = 1`:

```sql
UPDATE dbo.alumnos
SET carrera = 'Ingeniería de Software', promedio = 16.80
WHERE id_alumno = 1;
```

### Resultado Esperado

* **En `dbo.alumnos`:** El registro `1` refleja su nueva carrera (*Ingeniería de Software*) y nuevo promedio (`16.80`).
* **En `dbo.[backup]`:** Se inserta automáticamente un registro conservando su carrera original (*Ingeniería de Sistemas*), su promedio previo (`15.50`) y la marca de tiempo (`fecha_modificacion`).


