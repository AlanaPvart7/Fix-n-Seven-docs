# ⚙️ Fase 2: Backend con .NET 10 y Clean Architecture

[⬅️ Fase 1](../fase-1/README.md) · [Índice](../README.md) · [Fase 3 ➡️](../fase-3/README.md)

La API REST está en [`backend/`](https://github.com/AlanaPvart7/Fix-n-Seven/tree/main/backend). Es una sola solución (`FixnSeven.slnx`) con **4 proyectos**, uno por capa.

## 1. Clean Architecture

```mermaid
flowchart TB
    API["<b>FixnSeven.API</b><br/>Controladores · JWT · ExceptionMiddleware · CORS · Scalar"]
    INF["<b>FixnSeven.Infrastructure</b><br/>DbContext · Repositorios · Migraciones · BCrypt · QuestPDF · QRCoder"]
    APP["<b>FixnSeven.Application</b><br/>Features: DTOs · Validators · Services · Interfaces"]
    DOM["<b>FixnSeven.Domain</b><br/>Entidades y estados · sin dependencias"]
    API --> APP
    INF --> APP
    APP --> DOM
    API -. registra .-> INF
```

| Capa | Qué contiene | Ejemplo |
|---|---|---|
| **Domain** | Entidades y constantes de estado. No depende de nada. | `ServiceOrder`, `TenantEntity`, `OrderStatus` |
| **Application** | Casos de uso: servicios, DTO, validadores e **interfaces** de los repositorios | `OrderService`, `IOrderRepository`, `CreateOrderValidator` |
| **Infrastructure** | Todo lo técnico: EF Core, PostgreSQL, archivos, PDF, hashing | `FixnSevenDbContext`, `OrderRepository` |
| **API** | La puerta HTTP: controladores, autenticación y middleware | `OrdersController`, `Program.cs` |

**La regla de dependencia:** las capas internas nunca conocen a las externas. `OrderService` no sabe que abajo hay PostgreSQL.

### Vertical Slicing

Dentro de `Application/Features/` el código se agrupa **por funcionalidad**, no por tipo de archivo:

```
Application/Features/Orders/
├── DTOs/              CreateOrderRequestDto, OrderSummaryResponseDto, ...
├── Validators/        CreateOrderValidator, ...
├── IOrderRepository.cs
└── OrderService.cs
```

Hay 14 funcionalidades: `Auth`, `Billing`, `Certificates`, `CustomerDevices`, `Customers`, `Employees`, `Enterprises`, `Equipment`, `Income`, `Orders`, `Reminders`, `Reports`, `Settings` y `Workshops`.

## 2. SOLID, Repositorio e inyección de dependencias

| Principio | Cómo se aplica |
|---|---|
| **S** Responsabilidad única | El controlador solo maneja HTTP; el servicio, las reglas; el repositorio, los datos. |
| **I** Segregación de interfaces | Un repositorio pequeño por funcionalidad, no uno gigante. |
| **D** Inversión de dependencias | `OrderService` depende de `IOrderRepository`; la implementación vive en Infrastructure. |

```csharp
// Infrastructure/DependencyInjection.cs
services.AddScoped<IOrderRepository, OrderRepository>();
```

## 3. Multiempresa (multi-tenant)

Es la pieza central del proyecto: **todos los talleres comparten la base de datos, pero ninguno ve los datos de otro.** Se logra en tres pasos:

```mermaid
sequenceDiagram
    participant U as Usuario (taller A)
    participant API as API
    participant EF as EF Core
    participant DB as PostgreSQL
    U->>API: GET /api/orders + JWT (enterprise_id = A)
    API->>API: JwtCurrentTenant lee el claim enterprise_id
    API->>EF: _context.ServiceOrders.ToListAsync()
    EF->>DB: SELECT ... WHERE "EnterpriseId" = 'A'
    DB-->>U: Solo las órdenes del taller A
```

1. **Toda tabla del taller hereda de `TenantEntity`** y lleva `EnterpriseId`.
2. **Un filtro global por tabla** en `FixnSevenDbContext` agrega el `WHERE` a cada consulta:

   ```csharp
   modelBuilder.Entity<ServiceOrder>().HasQueryFilter(x => x.EnterpriseId == CurrentEnterpriseId);
   ```

3. **`SaveChangesAsync`** pone el `EnterpriseId` del token al crear y **prohíbe cambiarlo** al editar.

El `EnterpriseId` sale del **claim `enterprise_id` del JWT** (`JwtCurrentTenant`), nunca del body: si viniera del body, cualquiera podría mandar el id de otra empresa.

> Si alguien pide un dato de otra empresa, la API responde **404** y no 403: para él ese registro no existe, y así no revelamos que existe.

## 4. Autenticación y roles (JWT)

| Token | Claims | Duración |
|---|---|---|
| Personal del taller | `employee_id`, `enterprise_id`, rol, correo, nombre | 8 horas |
| Comprador | `customer_account_id`, rol `Customer`, correo, nombre | 7 días |

- La API valida **emisor, audiencia, vigencia y firma** (`AddJwtBearer` en `Program.cs`).
- Los permisos se controlan con `[Authorize(Roles = "Admin,Reception")]`. Si el rol no alcanza: **403**.
- Las contraseñas se guardan con **BCrypt** (hash con sal). El login responde igual si falla el correo o la contraseña.
- Los códigos privados (dueño del equipo, transferencia) también se guardan como hash. Tras **5 intentos fallidos** la vinculación se bloquea 15 minutos (**429**).

## 5. Validación y manejo de errores

```mermaid
flowchart LR
    R[Petición] --> MW[ExceptionMiddleware]
    MW --> C[Controlador]
    C -->|ValidateAndThrowAsync| V{FluentValidation}
    V -->|inválido| E400["400 ValidationProblemDetails<br/>errores por campo"]
    V -->|válido| S[Servicio]
    S -->|regla rota| E409["ServiceResult: 404 / 409"]
    S -->|ok| OK["200 / 201 / 204"]
```

- Cada DTO de entrada tiene su **validador** (`CreateOrderValidator`), registrados todos con `AddValidatorsFromAssembly`.
- **`ExceptionMiddleware`** es el primero del pipeline: una `ValidationException` → **400** con los errores agrupados por campo; cualquier otro error → **500** sin detalles internos (se guarda en el log).
- Las reglas que dependen de los datos viven en los **servicios**, que devuelven `ServiceResult<T>` con código y mensaje. Ejemplo: 409 «La orden ya está cerrada».

| Código | Significado en el proyecto |
|---|---|
| 200 / 201 / 204 | Consulta correcta / creado / actualizado sin cuerpo |
| 400 | Datos inválidos (FluentValidation) |
| 401 | Sin sesión o token vencido |
| 403 | El rol no tiene permiso |
| 404 | No existe (o es de otra empresa) |
| 409 | Choca con el estado actual (orden cerrada, límite del plan, certificado vigente) |
| 429 | Demasiados intentos |

## 6. Mapa de la API (22 controladores, 75 endpoints)

| Controlador | Ruta | Quién | Qué hace |
|---|---|---|---|
| Auth / Enterprises | `/api/auth`, `/api/enterprises` | Público · Admin | Registro de empresa, login, perfil del taller |
| Catalogs | `/api/plans`, `/api/enterprise-types` | Público | Listas para el registro |
| Employees | `/api/employees` | Admin | Personal |
| Customers | `/api/customers` | Admin, Recepción | Clientes |
| EquipmentCategories | `/api/equipment-categories` | Admin | Categorías |
| Equipment | `/api/equipment` | Personal | Equipos e historial |
| Orders | `/api/orders` | Personal | Crear, asignar, ítems, cerrar, PDF |
| Payments | `/api/orders/{id}/payments` | Admin, Recepción | Cobros |
| Certificates | `/api/certificates` | Admin, Técnico | Emitir y revocar |
| CertificateSettings | `/api/certificate-settings` | Admin | Duración y escala de puntajes |
| Reminders | `/api/reminders` | Admin, Recepción | Garantías y mantenimientos |
| Reports | `/api/reports` | Admin, Técnico | Revisar y resolver reportes |
| IncomeReports | `/api/income-reports` | Admin | Ingresos por periodo y técnico |
| Billing | `/api/billing` | Admin | Plan, método de pago y mensualidad |
| CustomerAuth | `/api/auth/customer-*` | Público | Registro y login del comprador |
| MyDevices / MyAccount | `/api/me/devices`, `/api/me/account` | Comprador | Equipos, archivos, transferencia, perfil |
| Public (4) | `/api/public/...` | Público | Verificar QR, reportar, archivos públicos, talleres |

## 7. Documentación y pruebas

- **Scalar + OpenAPI:** documentación interactiva generada desde el código en `/scalar/v1`.
- **REST Client:** [`FixnSeven.API.http`](https://github.com/AlanaPvart7/Fix-n-Seven/blob/main/backend/FixnSeven.API/FixnSeven.API.http) con más de 270 peticiones, cada endpoint con su caso correcto y sus errores.

## 8. Configuración (12-Factor)

Los secretos y la configuración van en **variables de entorno**, nunca en el código: `.env` en local (leído con DotNetEnv; el repo solo trae `example.env`) y las variables de cada servicio en la nube. Ejemplos: cadena de conexión, clave del JWT y `CORS_ALLOWED_ORIGINS`.

## ✅ Buenas prácticas de esta fase

- Clean Architecture con la regla de dependencia y **Vertical Slicing**.
- **DIP + Repositorio**: los servicios dependen de interfaces.
- **DTO** de entrada y salida: nunca se exponen entidades (ni `PasswordHash`, ni `EnterpriseId` en la entrada).
- Validación con **FluentValidation** y errores centralizados en un **middleware global**.
- Aislamiento de empresas en tres niveles: token, filtro global y llaves compuestas.
- Configuración fuera del código (12-Factor) y documentación automática con OpenAPI.
