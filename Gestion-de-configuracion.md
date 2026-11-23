# Gestión de configuración

## 1. Propósito
Establecer reglas para identificar, organizar, versionar, controlar, verificar y mantener los elementos del **Gestor de Notas Académicas**, preservando la integridad del producto y la trazabilidad de cada cambio.

## 2. Alcance
Incluye código backend y frontend, dependencias, configuración de construcción, persistencia, variables de entorno, pruebas, documentación, archivos de entregas y configuración de servicios externos.

## 3. Elementos de configuración

| Elemento | Ubicación / referencia | Control |
|---|---|---|
| Backend Java | `backend/` | Git, revisión de código, Maven Wrapper y pruebas JUnit. |
| Frontend Angular | `frontend/` | Git, dependencias, revisión y pruebas Karma. |
| Construcción backend | `backend/pom.xml`, `backend/mvnw`, `backend/mvnw.cmd` | Revisar cambios y compatibilidad. |
| Configuración frontend | `frontend/package.json` y archivo de bloqueo si existe | Mantener dependencias reproducibles. |
| Persistencia | Entidades y configuración de conexión | Proteger credenciales y validar integridad. |
| Seguridad | JWT y autorización | Revisar permisos y no versionar secretos. |
| Archivos | Directorio configurado por `UPLOADS_DIR` | Validar acceso, almacenamiento y respaldo. |
| Documentación | `README.md`, `instalaciones.md`, `EJECUCION_PROYECTO.md` y Wiki | Actualizar con cambios técnicos o funcionales. |
| Pruebas | Pruebas backend y frontend | Versionar y ejecutar antes de integrar. |

## 4. Herramientas y repositorio
El proyecto utiliza Git y GitHub. Repositorio: https://github.com/JuanesSosa/ProyectoIng

La rama `main` representa la línea de integración estable. Los cambios nuevos deben desarrollarse en ramas independientes y, cuando el flujo del equipo lo permita, integrarse mediante Pull Requests.

## 5. Estrategia de ramas

| Rama | Uso |
|---|---|
| `main` | Versión estable e integrada. |
| `feature/nombre-funcionalidad` | Funcionalidades nuevas. |
| `fix/nombre-error` | Corrección de defectos. |
| `docs/nombre-documentacion` | Documentación. |
| `test/nombre-prueba` | Pruebas. |

### Flujo recomendado

```bash
git checkout main
git pull origin main
git checkout -b docs/gestion-proyecto

git status
git diff
git add .
git commit -m "docs: agrega planes de gestión del proyecto"
git push -u origin docs/gestion-proyecto
```

Después se crea un Pull Request hacia `main`, se revisa el cambio y se ejecutan las pruebas pertinentes antes de integrar. Si el equipo trabaja directamente sobre `main`, debe mantener commits pequeños y verificables y coordinar los cambios compartidos.

## 6. Convención de commits

| Prefijo | Uso | Ejemplo |
|---|---|---|
| `feat:` | Nueva funcionalidad | `feat: agrega seguimiento de notas` |
| `fix:` | Corrección | `fix: valida porcentajes de rúbrica` |
| `docs:` | Documentación | `docs: actualiza guía de instalación` |
| `test:` | Pruebas | `test: agrega pruebas de promedio ponderado` |
| `refactor:` | Reestructuración interna | `refactor: organiza servicios de calificación` |
| `chore:` | Mantenimiento | `chore: actualiza dependencias` |

Cada commit debe representar un cambio coherente y tener un mensaje descriptivo.

## 7. Control de cambios
Todo cambio que afecte código, datos, seguridad, dependencias o documentación debe seguir este proceso:

1. Solicitar y describir el cambio y su motivo.
2. Analizar impacto en backend, frontend, base de datos, pruebas y documentación.
3. Acordar prioridad y aprobación con el equipo.
4. Implementar en una rama apropiada.
5. Ejecutar pruebas y revisar regresiones.
6. Integrar el cambio mediante revisión.
7. Actualizar Wiki, README o guías cuando corresponda.

Los cambios en reglas de calificación, permisos, datos o archivos requieren pruebas específicas.

