<p align="center"><strong>English</strong> | <a href="README.ru.md">Русский</a></p>

<h1 align="center">BeautyStudio</h1>
<p align="center">A Russian-language Windows prototype for managing beauty salon services, clients, and appointments.</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="Code license MIT"></a>
  <img src="https://img.shields.io/badge/.NET_Framework-4.7.2-512BD4?style=flat-square" alt=".NET Framework 4.7.2">
  <img src="https://img.shields.io/badge/Database-SQL_Server-A91D22?style=flat-square" alt="SQL Server database">
</p>
<p align="center"><a href="#features">Features</a> · <a href="docs/getting-started.md">Setup and usage guide</a></p>

## Overview

The desktop app opens directly to a service catalog and provides separate tabs for client profiles and appointments. A SQL Server database stores all three lists. BeautyStudio is available as source in the `Soloon` solution. [GitHub Releases](https://github.com/Pikatoise/BeautyStudio/releases) has no published builds.

## Features

- Add, edit, and delete services. Each service can have a price, duration in seconds, description, discount, and image path.
- Add, edit, and delete client profiles with contact details, dates, a gender code, and an optional photo path.
- Add, edit, and delete appointments that link an existing client and service. Appointment time is stored as text. The list displays stored comments, but the appointment form's description field does not save them.

## Tech Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light" alt="C#, WPF on .NET Framework 4.7.2">
</picture>

## Technical Highlights

### Database-first Entity Framework model

The checked-in [EDMX model](Soloon/Model1.edmx) maps the SQL Server schema to Entity Framework 6 entities. Each editor saves through the same context, and the main window reloads its three lists after an operation.

## License

The project's original source code is under the [MIT License](LICENSE). The [Entity Framework 6.2.0 source](https://github.com/dotnet/ef6/blob/6.2.0/License.txt) uses Apache 2.0. [Extended WPF Toolkit 4.5.1](https://github.com/xceedsoftware/wpftoolkit/blob/4.5.1/license.md) uses the Xceed Community License, which restricts use to noncommercial scenarios and imposes distribution limits. The bundled salon images under `Soloon/Услуги салона красоты/` have undocumented provenance and reuse terms and are outside the MIT grant.

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
