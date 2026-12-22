<div align="center">

<h1>GradEm-UNA</h1>

<p><b>Plataforma de gestión de egresados y bolsa de empleo</b><br>Universidad Nacional de Costa Rica (UNA) · Ingeniería en Sistemas de Información</p>

<p>
<img src="https://skillicons.dev/icons?i=laravel,php,react,ts,tailwind,vite,mysql,githubactions&perline=8" alt="Laravel, PHP, React, TypeScript, Tailwind CSS, Vite, MySQL, GitHub Actions">
</p>

<p><a href="README.md">English</a> &nbsp;|&nbsp; <b>Español</b></p>

</div>

---

> **Nota.** Este es mi fork personal del repositorio del equipo [Josthyn-Villalobos-Sanchez-581/GradEm-UNA](https://github.com/Josthyn-Villalobos-Sanchez-581/GradEm-UNA), que mantengo aquí para mostrar el trabajo que realicé dentro de un equipo universitario de cinco personas. El repositorio original es la fuente oficial.

## Sobre el proyecto

GradEm-UNA es una aplicación web que conecta a la universidad con sus egresados. Mantiene los perfiles y currículums de los egresados, gestiona las empresas y sus ofertas de empleo, permite que los egresados se postulen y ofrece a los administradores herramientas para gestionar usuarios, permisos, cursos y estadísticas. Se desarrolló durante mi carrera de Ingeniería en Sistemas de Información, antes de mi práctica profesional supervisada (Muni Data), y fue la base de mucho de lo que apliqué después allí.

## Módulos principales

<table>
<tr>
<td width="50%" valign="top">

**Acceso y seguridad**<br>
Inicio de sesión, códigos de verificación por correo, recuperación de contraseña, control de sesión y acceso por roles y permisos (Laravel Sanctum y middleware propio).

</td>
<td width="50%" valign="top">

**Perfil del egresado y currículum**<br>
Datos personales y académicos, foto de perfil, plataformas externas y generador de currículum con exportación a PDF.

</td>
</tr>
<tr>
<td valign="top">

**Bolsa de empleo**<br>
Empresas, ofertas de empleo y postulaciones, con sus propios catálogos (áreas, modalidades, ubicaciones).

</td>
<td valign="top">

**Cursos y eventos**<br>
Gestión de cursos y notificaciones para los egresados.

</td>
</tr>
<tr>
<td valign="top">

**Documentos**<br>
Carga y gestión de documentos adjuntos, además de generación de certificados.

</td>
<td valign="top">

**Administración y estadísticas**<br>
Registro de usuarios por parte de administradores, gestión de permisos y un panel de estadísticas.

</td>
</tr>
</table>

## Mi aporte

Participé en todas las fases del proyecto (análisis, diseño, desarrollo y pruebas) y, dentro del equipo, desarrollé principalmente estos módulos:

- **Documentos**: carga y gestión de archivos.
- **Registro de usuarios**.
- **Cursos y eventos**.
- **Pruebas**: funcionales, unitarias y heurísticas.

El equipo trabajó por sprints. Una lección que me dejó este proyecto es que el esquema de la base de datos se modificó a mano en lugar de usar migraciones, lo que provocó inconsistencias entre la base de datos y el código; en mi proyecto posterior apliqué el enfoque contrario, con migraciones versionadas.

## Demo

Recorrido por el sistema (interfaz en español, datos de ejemplo).

https://github.com/user-attachments/assets/a3911d9c-0a65-45e7-8c86-37ac6393b405

## Capturas de pantalla

La interfaz está en español. Todos los datos mostrados son de ejemplo.

<table>
<tr>
<td colspan="2" align="center"><img src="docs/images/04-documents.png" alt="Pantalla de carga de documentos"><br><sub>Documentos: carga por tipo de documento</sub></td>
</tr>
<tr>
<td colspan="2" align="center"><img src="docs/images/05-courses.png" alt="Pantalla de gestión de cursos"><br><sub>Cursos: gestión, filtros y publicación</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="docs/images/01-register.png" alt="Selección del tipo de cuenta"><br><sub>Registro de usuarios: tipo de cuenta y verificación por correo</sub></td>
<td width="50%" align="center"><img src="docs/images/02-register-student.png" alt="Formulario de registro de estudiante"><br><sub>Registro de usuarios: formulario de estudiante</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/images/03-register-company.png" alt="Formulario de registro de empresa"><br><sub>Registro de usuarios: formulario de empresa</sub></td>
<td align="center"><img src="docs/images/06-statistics.png" alt="Panel de estadísticas"><br><sub>Estadísticas: ofertas y postulaciones</sub></td>
</tr>
</table>

## Stack tecnológico

| Capa | Tecnologías |
|---|---|
| Backend | PHP 8.2, Laravel 12, Laravel Sanctum, DomPDF |
| Frontend | React, TypeScript, Inertia.js, Tailwind CSS 4, Radix UI (shadcn/ui), Vite |
| Base de datos | MySQL |
| Pruebas | Pest, PHPUnit |
| Herramientas | ESLint, Prettier, Laravel Pint, GitHub Actions |

## Estructura del repositorio

```text
backend/
├── app/            Controladores, middleware, modelos, servicios
├── database/       Migraciones, factories, seeders
├── resources/      Páginas y componentes React + TypeScript
├── routes/         Rutas web y API
├── tests/          Pruebas con Pest
└── .github/        Flujos de CI
```

## Cómo ejecutarlo

Requisitos: PHP 8.2+, Composer, Node.js y un servidor MySQL.

```bash
git clone https://github.com/GeraldHR17/GradEm-UNA.git
cd GradEm-UNA/backend

composer install
npm install

cp .env.example .env
php artisan key:generate
# configurar las variables DB_* en .env

composer run dev     # servidores de desarrollo (Laravel y Vite)
composer test        # ejecutar las pruebas
```

> El repositorio solo incluye unas pocas migraciones de Laravel, porque la mayor parte del esquema se creó manualmente durante el desarrollo. Para ejecutar toda la aplicación en local también se necesita el esquema MySQL original del equipo.

## Autor

**Gerald J. Huertas Rodríguez** · Full Stack Developer · [LinkedIn](https://www.linkedin.com/in/gerald-huertas-249412344) · [GitHub](https://github.com/GeraldHR17)
