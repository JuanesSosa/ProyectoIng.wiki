# Gestión de riesgos

## 1. Propósito
Definir cómo identificar, analizar, priorizar, responder y monitorear eventos que puedan afectar el desarrollo, calidad, seguridad o entrega del **Gestor de Notas Académicas**.

## 2. Contexto
El sistema utiliza Java 21, Spring Boot 4, Angular 19, Node.js y MySQL 8. Maneja información académica, permisos diferenciados, calificaciones, rúbricas y archivos entregados por estudiantes. La integridad y confidencialidad de estos datos son prioritarias.

## 3. Método de valoración
Se asigna una escala de 1 a 5 para probabilidad e impacto. **Puntaje = Probabilidad × Impacto**.

| Valor | Probabilidad | Impacto |
|---:|---|---|
| 1 | Muy baja | Insignificante |
| 2 | Baja | Menor |
| 3 | Media | Moderado |
| 4 | Alta | Grave |
| 5 | Muy alta | Crítico |

| Puntaje | Nivel | Tratamiento |
|---:|---|---|
| 1–4 | Bajo | Aceptar y monitorear. |
| 5–9 | Medio | Mitigar y revisar periódicamente. |
| 10–16 | Alto | Priorizar mitigación y asignar responsable. |
| 17–25 | Crítico | Atender inmediatamente y activar contingencia. |

## 4. Registro inicial de riesgos

| ID | Riesgo | P | I | Puntaje | Nivel |
|---|---|---:|---:|---:|---|
| R01 | Fallo de conexión Spring Boot–MySQL por credenciales, puerto o variables incorrectas. | 3 | 4 | 12 | Alto |
| R02 | Incompatibilidad de Java, Node, Angular o dependencias. | 3 | 3 | 9 | Medio |
| R03 | Errores en promedios, acumulados o porcentajes de actividades y rúbricas. | 3 | 5 | 15 | Alto |
| R04 | Acceso no autorizado a notas o datos por fallos JWT o permisos por rol. | 2 | 5 | 10 | Alto |
| R05 | Pérdida, corrupción o modificación accidental de información académica. | 2 | 5 | 10 | Alto |
| R06 | Fallos al cargar, almacenar, descargar o validar entregas. | 3 | 4 | 12 | Alto |
| R07 | Errores de integración entre Angular y endpoints REST. | 3 | 4 | 12 | Alto |
| R08 | Envío de notas por correo no disponible por configuración o indisponibilidad de Brevo. | 3 | 2 | 6 | Medio |
| R09 | Defectos no detectados por cobertura insuficiente de pruebas. | 3 | 4 | 12 | Alto |
| R10 | Retrasos por distribución inadecuada de tareas o falta de seguimiento. | 3 | 4 | 12 | Alto |
| R11 | Exposición de contraseñas, JWT o claves API en Git. | 2 | 5 | 10 | Alto |
| R12 | Conflictos de cambios simultáneos o sobrescritura de funcionalidades. | 3 | 3 | 9 | Medio |

Las valoraciones son iniciales y deben revisarse con el estado real del proyecto.

## 5. Respuestas y contingencias

| ID | Prevención / mitigación | Contingencia |
|---|---|---|
| R01 | Documentar `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`; validar servicio, puerto y conexión. | Revisar logs, servicio MySQL, puerto y credenciales; restaurar configuración válida. |
| R02 | Fijar versiones y documentar instalaciones; usar Maven Wrapper y archivo de bloqueo del frontend si existe. | Instalar versión compatible y reconstruir dependencias. |
| R03 | Centralizar reglas y probar límites, porcentajes parciales y sumas máximas de 100 %. | Corregir lógica, revisar resultados afectados y repetir pruebas. |
| R04 | Verificar JWT y autorización backend para ADMIN, DOCENTE y ESTUDIANTE en cada endpoint. | Bloquear endpoint afectado, corregir permisos y rotar credenciales comprometidas. |
| R05 | Aplicar integridad referencial, validar operaciones destructivas y respaldar periódicamente. | Restaurar última copia válida y documentar recuperación. |
| R06 | Validar extensión, tamaño y permisos de archivos. | Rechazar archivos inválidos y recuperar desde respaldo si existe. |
| R07 | Definir contratos API y probar rutas, DTO y flujos de integración. | Aislar servicio defectuoso y corregir contrato antes de continuar. |
| R08 | Validar variables de Brevo y remitente; probar en desarrollo. | Informar que el correo no está configurado y mantener disponibles las demás funciones. |
| R09 | Ejecutar pruebas backend y frontend antes de integrar cambios. | Crear prueba de regresión, corregir y repetir suite afectada. |
| R10 | Dividir tareas, asignar responsables y hacer seguimiento semanal. | Repriorizar funcionalidades esenciales y aprobar actualización del cronograma. |
| R11 | Usar variables de entorno, excluir secretos y revisar cambios antes del push. | Revocar y rotar la credencial expuesta; evaluar limpieza del historial. |
| R12 | Usar ramas separadas, sincronizar y revisar Pull Requests. | Resolver conflictos, ejecutar pruebas y documentar la resolución. |

## 6. Monitoreo
En cada revisión semanal se comprobará vigencia, probabilidad, impacto, acciones preventivas, señales de materialización y necesidad de contingencia. Los riesgos materializados se registrarán como incidencias o Issues y se vincularán con los commits que los resuelvan.

## 7. Indicadores
- Riesgos críticos y altos abiertos.
- Riesgos materializados.
- Acciones de mitigación vencidas.
- Defectos por funcionalidad.
- Incidentes que afecten confidencialidad o integridad de calificaciones.

## 8. Escalamiento y revisión
Un riesgo crítico se comunica inmediatamente; uno alto debe tener acción y responsable. Cualquier riesgo que afecte notas, permisos o datos personales es prioritario. Los cambios de tiempo se reflejan en [[Cronograma]] y los cambios técnicos siguen [[Gestión de configuración]].

Este registro es una línea base propuesta. El equipo debe confirmar valoraciones, responsables y acciones según el avance real.
