# Diagrama de arquitectura del software

## 1. Descripción general

El **Gestor de Notas Académicas** utiliza una arquitectura web cliente-servidor de tres capas principales: presentación (Angular), lógica de negocio y API REST (Spring Boot), y persistencia (MySQL). El frontend se comunica con el backend mediante solicitudes HTTP; las operaciones protegidas utilizan un token JWT en la cabecera `Authorization: Bearer`.

El backend también interactúa con dos recursos externos o complementarios: el almacenamiento de archivos de entregas en el servidor y la API HTTPS de Brevo para el envío de correos con informes de notas.

## 2. Diagrama general

```mermaid
flowchart TB
    U[Usuarios del sistema<br/>Administrador · Docente · Estudiante]

    subgraph FE[Frontend — Angular 19]
      UI[Interfaz web<br/>Login · Inicio · Usuarios · Estudiantes<br/>Asignaturas · Grupos · Notas]
      AUTH[Autenticación y autorización en cliente<br/>AuthService · AuthGuard]
      HTTP[Servicios HTTP<br/>Usuario · Estudiante · Asignatura<br/>Grupo · Actividad]
      INT[AuthInterceptor<br/>Adjunta token JWT cuando existe]
      UI --> AUTH
      UI --> HTTP
      AUTH --> HTTP
      HTTP --> INT
    end

    subgraph BE[Backend — Java 21 / Spring Boot 4]
      API[API REST<br/>Controladores: Auth, Usuario, Estudiante,<br/>Asignatura, Grupo, Actividad, Entrega y Correo]
      SEC[Seguridad<br/>Spring Security · Filtro JWT · CORS<br/>Roles ADMIN · DOCENTE · ESTUDIANTE]
      SVC[Servicios y reglas de negocio<br/>Autenticación · Permisos · Gestión académica<br/>Cálculo y progreso de notas · Entregas · Correo]
      REP[Repositorios Spring Data JPA]
      ORM[Hibernate / JPA]
      API --> SEC
      SEC --> SVC
      SVC --> REP
      REP --> ORM
    end

    DB[(MySQL 8<br/>Base de datos gestor_notas<br/>Usuarios · Estudiantes · Asignaturas<br/>Grupos · Matrículas · Actividades<br/>Criterios · Calificaciones · Entregas)]
    FILES[(Almacenamiento de archivos<br/>Carpeta configurada UPLOADS_DIR)]
    BREVO[API HTTPS de Brevo<br/>Envío de correos]

    U --> UI
    INT <-->|HTTP / JSON<br/>API REST · puerto 8080| API
    ORM <-->|SQL| DB
    SVC -->|Guardar / leer archivos| FILES
    SVC -->|Solicitud HTTPS<br/>API key configurada| BREVO
```

## 3. Responsabilidad de cada capa

| Capa | Tecnología / componentes | Responsabilidad |
|---|---|---|
| Presentación | Angular 19 | Mostrar las pantallas y permitir la interacción de administradores, docentes y estudiantes. |
| Comunicación del frontend | Servicios Angular y `HttpClient` | Consumir los endpoints REST del backend. |
| Autenticación del frontend | `AuthService`, `AuthGuard` y `AuthInterceptor` | Gestionar la sesión del usuario, proteger rutas y adjuntar el JWT a las solicitudes que lo requieren. |
| API y seguridad | Spring Boot 4, controladores y Spring Security | Recibir solicitudes HTTP, validar el JWT, aplicar CORS y controlar el acceso según el rol. |
| Lógica de negocio | Clases de servicio | Aplicar reglas académicas, permisos, cálculos de notas, seguimiento del progreso, gestión de entregas y envío de correos. |
| Persistencia | Spring Data JPA, Hibernate y repositorios | Consultar y guardar la información del sistema en la base de datos. |
| Base de datos | MySQL 8 | Almacenar usuarios, roles, estudiantes, asignaturas, grupos, matrículas, actividades, rúbricas, calificaciones y metadatos de entregas. |
| Archivos | Almacenamiento del servidor | Guardar los archivos que los estudiantes adjuntan a las actividades. La ruta se configura mediante `UPLOADS_DIR`. |
| Correo | API HTTPS de Brevo | Enviar por correo los informes de notas cuando se configura la clave API y el remitente. |

## 4. Flujo principal de comunicación

1. El usuario ingresa a la aplicación web desarrollada en Angular.
2. Para iniciar sesión, el frontend envía las credenciales al endpoint `POST /api/auth/login`.
3. El backend valida las credenciales y, si son correctas, devuelve un token JWT y los datos básicos del usuario y su rol.
4. En las solicitudes protegidas, el interceptor de Angular adjunta el token en la cabecera `Authorization: Bearer <token>`.
5. Spring Security valida el token y aplica los permisos correspondientes al rol y al recurso solicitado.
6. El controlador recibe la petición y delega la operación al servicio correspondiente.
7. Los servicios aplican las reglas de negocio y utilizan los repositorios JPA para consultar o actualizar MySQL.
8. El backend devuelve una respuesta HTTP (normalmente datos JSON) al frontend, que actualiza la interfaz.

## 5. Flujos complementarios

- **Entrega de actividades:** el estudiante carga un archivo desde Angular; el backend valida la operación, guarda el archivo en el almacenamiento configurado y registra la información asociada en la base de datos.
- **Envío de notas por correo:** el servicio de correo prepara la información de las calificaciones y realiza una solicitud HTTPS a Brevo. Esta función requiere `BREVO_API_KEY` y `MAIL_FROM`.
- **Control de acceso:** el administrador gestiona la información general; el docente administra actividades, rúbricas y calificaciones de sus grupos; el estudiante consulta su propio seguimiento y gestiona sus entregas.

## 6. Tecnologías y configuración de ejecución

- **Frontend:** Angular 19, ejecutado normalmente en `http://localhost:4200`.
- **Backend:** Java 21 y Spring Boot 4, ejecutado normalmente en `http://localhost:8080`.
- **Base de datos:** MySQL 8, normalmente en el puerto `3306`.
- **Autenticación:** JWT con esquema Bearer.
- **Comunicación:** HTTP/REST entre frontend y backend; HTTPS para la integración con Brevo.

Los puertos indicados corresponden a la configuración local documentada; pueden cambiarse mediante configuración del entorno.

## 7. Ubicación de los componentes en el código

- `frontend/src/app/pages/`: pantallas de la aplicación.
- `frontend/src/app/core/`: autenticación, guardas, interceptor y utilidades compartidas.
- `frontend/src/app/services/`: servicios HTTP del frontend.
- `backend/src/main/java/com/fullstack/fullstack/controller/`: controladores REST.
- `backend/src/main/java/com/fullstack/fullstack/config/` y `security/`: configuración de seguridad y JWT.
- `backend/src/main/java/com/fullstack/fullstack/service/`: lógica de negocio.
- `backend/src/main/java/com/fullstack/fullstack/repository/`: repositorios de persistencia.
- `backend/src/main/java/com/fullstack/fullstack/model/entity/`: entidades del dominio.
- `backend/src/main/resources/application.properties`: configuración de conexión, CORS, JWT, archivos y correo.

---

**Proyecto:** Gestor de Notas Académicas  
**Área:** Ingeniería de Sistemas  
**Documento:** Arquitectura del software
