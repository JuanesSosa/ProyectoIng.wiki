<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>B. Documentación del proyecto</span></h1><h2><span>1. Descripción</span></h2><p><span>El Gestor de Notas Académicas es una aplicación web fullstack orientada a la administración de información académica. Permite gestionar usuarios, estudiantes, asignaturas y calificaciones mediante una interfaz web conectada a un backend y una base de datos relacional.</span></p><h2><span>2. Objetivo general</span></h2><p><span>Desarrollar una aplicación web que centralice la gestión de notas académicas y facilite su registro, actualización y consulta, aplicando reglas de negocio y permisos de acceso.</span></p><h2><span>3. Objetivos específicos</span></h2><ul><li><p><span>Gestionar usuarios según sus roles.</span></p></li><li><p><span>Administrar la información de estudiantes y asignaturas.</span></p></li><li><p><span>Permitir a los docentes registrar y actualizar calificaciones.</span></p></li><li><p><span>Facilitar la consulta de notas y promedios.</span></p></li><li><p><span>Restringir el acceso a la información de acuerdo con los permisos de cada rol.</span></p></li><li><p><span>Validar los datos antes de almacenarlos.</span></p></li><li><p><span>Mantener la integridad de la información académica.</span></p></li></ul><h2><span>4. Alcance funcional</span></h2><p><span>El proyecto contempla:</span></p><ul><li><p><span>Autenticación de usuarios.</span></p></li><li><p><span>Administración de usuarios.</span></p></li><li><p><span>Gestión de estudiantes.</span></p></li><li><p><span>Gestión de asignaturas.</span></p></li><li><p><span>Registro y actualización de notas.</span></p></li><li><p><span>Consulta de calificaciones.</span></p></li><li><p><span>Consulta de promedios.</span></p></li><li><p><span>Panel de información para los roles autorizados.</span></p></li></ul><p><span>La generación de informes se considera una posible ampliación futura.</span></p><h2><span>5. Tecnologías</span></h2>
Tecnología | Función
-- | --
Java 21 | Lenguaje del backend
Spring Boot 4 | Desarrollo de servicios y API
Angular 19 | Interfaz de usuario
MySQL 8 | Persistencia de información
JWT | Autenticación mediante tokens
Maven | Gestión y ejecución del backend
Node.js y npm | Herramientas del frontend
H2 | Base de datos en memoria para pruebas del backend

<h2><span>6. Organización del código</span></h2><h3><span>Backend</span></h3><p><span>El backend está organizado en paquetes relacionados con configuración, controladores, DTO, excepciones, entidades, repositorios, seguridad y servicios.</span></p><h3><span>Frontend</span></h3><p><span>El frontend contiene módulos y carpetas para modelos, autenticación, guards, interceptores, servicios, estructura visual y páginas de la aplicación.</span></p><p><span>Esta separación facilita el mantenimiento y la organización de las responsabilidades del sistema.</span></p></body></html><!--EndFragment-->
</body>
</html>