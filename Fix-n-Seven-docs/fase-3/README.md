# 🎨 Fase 3: Frontend con React 19 y TypeScript

[⬅️ Fase 2](../fase-2/README.md) · [Índice](../README.md) · [Fase 4 ➡️](../fase-4/README.md)

El frontend está en [`frontend/`](https://github.com/AlanaPvart7/Fix-n-Seven/tree/main/frontend): una **SPA** (Single Page Application) con React 19, TypeScript 6 y Vite 8. El navegador descarga la app una vez y luego cambia de pantalla sin recargar, pidiendo solo datos (JSON) a la API.

## 1. Estructura (Vertical Slicing)

Igual que el backend, el código se organiza **por funcionalidad**:

```
frontend/src/
├── router/        router.tsx, ProtectedRoute.tsx
├── layouts/       AppLayout (personal), CustomerLayout (comprador), PublicLayout, Sidebar
├── features/      una carpeta por funcionalidad
│   └── orders/
│       ├── api/          llamadas HTTP
│       ├── types/        espejo de los DTO del backend
│       ├── schemas/      esquemas de Zod
│       └── components/   pantallas y componentes
└── shared/        lo que usan todas las features
    ├── api/       apiClient.ts (Axios), errors.ts
    ├── auth/      sessionStore.ts
    ├── hooks/     useFetch, useDebouncedValue, useIdleLogout
    └── components/ Button, Modal, FormField, Badge, ...
```

## 2. Rutas, rutas protegidas y carga diferida

- **`createBrowserRouter`** (Data Router de React Router 7) define todas las rutas en [`router.tsx`](https://github.com/AlanaPvart7/Fix-n-Seven/blob/main/frontend/src/router/router.tsx).
- **Carga diferida (`lazy`):** cada pantalla se descarga solo cuando se abre (*code splitting*), así la primera carga es liviana.
- **`ProtectedRoute`** recibe los roles permitidos: sin sesión → manda al login y recuerda a dónde volver; con un rol que no alcanza → «Acceso denegado».
- **Errores:** un `errorElement` atrapa los errores de cualquier pantalla y la ruta comodín `*` muestra la página 404.

| Zona | Rutas | Quién |
|---|---|---|
| Pública | `/`, `/talleres`, `/verificar/:code`, `/seguimiento` | Cualquiera, sin cuenta |
| Taller | `/app/...` (órdenes, clientes, equipos, reportes, ingresos, plan...) | Admin, Recepción, Técnico |
| Comprador | `/mi-cuenta/...` (mis equipos, mis datos, ayuda) | Comprador |

> El guardia de rutas mejora la experiencia, pero **la seguridad real está en la API**: cada endpoint vuelve a validar el JWT y el rol.

## 3. Sesión y estado global

- El estado global de autenticación vive en un **Context** (`AuthProvider`): usuario, `isAuthenticated`, `login`, `register` y `logout`. Cualquier componente lo usa con `useAuth()`.
- El token se guarda en **localStorage** (sobrevive a un F5).

**¿Por qué localStorage y no una cookie HttpOnly?** La API está en otro dominio (Render) y las cookies entre dominios se complican. localStorage es vulnerable a **XSS**, así que lo mitigamos: el token vence (8 h), la sesión se cierra por inactividad, React escapa el HTML por defecto y la API valida firma y vigencia. Una cookie HttpOnly protegería mejor contra XSS, pero exigiría protección contra **CSRF**.

## 4. Axios e interceptores

Hay una sola instancia, [`apiClient.ts`](https://github.com/AlanaPvart7/Fix-n-Seven/blob/main/frontend/src/shared/api/apiClient.ts):

```ts
// Petición: agrega el JWT a TODAS las llamadas
apiClient.interceptors.request.use((config) => {
  const session = readSession()
  if (session) config.headers.Authorization = `Bearer ${session.token}`
  return config
})

// Respuesta: si la API dice 401, se purga la sesión y se avisa a la app
apiClient.interceptors.response.use((r) => r, (error) => {
  if (error.response?.status === 401 && readSession()) {
    clearSession()
    window.dispatchEvent(new Event(SESSION_EXPIRED_EVENT))
  }
  return Promise.reject(error)
})
```

El **extractor universal de errores** (`extraerMensajeErrorBackend` en `errors.ts`) convierte cualquier respuesta de error (FluentValidation, `ProblemDetails`, 401, 403, 404, API apagada o bloqueada por CORS) en un mensaje claro. `extraerErroresPorCampo` pinta el error de .NET debajo del campo correcto.

## 5. Formularios: Zod + React Hook Form

- Cada formulario tiene un **esquema de Zod** que repite las reglas y mensajes de su validador de FluentValidation (validación **simétrica**). Ejemplo: la contraseña pide mínimo 8 caracteres, una mayúscula y un número en los dos lados.
- `mode: 'onChange'`: el error aparece mientras se escribe y el botón solo se activa si el formulario es válido.
- **¿Por qué validar dos veces?** El frontend valida para la experiencia (aviso inmediato); el backend, para la seguridad, porque alguien podría llamar a la API sin pasar por la página.

## 6. Custom hooks

| Hook | Qué hace |
|---|---|
| `useFetch` | Consultas con estado de carga, error y reintentar |
| `useDebouncedValue` | Espera a que el usuario deje de escribir antes de buscar |
| `useIdleLogout` | Cierra la sesión tras 15 minutos sin actividad (aviso 60 s antes), compartido entre pestañas |

## 7. Diseño

**Tailwind CSS 4** con el estilo de la plantilla Mosaic, modo claro y oscuro, y diseño responsive (se usa desde el celular). Las clases repetidas están centralizadas en `shared/utils/styles.ts`. El catálogo de talleres usa **Leaflet + OpenStreetMap**.

## ✅ Buenas prácticas de esta fase

- **Feature-Sliced / Vertical Slicing** también en el cliente.
- **TypeScript** con tipos espejo de los DTO del backend.
- Rutas privadas por rol, carga diferida, manejo de errores y 404.
- Una sola instancia de Axios con **interceptores**; nunca se repite el token en los componentes.
- Validación **simétrica** Zod ↔ FluentValidation.
- La URL de la API viene de una variable de entorno (`VITE_API_BASE_URL`).
