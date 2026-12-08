# ☁️ Fase 5: Integración continua, despliegue y nube

[⬅️ Fase 4](../fase-4/README.md) · [Índice](../README.md)

## 1. Integración continua (CI) con GitHub Actions

La **CI** revisa automáticamente cada cambio, para descubrir los errores antes de que lleguen a producción.

[`.github/workflows/ci.yml`](https://github.com/AlanaPvart7/Fix-n-Seven/blob/main/.github/workflows/ci.yml) corre en cada **push** o **pull request** a `main`:

```mermaid
flowchart LR
    P[git push a main] --> B["job backend<br/>dotnet restore + build"]
    P --> F["job frontend<br/>pnpm install + lint + build"]
    B --> D["job docker<br/>construye las 2 imágenes"]
    F --> D
    D --> OK{¿Todo verde?}
    OK -->|sí| R[Render despliega]
    OK -->|no| X[❌ No se despliega]
```

| Job | Qué hace |
|---|---|
| `backend` | `dotnet restore` + `dotnet build -c Release` de la API |
| `frontend` | `pnpm install --frozen-lockfile` + `pnpm lint` (ESLint) + `pnpm build` (TypeScript + Vite) |
| `docker` | Construye las dos imágenes. Tiene `needs: [backend, frontend]`: solo corre si los otros pasaron |

### Anatomía del archivo

| Clave | Para qué |
|---|---|
| `name` | Nombre del workflow |
| `on` | Cuándo corre (`push` y `pull_request` a `main`) |
| `jobs` | Los trabajos; corren en paralelo salvo que uno tenga `needs` |
| `runs-on` | La máquina (runner): `ubuntu-latest` |
| `steps` | Los pasos: `uses` para acciones ya hechas (`actions/checkout@v4`, `actions/setup-dotnet@v4`...) y `run` para comandos |

> Las pruebas de los endpoints se hicieron con el archivo `.http`. Agregar pruebas automáticas (xUnit / Vitest) como un job más sería el siguiente paso.

## 2. Despliegue continuo (CD)

Cada cambio aprobado llega solo a producción:

| Pieza | Servicio | Cómo se actualiza |
|---|---|---|
| Base de datos | **Neon** (PostgreSQL administrado, con SSL) | La API aplica las migraciones al arrancar |
| API | **Render** (desde `backend/Dockerfile`) | En cada push a `main`, **después de que pasa la CI** (*Auto-Deploy: After CI Checks Pass*). Health check en `/health` |
| Web | **Vercel** (`frontend/`, con `vercel.json` para las rutas de la SPA) | En cada push a `main` |

```mermaid
sequenceDiagram
    participant Dev as Desarrollador
    participant GH as GitHub
    participant CI as GitHub Actions
    participant R as Render (API)
    participant V as Vercel (Web)
    participant N as Neon (BD)
    Dev->>GH: git push a main
    GH->>CI: corre ci.yml
    GH->>V: publica el frontend
    CI-->>R: ✅ CI aprobada
    R->>R: construye la imagen y arranca la API
    R->>N: aplica migraciones pendientes
    R->>R: /health responde → cambia a la versión nueva
```

**Secretos:** la cadena de conexión de Neon, la clave del JWT, `CORS_ALLOWED_ORIGINS` y `VITE_API_BASE_URL` viven en las **variables de entorno** de cada servicio, nunca en el repositorio.

## 3. Cuánto cuesta

| Servicio | Uso | Plan | Costo mensual |
|---|---|---|---|
| GitHub (repositorio, Projects, Actions) | Código, Kanban y CI | Gratis | $0 |
| Vercel | Frontend | Hobby (gratis) | $0 |
| Render | API en Docker | Free | $0 |
| Neon | PostgreSQL | Free | $0 |
| **Total** | | | **$0** |

- No se compró dominio: usamos los subdominios de Vercel y Render.
- **Costo por taller:** como todos comparten la misma API y la misma base de datos (multiempresa), agregar un taller **no agrega servidores**; solo ocupa unas filas más en la base. Por eso el modelo SaaS escala bien.
- **Limitación del plan gratis:** Render apaga la API tras un rato sin uso; la primera petición tarda unos segundos en «despertarla».
- **Para producción real** habría que pasar a planes pagos (sin esa pausa, con más almacenamiento y respaldos), y aun así un solo servidor atiende a todos los talleres.

## ✅ Buenas prácticas de esta fase

- CI en **3 etapas** que bloquea el despliegue si algo falla.
- Despliegue **automático** y solo después de la CI.
- **Health check** antes de mandar tráfico a la versión nueva.
- Migraciones aplicadas por la propia API al arrancar.
- Secretos en variables de entorno, **HTTPS** en todo y **CORS** limitado al dominio oficial.
