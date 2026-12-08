# 🧭 Fase 1: Análisis, historias de usuario y base de datos

[⬅️ Volver al índice](../README.md) · [Siguiente: Fase 2 ➡️](../fase-2/README.md)

## 1. El problema

Los talleres pequeños de reparación (celulares, laptops, consolas, televisores) llevan todo en cuadernos o por WhatsApp:

- pierden el **historial** de cada equipo;
- olvidan avisar de **garantías y mantenimientos**;
- no saben **cuánto facturaron** ni qué técnico hizo cada trabajo.

Y quien **compra un equipo usado** no tiene forma de saber en qué estado está de verdad.

## 2. La solución

Una aplicación web, usable desde el celular, con tres pilares:

| Pilar | Qué resuelve |
|---|---|
| **Taller** | Clientes, equipos, órdenes de servicio, trabajos, repuestos y cobros. Cada taller ve solo sus datos. |
| **Certificado con QR** | El técnico califica el equipo (puntaje y nivel) y cualquiera lo verifica escaneando el QR, sin crear cuenta. |
| **Comprador** | Cuenta gratis para guardar sus equipos, subir fotos y pasarlos al nuevo dueño con un código. |

**Modelo de negocio (SaaS):** el taller paga una mensualidad según su plan. Como todos comparten un servidor y una base de datos, cada taller nuevo casi no aumenta el costo.

| Plan | Precio | Usuarios | Órdenes al mes |
|---|---|---|---|
| Básico | $1,500 | 50 | 200 |
| Profesional | $2,000 | 100 | Ilimitadas |
| Taller+ | $2,500 | Ilimitados | Ilimitadas |

## 3. Organización del trabajo

Usamos un tablero **Kanban en GitHub Projects** (Backlog → En progreso → Hecho) con **31 historias de usuario** agrupadas en **8 épicas**.

