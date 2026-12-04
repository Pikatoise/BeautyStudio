# BeautyStudio Setup and Usage Guide

## Getting Started
Use Windows, Git, Visual Studio with the **.NET desktop development** workload and **.NET Framework 4.7.2 targeting pack**, SQL Server Express LocalDB, and `sqlcmd`. The walkthrough was verified with Visual Studio MSBuild and SQL Server 2025 LocalDB.

From Developer PowerShell for Visual Studio, build the executable from source.

```powershell
git clone https://github.com/Pikatoise/BeautyStudio.git
cd BeautyStudio
msbuild .\Soloon.sln /restore /p:Configuration=Release
```

## Configuration

Create a fresh private LocalDB instance named `BeautyStudioReadme`. The supplied [SQL export](../BeautyStudio.sql) contains machine-specific database file paths and no seed records. Create the database under `demo-local`, import the table and constraint batches, and seed the required gender codes.

```powershell
SqlLocalDB create BeautyStudioReadme -s
$ErrorActionPreference = 'Stop'
$server = '(localdb)\BeautyStudioReadme'
$demoDir = New-Item -ItemType Directory -Force .\demo-local
$dataPath = (Join-Path $demoDir.FullName 'Soloon.mdf').Replace("'", "''")
$logPath = (Join-Path $demoDir.FullName 'Soloon_log.ldf').Replace("'", "''")
$schema = Get-Content .\BeautyStudio.sql -Raw
$tables = [regex]::Split($schema, '(?m)^USE \[Soloon\]\r?\nGO\r?\n', 2)[1]
@"
CREATE DATABASE [Soloon]
ON (NAME = N'Soloon', FILENAME = N'$dataPath')
LOG ON (NAME = N'Soloon_log', FILENAME = N'$logPath')
GO
USE [Soloon]
GO
$tables
"@ | Set-Content (Join-Path $demoDir.FullName 'schema.sql') -Encoding Unicode
sqlcmd -S $server -E -b -i (Join-Path $demoDir.FullName 'schema.sql')
if ($LASTEXITCODE -ne 0) { throw 'Schema import failed.' }
sqlcmd -S $server -E -b -d Soloon -Q "INSERT dbo.Gender (Code, Name) VALUES (N'F', N'Female'), (N'M', N'Male');"
if ($LASTEXITCODE -ne 0) { throw 'Lookup insert failed.' }
```

Point the built `Soloon.exe.config` at the private instance before launching. The app uses the `SoloonEntities3` entry. The example updates all four Entity Framework entries and keeps their metadata, database name, and Windows authentication settings.

```powershell
$config = '.\Soloon\bin\Release\Soloon.exe.config'
[xml]$settings = Get-Content $config -Raw
foreach ($entry in $settings.configuration.connectionStrings.add) {
    $entry.connectionString = $entry.connectionString -replace '(?i)data source=[^;]+', "data source=$server"
}
$settings.Save((Resolve-Path $config).Path)
```

## Usage

```powershell
.\Soloon\bin\Release\Soloon.exe
```

1. In **Услуги** (Services), use **Добавить** (Add) to create a fictional service such as `Demo manicure` with a cost of `900` and a duration of `2700` seconds. Save with **Добавить/Редактировать**.
2. In **Клиенты** (Clients), add a fictional client with a first name, surname, patronymic, registration date, phone, and gender code `F` or `M`. A fictional email such as `client@example.test` is suitable.
3. In **Запись** (Appointments), choose the client and service from the lists, enter a time such as `2026-12-05 10:00`, and save. Use unique service titles and unique full names with all three name parts, since the form resolves selections by their displayed text.
4. Select the appointment and use **Изменить** (Edit) to change its time. Use **Удалить** (Delete) to remove the appointment before deleting the client or service it references.
