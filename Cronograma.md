# Cronograma del proyecto

## 1. Propósito y alcance
Este cronograma organiza la planeación, desarrollo, integración, pruebas y documentación del **Gestor de Notas Académicas**. Es una propuesta relativa: las semanas se cuentan desde la aprobación del plan. El equipo debe confirmar las fechas calendario y responsables antes de convertirlo en línea base.

El proyecto contempla backend Java 21 + Spring Boot 4, frontend Angular 19, Node.js, MySQL 8, autenticación JWT, pruebas JUnit/H2 y Karma/Chrome Headless. Incluye administración de usuarios, estudiantes, asignaturas, grupos y matrículas; actividades, rúbricas, calificaciones, seguimiento académico, entregas y envío de notas por correo mediante Brevo cuando esté configurado.

## 2. Plan de trabajo propuesto

| Fase | Periodo estimado | Actividades | Entregable / criterio de cierre |
|---|---|---|---|
| Planeación y análisis | Semana 1 | Revisar alcance, requisitos, roles, reglas de negocio y prioridades. | Alcance y requisitos revisados por el equipo. |
| Preparación del entorno | Semana 1 | Verificar Java 21, Maven Wrapper, Node, Angular, MySQL, variables y Git. | Entorno reproducible y guía de ejecución. |
| Diseño y persistencia | Semana 2 | Revisar arquitectura, entidades, relaciones, restricciones y conexión MySQL. | Modelo de dominio y persistencia coherentes. |
| Backend y seguridad | Semanas 2–3 | Revisar API REST, servicios, repositorios, DTO, JWT y permisos por rol. | API operativa y endpoints principales verificados. |
| Frontend | Semanas 3–4 | Construir páginas, componentes, servicios HTTP, formularios, guards e interceptor. | Interfaces conectadas con el backend. |
| Integración funcional | Semana 5 | Integrar flujos ADMIN, DOCENTE y ESTUDIANTE; probar notas, rúbricas y entregas. | Flujos principales ejecutables de extremo a extremo. |
| Pruebas y correcciones | Semana 6 | Ejecutar pruebas unitarias, integración y pruebas manuales por rol. | Evidencias de pruebas y defectos críticos corregidos. |
| Documentación y cierre | Semana 6 | Actualizar README, Wiki, instalación, API, riesgos y configuración. | Documentación consistente y demostración funcional. |

## 3. Diagrama de Gantt de referencia

> Las fechas son ilustrativas y deben ajustarse al calendario académico y a la fecha real de inicio.

```mermaid
gantt
    title Cronograma propuesto - Gestor de Notas Académicas
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Planeación
    Análisis y alcance              :a1, 2026-11-23, 7d
    Preparación del entorno         :a2, 2026-11-23, 7d
    section Diseño y desarrollo
    Diseño y persistencia           :a3, after a2, 7d
    Backend y seguridad             :a4, after a3, 14d
    Frontend                        :a5, 2026-12-07, 14d
    section Integración y calidad
    Integración funcional           :a6, 2026-12-21, 7d
    Pruebas y correcciones          :a7, after a6, 7d
    section Cierre
    Documentación y demostración    :a8, after a7, 7d
```

## 4. Hitos de control

| Hito | Evidencia |
|---|---|
| H1. Planeación aprobada | Alcance, requisitos y cronograma revisados. |
| H2. Entorno preparado | Backend y frontend ejecutables siguiendo la guía. |
| H3. Backend integrado | API, conexión MySQL y permisos verificados. |
| H4. Frontend integrado | Flujos principales consumen la API. |
| H5. Funcionalidades verificadas | Roles y reglas de calificación probados. |
| H6. Entrega documentada | Pruebas, Wiki, README y versión revisados. |

## 5. Seguimiento y control
En una reunión semanal se revisarán actividades previstas y completadas, responsables, fechas, porcentaje de avance, evidencias, bloqueos y acciones correctivas. Los cambios que afecten alcance, duración o entregables se registran según [[Gestión de configuración]].

## 6. Responsables funcionales
| Frente | Responsabilidad |
|---|---|
| Coordinación | Mantener cronograma, convocar seguimiento y registrar acuerdos. |
| Backend y base de datos | API, lógica de negocio, persistencia, seguridad y pruebas backend. |
| Frontend | Interfaz Angular, navegación, formularios e integración API. |
| Calidad y documentación | Casos de prueba, evidencias, Wiki y guías. |

La asignación nominal debe acordarse con los integrantes reales; una persona puede asumir más de un frente.