📌 **[Ver el tablero con las historias en GitHub Projects](https://github.com/users/Cesg1/projects/1/views/1)**

Cada historia sigue el mismo formato:

- **Como** [rol] **quiero** [acción] **para** [beneficio].
- **Épica** y **estimación** (S, M o L).
- **Criterios de aceptación** con el formato **Dado / Cuando / Entonces**, incluyendo el caso correcto y los errores con su código HTTP.
- **Contrato** del endpoint: ruta, método, DTO de entrada, DTO de salida y código de respuesta.

### Ejemplo completo: HU-08

> **Como** recepcionista **quiero** abrir una orden de servicio para un equipo y asignarla a un técnico **para** controlar quién la repara.
>
> **Épica:** E3 Órdenes de servicio · **Estimación:** M (3)
>
> - **Dado** un equipo y el problema reportado, **cuando** creo la orden sin técnico, **entonces** queda en estado Recibida (201); si la creo con técnico, queda En proceso.
> - **Dado** una orden abierta, **cuando** le asigno un técnico, **entonces** la orden aparece en la lista de ese técnico (204).
> - **Dado** un técnico de otra empresa, **cuando** intento asignarlo, **entonces** recibo un error 404.
> - **Dado** que mi empresa llegó al límite de órdenes del mes de su plan, **cuando** creo otra, **entonces** recibo un error 409.
>
> **Contrato**
> - `POST /api/orders` · Entrada: `CreateOrderRequestDto` · Salida: `OrderSummaryResponseDto` (201)
> - `PUT /api/orders/{id}/assign` · Entrada: `AssignTechnicianRequestDto` (204)

La lista completa con criterios y contratos está en **[historias-de-usuario.md](./historias-de-usuario.md)** y en el **[tablero de GitHub Projects](https://github.com/users/Cesg1/projects/1/views/1)**.

### Las 8 épicas

| Épica | Historias |
|---|---|
| E1 Identidad, empresa y seguridad | HU-01, HU-02, HU-03, HU-04, HU-27 |
| E2 Clientes y equipos | HU-05, HU-06, HU-07, HU-11 |
| E3 Órdenes de servicio | HU-08, HU-09, HU-10, HU-12, HU-13 |
| E4 Certificados y verificación QR | HU-14, HU-15, HU-16, HU-22, HU-23 |
| E5 Seguimiento y administración | HU-17, HU-21, HU-24, HU-30 |
| E6 Cuenta del comprador | HU-19, HU-20, HU-25, HU-26 |
| E7 Plataforma y despliegue | HU-18 |
| E8 Catálogo de talleres y soporte | HU-28, HU-29, HU-31 |

## 4. Base de datos

### Diagrama entidad-relación

![Diagrama entidad-relación de Fix n' Seven](../img/diagrama-er.png)

El código fuente del diagrama (Mermaid) está en [`img/er.mmd`](../img/er.mmd).

Las **20 tablas** se dividen en tres grupos:

| Grupo | Tablas | ¿Lleva `EnterpriseId`? |
|---|---|---|
| Catálogos globales | `Plans`, `EnterpriseTypes`, `RoleEmployees` | No: son iguales para todos |
| El inquilino | `Enterprises` | No: es la empresa misma |
| Datos del taller (13) | `Employees`, `Customers`, `EquipmentCategories`, `Equipment`, `ServiceOrders`, `ServiceItems`, `Payments`, `Certificates`, `CertificateGradeScales`, `ServiceReminders`, `Reports`, `ReportAttachments`, `SubscriptionPayments` | **Sí**, con filtro global |
| Comprador | `CustomerAccounts`, `CustomerDevices`, `CustomerDeviceFiles` | No: el comprador no pertenece a ningún taller |

### Decisiones de diseño

**Tercera forma normal (3FN).** Cada dato vive en un solo lugar y depende solo de la llave de su tabla:

- No guardamos el **total** de la orden: es la suma de `Quantity × UnitPrice` de sus líneas.
- No guardamos el **saldo**: es el total menos los pagos.
- El estado **«Vencido»** del certificado no se guarda: se calcula comparando `ExpiresAt` con la fecha actual.

**Datos históricos (no son redundancia).** Algunos valores se guardan como «foto» del momento, porque no deben cambiar después:

- `Certificates.Grade`: si el Admin cambia la escala mañana, el certificado ya emitido conserva su nivel.
- `ServiceItems.UnitPrice`: el precio pactado en **esa** orden.
- `ServiceOrders.CustomerId`: quién trajo el equipo ese día, aunque luego cambie de dueño.
- `SubscriptionPayments.PlanName`: el plan que se pagó ese mes.

**UUID v7 como llave primaria** (`Guid.CreateVersion7()`):

- Un `int` autoincremental se adivina: si mi orden es la 105, alguien puede probar la 104 de otro taller. Un UUID no.
- La versión 7 empieza con la fecha, así los ids nuevos van ordenados y no fragmentan los índices de PostgreSQL como un UUID aleatorio (v4).

**Llaves foráneas compuestas `(EnterpriseId, Id)`.** Una orden apunta a su equipo con `(EnterpriseId, EquipmentId)`. Así **la propia base de datos** impide que una orden de la empresa A use un equipo de la empresa B.

**Restricciones CHECK e índices únicos.**

| Tipo | Ejemplos |
|---|---|
| CHECK | Montos mayores a 0, métodos de pago válidos, coordenadas en rango, últimos 4 dígitos de tarjeta, un taller solo aparece en el catálogo con ciudad, dirección, teléfono y ubicación |
| Único | IMEI por empresa, correo por usuario, un solo certificado vigente por equipo, un solo pago de mensualidad por mes y empresa |

### Code-First y migraciones

Escribimos las entidades en C# y EF Core genera las tablas. Cada cambio queda en una **migración**:

| # | Migración |
|---|---|
| 1 | `InitialCreate` |
| 2 | `AddEmployees` |
| 3 | `AddEquipment` |
| 4 | `AddServiceOrders` |
| 5 | `AddCertificates` |
| 6 | `AddServiceReminders` |
| 7 | `AddPaymentsAndSettings` |
| 8 | `AddReports` |
| 9 | `AddCustomerAccounts` |
| 10 | `AddWorkshopProfile` |
| 11 | `AddBillingAndCustomerProfile` |

El script SQL completo ([`database/FixnSevenDB.sql`](https://github.com/AlanaPvart7/Fix-n-Seven/blob/main/database/FixnSevenDB.sql)) se genera desde las migraciones:

```bash
dotnet ef migrations script --idempotent --project FixnSeven.Infrastructure --startup-project FixnSeven.API -o ../database/FixnSevenDB.sql
```

*Idempotente* significa que se puede correr varias veces sin romper nada.

## ✅ Buenas prácticas de esta fase

- Historias con criterios verificables y **contrato de API** antes de programar, para que backend y frontend trabajen en paralelo.
- Base de datos en **3FN**, con los datos históricos justificados.
- **UUID v7** en lugar de ids adivinables.
- Integridad garantizada **en la base** (llaves compuestas, CHECK, índices únicos), no solo en el código.
