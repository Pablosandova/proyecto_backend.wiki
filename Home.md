Welcome to the proyecto_backend wiki!
# Documentación de la Base de Datos

## Descripción General
Esta base de datos está diseñada para una empresa de servicios de desarrollo y telecomunicaciones. Contiene información sobre los servicios ofrecidos, la misión y visión de la empresa, las ciudades donde opera, y la relación entre servicios y ciudades.

---

## Tablas de la Base de Datos

### 1. Tabla `Servicios`
Almacena información sobre los servicios ofrecidos por la empresa.

| Campo              | Tipo de Dato       | Descripción                                      |
|--------------------|--------------------|------------------------------------------------|
| `id`              | BIGINT UNSIGNED    | Identificador único del servicio (PK).         |
| `Nombre`          | VARCHAR(255)       | Nombre del servicio.                           |
| `Costo`           | BIGINT             | Costo del servicio.                            |
| `Duracion`        | BIGINT             | Duración del servicio en días.                 |
| `Descripcion`     | BIGINT             | Descripción del servicio.                      |
| `Tipo`            | VARCHAR(255)       | Tipo de servicio (e.g., Desarrollo, Soporte).  |
| `Min integrantes` | BIGINT             | Número mínimo de integrantes requeridos.       |
| `Max integrantes` | BIGINT             | Número máximo de integrantes permitidos.       |

---

### 2. Tabla `Nosotros`
Contiene información sobre la misión, visión, equipo y jerarquía de la empresa.

| Campo       | Tipo de Dato    | Descripción                                |
|-------------|-----------------|--------------------------------------------|
| `id`        | BIGINT UNSIGNED | Identificador único (PK).                  |
| `Mision`    | VARCHAR(255)    | Misión de la empresa.                      |
| `Vision`    | VARCHAR(255)    | Visión de la empresa.                      |
| `Equipo`    | VARCHAR(255)    | Descripción del equipo de trabajo.         |
| `Jerarquia` | VARCHAR(255)    | Estructura jerárquica de la empresa.       |

---

### 3. Tabla `Ciudades`
Lista las ciudades donde la empresa ofrece sus servicios.

| Campo    | Tipo de Dato    | Descripción                                |
|----------|-----------------|--------------------------------------------|
| `id`     | BIGINT UNSIGNED | Identificador único de la ciudad (PK).     |
| `Nombre` | VARCHAR(255)    | Nombre de la ciudad.                       |

---

### 4. Tabla `ServiciosCiudades`
Relaciona los servicios con las ciudades donde están disponibles.

| Campo        | Tipo de Dato    | Descripción                                |
|--------------|-----------------|--------------------------------------------|
| `id`         | BIGINT UNSIGNED | Identificador único de la relación (PK).   |
| `idServicio` | BIGINT UNSIGNED | Identificador del servicio (FK).          |
| `idCiudad`   | BIGINT UNSIGNED | Identificador de la ciudad (FK).          |

#### Restricciones:
- **`serviciosciudades_idciudad_foreign`**: Llave foránea que referencia el campo `id` de la tabla `Ciudades`.
- **`serviciosciudades_idservicio_foreign`**: Llave foránea que referencia el campo `id` de la tabla `Servicios`.

---

## Relaciones entre Tablas

1. **`Servicios` ↔ `ServiciosCiudades`**:
   - Un servicio puede estar disponible en múltiples ciudades.
   - Relación: Uno a Muchos.

2. **`Ciudades` ↔ `ServiciosCiudades`**:
   - Una ciudad puede tener múltiples servicios disponibles.
   - Relación: Uno a Muchos.

---

## Ejemplo de Consultas

### 1. Obtener todos los servicios disponibles en una ciudad específica:
```sql
SELECT s.Nombre, s.Costo, s.Tipo
FROM Servicios s
JOIN ServiciosCiudades sc ON s.id = sc.idServicio
JOIN Ciudades c ON sc.idCiudad = c.id
WHERE c.Nombre = 'Ciudad de México';



![conexion a localhost](https://github.com/user-attachments/assets/29bea177-878b-4763-8e37-de2b7a5288b4)
