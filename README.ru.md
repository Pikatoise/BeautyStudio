<p align="center"><a href="README.md">English</a> | <strong>Русский</strong></p>

<h1 align="center">BeautyStudio</h1>
<p align="center">Русскоязычный прототип приложения для Windows, в котором можно вести услуги, клиентов и записи салона красоты.</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="Лицензия на код MIT"></a>
  <img src="https://img.shields.io/badge/.NET_Framework-4.7.2-512BD4?style=flat-square" alt=".NET Framework 4.7.2">
  <img src="https://img.shields.io/badge/Database-SQL_Server-A91D22?style=flat-square" alt="База данных SQL Server">
</p>
<p align="center"><a href="#возможности">Возможности</a> · <a href="docs/getting-started.md">Руководство по настройке и использованию</a></p>

## О проекте

При запуске настольное приложение открывает каталог услуг. Клиенты и записи на приём размещены на отдельных вкладках. Все три списка хранятся в базе данных SQL Server. Исходный код BeautyStudio доступен в решении `Soloon`. Готовых сборок в [GitHub Releases](https://github.com/Pikatoise/BeautyStudio/releases) пока нет.

## Возможности

- Добавление, редактирование и удаление услуг. Для каждой услуги можно указать стоимость, длительность в секундах, описание, скидку и путь к изображению.
- Добавление, редактирование и удаление карточек клиентов с контактными данными, датами, кодом пола и необязательным путём к фотографии.
- Добавление, редактирование и удаление записей, связывающих существующего клиента с услугой. Время приёма хранится как текст. Список показывает сохранённые комментарии, но поле «Описание» в форме их не сохраняет.

## Технологии

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light" alt="C#, WPF на .NET Framework 4.7.2">
</picture>

## Технические решения

### Модель Entity Framework на основе базы данных

[Модель EDMX](Soloon/Model1.edmx) связывает схему SQL Server с сущностями Entity Framework 6. Формы сохраняют изменения через общий контекст. После каждой операции главное окно заново загружает три списка.

## Лицензия

Оригинальный код проекта распространяется по [лицензии MIT](LICENSE). [Исходный код Entity Framework 6.2.0](https://github.com/dotnet/ef6/blob/6.2.0/License.txt) распространяется по Apache 2.0. [Extended WPF Toolkit 4.5.1](https://github.com/xceedsoftware/wpftoolkit/blob/4.5.1/license.md) распространяется по лицензии Xceed Community License, которая разрешает только некоммерческое использование и ограничивает распространение. Происхождение и условия повторного использования изображений из `Soloon/Услуги салона красоты/` не документированы. Лицензия MIT на них не распространяется.

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
