# Galpermex — Sistema web de gestión empresarial

<p align="center">
  <strong>Plataforma web para la gestión de clientes, empleados y solicitudes de contacto.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=dotnet&logoColor=white" alt="C#"/>
  <img src="https://img.shields.io/badge/ASP.NET%20MVC-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="ASP.NET MVC"/>
  <img src="https://img.shields.io/badge/.NET%20Framework-4.8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET Framework 4.8"/>
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
</p>

---

## Descripción del proyecto

Galpermex es un sistema web desarrollado para apoyar la gestión de procesos administrativos y comerciales de una empresa, centralizando en una plataforma la administración de empleados y clientes, el control de acceso mediante perfiles y el seguimiento de diferentes actividades del sistema.

El proyecto contempla tanto un sitio institucional de acceso público como módulos internos para la administración y atención de clientes.

Fue desarrollado como parte de las Residencias Profesionales del Instituto Tecnológico de Ciudad Madero.

## Mi participación en el proyecto

Participé como desarrollador principal de la versión inicial de Galpermex, siendo responsable de establecer la estructura técnica de la solución y desarrollar sus principales funcionalidades.

El desarrollo se realizó utilizando prácticas de Extreme Programming (XP), manteniendo comunicación continua con los involucrados para comprender sus necesidades y orientar la evolución del sistema.

Mi participación comprendió:

- **Desarrollo de software:** diseño de la estructura inicial, implementación de la arquitectura por capas y desarrollo de los módulos principales.
- **Análisis de requerimientos:** reuniones periódicas con los involucrados para identificar necesidades, evaluar propuestas y definir nuevas funcionalidades.
- **Mejora continua:** revisión de observaciones, corrección de problemas y ajustes funcionales a partir de la retroalimentación.
- **Implementación técnica:** desarrollo backend y frontend, integración con SQL Server y construcción de las funcionalidades del sistema.
- **Seguimiento del desarrollo:** revisión de avances y validación de mejoras con las personas involucradas.
- **Acompañamiento técnico:** después de desarrollar y entregar la versión inicial, brindé orientación y apoyo técnico a los compañeros que continuaron con el proyecto, facilitando la comprensión de la estructura y el funcionamiento del sistema.

### Metodología de trabajo: Extreme Programming (XP)

Se utilizaron prácticas de XP para favorecer la evolución progresiva del sistema y mantener una comunicación cercana con las personas involucradas.

```mermaid
flowchart TD
    A["Reuniones con involucrados"] --> B["Identificación de necesidades"]
    B --> C["Definición de mejoras y funcionalidades"]
    C --> D["Desarrollo e implementación"]
    D --> E["Revisión y retroalimentación"]
    E --> F["Correcciones y ajustes"]
    F --> A
```

Este ciclo permitió orientar el desarrollo a partir de las necesidades identificadas, incorporar mejoras y mantener una dinámica de trabajo basada en la retroalimentación continua.

## Funcionalidades principales

### 1. Sitio institucional

- Página de inicio y presentación de la empresa.
- Sección de servicios.
- Información institucional.
- Apartado de clientes.
- Formulario público de contacto.
- Sección de aviso de privacidad.

### 2. Administración de empleados

- Consulta de empleados registrados.
- Registro y edición de información.
- Habilitación e inhabilitación de cuentas.
- Consulta de información relacionada con la actividad de los usuarios.
- Acceso a funcionalidades administrativas según el perfil asignado.

### 3. Administración de clientes

- Registro y consulta de clientes.
- Edición de información.
- Habilitación e inhabilitación de cuentas.
- Administración desde los perfiles autorizados.

### 4. Autenticación y control de acceso

- Inicio y cierre de sesión.
- Diferenciación entre usuarios Administrador, Asesor y Cliente.
- Restricción de funcionalidades de acuerdo con el rol.
- Control de acceso a secciones internas mediante atributos de autorización.

### 5. Bitácora de conexiones

- Registro de eventos de inicio y cierre de sesión.
- Almacenamiento de información de las conexiones.
- Consulta del historial de actividad de empleados y clientes desde los módulos administrativos.

### 6. Gestión de solicitudes de contacto

- Recepción de solicitudes mediante un formulario público.
- Clasificación de solicitudes por asunto.
- Notificaciones por correo electrónico.
- Consulta de solicitudes desde el área administrativa.
- Seguimiento del estado de lectura de los mensajes.

---

## Arquitectura del sistema

Se implementó una arquitectura por capas para separar las responsabilidades de presentación, lógica de negocio, acceso a datos y representación de entidades.

```mermaid
flowchart TD
    A["Usuario"] --> B["Aplicación web ASP.NET MVC 5"]
    B --> C["Capa de negocio"]
    C --> D["Capa de datos"]
    D --> E[("Microsoft SQL Server")]
    F["Capa de entidades"] -.->|"Modelos compartidos"| B
    F -.-> C
    F -.-> D
```

### Organización de la solución

