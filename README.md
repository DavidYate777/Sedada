<div align="center">

# SEDADA

### Sistema de Gestión Integral para Restaurantes

Aplicación web desarrollada en **Java 17**, utilizando el patrón de arquitectura **Modelo–Vista–Controlador (MVC)** y tecnologías orientadas al desarrollo web, gestión de bases de datos y ejecución de aplicaciones Java.

<br>

<a href="https://www.java.com/">
<img src="https://img.shields.io/badge/Java%2017-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 17">
</a>

<a href="https://www.jetbrains.com/idea/">
<img src="https://img.shields.io/badge/IntelliJ%20IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white" alt="IntelliJ IDEA">
</a>

<a href="https://www.postgresql.org/">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
</a>

<a href="https://supabase.com/">
<img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase">
</a>

<a href="https://www.mysql.com/">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
</a>

<a href="https://glassfish.org/">
<img src="https://img.shields.io/badge/GlassFish-2C2255?style=for-the-badge&logo=glassfish&logoColor=white" alt="GlassFish">
</a>

<a href="https://developer.mozilla.org/es/docs/Web/HTML">
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
</a>

<a href="https://git-scm.com/">
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
</a>

<br><br>

<img src="https://img.shields.io/badge/Architecture-MVC-6DB33F?style=flat-square" alt="MVC Architecture">

<img src="https://img.shields.io/badge/Status-En%20desarrollo-orange?style=flat-square" alt="Project Status">

<img src="https://img.shields.io/badge/Platform-Web-blue?style=flat-square" alt="Web Platform">

</div>

---

## Descripción

**SEDADA** es un sistema web orientado a la gestión integral de restaurantes.

El proyecto está desarrollado principalmente en **Java 17** y utiliza el patrón de arquitectura **Modelo–Vista–Controlador (MVC)** para organizar sus diferentes componentes.

La aplicación integra tecnologías de desarrollo web, bases de datos relacionales y herramientas de servidor para proporcionar una solución orientada a la administración de información de establecimientos gastronómicos.

El proyecto se encuentra actualmente en **desarrollo y evolución**.

---

## Propósito

El propósito principal de SEDADA es desarrollar una solución tecnológica que permita digitalizar y centralizar diferentes procesos administrativos de un restaurante.

El proyecto está orientado a aplicar conocimientos relacionados con:

- Desarrollo de software.
- Programación orientada a objetos.
- Desarrollo de aplicaciones web.
- Arquitectura MVC.
- Bases de datos relacionales.
- Conectividad mediante JDBC.
- Gestión de información.
- Control de acceso.
- Desarrollo y ejecución de aplicaciones Java.

---

## Tecnologías utilizadas

### Lenguaje de programación

<div align="center">

<a href="https://www.java.com/">
<img src="https://img.shields.io/badge/Java%2017-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 17">
</a>

</div>

**Java 17** es el lenguaje principal utilizado para el desarrollo de SEDADA.

El proyecto aplica conceptos de programación orientada a objetos y separación de responsabilidades.

---

### Entorno de desarrollo

<div align="center">

<a href="https://www.jetbrains.com/idea/">
<img src="https://img.shields.io/badge/IntelliJ%20IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white" alt="IntelliJ IDEA">
</a>

</div>

**IntelliJ IDEA** es el entorno de desarrollo utilizado para la creación, organización, compilación y ejecución del proyecto.

---

### Desarrollo web

<div align="center">

<a href="https://developer.mozilla.org/es/docs/Web/HTML">
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
</a>

<a href="https://developer.mozilla.org/es/docs/Web/CSS">
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
</a>

</div>

Las tecnologías web utilizadas permiten construir y presentar la interfaz de usuario de la aplicación mediante vistas desarrolladas directamente en archivos **HTML** (reemplazando el uso anterior de JSP).

| Tecnología | Uso                                            |
| ---------- | ---------------------------------------------- |
| **HTML5**  | Estructura y vistas de las páginas del sistema |
| **CSS3**   | Diseño y estilos de las interfaces             |

---

## Arquitectura

<div align="center">

<img src="https://img.shields.io/badge/MVC-Model%20View%20Controller-6DB33F?style=for-the-badge" alt="MVC">

</div>

SEDADA utiliza el patrón **Modelo–Vista–Controlador (MVC)** como arquitectura principal.

```text
                    SEDADA
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
     MODELO          VISTA       CONTROLADOR
        |              |              |
        +--------------+--------------+
                       |
                       v
                 BASE DE DATOS