## 8. Configuración por entorno

Variables documentadas para backend:

| Variable | Propósito |
|---|---|
| `DB_URL` | Dirección JDBC de MySQL. |
| `DB_USERNAME` | Usuario de conexión. |
| `DB_PASSWORD` | Contraseña de conexión. |
| `JWT_SECRET` | Secreto privado para firmar JWT; mínimo 32 caracteres. |
| `JWT_EXPIRATION_MINUTES` | Tiempo de expiración del token. |
| `CORS_ALLOWED_ORIGIN` | Origen permitido del frontend. |
| `SEED_ENABLED` | Control de datos iniciales. |
| `UPLOADS_DIR` | Directorio de entregas. |
| `BREVO_API_KEY` | Clave privada del servicio de correo. |
| `MAIL_FROM` | Remitente verificado. |
| `MAIL_FROM_NAME` | Nombre opcional del remitente. |

**Reglas de seguridad:**
- No subir contraseñas, tokens, claves API ni `.env` con valores reales.
- Versionar solo plantillas con valores ficticios o vacíos.
- Mantener secretos fuera del historial de Git.
- Si una credencial se publica, revocarla y generar otra.
- En producción, desactivar datos de demostración mediante la configuración correspondiente.

## 9. Líneas base

| Línea base | Contenido | Criterio |
|---|---|---|
| LB-01 Requisitos y diseño | Alcance, requisitos, reglas y arquitectura. | Revisión del equipo. |
| LB-02 Backend y persistencia | API, entidades, seguridad y conexión a datos. | Pruebas backend y revisión técnica. |
| LB-03 Frontend integrado | Interfaz Angular conectada a la API. | Flujos principales funcionales. |
| LB-04 Versión candidata | Sistema integrado, pruebas y documentación. | Defectos críticos corregidos. |
| LB-05 Entrega | Código, documentación y versión identificada. | Aprobación de entrega. |

Toda modificación posterior a una línea base debe quedar trazada mediante commits y, cuando aplique, Pull Requests.

## 10. Verificación
Antes de integrar o entregar una versión se debe comprobar:
- Backend compila y ejecuta pruebas.
- Frontend instala dependencias y compila.
- No se incluyen secretos ni archivos locales innecesarios.
- Variables de entorno documentadas.
- Permisos ADMIN, DOCENTE y ESTUDIANTE correctos.
- Cálculos de actividades, rúbricas y notas conservan sus reglas.
- Carga y descarga de archivos mantiene sus restricciones.
- Documentación corresponde a la versión del código.

Comandos de referencia:

```bash
# Backend
cd backend
./mvnw test

# Frontend
cd frontend
npm install
npm run test:ci
```

En Windows se utiliza `mvnw.cmd`; para evitar el bloqueo de PowerShell con npm puede utilizarse `npm.cmd`.

## 11. Respaldo y recuperación
Mantener el repositorio remoto actualizado, conservar commits descriptivos y realizar copias de seguridad de MySQL y de los archivos de entregas según la política acordada. Probar periódicamente la restauración. Git conserva el historial del código, pero **no reemplaza** los respaldos de la base de datos ni de los archivos subidos por estudiantes.

## 12. Responsabilidades
| Rol funcional | Responsabilidad |
|---|---|
| Coordinación | Prioridades y aprobación de cambios de alcance. |
| Desarrolladores | Ramas, commits y mantenimiento del código. |
| Revisor técnico | Revisar cambios, pruebas, seguridad y compatibilidad. |
| Documentación | Mantener Wiki y guías sincronizadas. |

El equipo debe asignar estos roles a sus integrantes reales.

## 13. Relación con otros planes
- Cambios de alcance o duración: [[Cronograma]].
- Riesgos asociados a cambios, seguridad o pérdida de información: [[Gestión de riesgos]].
- Versiones entregadas: cumplir hitos y criterios acordados.

## 14. Mantenimiento
El equipo debe revisar y aprobar este procedimiento. Se actualizará cuando cambien tecnologías, estructura del repositorio, proceso de integración o criterios de entrega.
