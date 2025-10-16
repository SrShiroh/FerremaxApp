# Ferremax-App

(Este proyecto fue creado con la finalidad de presentarlo como examén de fin de semestre de la materia Programación orientada a objetos)

## Descripción

Ferremax-App es una aplicación simple de escritorio diseñada para la gestión interna de una empresa. Permite a los administradores y empleados interactuar con un sistema centralizado para gestionar usuarios y solicitudes de manera eficiente.

## Funcionalidades Principales

La aplicación cuenta con dos roles de usuario principales: Administrador y Empleado.

### Funcionalidades del Administrador
- **Inicio de Sesión:** Acceso seguro a la aplicación.
- **Registro de Nuevos Usuarios:** Capacidad para crear cuentas para nuevos empleados o administradores, asignándoles un rol específico.
- **Gestión de Empleados:** Visualizar, editar y eliminar perfiles de empleados.
- **Visualización de Solicitudes:** Ver todas las solicitudes generadas por los empleados.

### Funcionalidades del Empleado
- **Inicio de Sesión:** Acceso seguro a la aplicación.
- **Creación de Solicitudes:** Generar nuevas solicitudes de productos o servicios.
- **Visualización de Solicitudes Propias:** Ver el estado y los detalles de las solicitudes que ha creado.

## Estructura del Proyecto

El proyecto sigue una arquitectura Modelo-Vista-Controlador (MVC) para separar las responsabilidades y facilitar el mantenimiento.

- `src/main/java/com/ferremax/`: Directorio raíz del código fuente.
  - `controller/`: Contiene los controladores que manejan la lógica de negocio y la interacción entre el modelo y la vista (`LoginController`).
  - `dao/`: (Data Access Object) Clases responsables de interactuar con la base de datos (`UsuarioDAO`, `SolicitudDAO`).
  - `db/`: Gestiona la conexión con la base de datos (`DatabaseConnection`).
  - `gui/`: Contiene todas las clases de la interfaz gráfica de usuario (vistas), construidas con Java Swing (`LoginFrame`, `AdminMainFrame`, etc.).
  - `model/`: Define los objetos del dominio de la aplicación (`Usuario`, `Solicitud`, `RolUsuario`, `EstadoSolicitud`).
  - `security/`: Maneja la sesión del usuario (`SessionManager`).
  - `util/`: Clases de utilidad para validaciones y manejo de excepciones.
  - `Main.java`: Punto de entrada de la aplicación.
- `src/main/resources/`: Contiene recursos estáticos.
  - `database.sql`: Script para la creación de la estructura de la base de datos.
  - `db.properties`: Archivo de configuración para los parámetros de conexión a la base de datos.
  - `images/`: Iconos e imágenes utilizadas en la interfaz.

## Tecnologías Utilizadas

- **Lenguaje:** Java
- **Interfaz Gráfica:** Java Swing
- **Base de Datos:** SQL (la configuración se encuentra en `db.properties`)
- **Gestión de Dependencias:** Maven (a través del `pom.xml`)

## Cómo Empezar

### Prerrequisitos
- JDK 8 o superior.
- Un sistema de gestión de bases de datos SQL (MySQL).
- Apache Maven.
