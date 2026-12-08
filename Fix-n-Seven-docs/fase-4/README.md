# 🐳 Fase 4: Contenerización con Docker y Nginx

[⬅️ Fase 3](../fase-3/README.md) · [Índice](../README.md) · [Fase 5 ➡️](../fase-5/README.md)

## El problema que resuelve

«En mi máquina sí funcionaba». Cada computadora tiene versiones distintas de .NET, Node o PostgreSQL. Docker empaqueta la aplicación con todo lo que necesita en una **imagen**; un **contenedor** es esa imagen corriendo, igual en cualquier computadora o servidor.

## Dockerfiles multi-stage

Un Dockerfile **multi-stage** tiene una etapa pesada para compilar y una liviana para ejecutar, que solo copia el resultado. La imagen final no trae el SDK ni el código fuente.

| Imagen | Etapa 1: compilar | Etapa 2: ejecutar |
|---|---|---|
| [`backend/Dockerfile`](https://github.com/AlanaPvart7/Fix-n-Seven/blob/main/backend/Dockerfile) | `dotnet/sdk:10.0-alpine`: `restore` (en caché) y `publish -c Release` | `dotnet/aspnet:10.0-alpine` con ICU (cultura `es-HN`), `tzdata` y un usuario sin privilegios |
| [`frontend/Dockerfile`](https://github.com/AlanaPvart7/Fix-n-Seven/blob/main/frontend/Dockerfile) | `node:22-alpine` + pnpm: `pnpm install --frozen-lockfile` y `pnpm build` | `nginx:1.27-alpine` con solo la carpeta `dist/` |

**¿Por qué Alpine?** Es un Linux mínimo: imágenes mucho más pequeñas, que se descargan y arrancan más rápido y tienen menos superficie de ataque.

**React compila con Node, Nginx sirve.** `pnpm build` genera archivos estáticos; en producción ya no hace falta Node.

## Nginx

- Sirve la SPA. Con `try_files $uri /index.html`, rutas como `/verificar/ABC` funcionan al recargar.
- Reenvía `/api` al contenedor de la API por la red interna: el navegador ve un solo origen.

## Docker Compose

[`docker-compose.yml`](https://github.com/AlanaPvart7/Fix-n-Seven/blob/main/docker-compose.yml) levanta el sistema completo con un solo comando:

```mermaid
flowchart LR
    B[Navegador] -->|:8080| W["web<br/>nginx:1.27-alpine"]
    W -->|/api| A["api<br/>aspnet:10.0-alpine<br/>:5093"]
    A --> D[("db<br/>postgres:16-alpine<br/>:5433")]
    D --- V1[(volumen pgdata)]
    A --- V2[(volumen storage)]
```

```bash
docker compose up --build      # todo listo en http://localhost:8080
```

| Servicio | Puerto | Detalle |
|---|---|---|
| `db` | 5433 | PostgreSQL 16 con **healthcheck** |
| `api` | 5093 | Espera a que la BD esté lista, reintenta hasta 10 veces y **aplica las migraciones sola** |
| `web` | 8080 | Nginx con la SPA |

Los datos (`pgdata`) y los archivos subidos (`storage`) viven en **volúmenes**: sobreviven a `docker compose down`. Solo se borran con `docker compose down -v`.

Además, [`infra/docker-compose.yml`](https://github.com/AlanaPvart7/Fix-n-Seven/tree/main/infra) levanta **solo PostgreSQL**, para programar con `dotnet run` y `pnpm dev`.

## ✅ Buenas prácticas de esta fase

- Imágenes **multi-stage** y **Alpine**: pequeñas y sin herramientas de compilación.
- Contenedor de la API con **usuario sin privilegios**.
- `restore` en una capa aparte para aprovechar la **caché** de Docker.
- **Healthcheck** y reintentos: la API no arranca antes que la base de datos.
- Datos en **volúmenes** y configuración por variables de entorno.