| Componente | Responsabilidad |
| :--- | :--- |
| `PaginaWeb_Galpermex_V1.0` | Presentación, controladores, vistas y navegación |
| `CapaNegocio` | Procesamiento y reglas de negocio |
| `CapaDatos` | Operaciones de acceso a la base de datos |
| `CapaEntidad` | Modelos y representación de las entidades |
| `Base de Datos` | Estructura SQL y procedimientos almacenados |

Esta organización permite mantener una separación clara entre las distintas partes de la aplicación y facilita el mantenimiento y la evolución de sus módulos.

### Flujo de atención de solicitudes

El módulo de contacto permite recibir información desde el sitio institucional y dar seguimiento a las solicitudes desde el área interna.

```mermaid
flowchart TD
    A["Visitante del sitio web"] --> B["Formulario de contacto"]
    B --> C["Registro de solicitud"]
    C --> D["Clasificación por asunto"]
    D --> E["Notificación por correo"]
    E --> F["Consulta en área administrativa"]
    F --> G["Seguimiento de la solicitud"]
```

## Modelo de datos

La base de datos se diseñó para organizar la información de los usuarios, la administración de accesos, el seguimiento de actividades y la atención de solicitudes.

El siguiente esquema presenta las principales entidades agrupadas por dominio funcional:

```mermaid
flowchart TB
    DB[("Base de datos Galpermex")]

    DB --> U["Usuarios y accesos"]
    DB --> L["Bitácoras y seguimiento"]
    DB --> C["Contacto y atención"]
    DB --> D["Documentos"]

    U --> U1["Empleados"]
    U --> U2["Clientes"]
    U --> U3["Roles"]
    U --> U4["Accion"]

    L --> L1["BitacoraConexiones"]
    L --> L2["BitacoraArchivos"]

    C --> C1["ContactoAsesores"]
    C --> C2["Asunto_Contacto"]
    C --> C3["BitacoraContactoAsesor"]

    D --> D1["ArchivosPDF"]
```

### Entidades principales

| Entidad | Propósito |
| :--- | :--- |
| `Empleados` | Información de empleados |
| `Clientes` | Información de clientes |
| `Roles` | Perfiles de acceso |
| `Accion` | Acciones registradas en el sistema |
| `BitacoraConexiones` | Historial de conexiones |
| `BitacoraArchivos` | Registro relacionado con archivos |
| `ArchivosPDF` | Entidad para archivos PDF |
| `ContactoAsesores` | Solicitudes de contacto |
| `Asunto_Contacto` | Clasificación de solicitudes |
| `BitacoraContactoAsesor` | Seguimiento de solicitudes |

---

## Tecnologías utilizadas

### Backend
- C#
- ASP.NET MVC 5
- .NET Framework 4.8
- ADO.NET

### Base de datos
- Microsoft SQL Server
- T-SQL
- Procedimientos almacenados

### Frontend
- HTML5
- CSS3
- JavaScript
- Bootstrap
- jQuery
- DataTables
- Font Awesome

### Herramientas de desarrollo
- Visual Studio
- SQL Server Management Studio

## Competencias técnicas y profesionales

### Desarrollo de software
- Desarrollo de aplicaciones web con C# y ASP.NET MVC.
- Diseño e implementación de arquitectura por capas.
- Programación orientada a objetos.
- Desarrollo de operaciones CRUD.
- Diseño y estructuración de bases de datos relacionales.
- Integración de aplicaciones con SQL Server.
- Acceso a datos mediante ADO.NET.
- Uso de procedimientos almacenados y consultas SQL.

### Análisis y gestión
- Levantamiento y análisis de requerimientos.
- Comunicación directa con involucrados.
- Identificación de oportunidades de mejora.
- Corrección de problemas y evolución funcional del sistema.
- Trabajo iterativo basado en prácticas de Extreme Programming (XP).
- Acompañamiento técnico y transferencia de conocimiento.

### Desarrollo frontend y seguridad
- Desarrollo de interfaces web con Bootstrap, jQuery y JavaScript.
- Implementación de autenticación y autorización basada en roles.
- Manejo de sesiones y restricciones de acceso.
- Integración de componentes frontend con funcionalidades backend.

---

## Contexto del proyecto

| Información | Detalle |
| :--- | :--- |
| **Proyecto** | Sistema de Control de Datos Galpermex |
| **Tipo** | Aplicación web empresarial |
| **Contexto** | Residencias Profesionales |
| **Institución** | Instituto Tecnológico de Ciudad Madero |
| **Rol** | Desarrollador principal de la versión inicial |
| **Metodología** | Extreme Programming (XP) |
| **Tecnologías principales** | C#, ASP.NET MVC 5 y SQL Server |

## Objetivo profesional

Este proyecto representa una experiencia de desarrollo de software en la que asumí la responsabilidad de construir la versión inicial de una solución empresarial, desde la organización de su arquitectura hasta la implementación de funcionalidades y el seguimiento de requerimientos con los involucrados.

Me permitió aplicar conocimientos de programación, bases de datos, arquitectura de software y desarrollo web, además de fortalecer habilidades de análisis, comunicación, resolución de problemas, colaboración y mejora continua.

---

<p align="center">
  <strong>Galpermex — Desarrollo de software orientado a procesos empresariales.</strong>
</p>
