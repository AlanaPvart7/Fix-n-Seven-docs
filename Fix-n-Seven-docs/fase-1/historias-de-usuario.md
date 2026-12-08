# 📋 Historias de usuario

[⬅️ Volver a la Fase 1](./README.md)

> **31 historias · 8 épicas.** Cada historia tiene el formato *Como… quiero… para…*, criterios de aceptación **Dado / Cuando / Entonces** y el **contrato** de su endpoint.
>
> 📌 **[Ver el tablero en GitHub Projects](https://github.com/users/Cesg1/projects/1/views/1)**

## 🗂️ Resumen por épica

| | Épica | Historias |
|---|---|---|
| 🔐 | **E1** [Identidad, empresa y seguridad](#e1) | [HU-01](#hu-01) · [HU-02](#hu-02) · [HU-03](#hu-03) · [HU-04](#hu-04) · [HU-27](#hu-27) |
| 👥 | **E2** [Clientes y equipos](#e2) | [HU-05](#hu-05) · [HU-06](#hu-06) · [HU-07](#hu-07) · [HU-11](#hu-11) |
| 🛠️ | **E3** [Órdenes de servicio](#e3) | [HU-08](#hu-08) · [HU-09](#hu-09) · [HU-10](#hu-10) · [HU-12](#hu-12) · [HU-13](#hu-13) |
| 🏅 | **E4** [Certificados y verificación QR](#e4) | [HU-14](#hu-14) · [HU-15](#hu-15) · [HU-16](#hu-16) · [HU-22](#hu-22) · [HU-23](#hu-23) |
| 📊 | **E5** [Seguimiento y administración](#e5) | [HU-17](#hu-17) · [HU-21](#hu-21) · [HU-24](#hu-24) · [HU-30](#hu-30) |
| 🛒 | **E6** [Cuenta del comprador](#e6) | [HU-19](#hu-19) · [HU-20](#hu-20) · [HU-25](#hu-25) · [HU-26](#hu-26) |
| ☁️ | **E7** [Plataforma y despliegue](#e7) | [HU-18](#hu-18) |
| 🗺️ | **E8** [Catálogo de talleres y soporte](#e8) | [HU-28](#hu-28) · [HU-29](#hu-29) · [HU-31](#hu-31) |

**Leyenda de tamaños:** `S (1)` pequeña · `M (3)` mediana · `L (5)` grande


---

<a id="e1"></a>

## 🔐 E1 · Identidad, empresa y seguridad

<a id="hu-01"></a>

### 🏪 HU-01 · Registrar mi empresa eligiendo su tipo y su plan

![épica: E1](https://img.shields.io/badge/%C3%A9pica-E1-7c3aed?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** dueño de un taller **quiero** registrar mi empresa eligiendo su tipo y su plan **para** empezar a usar el sistema.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | un correo que no está registrado | envío el nombre de la empresa, su tipo, su plan y los datos del administrador | ✅ Se crea la empresa y su primer usuario con rol Admin (201) y quedo con sesión iniciada. |
| 2 | un correo que ya existe | intento registrarme | ✅ Recibo un error 409 (conflicto). |
| 3 | una contraseña de menos de 8 caracteres, sin mayúscula o sin número | intento registrarme | ✅ Recibo un error 400 con el detalle del campo. |
| 4 | que elijo un tipo de empresa | termina el registro | ✅ La empresa queda con los días de vigencia del certificado por defecto de ese tipo. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟢 `GET` | `/api/enterprise-types` | — | `List<EnterpriseTypeResponseDto>` | 200 |
| 🟢 `GET` | `/api/plans` | — | `List<PlanResponseDto>` | 200 |
| 🟡 `POST` | `/api/enterprises/register` | `RegisterEnterpriseRequestDto` | `LoginResponseDto` | 201 |

</details>

<a id="hu-02"></a>

### 🧑‍🔧 HU-02 · Iniciar sesión con mi correo y contraseña

![épica: E1](https://img.shields.io/badge/%C3%A9pica-E1-7c3aed?style=flat-square) ![tamaño: S (1)](https://img.shields.io/badge/tama%C3%B1o-S%20%281%29-6b7280?style=flat-square)

> **Como** empleado del taller **quiero** iniciar sesión con mi correo y contraseña **para** acceder a los datos de mi empresa.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | credenciales correctas | inicio sesión | ✅ Recibo un token JWT que incluye mi empresa (`enterprise_id`) y mi rol. |
| 2 | credenciales incorrectas | intento iniciar sesión | ✅ Recibo un error 401 sin indicar cuál dato falló. |
| 3 | un token vencido o inválido | hago cualquier petición | ✅ Recibo 401 y el frontend me devuelve al login con el aviso «Su sesión venció». |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟡 `POST` | `/api/auth/login` | `LoginRequestDto` | `LoginResponseDto` | 200 |

</details>

<a id="hu-03"></a>

### 👑 HU-03 · Crear empleados con rol de recepción o técnico

![épica: E1](https://img.shields.io/badge/%C3%A9pica-E1-7c3aed?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** administrador **quiero** crear empleados con rol de recepción o técnico **para** que mi equipo use el sistema.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | que soy Admin | creo un empleado con correo, contraseña y rol | ✅ Ese empleado puede iniciar sesión y solo ve datos de mi empresa (201). |
| 2 | que soy Recepción o Técnico | intento crear un empleado | ✅ Recibo un error 403 (sin permiso). |
| 3 | que mi empresa llegó al límite de usuarios de su plan | creo otro | ✅ Recibo un error 409 con un mensaje que sugiere cambiar de plan. |
| 4 | un empleado de mi empresa | cambio su nombre o su rol | ✅ Se guarda (204). |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟡 `POST` | `/api/employees` | `CreateEmployeeRequestDto` | `EmployeeResponseDto` | 201 |
| 🟢 `GET` | `/api/employees?role&page&pageSize` | — | `PagedResponseDto<EmployeeResponseDto>` | 200 |
| 🟢 `GET` | `/api/employees/{id}` | — | `EmployeeResponseDto` | 200 |
| 🔵 `PUT` | `/api/employees/{id}` | `UpdateEmployeeRequestDto` | — | 204 |

</details>

<a id="hu-04"></a>

### 🏪 HU-04 · Que mis datos nunca se mezclen con los de otro taller

![épica: E1](https://img.shields.io/badge/%C3%A9pica-E1-7c3aed?style=flat-square) ![tamaño: L (5)](https://img.shields.io/badge/tama%C3%B1o-L%20%285%29-6b7280?style=flat-square)

> **Como** dueño de un taller **quiero** que mis datos nunca se mezclen con los de otro taller **para** proteger mi información.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | dos empresas con clientes distintos | un usuario de la empresa A consulta los clientes | ✅ Solo ve los clientes de la empresa A. |
| 2 | el identificador de un registro de otra empresa | lo consulto directamente | ✅ Recibo un error 404 (no existe). |
| 3 | cualquier petición | el sistema decide a qué empresa pertenece | ✅ La empresa sale del token JWT, nunca de los datos que envía el usuario. |
| 4 | un registro nuevo | se guarda | ✅ Su `EnterpriseId` lo pone el sistema desde el token y nunca se puede cambiar. |

<details>
<summary><b>📡 Contrato de la API</b></summary>


> Aplica a todos los endpoints: un **Global Query Filter** (`HasQueryFilter`) de EF Core aplica el `EnterpriseId` del JWT en cada consulta, y `SaveChangesAsync` lo asigna al crear.

</details>

<a id="hu-27"></a>

### 👤 HU-27 · Que mi sesión se cierre sola si dejo la página sin usar

![épica: E1](https://img.shields.io/badge/%C3%A9pica-E1-7c3aed?style=flat-square) ![tamaño: S (1)](https://img.shields.io/badge/tama%C3%B1o-S%20%281%29-6b7280?style=flat-square)

> **Como** usuario **quiero** que mi sesión se cierre sola si dejo la página sin usar **para** que nadie use mi cuenta en una computadora compartida.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | que pasan 14 minutos sin mover el mouse, teclear, tocar ni desplazarme | sigo sin actividad | ✅ Veo el aviso «¿Sigue ahí?» con una cuenta regresiva de 60 segundos. |
| 2 | el aviso | pulso «Seguir conectado» | ✅ La sesión continúa. |
| 3 | el aviso | llega a 0 | ✅ Se cierra la sesión y el login me explica que fue por inactividad. |
| 4 | varias pestañas abiertas | uso una de ellas | ✅ Ninguna se cierra (la actividad se comparte entre pestañas). |

<details>
<summary><b>📡 Contrato de la API</b></summary>


> Sin endpoint: frontend (`shared/hooks/useIdleLogout.ts`). Aplica al personal del taller y a los compradores.

</details>


---

<a id="e2"></a>

## 👥 E2 · Clientes y equipos

<a id="hu-05"></a>

### 🗂️ HU-05 · Registrar clientes con nombre, teléfono y correo

![épica: E2](https://img.shields.io/badge/%C3%A9pica-E2-2563eb?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** recepcionista **quiero** registrar clientes con nombre, teléfono y correo **para** asociarles sus equipos.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | un nombre y un teléfono válidos | guardo el cliente | ✅ Aparece en mi lista de clientes (201). |
| 2 | un nombre vacío | intento guardar | ✅ Recibo un error 400 con el detalle del campo. |
| 3 | que busco por nombre o teléfono | consulto la lista | ✅ Veo solo las coincidencias, paginadas. |
| 4 | un cliente de mi empresa | corrijo sus datos | ✅ Se guardan (204). |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟡 `POST` | `/api/customers` | `CreateCustomerRequestDto` | `CustomerResponseDto` | 201 |
| 🟢 `GET` | `/api/customers?search&page&pageSize` | — | `PagedResponseDto<CustomerResponseDto>` | 200 |
| 🟢 `GET` | `/api/customers/{id}` | — | `CustomerResponseDto` | 200 |
| 🔵 `PUT` | `/api/customers/{id}` | `UpdateCustomerRequestDto` | — | 204 |

</details>

<a id="hu-06"></a>

### 🗂️ HU-06 · Registrar un equipo con su identificador (IMEI o número de serie), marca y modelo

![épica: E2](https://img.shields.io/badge/%C3%A9pica-E2-2563eb?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** recepcionista **quiero** registrar un equipo con su identificador (IMEI o número de serie), marca y modelo **para** tener su historial.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | un identificador que ya existe en mi taller | intento registrar el equipo | ✅ Recibo un error 409 (conflicto) por duplicado. |
| 2 | el mismo identificador en otro taller | lo registro | ✅ Se guarda sin problema. |
| 3 | un equipo propio de la empresa | lo registro sin cliente | ✅ Se guarda con el cliente vacío. |
| 4 | una categoría que no es de mi empresa | intento registrar el equipo | ✅ Recibo un error 400. (El tipo ya no es una lista fija: es una categoría de la empresa, ver HU-11.) |
| 5 | un equipo de mi empresa | corrijo sus datos | ✅ Se guardan (204). |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟡 `POST` | `/api/equipment` | `CreateEquipmentRequestDto (CustomerId?, CategoryId, Identifier, Brand, Model, CurrentUsage?)` | `EquipmentResponseDto` | 201 |
| 🟢 `GET` | `/api/equipment?identifier&customerId&page&pageSize` | — | `PagedResponseDto<EquipmentResponseDto>` | 200 |
| 🔵 `PUT` | `/api/equipment/{id}` | `UpdateEquipmentRequestDto` | — | 204 |

</details>

<a id="hu-07"></a>

### 🔧 HU-07 · Ver el historial de un equipo

![épica: E2](https://img.shields.io/badge/%C3%A9pica-E2-2563eb?style=flat-square) ![tamaño: S (1)](https://img.shields.io/badge/tama%C3%B1o-S%20%281%29-6b7280?style=flat-square)

> **Como** técnico **quiero** ver el historial de un equipo **para** saber qué reparaciones tuvo antes.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | un equipo con órdenes | abro su detalle | ✅ Veo sus órdenes ordenadas por fecha y su certificado vigente. |
| 2 | un equipo con certificados anteriores | consulto sus certificados | ✅ Veo la lista completa con su estado (Vigente, Vencido o Revocado). |
| 3 | un equipo de otra empresa | lo consulto | ✅ Recibo un error 404 (no existe). |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟢 `GET` | `/api/equipment/{id}` | — | `EquipmentDetailResponseDto` | 200 |
| 🟢 `GET` | `/api/equipment/{id}/certificates` | — | `List<CertificateResponseDto>` | 200 |

</details>

<a id="hu-11"></a>

### 👑 HU-11 · Crear las categorías de equipo de mi taller (celulares, laptops, consolas…)

![épica: E2](https://img.shields.io/badge/%C3%A9pica-E2-2563eb?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** administrador **quiero** crear las categorías de equipo de mi taller (celulares, laptops, consolas…) **para** clasificar los equipos según mi rubro.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | que soy Admin | creo una categoría con su nombre, el nombre de su identificador (IMEI, número de serie…) y cómo mide el uso (Fechas u Horas) | ✅ Queda disponible al registrar equipos (201). |
| 2 | una categoría con el mismo nombre en mi taller | intento crearla | ✅ Recibo un error 409 (conflicto). |
| 3 | que soy Recepción o Técnico | consulto las categorías | ✅ Las veo, pero si intento crear o editar una recibo 403. |
| 4 | las categorías de otro taller | consulto las mías | ✅ No aparecen. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟢 `GET` | `/api/equipment-categories` | — | `List<EquipmentCategoryResponseDto>` | 200 |
| 🟢 `GET` | `/api/equipment-categories/{id}` | — | `EquipmentCategoryResponseDto` | 200 |
| 🟡 `POST` | `/api/equipment-categories` | `CreateEquipmentCategoryRequestDto` | `EquipmentCategoryResponseDto` | 201 |
| 🔵 `PUT` | `/api/equipment-categories/{id}` | `UpdateEquipmentCategoryRequestDto` | — | 204 |

</details>


---

<a id="e3"></a>

## 🛠️ E3 · Órdenes de servicio

<a id="hu-08"></a>

### 🗂️ HU-08 · Abrir una orden de servicio

![épica: E3](https://img.shields.io/badge/%C3%A9pica-E3-0891b2?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** recepcionista **quiero** abrir una orden de servicio **para** un equipo y asignarla a un técnico para controlar quién la repara.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | un equipo y el problema reportado | creo la orden sin técnico | ✅ Queda en estado Recibida (201); si la creo con técnico, queda En proceso. |
| 2 | una orden abierta | le asigno un técnico | ✅ La orden aparece en la lista de ese técnico (204). |
| 3 | un técnico de otra empresa | intento asignarlo | ✅ Recibo un error 404 (no existe). |
| 4 | que mi empresa llegó al límite de órdenes del mes de su plan | creo otra | ✅ Recibo un error 409. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟡 `POST` | `/api/orders` | `CreateOrderRequestDto` | `OrderSummaryResponseDto` | 201 |
| 🔵 `PUT` | `/api/orders/{id}/assign` | `AssignTechnicianRequestDto` | — | 204 |
| 🟢 `GET` | `/api/employees?role=Technician` | — | `PagedResponseDto<EmployeeResponseDto>` | 200 |

</details>

<a id="hu-09"></a>

### 🔧 HU-09 · Ver solo mis órdenes asignadas

![épica: E3](https://img.shields.io/badge/%C3%A9pica-E3-0891b2?style=flat-square) ![tamaño: S (1)](https://img.shields.io/badge/tama%C3%B1o-S%20%281%29-6b7280?style=flat-square)

> **Como** técnico **quiero** ver solo mis órdenes asignadas **para** enfocarme en mi trabajo.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | que soy Técnico | consulto las órdenes | ✅ No aparecen las de otros técnicos. |
| 2 | que soy Admin o Recepción | consulto las órdenes | ✅ Veo todas y puedo filtrar por estado, técnico y fechas. |
| 3 | una orden de mi lista | abro su detalle | ✅ Veo el equipo, el problema reportado, los trabajos, el total y lo cobrado. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟢 `GET` | `/api/orders?status&technicianId&from&to&page&pageSize` | — | `PagedResponseDto<OrderSummaryResponseDto>` | 200 |
| 🟢 `GET` | `/api/orders/{id}` | — | `OrderDetailResponseDto` | 200 |

</details>

<a id="hu-10"></a>

### 🔧 HU-10 · Agregar trabajos y repuestos con cantidad y precio

![épica: E3](https://img.shields.io/badge/%C3%A9pica-E3-0891b2?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** técnico **quiero** agregar trabajos y repuestos con cantidad y precio **para** calcular el costo de la reparación.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | una orden abierta | agrego un trabajo o repuesto | ✅ El total de la orden se recalcula como la suma de cantidad por precio (201). |
| 2 | una cantidad menor o igual a cero, o un precio negativo | intento agregarlo | ✅ Recibo un error 400. |
| 3 | una orden que no está asignada a mí | intento agregar un trabajo | ✅ Recibo un error 403. |
| 4 | una orden con técnico | la cierro con la descripción del trabajo realizado | ✅ Queda Cerrada (204). |
| 5 | una orden sin técnico | intento cerrarla | ✅ Recibo un error 409. |
| 6 | una orden cerrada | intento agregar un trabajo o cerrarla otra vez | ✅ Recibo un error 409. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟡 `POST` | `/api/orders/{id}/items` | `AddServiceItemRequestDto` | `ServiceItemResponseDto` | 201 |
| 🔵 `PUT` | `/api/orders/{id}/close` | `CloseOrderRequestDto` | — | 204 |

</details>

<a id="hu-12"></a>

### 🗂️ HU-12 · Descargar la orden en un documento imprimible (PDF, formato de documento portátil)

![épica: E3](https://img.shields.io/badge/%C3%A9pica-E3-0891b2?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** recepcionista **quiero** descargar la orden en un documento imprimible (PDF, formato de documento portátil) **para** entregárselo al cliente.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | una orden | pido el documento | ✅ Incluye los datos del cliente y del equipo, los trabajos, el total y el nombre de la empresa. |
| 2 | una orden con certificado vigente | pido el documento | ✅ Incluye el código QR de verificación del certificado. |
| 3 | una orden de otra empresa | pido el documento | ✅ Recibo un error 404 (no existe). |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟢 `GET` | `/api/orders/{id}/pdf` | — | `archivo PDF (application/pdf)` | 200 |

</details>

<a id="hu-13"></a>

### 🗂️ HU-13 · Registrar los cobros de una orden

![épica: E3](https://img.shields.io/badge/%C3%A9pica-E3-0891b2?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** recepcionista **quiero** registrar los cobros de una orden **para** saber cuánto se ha pagado y cuánto falta.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | una orden con saldo | registro un pago con monto y método (Efectivo, Tarjeta o Transferencia) | ✅ Queda guardado con la fecha y quien lo recibió, y se actualiza el saldo (201). |
| 2 | un pago mayor al saldo pendiente | intento registrarlo | ✅ Recibo un error 400. |
| 3 | una orden sin saldo pendiente | intento registrar un pago | ✅ Recibo un error 409. |
| 4 | un método que no es Efectivo, Tarjeta ni Transferencia, o un monto menor o igual a 0 | registro el pago | ✅ Recibo un error 400. |
| 5 | que soy Técnico | intento registrar un pago | ✅ Recibo un error 403. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟡 `POST` | `/api/orders/{id}/payments` | `CreatePaymentRequestDto` | `PaymentResponseDto` | 201 |
| 🟢 `GET` | `/api/orders/{id}/payments` | — | `List<PaymentResponseDto>` | 200 |
| 🟢 `GET` | `/api/payments/{id}` | — | `PaymentResponseDto` | 200 |

</details>


---

<a id="e4"></a>

## 🏅 E4 · Certificados y verificación QR

<a id="hu-14"></a>

### 🔧 HU-14 · Asignar un certificado de calidad a un equipo

![épica: E4](https://img.shields.io/badge/%C3%A9pica-E4-059669?style=flat-square) ![tamaño: L (5)](https://img.shields.io/badge/tama%C3%B1o-L%20%285%29-6b7280?style=flat-square)

> **Como** técnico **quiero** asignar un certificado de calidad a un equipo **para** respaldar su estado.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | un equipo de una orden que tengo asignada | emito el certificado con un nivel (Excelente, Bueno, Regular o Reprobado) y un puntaje de 0 a 100 | ✅ Queda Vigente con fecha de vencimiento y código de verificación (201). |
| 2 | un certificado recién emitido | recibo la respuesta | ✅ Trae el **código privado del dueño**, que se muestra una sola vez y solo se guarda cifrado. |
| 3 | un puntaje fuera del rango del nivel según la escala de mi taller (por ejemplo, Bueno exige 75 a 89) | intento emitirlo | ✅ Recibo un error 400. |
| 4 | que el equipo ya tiene un certificado vigente | intento emitir otro | ✅ Recibo un error 409: primero se revoca (HU-15) y después se emite uno nuevo. |
| 5 | un equipo de una orden que no tengo asignada | intento certificarlo | ✅ Recibo un error 403. |
| 6 | un nivel Reprobado | emito el certificado | ✅ Se guarda y la lista Warnings de la respuesta indica que el equipo no queda apto. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟡 `POST` | `/api/certificates` | `IssueCertificateRequestDto` | `CertificateResponseDto con OwnerCode` | 201 |
| 🟢 `GET` | `/api/certificates/{id}` | — | `CertificateResponseDto` | 200 |

</details>

<a id="hu-15"></a>

### 🔧 HU-15 · Revocar un certificado indicando el motivo

![épica: E4](https://img.shields.io/badge/%C3%A9pica-E4-059669?style=flat-square) ![tamaño: S (1)](https://img.shields.io/badge/tama%C3%B1o-S%20%281%29-6b7280?style=flat-square)

> **Como** técnico **quiero** revocar un certificado indicando el motivo **para** corregir un error.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | un certificado vigente que yo emití | lo revoco con un motivo de al menos 5 caracteres | ✅ Queda Revocado y no se puede editar (204). |
| 2 | un certificado que emitió otro técnico | intento revocarlo | ✅ Recibo un error 403 (el Admin sí puede). |
| 3 | un certificado ya revocado | intento revocarlo otra vez | ✅ Recibo un error 409. |
| 4 | un certificado revocado | alguien consulta el código público | ✅ Ve el estado Revocado. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🔵 `PUT` | `/api/certificates/{id}/revoke` | `RevokeCertificateRequestDto` | — | 204 |

</details>

<a id="hu-16"></a>

### 🛒 HU-16 · Escanear el código QR (código de respuesta rápida) de un certificado

![épica: E4](https://img.shields.io/badge/%C3%A9pica-E4-059669?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** comprador **quiero** escanear el código QR (código de respuesta rápida) de un certificado **para** comprobar que es auténtico sin crear una cuenta.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | un código de verificación válido | abro el enlace público | ✅ Veo el estado, el nivel y el puntaje, las fechas, el taller y el técnico que hicieron la inspección, y los datos del equipo con el identificador parcial (últimos 4 caracteres). |
| 2 | cualquier certificado | abro el enlace público | ✅ Nunca veo al dueño, sus datos de contacto, notas internas, precios ni órdenes. |
| 3 | un código que no existe | abro el enlace | ✅ Recibo un error 404. |
| 4 | un certificado | el dueño lo quiere compartir | ✅ Puede descargar la imagen del QR, copiar el enlace o mandarlo por WhatsApp. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟢 `GET` | `/api/public/certificates/{code}` | — | `PublicCertificateResponseDto` | 200 |
| 🟢 `GET` | `/api/public/certificates/{code}/qr` | — | `imagen PNG del QR` | 200 |

</details>

<a id="hu-22"></a>

### 🛒 HU-22 · Reportar un certificado que no coincide con el estado real del equipo

![épica: E4](https://img.shields.io/badge/%C3%A9pica-E4-059669?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** comprador **quiero** reportar un certificado que no coincide con el estado real del equipo **para** que el taller lo revise, sin crear una cuenta.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | un certificado | envío un reporte con el motivo (EstadoDistinto, NivelIncorrecto, DatosErroneos, PosibleFalsificacion u Otro), una descripción de al menos 20 caracteres, mi nombre y mi correo | ✅ Recibo un código de seguimiento (201). |
| 2 | mi código de seguimiento | subo pruebas (fotos o PDF) | ✅ Quedan adjuntas al reporte; si el reporte ya fue resuelto, recibo 409. |
| 3 | mi código de seguimiento | consulto el reporte | ✅ Veo su estado (Recibido, EnRevision, Aceptado o Rechazado) y la explicación del taller. |
| 4 | un mismo correo que ya envió el máximo de reportes del día | envía otro | ✅ Recibe un error 429. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟡 `POST` | `/api/public/certificates/{code}/reports` | `CreateReportRequestDto` | `ReportResponseDto` | 201 |
| 🟡 `POST` | `/api/public/reports/{trackingCode}/attachments` | `archivo (multipart)` | `AttachmentResponseDto` | 201 |
| 🟢 `GET` | `/api/public/reports/{trackingCode}` | — | `PublicReportStatusResponseDto` | 200 |

</details>

<a id="hu-23"></a>

### 👑 HU-23 · Revisar y resolver los reportes de mis certificados

![épica: E4](https://img.shields.io/badge/%C3%A9pica-E4-059669?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** administrador **quiero** revisar y resolver los reportes de mis certificados **para** corregir errores y mantener la confianza en el taller.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | reportes de mis certificados | consulto la lista | ✅ Los veo filtrados por estado, paginados, con sus pruebas para descargar. |
| 2 | un reporte Recibido | lo paso a revisión | ✅ Queda EnRevision (204); si no estaba Recibido, recibo 409. |
| 3 | un reporte | lo acepto o lo rechazo con una explicación de al menos 10 caracteres | ✅ Queda resuelto (204); si lo acepto puedo revocar el certificado en el mismo paso. |
| 4 | que yo emití el certificado reportado | intento resolver su reporte | ✅ Recibo un error 403. |
| 5 | que soy Técnico | abro un reporte de un certificado mío | ✅ Puedo verlo, pero no resolverlo. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟢 `GET` | `/api/reports?status&certificateId&page&pageSize` | — | `PagedResponseDto<ReportSummaryResponseDto>` | 200 |
| 🟢 `GET` | `/api/reports/{id}` | — | `ReportDetailResponseDto` | 200 |
| 🟢 `GET` | `/api/reports/{id}/attachments/{attachmentId}` | — | el archivo | 200 |
| 🔵 `PUT` | `/api/reports/{id}/resolve` | `ResolveReportRequestDto` | — | 204 |
| 🔵 `PUT` | `/api/reports/{id}/review` | — | — | 204 |

</details>


---

<a id="e5"></a>

## 📊 E5 · Seguimiento y administración

<a id="hu-17"></a>

### 👑 HU-17 · Ver las garantías y mantenimientos que vencen pronto

![épica: E5](https://img.shields.io/badge/%C3%A9pica-E5-d97706?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** administrador **quiero** ver las garantías y mantenimientos que vencen pronto **para** contactar al cliente.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | un equipo | creo un recordatorio con su motivo y una fecha o unas horas de uso (al menos una de las dos) | ✅ Queda guardado (201). |
| 2 | recordatorios con fecha | consulto los próximos N días (por defecto 30) | ✅ Veo el equipo, el cliente, su teléfono, el motivo y la fecha; primero los vencidos y luego los más cercanos. |
| 3 | un recordatorio por horas de uso | lo consulto | ✅ Veo las horas de uso en lugar de la fecha. |
| 4 | que ya llamé al cliente | borro el recordatorio | ✅ Sale de la lista (204). |
| 5 | recordatorios de otra empresa | consulto | ✅ No aparecen en mi lista. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟢 `GET` | `/api/reminders/upcoming?days` | — | `List<ReminderResponseDto>` | 200 |
| 🟢 `GET` | `/api/reminders/{id}` | — | `ReminderResponseDto` | 200 |
| 🟡 `POST` | `/api/reminders` | `CreateReminderRequestDto` | `ReminderResponseDto` | 201 |
| 🔴 `DELETE` | `/api/reminders/{id}` | — | — | 204 |

</details>

<a id="hu-21"></a>

### 👑 HU-21 · Ver cuánto facturó mi taller en un periodo y qué técnico hizo cada trabajo

![épica: E5](https://img.shields.io/badge/%C3%A9pica-E5-d97706?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** administrador **quiero** ver cuánto facturó mi taller en un periodo y qué técnico hizo cada trabajo **para** tomar decisiones.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | órdenes cerradas y pagos registrados | consulto un rango de fechas | ✅ Veo el total facturado, el total cobrado y el total por técnico. |
| 2 | un rango | agrupo por día o por mes | ✅ Veo los totales de cada periodo. |
| 3 | una fecha inicial mayor que la final, un rango de más de un año o un groupBy distinto de day o month | consulto | ✅ Recibo un error 400. |
| 4 | que soy Recepción o Técnico | intento consultar | ✅ Recibo un error 403. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟢 `GET` | `/api/income-reports?from&to&groupBy` | — | `IncomeReportResponseDto` | 200 |

</details>

<a id="hu-24"></a>

### 👑 HU-24 · Definir cuántos días dura un certificado y la escala de puntajes de cada nivel

![épica: E5](https://img.shields.io/badge/%C3%A9pica-E5-d97706?style=flat-square) ![tamaño: S (1)](https://img.shields.io/badge/tama%C3%B1o-S%20%281%29-6b7280?style=flat-square)

> **Como** administrador **quiero** definir cuántos días dura un certificado y la escala de puntajes de cada nivel **para** adaptarlos a mi taller.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | que soy Admin | cambio la vigencia a un valor de 1 a 365 días | ✅ Los nuevos certificados vencen con esa vigencia (204). |
| 2 | una escala con los 4 niveles, sin huecos ni traslapes, de 0 a 100 y en orden (Reprobado < Regular < Bueno < Excelente) | la guardo | ✅ Se usa para validar los puntajes de HU-14. |
| 3 | una escala con huecos o traslapes | intento guardarla | ✅ Recibo un error 400. |
| 4 | que soy Técnico o Recepción | consulto los ajustes | ✅ Los veo, pero si intento cambiarlos recibo 403. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟢 `GET` | `/api/certificate-settings` | — | `CertificateSettingsResponseDto` | 200 |
| 🔵 `PUT` | `/api/certificate-settings` | `UpdateCertificateSettingsRequestDto` | — | 204 |

</details>

<a id="hu-30"></a>

### 👑 HU-30 · Ver mi plan, el cobro del mes y pagarlo con tarjeta o transferencia

![épica: E5](https://img.shields.io/badge/%C3%A9pica-E5-d97706?style=flat-square) ![tamaño: L (5)](https://img.shields.io/badge/tama%C3%B1o-L%20%285%29-6b7280?style=flat-square)

> **Como** administrador **quiero** ver mi plan, el cobro del mes y pagarlo con tarjeta o transferencia **para** mantener mi taller al día.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | mi empresa | abro «Mi plan y pagos» | ✅ Veo el plan, el precio mensual, si el mes está Pagado, Pendiente o Vencido (fecha límite: día 10), el uso de usuarios y órdenes contra el límite del plan y el historial de pagos. |
| 2 | una tarjeta válida | la guardo como método de pago | ✅ Solo se guardan la marca y los últimos 4 dígitos; el número completo y el CVC nunca salen del navegador (204). |
| 3 | una tarjeta vencida o sin los 4 dígitos | intento guardarla | ✅ Recibo un error 400. |
| 4 | un método de pago guardado | pago el mes | ✅ Queda registrado como Pagado (201, modo demostración: no hay cobro real). Si es por transferencia, se exige el número de referencia. |
| 5 | el mes ya pagado | intento pagar otra vez | ✅ Recibo un error 409. Sin método de pago, recibo 400. |
| 6 | otro plan | cambio de plan | ✅ Se aplica (204); si mis usuarios u órdenes del mes no caben en el plan nuevo, recibo 409. |
| 7 | el mes vencido, o a 3 días o menos de la fecha límite | uso el sistema | ✅ Veo un aviso arriba de todas las pantallas. |
| 8 | que soy Recepción o Técnico | intento entrar | ✅ Recibo un error 403. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟢 `GET` | `/api/billing` | — | `BillingSummaryResponseDto` | 200 |
| 🔵 `PUT` | `/api/billing/payment-method` | `UpdatePaymentMethodRequestDto` | — | 204 |
| 🟡 `POST` | `/api/billing/pay` | `PaySubscriptionRequestDto` | `SubscriptionPaymentResponseDto` | 201 |
| 🔵 `PUT` | `/api/billing/plan` | `ChangePlanRequestDto` | — | 204 |

> Tabla nueva: SubscriptionPayments (con EnterpriseId, un pago por mes y empresa).

</details>


---

<a id="e6"></a>

## 🛒 E6 · Cuenta del comprador

<a id="hu-19"></a>

### 🛒 HU-19 · Crear una cuenta y vincular mi equipo con el código privado que me dio el taller

![épica: E6](https://img.shields.io/badge/%C3%A9pica-E6-db2777?style=flat-square) ![tamaño: L (5)](https://img.shields.io/badge/tama%C3%B1o-L%20%285%29-6b7280?style=flat-square)

> **Como** comprador final **quiero** crear una cuenta y vincular mi equipo con el código privado que me dio el taller **para** guardar su información.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | datos válidos | creo mi cuenta con correo y contraseña | ✅ Puedo iniciar sesión y mi cuenta no queda enlazada a la ficha de cliente de ningún taller. |
| 2 | un código de verificación y un código de dueño válidos | vinculo el equipo | ✅ Aparece en mis equipos (201) y ese código del dueño ya no se puede volver a usar. |
| 3 | un código de transferencia vigente (HU-25) | vinculo el equipo | ✅ Pasa a mi cuenta y sale de la del dueño anterior. |
| 4 | solo el código público del QR | intento vincular | ✅ No puedo hacerlo (400). |
| 5 | 5 intentos fallidos seguidos | intento otra vez | ✅ La cuenta se bloquea 15 minutos (429). |
| 6 | un equipo de otra cuenta | lo consulto | ✅ Recibo un error 404. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟡 `POST` | `/api/auth/customer-register` | `RegisterCustomerRequestDto` | `CustomerLoginResponseDto` | 201 |
| 🟡 `POST` | `/api/auth/customer-login` | `CustomerLoginRequestDto` | `CustomerLoginResponseDto` | 200 |
| 🟡 `POST` | `/api/me/devices` | `LinkDeviceRequestDto` | `CustomerDeviceResponseDto` | 201 |

> GET /api/me/devices?page&pageSize y GET /api/me/devices/{id}. Salida: CustomerDeviceResponseDto

</details>

<a id="hu-20"></a>

### 🛒 HU-20 · Agregar información y fotos a mi equipo y decidir si se ven en el QR

![épica: E6](https://img.shields.io/badge/%C3%A9pica-E6-db2777?style=flat-square) ![tamaño: L (5)](https://img.shields.io/badge/tama%C3%B1o-L%20%285%29-6b7280?style=flat-square)

> **Como** comprador final **quiero** agregar información y fotos a mi equipo y decidir si se ven en el QR **para** venderlo por mi cuenta.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | que no activé «mostrar a compradores» | un tercero escanea el QR | ✅ No ve mi información. |
| 2 | que activé «mostrar a compradores» | un tercero escanea el QR | ✅ Ve los accesorios, la descripción y las fotos públicas, pero nunca mi nombre ni mi contacto. |
| 3 | una fecha de compra futura | guardo | ✅ Recibo un error 400. |
| 4 | un archivo (foto JPG, PNG, WEBP o HEIC, o factura PDF) de hasta 10 MB | lo subo | ✅ Se guarda (201); los PDF siempre son privados (400 si lo marco público); máximo 10 archivos por equipo. |
| 5 | mis archivos privados | los abro | ✅ Solo yo puedo verlos, con mi sesión. |
| 6 | un taller o distribuidor | intenta ver mi información | ✅ No puede verla. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🔵 `PUT` | `/api/me/devices/{id}` | `UpdateCustomerDeviceRequestDto` | `CustomerDeviceResponseDto con Warnings` | 200 |
| 🟡 `POST` | `/api/me/devices/{id}/files` | `archivo (multipart) + isPublic` | `CustomerDeviceFileResponseDto` | 201 |
| 🟢 `GET` | `/api/me/devices/{id}/files/{fileId}` | — | `el archivo (solo el dueño)` | 200 |
| 🟢 `GET` | `/api/public/device-files/{id}` | — | `la foto pública (solo si el dueño la comparte)` | 200 |
| 🔴 `DELETE` | `/api/me/devices/{id}/files/{fileId}` | — | — | 204 |

</details>

<a id="hu-25"></a>

### 🛒 HU-25 · Pasarle mi equipo al nuevo dueño cuando lo venda

![épica: E6](https://img.shields.io/badge/%C3%A9pica-E6-db2777?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** comprador final **quiero** pasarle mi equipo al nuevo dueño cuando lo venda **para** que el certificado quede a su nombre.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | un equipo de mi cuenta | genero un código de transferencia | ✅ Lo veo una sola vez y vence en 7 días (201). |
| 2 | ese código | el comprador lo usa para vincular el equipo (HU-19) | ✅ El equipo pasa a su cuenta y sale de la mía. |
| 3 | un código ya usado o vencido | alguien intenta usarlo | ✅ Recibe un error 400. |
| 4 | la transferencia hecha | alguien escanea el QR | ✅ Ya no ve mis fotos ni mi información. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟡 `POST` | `/api/me/devices/{id}/transfer` | — | `TransferCodeResponseDto` | 201 |

</details>

<a id="hu-26"></a>

### 🛒 HU-26 · Cambiar mis datos y mi contraseña

![épica: E6](https://img.shields.io/badge/%C3%A9pica-E6-db2777?style=flat-square) ![tamaño: S (1)](https://img.shields.io/badge/tama%C3%B1o-S%20%281%29-6b7280?style=flat-square)

> **Como** comprador final **quiero** cambiar mis datos y mi contraseña **para** mantener mi cuenta al día y segura.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | mi cuenta | abro «Mis datos» | ✅ Veo mi nombre, correo, teléfono y la fecha en que creé la cuenta. |
| 2 | un nombre válido | cambio mi nombre o mi teléfono | ✅ Se guardan (200) y el saludo muestra el nombre nuevo. |
| 3 | un nombre vacío | intento guardar | ✅ Recibo un error 400 con el detalle del campo. |
| 4 | mi contraseña actual correcta y una nueva de al menos 8 caracteres con mayúscula y número | la cambio | ✅ Se guarda (204). |
| 5 | una contraseña actual incorrecta, o una nueva igual a la actual | intento cambiarla | ✅ Recibo un error 400. |
| 6 | que soy empleado de un taller | intento usar estos endpoints | ✅ Recibo un error 403. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟢 `GET` | `/api/me/account` | — | `CustomerProfileResponseDto` | 200 |
| 🔵 `PUT` | `/api/me/account` | `UpdateCustomerProfileRequestDto` | `CustomerProfileResponseDto` | 200 |
| 🔵 `PUT` | `/api/me/account/password` | `ChangeCustomerPasswordRequestDto` | — | 204 |

</details>


---

<a id="e7"></a>

## ☁️ E7 · Plataforma y despliegue

<a id="hu-18"></a>

### 🏪 HU-18 · Usar el sistema desde internet y desde mi celular

![épica: E7](https://img.shields.io/badge/%C3%A9pica-E7-475569?style=flat-square) ![tamaño: L (5)](https://img.shields.io/badge/tama%C3%B1o-L%20%285%29-6b7280?style=flat-square)

> **Como** dueño de un taller **quiero** usar el sistema desde internet y desde mi celular **para** trabajar sin instalar nada.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | el sistema desplegado en la nube (Vercel + Render + Neon, todo HTTPS) | abro el enlace público | ✅ Puedo iniciar sesión desde el celular o la computadora. |
| 2 | la base de datos en Neon | se reinicia el servidor | ✅ Los datos siguen guardados y las migraciones se aplican solas al arrancar. |
| 3 | el código en el repositorio | reviso los archivos | ✅ No hay contraseñas ni claves guardadas (se usan variables de entorno). |
| 4 | el repositorio | corro `docker compose up --build` | ✅ Se levantan la BD, la API y la web con un solo comando. |
| 5 | un push a `main` | GitHub Actions compila y revisa todo | ✅ Render y Vercel despliegan solos; si la CI falla, Render no despliega. |

<details>
<summary><b>📡 Contrato de la API</b></summary>


> Sin endpoint nuevo: tarea de infraestructura. GET /health para el health check de Render.

</details>


---

<a id="e8"></a>

## 🗺️ E8 · Catálogo de talleres y soporte

<a id="hu-28"></a>

### 👑 HU-28 · Publicar el perfil de mi taller con su dirección y ubicación en el mapa

![épica: E8](https://img.shields.io/badge/%C3%A9pica-E8-65a30d?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** administrador **quiero** publicar el perfil de mi taller con su dirección y ubicación en el mapa **para** que los clientes me encuentren.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | que soy Admin | guardo la descripción, ciudad, dirección, teléfono, WhatsApp, horario y la ubicación marcada en el mapa | ✅ Se guarda el perfil (204). |
| 2 | que activo «aparecer en el catálogo» | me falta la ciudad, la dirección, el teléfono o la ubicación | ✅ Recibo un error 400. |
| 3 | un WhatsApp con letras o coordenadas fuera de rango | guardo | ✅ Recibo un error 400. |
| 4 | que desactivo «aparecer en el catálogo» | alguien busca talleres | ✅ Mi taller ya no aparece. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟢 `GET` | `/api/enterprises/me/profile` | — | `WorkshopProfileDto` | 200 |
| 🔵 `PUT` | `/api/enterprises/me/profile` | `WorkshopProfileDto` | — | 204 |

</details>

<a id="hu-29"></a>

### 🙋 HU-29 · Buscar talleres certificados en un mapa, sin crear una cuenta,

![épica: E8](https://img.shields.io/badge/%C3%A9pica-E8-65a30d?style=flat-square) ![tamaño: M (3)](https://img.shields.io/badge/tama%C3%B1o-M%20%283%29-6b7280?style=flat-square)

> **Como** persona con un equipo dañado **quiero** buscar talleres certificados en un mapa, sin crear una cuenta, **para** elegir dónde repararlo.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | talleres que activaron su perfil público | abro el catálogo | ✅ Los veo en una lista y en un mapa, primero los que tienen más certificados vigentes. |
| 2 | que busco por nombre o filtro por ciudad o tipo | consulto | ✅ Veo solo las coincidencias, paginadas. |
| 3 | un taller | abro su ficha | ✅ Veo su descripción, dirección, horario, su ubicación en el mapa, su WhatsApp y los tipos de equipo que atiende. |
| 4 | un taller que no activó su perfil | abro su ficha | ✅ Recibo un error 404. |

<details>
<summary><b>📡 Contrato de la API</b></summary>

| Método | Ruta | Entrada | Salida | Código |
|---|---|---|---|:-:|
| 🟢 `GET` | `/api/public/workshops?search&city&type&page&pageSize` | — | `PagedResponseDto<PublicWorkshopResponseDto>` | 200 |
| 🟢 `GET` | `/api/public/workshops/cities` | — | `List<string>` | 200 |
| 🟢 `GET` | `/api/public/workshops/{id}` | — | `PublicWorkshopDetailResponseDto` | 200 |

</details>

<a id="hu-31"></a>

### 👤 HU-31 · Saber cómo contactar a soporte si tengo un problema con la página

![épica: E8](https://img.shields.io/badge/%C3%A9pica-E8-65a30d?style=flat-square) ![tamaño: S (1)](https://img.shields.io/badge/tama%C3%B1o-S%20%281%29-6b7280?style=flat-square)

> **Como** usuario del sistema **quiero** saber cómo contactar a soporte si tengo un problema con la página **para** que me ayuden rápido.

| # | Dado… | Cuando… | Entonces… |
|:-:|---|---|---|
| 1 | que soy personal del taller | abro «Soporte» en el menú | ✅ Veo el WhatsApp, el correo, el horario de atención y las respuestas a los problemas frecuentes. |
| 2 | que soy comprador | abro «Ayuda» | ✅ Veo cómo funciona mi cuenta, de dónde salen los códigos, las preguntas frecuentes y el contacto de soporte. |
| 3 | que pulso el botón de WhatsApp | se abre la conversación | ✅ Ya trae un mensaje inicial con mi nombre. |

<details>
<summary><b>📡 Contrato de la API</b></summary>


> Sin endpoint: frontend (`shared/utils/support.ts` y `SupportCard`).

</details>

