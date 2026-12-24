# Ivy One Business, One Platform: business management app in C# and .NET

[![.NET](https://github.com/SpaceCorps/ivy-one-business-one-platform/actions/workflows/build.yaml/badge.svg)](https://github.com/SpaceCorps/ivy-one-business-one-platform/actions/workflows/build.yaml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

**An all-in-one business management web app, written entirely in C# with [Ivy](https://github.com/Ivy-Interactive/Ivy).** Accounting, CRM, sales, inventory, HR, projects and more sit side by side as apps in one browser window, on one SQLite database.

Ivy is a web framework for building interactive web applications with C# and .NET, so there is no separate frontend project here.

[Apps](#apps) · [Run it](#run-it) · [Docker](#docker) · [Project layout](#project-layout) · [License](#license)

## Apps

| Area | Apps |
|---|---|
| Finance and sales | Accounting, CRM, Sales, Point of Sale, Subscriptions, Rental, Sign |
| Operations | Inventory, Purchase, Manufacturing, Field Service, Project, Planning, Timesheets |
| People and support | HR, Helpdesk, Discuss, Knowledge, Documents |
| Marketing and web | Email Marketing, Social Marketing, Website |
| Overview and tools | Main Dashboard, Dashboard, Studio |

The app creates its SQLite database (`business_platform.db`) on the first start and fills it with sample data.

## Run it

> **Note:** the project does not build with the current Ivy 1.x package (checked in December 2026): the compiler can't find the `Ivy` namespace. The steps below work again once the package reference is fixed.

You need the [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0).

```sh
git clone https://github.com/SpaceCorps/ivy-one-business-one-platform.git
cd ivy-one-business-one-platform
dotnet watch
```

The console shows the address to open in your browser.

## Docker

```sh
docker build -t ivy-one-business .
docker run --rm -p 8080:80 ivy-one-business
```

Then open <http://localhost:8080>. The database lives inside the container, so removing the container removes the data.

## Deploy

With the Ivy command-line tool:

```sh
ivy deploy
```

## Project layout

| Path | What is in it |
|---|---|
| `Apps/` | One folder per app, plus the main dashboard |
| `Data/` | The Entity Framework Core context and entities |
| `Services/` | Database setup and sample data |
| `Program.cs` | Server start-up |

## Related projects

- [obop](https://github.com/SpaceCorps/obop): the open-source business platform SpaceCorps now builds in Rust, a separate codebase
- [open-accounting-sweden](https://github.com/SpaceCorps/open-accounting-sweden): self-hosted bookkeeping for Swedish companies

Built by [SpaceCorps](https://spacecorps.tech). More projects: [github.com/SpaceCorps](https://github.com/SpaceCorps).

## License

Apache-2.0, see [LICENSE](LICENSE).
