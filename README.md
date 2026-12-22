<div align="center">

<h1>GradEm-UNA</h1>

<p><b>Graduate management and job placement platform</b><br>Universidad Nacional de Costa Rica (UNA) · Information Systems Engineering</p>

<p>
<img src="https://skillicons.dev/icons?i=laravel,php,react,ts,tailwind,vite,mysql,githubactions&perline=8" alt="Laravel, PHP, React, TypeScript, Tailwind CSS, Vite, MySQL, GitHub Actions">
</p>

<p><b>English</b> &nbsp;|&nbsp; <a href="README.es.md">Español</a></p>

</div>

---

> **Note.** This is my personal fork of the team repository [Josthyn-Villalobos-Sanchez-581/GradEm-UNA](https://github.com/Josthyn-Villalobos-Sanchez-581/GradEm-UNA), kept here to showcase the work I did as part of a five-person university team. The upstream repository is the source of truth.

## About the project

GradEm-UNA is a web application that connects the university with its graduates. It keeps graduate profiles and CVs, manages companies and their job offers, lets graduates apply to them, and gives administrators tools to manage users, permissions, courses and statistics. It was built during my Information Systems Engineering degree, before my supervised professional practice (Muni Data), and it was the foundation for much of what I later applied there.

## Main modules

<table>
<tr>
<td width="50%" valign="top">

**Access and security**<br>
Login, e-mail verification codes, password recovery, session control, and role and permission based access (Laravel Sanctum plus custom middleware).

</td>
<td width="50%" valign="top">

**Graduate profiles and CV**<br>
Personal and academic data, profile photo, external platforms, and a CV builder with PDF export.

</td>
</tr>
<tr>
<td valign="top">

**Job board**<br>
Companies, job offers and applications, with their own catalogs (areas, modalities, locations).

</td>
<td valign="top">

**Courses and events**<br>
Course management and notifications for graduates.

</td>
</tr>
<tr>
<td valign="top">

**Documents**<br>
Upload and management of attached documents, plus certificate generation.

</td>
<td valign="top">

**Administration and statistics**<br>
User registration by administrators, permissions management and a statistics dashboard.

</td>
</tr>
</table>

## My contribution

I worked in all the phases of the project (analysis, design, development and testing) and, inside the team, I mainly built these modules:

- **Documents**: upload and management of files.
- **User registration**.
- **Courses and events**.
- **Testing**: functional, unit and heuristic tests.

The team worked in sprints. One lesson I took from this project is that the database schema was changed by hand instead of through migrations, which caused mismatches between the database and the code; I applied the opposite approach, versioned migrations, in my later project.

## Demo

A walkthrough of the system (interface in Spanish, sample data).



https://github.com/user-attachments/assets/a3911d9c-0a65-45e7-8c86-37ac6393b405



## Screenshots

The interface is in Spanish. All data shown is sample data.

<table>
<tr>
<td colspan="2" align="center"><img src="docs/images/04-documents.png" alt="Document upload screen"><br><sub>Documents: upload by document type</sub></td>
</tr>
<tr>
<td colspan="2" align="center"><img src="docs/images/05-courses.png" alt="Course management screen"><br><sub>Courses: management, filters and publishing</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="docs/images/01-register.png" alt="Account type selection"><br><sub>User registration: account type and e-mail verification</sub></td>
<td width="50%" align="center"><img src="docs/images/02-register-student.png" alt="Student registration form"><br><sub>User registration: student form</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/images/03-register-company.png" alt="Company registration form"><br><sub>User registration: company form</sub></td>
<td align="center"><img src="docs/images/06-statistics.png" alt="Statistics dashboard"><br><sub>Statistics: offers and applications</sub></td>
</tr>
</table>

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | PHP 8.2, Laravel 12, Laravel Sanctum, DomPDF |
| Frontend | React, TypeScript, Inertia.js, Tailwind CSS 4, Radix UI (shadcn/ui), Vite |
| Database | MySQL |
| Testing | Pest, PHPUnit |
| Tooling | ESLint, Prettier, Laravel Pint, GitHub Actions |

## Repository structure

```text
backend/
├── app/            Controllers, middleware, models, services
├── database/       Migrations, factories, seeders
├── resources/      React + TypeScript pages and components
├── routes/         Web and API routes
├── tests/          Pest tests
└── .github/        CI workflows
```

## Getting started

Requirements: PHP 8.2+, Composer, Node.js and a MySQL server.

```bash
git clone https://github.com/GeraldHR17/GradEm-UNA.git
cd GradEm-UNA/backend

composer install
npm install

cp .env.example .env
php artisan key:generate
# configure the DB_* variables in .env

composer run dev     # development servers (Laravel and Vite)
composer test        # run the test suite
```

> The repository only includes a few Laravel migrations, because most of the schema was created manually during development. To run the whole application locally you also need the original MySQL schema from the team.

## Author

**Gerald J. Huertas Rodríguez** · Full Stack Developer · [LinkedIn](https://www.linkedin.com/in/gerald-huertas-249412344) · [GitHub](https://github.com/GeraldHR17)
