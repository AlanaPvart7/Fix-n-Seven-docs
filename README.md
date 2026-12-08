# 📘 Fix n' Seven: documentación del proyecto

**Proyecto final de Programación Web (IS-912) · UNAH · 2026**

> Este repositorio es **solo la documentación**. El código está en **[AlanaPvart7/Fix-n-Seven](https://github.com/AlanaPvart7/Fix-n-Seven)**.
Equipo: Alana · César Sierra · Kevin Flores · Kevin Martínez

Fix n' Seven es un **SaaS multiempresa** para talleres de reparación de equipos electrónicos y distribuidores de equipos usados. Cada taller maneja clientes, equipos, órdenes de servicio y cobros, y emite **certificados de estado** que cualquier persona verifica escaneando un **QR**. Todos los talleres comparten una base de datos, pero cada uno solo ve sus datos gracias al `EnterpriseId` que viaja en el JWT.

| | |
|---|---|
| 🌐 Web | https://fix-n-seven.vercel.app |
| ⚙️ API | https://fixnseven-api.onrender.com (documentación en `/scalar/v1`) |
| 📌 Historias (Kanban) | https://github.com/users/Cesg1/projects/1/views/1 |
| 🎤 Presentación | [Fix_n_Seven_Presentacion.pdf](./presentacion/Fix_n_Seven_Presentacion.pdf) |
| 💻 Código | [`backend/`](https://github.com/AlanaPvart7/Fix-n-Seven/tree/main/backend) · [`frontend/`](https://github.com/AlanaPvart7/Fix-n-Seven/tree/main/frontend) · [`database/`](https://github.com/AlanaPvart7/Fix-n-Seven/tree/main/database) |

---

## Contenido

Este repositorio explica **cómo se construyó el proyecto, fase por fase**: qué se hizo, cómo funciona, qué buenas prácticas se aplicaron y dónde está cada cosa en el código.

| Fase | Tema | Qué vas a encontrar |
|---|---|---|
| **[Fase 1](./fase-1/README.md)** | Análisis y base de datos | El problema, las 31 historias de usuario, los contratos de la API y el diagrama entidad-relación (3FN y UUID v7) |
| **[Fase 2](./fase-2/README.md)** | Backend (.NET 10) | Clean Architecture, multiempresa, JWT, validación, errores y el mapa de los 75 endpoints |
| **[Fase 3](./fase-3/README.md)** | Frontend (React 19) | SPA, rutas protegidas, estado global, interceptores de Axios, Zod y custom hooks |
| **[Fase 4](./fase-4/README.md)** | Docker | Dockerfiles multi-stage, Nginx y `docker-compose` |
| **[Fase 5](./fase-5/README.md)** | CI/CD y nube | GitHub Actions, Render, Vercel, Neon y cuánto cuesta |
| **[Presentación](./presentacion/Fix_n_Seven_Presentacion.pdf)** | Exposición | Las 12 diapositivas en PDF |
| **[Cómo usar estos repositorios](./como-usar-el-repo.md)** | Git | Cómo levantar el proyecto y cómo editar esta documentación |

```mermaid
flowchart LR
    F1["Fase 1<br/>Análisis y BD"] --> F2["Fase 2<br/>Backend .NET"] --> F3["Fase 3<br/>Frontend React"] --> F4["Fase 4<br/>Docker"] --> F5["Fase 5<br/>CI/CD y nube"]
```

## El proyecto en cifras

| Dato | Valor |
|---|---|
| Historias de usuario / épicas | 31 / 8 |
| Tablas en la base de datos | 20 (13 con `EnterpriseId` y filtro global) |
| Migraciones de EF Core | 11 |
| Controladores / endpoints | 22 / 75 |
| Peticiones de prueba en `FixnSeven.API.http` | más de 270 |
| Roles | Admin, Recepción, Técnico (del taller) y Comprador |
| Costo mensual de la infraestructura | **$0** (planes gratuitos, ver [Fase 5](./fase-5/README.md#cuánto-cuesta)) |

## Stack

| Capa | Tecnologías |
|---|---|
| Backend | .NET 10, ASP.NET Core, Entity Framework Core 10 + Npgsql, FluentValidation, JWT, BCrypt, Scalar/OpenAPI, QuestPDF, QRCoder |
| Base de datos | PostgreSQL 16, UUID v7, 3FN |
| Frontend | React 19, TypeScript, Vite, React Router 7, Axios, Zod + React Hook Form, Tailwind CSS 4, Leaflet |
| Infraestructura | Docker (multi-stage, Alpine), Nginx, Docker Compose |
| CI/CD | GitHub Actions, Render, Vercel, Neon |
| Gestión | GitHub Projects (Kanban) |
