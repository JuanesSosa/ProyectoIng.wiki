# Diagramas del sistema

Esta sección reúne los diagramas de análisis y diseño del **Gestor de Notas Académicas**. Incluye los diagramas de secuencia de los principales procesos y los diagramas entidad-relación del modelo de datos.

> **Nota:** los diagramas de secuencia y entidad-relación sirven como documentación visual del proyecto. Antes de tratarlos como documentación técnica definitiva, contrasta los nombres de métodos, atributos, tablas y relaciones con la implementación actual del backend y el esquema de la base de datos.

## 1. Diagrama de secuencia: autenticación de usuario

Representa el inicio de sesión y la validación de las credenciales del usuario.

![Diagrama de secuencia: autenticación de usuario](images/01-secuencia-autenticacion-login.png)

## 2. Diagrama de secuencia: registrar estudiante

Representa el registro de un estudiante y la validación de que su documento no esté duplicado.

![Diagrama de secuencia: registrar estudiante](images/02-secuencia-registrar-estudiante.png)

## 3. Diagrama de secuencia: crear asignatura

Representa la creación de una asignatura y la comprobación de que su código sea único.

![Diagrama de secuencia: crear asignatura](images/03-secuencia-crear-asignatura.png)

## 4. Diagrama de secuencia: registrar nota

Representa el registro de una calificación, las validaciones y el manejo de errores por datos inválidos o notas duplicadas.

![Diagrama de secuencia: registrar nota](images/04-secuencia-registrar-nota.png)

## 5. Diagrama de secuencia: consultar notas de un estudiante

Representa la consulta de calificaciones con filtros opcionales, como periodo y asignatura.

![Diagrama de secuencia: consultar notas de un estudiante](images/05-secuencia-consultar-notas.png)

## 6. Diagrama de secuencia: generar resumen de notas por periodo

Representa la consulta de notas de un periodo y el cálculo de promedios y ponderaciones para construir el resumen académico.

![Diagrama de secuencia: generar resumen de notas por periodo](images/06-secuencia-resumen-notas-periodo.png)

## 7. Diagrama entidad-relación: gestión académica

Representa las entidades principales de la gestión académica y sus relaciones.

![Diagrama entidad-relación: gestión académica](images/07-entidad-relacion-gestion-academica.png)

## 8. Diagrama entidad-relación: alternativa del modelo

Se conserva esta segunda versión del diagrama entidad-relación como referencia adicional para su comparación y revisión frente a las entidades JPA reales.

![Diagrama entidad-relación: alternativa del modelo](images/08-entidad-relacion-gestion-academica-alternativo.png)

---

## Convenciones

- **PK:** clave primaria.
- **FK:** clave foránea.
- **UK:** atributo o conjunto de atributos único.
- **Línea de vida:** participante de una interacción en un diagrama de secuencia.
- **Flecha de mensaje:** llamada o respuesta entre participantes.
- **Cardinalidad:** cantidad de instancias que pueden participar en una relación del modelo entidad-relación.
