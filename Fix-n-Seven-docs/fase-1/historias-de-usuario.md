# 📋 Historias de usuario

[⬅️ Volver a la Fase 1](./README.md)

31 historias en 8 épicas, con sus criterios de aceptación (**Dado / Cuando / Entonces**) y el contrato de cada endpoint.

---

### HU-01 · Como dueño de un taller quiero registrar mi empresa eligiendo su tipo y su plan para empezar a usar el sistema.

**Épica:** E1 Identidad, empresa y seguridad · **Estimación:** M (3)

- **Dado** un correo que no está registrado, **cuando** envío el nombre de la empresa, su tipo, su plan y los datos del administrador, **entonces** se crea la empresa y su primer usuario con rol Admin (201) y quedo con sesión iniciada.
- **Dado** un correo que ya existe, **cuando** intento registrarme, **entonces** recibo un error 409 (conflicto).
- **Dado** una contraseña de menos de 8 caracteres, sin mayúscula o sin número, **cuando** intento registrarme, **entonces** recibo un error 400 con el detalle del campo.
- **Dado** que elijo un tipo de empresa, **cuando** termina el registro, **entonces** la empresa queda con los días de vigencia del certificado por defecto de ese tipo.

**Contrato**
- GET /api/enterprise-types. Salida: List<EnterpriseTypeResponseDto>
- GET /api/plans. Salida: List<PlanResponseDto>
- POST /api/enterprises/register. Entrada: RegisterEnterpriseRequestDto. Salida: LoginResponseDto (201)

---

### HU-02 · Como empleado del taller quiero iniciar sesión con mi correo y contraseña para acceder a los datos de mi empresa.

**Épica:** E1 Identidad, empresa y seguridad · **Estimación:** S (1)

- **Dado** credenciales correctas, **cuando** inicio sesión, **entonces** recibo un token JWT que incluye mi empresa (`enterprise_id`) y mi rol.
- **Dado** credenciales incorrectas, **cuando** intento iniciar sesión, **entonces** recibo un error 401 sin indicar cuál dato falló.
- **Dado** un token vencido o inválido, **cuando** hago cualquier petición, **entonces** recibo 401 y el frontend me devuelve al login con el aviso «Su sesión venció».

**Contrato**
- POST /api/auth/login. Entrada: LoginRequestDto. Salida: LoginResponseDto (200)

---

### HU-03 · Como administrador quiero crear empleados con rol de recepción o técnico para que mi equipo use el sistema.

**Épica:** E1 Identidad, empresa y seguridad · **Estimación:** M (3)

- **Dado** que soy Admin, **cuando** creo un empleado con correo, contraseña y rol, **entonces** ese empleado puede iniciar sesión y solo ve datos de mi empresa (201).
- **Dado** que soy Recepción o Técnico, **cuando** intento crear un empleado, **entonces** recibo un error 403 (sin permiso).
- **Dado** que mi empresa llegó al límite de usuarios de su plan, **cuando** creo otro, **entonces** recibo un error 409 con un mensaje que sugiere cambiar de plan.
- **Dado** un empleado de mi empresa, **cuando** cambio su nombre o su rol, **entonces** se guarda (204).

**Contrato**
- POST /api/employees. Entrada: CreateEmployeeRequestDto. Salida: EmployeeResponseDto (201)
- GET /api/employees?role&page&pageSize. Salida: PagedResponseDto<EmployeeResponseDto>
- GET /api/employees/{id}. Salida: EmployeeResponseDto
- PUT /api/employees/{id}. Entrada: UpdateEmployeeRequestDto (204)

---

### HU-04 · Como dueño de un taller quiero que mis datos nunca se mezclen con los de otro taller para proteger mi información.

**Épica:** E1 Identidad, empresa y seguridad · **Estimación:** L (5)

- **Dado** dos empresas con clientes distintos, **cuando** un usuario de la empresa A consulta los clientes, **entonces** solo ve los clientes de la empresa A.
- **Dado** el identificador de un registro de otra empresa, **cuando** lo consulto directamente, **entonces** recibo un error 404 (no existe).
- **Dado** cualquier petición, **cuando** el sistema decide a qué empresa pertenece, **entonces** la empresa sale del token JWT, nunca de los datos que envía el usuario.
- **Dado** un registro nuevo, **cuando** se guarda, **entonces** su `EnterpriseId` lo pone el sistema desde el token y nunca se puede cambiar.

**Contrato**
- Aplica a todos los endpoints: un **Global Query Filter** (`HasQueryFilter`) de EF Core aplica el `EnterpriseId` del JWT en cada consulta, y `SaveChangesAsync` lo asigna al crear.

---

### HU-05 · Como recepcionista quiero registrar clientes con nombre, teléfono y correo para asociarles sus equipos.

**Épica:** E2 Clientes y equipos · **Estimación:** M (3)

- **Dado** un nombre y un teléfono válidos, **cuando** guardo el cliente, **entonces** aparece en mi lista de clientes (201).
- **Dado** un nombre vacío, **cuando** intento guardar, **entonces** recibo un error 400 con el detalle del campo.
- **Dado** que busco por nombre o teléfono, **cuando** consulto la lista, **entonces** veo solo las coincidencias, paginadas.
- **Dado** un cliente de mi empresa, **cuando** corrijo sus datos, **entonces** se guardan (204).

**Contrato**
- POST /api/customers. Entrada: CreateCustomerRequestDto. Salida: CustomerResponseDto (201)
- GET /api/customers?search&page&pageSize. Salida: PagedResponseDto<CustomerResponseDto>
- GET /api/customers/{id}. Salida: CustomerResponseDto
- PUT /api/customers/{id}. Entrada: UpdateCustomerRequestDto (204)

---

### HU-06 · Como recepcionista quiero registrar un equipo con su identificador (IMEI o número de serie), marca y modelo para tener su historial.

**Épica:** E2 Clientes y equipos · **Estimación:** M (3)

- **Dado** un identificador que ya existe en mi taller, **cuando** intento registrar el equipo, **entonces** recibo un error 409 (conflicto) por duplicado.
- **Dado** el mismo identificador en otro taller, **cuando** lo registro, **entonces** se guarda sin problema.
- **Dado** un equipo propio de la empresa, **cuando** lo registro sin cliente, **entonces** se guarda con el cliente vacío.
- **Dado** una categoría que no es de mi empresa, **cuando** intento registrar el equipo, **entonces** recibo un error 400. (El tipo ya no es una lista fija: es una categoría de la empresa, ver HU-11.)
- **Dado** un equipo de mi empresa, **cuando** corrijo sus datos, **entonces** se guardan (204).

**Contrato**
- POST /api/equipment. Entrada: CreateEquipmentRequestDto (CustomerId?, CategoryId, Identifier, Brand, Model, CurrentUsage?). Salida: EquipmentResponseDto (201)
- GET /api/equipment?identifier&customerId&page&pageSize. Salida: PagedResponseDto<EquipmentResponseDto>
- PUT /api/equipment/{id}. Entrada: UpdateEquipmentRequestDto (204)

---

### HU-07 · Como técnico quiero ver el historial de un equipo para saber qué reparaciones tuvo antes.

**Épica:** E2 Clientes y equipos · **Estimación:** S (1)

- **Dado** un equipo con órdenes, **cuando** abro su detalle, **entonces** veo sus órdenes ordenadas por fecha y su certificado vigente.
- **Dado** un equipo con certificados anteriores, **cuando** consulto sus certificados, **entonces** veo la lista completa con su estado (Vigente, Vencido o Revocado).
- **Dado** un equipo de otra empresa, **cuando** lo consulto, **entonces** recibo un error 404 (no existe).

**Contrato**
- GET /api/equipment/{id}. Salida: EquipmentDetailResponseDto
- GET /api/equipment/{id}/certificates. Salida: List<CertificateResponseDto>

---

### HU-08 · Como recepcionista quiero abrir una orden de servicio para un equipo y asignarla a un técnico para controlar quién la repara.

**Épica:** E3 Órdenes de servicio · **Estimación:** M (3)

- **Dado** un equipo y el problema reportado, **cuando** creo la orden sin técnico, **entonces** queda en estado Recibida (201); si la creo con técnico, queda En proceso.
- **Dado** una orden abierta, **cuando** le asigno un técnico, **entonces** la orden aparece en la lista de ese técnico (204).
- **Dado** un técnico de otra empresa, **cuando** intento asignarlo, **entonces** recibo un error 404 (no existe).
- **Dado** que mi empresa llegó al límite de órdenes del mes de su plan, **cuando** creo otra, **entonces** recibo un error 409.

**Contrato**
- POST /api/orders. Entrada: CreateOrderRequestDto. Salida: OrderSummaryResponseDto (201)
- PUT /api/orders/{id}/assign. Entrada: AssignTechnicianRequestDto (204)
- GET /api/employees?role=Technician. Salida: PagedResponseDto<EmployeeResponseDto>

---

### HU-09 · Como técnico quiero ver solo mis órdenes asignadas para enfocarme en mi trabajo.

**Épica:** E3 Órdenes de servicio · **Estimación:** S (1)

- **Dado** que soy Técnico, **cuando** consulto las órdenes, **entonces** no aparecen las de otros técnicos.
- **Dado** que soy Admin o Recepción, **cuando** consulto las órdenes, **entonces** veo todas y puedo filtrar por estado, técnico y fechas.
- **Dado** una orden de mi lista, **cuando** abro su detalle, **entonces** veo el equipo, el problema reportado, los trabajos, el total y lo cobrado.

**Contrato**
- GET /api/orders?status&technicianId&from&to&page&pageSize. Salida: PagedResponseDto<OrderSummaryResponseDto>
- GET /api/orders/{id}. Salida: OrderDetailResponseDto

---

### HU-10 · Como técnico quiero agregar trabajos y repuestos con cantidad y precio para calcular el costo de la reparación.

**Épica:** E3 Órdenes de servicio · **Estimación:** M (3)

- **Dado** una orden abierta, **cuando** agrego un trabajo o repuesto, **entonces** el total de la orden se recalcula como la suma de cantidad por precio (201).
- **Dado** una cantidad menor o igual a cero, o un precio negativo, **cuando** intento agregarlo, **entonces** recibo un error 400.
- **Dado** una orden que no está asignada a mí, **cuando** intento agregar un trabajo, **entonces** recibo un error 403.
- **Dado** una orden con técnico, **cuando** la cierro con la descripción del trabajo realizado, **entonces** queda Cerrada (204).
- **Dado** una orden sin técnico, **cuando** intento cerrarla, **entonces** recibo un error 409.
- **Dado** una orden cerrada, **cuando** intento agregar un trabajo o cerrarla otra vez, **entonces** recibo un error 409.

**Contrato**
- POST /api/orders/{id}/items. Entrada: AddServiceItemRequestDto. Salida: ServiceItemResponseDto (201)
- PUT /api/orders/{id}/close. Entrada: CloseOrderRequestDto (204)

---

### HU-11 · Como administrador quiero crear las categorías de equipo de mi taller (celulares, laptops, consolas…) para clasificar los equipos según mi rubro.

**Épica:** E2 Clientes y equipos · **Estimación:** M (3)

- **Dado** que soy Admin, **cuando** creo una categoría con su nombre, el nombre de su identificador (IMEI, número de serie…) y cómo mide el uso (Fechas u Horas), **entonces** queda disponible al registrar equipos (201).
- **Dado** una categoría con el mismo nombre en mi taller, **cuando** intento crearla, **entonces** recibo un error 409 (conflicto).
- **Dado** que soy Recepción o Técnico, **cuando** consulto las categorías, **entonces** las veo, pero si intento crear o editar una recibo 403.
- **Dado** las categorías de otro taller, **cuando** consulto las mías, **entonces** no aparecen.

**Contrato**
- GET /api/equipment-categories. Salida: List<EquipmentCategoryResponseDto>
- GET /api/equipment-categories/{id}. Salida: EquipmentCategoryResponseDto
- POST /api/equipment-categories. Entrada: CreateEquipmentCategoryRequestDto. Salida: EquipmentCategoryResponseDto (201)
- PUT /api/equipment-categories/{id}. Entrada: UpdateEquipmentCategoryRequestDto (204)

---

### HU-12 · Como recepcionista quiero descargar la orden en un documento imprimible (PDF, formato de documento portátil) para entregárselo al cliente.

**Épica:** E3 Órdenes de servicio · **Estimación:** M (3)

- **Dado** una orden, **cuando** pido el documento, **entonces** incluye los datos del cliente y del equipo, los trabajos, el total y el nombre de la empresa.
- **Dado** una orden con certificado vigente, **cuando** pido el documento, **entonces** incluye el código QR de verificación del certificado.
- **Dado** una orden de otra empresa, **cuando** pido el documento, **entonces** recibo un error 404 (no existe).

**Contrato**
- GET /api/orders/{id}/pdf. Salida: archivo PDF (application/pdf)

---

### HU-13 · Como recepcionista quiero registrar los cobros de una orden para saber cuánto se ha pagado y cuánto falta.

**Épica:** E3 Órdenes de servicio · **Estimación:** M (3)

- **Dado** una orden con saldo, **cuando** registro un pago con monto y método (Efectivo, Tarjeta o Transferencia), **entonces** queda guardado con la fecha y quien lo recibió, y se actualiza el saldo (201).
- **Dado** un pago mayor al saldo pendiente, **cuando** intento registrarlo, **entonces** recibo un error 400.
- **Dado** una orden sin saldo pendiente, **cuando** intento registrar un pago, **entonces** recibo un error 409.
- **Dado** un método que no es Efectivo, Tarjeta ni Transferencia, o un monto menor o igual a 0, **cuando** registro el pago, **entonces** recibo un error 400.
- **Dado** que soy Técnico, **cuando** intento registrar un pago, **entonces** recibo un error 403.

**Contrato**
- POST /api/orders/{id}/payments. Entrada: CreatePaymentRequestDto. Salida: PaymentResponseDto (201)
- GET /api/orders/{id}/payments. Salida: List<PaymentResponseDto>
- GET /api/payments/{id}. Salida: PaymentResponseDto

---

### HU-14 · Como técnico quiero asignar un certificado de calidad a un equipo para respaldar su estado.

**Épica:** E4 Certificados y verificación QR · **Estimación:** L (5)

- **Dado** un equipo de una orden que tengo asignada, **cuando** emito el certificado con un nivel (Excelente, Bueno, Regular o Reprobado) y un puntaje de 0 a 100, **entonces** queda Vigente con fecha de vencimiento y código de verificación (201).
- **Dado** un certificado recién emitido, **cuando** recibo la respuesta, **entonces** trae el **código privado del dueño**, que se muestra una sola vez y solo se guarda cifrado.
- **Dado** un puntaje fuera del rango del nivel según la escala de mi taller (por ejemplo, Bueno exige 75 a 89), **cuando** intento emitirlo, **entonces** recibo un error 400.
- **Dado** que el equipo ya tiene un certificado vigente, **cuando** intento emitir otro, **entonces** recibo un error 409: primero se revoca (HU-15) y después se emite uno nuevo.
- **Dado** un equipo de una orden que no tengo asignada, **cuando** intento certificarlo, **entonces** recibo un error 403.
- **Dado** un nivel Reprobado, **cuando** emito el certificado, **entonces** se guarda y la lista Warnings de la respuesta indica que el equipo no queda apto.

**Contrato**
- POST /api/certificates. Entrada: IssueCertificateRequestDto. Salida: CertificateResponseDto con OwnerCode (201)
- GET /api/certificates/{id}. Salida: CertificateResponseDto

---

### HU-15 · Como técnico quiero revocar un certificado indicando el motivo para corregir un error.

**Épica:** E4 Certificados y verificación QR · **Estimación:** S (1)

- **Dado** un certificado vigente que yo emití, **cuando** lo revoco con un motivo de al menos 5 caracteres, **entonces** queda Revocado y no se puede editar (204).
- **Dado** un certificado que emitió otro técnico, **cuando** intento revocarlo, **entonces** recibo un error 403 (el Admin sí puede).
- **Dado** un certificado ya revocado, **cuando** intento revocarlo otra vez, **entonces** recibo un error 409.
- **Dado** un certificado revocado, **cuando** alguien consulta el código público, **entonces** ve el estado Revocado.

**Contrato**
- PUT /api/certificates/{id}/revoke. Entrada: RevokeCertificateRequestDto (204)

---

### HU-16 · Como comprador quiero escanear el código QR (código de respuesta rápida) de un certificado para comprobar que es auténtico sin crear una cuenta.

**Épica:** E4 Certificados y verificación QR · **Estimación:** M (3)

- **Dado** un código de verificación válido, **cuando** abro el enlace público, **entonces** veo el estado, el nivel y el puntaje, las fechas, el taller y el técnico que hicieron la inspección, y los datos del equipo con el identificador parcial (últimos 4 caracteres).
- **Dado** cualquier certificado, **cuando** abro el enlace público, **entonces** nunca veo al dueño, sus datos de contacto, notas internas, precios ni órdenes.
- **Dado** un código que no existe, **cuando** abro el enlace, **entonces** recibo un error 404.
- **Dado** un certificado, **cuando** el dueño lo quiere compartir, **entonces** puede descargar la imagen del QR, copiar el enlace o mandarlo por WhatsApp.

**Contrato**
- GET /api/public/certificates/{code}. Salida: PublicCertificateResponseDto
- GET /api/public/certificates/{code}/qr. Salida: imagen PNG del QR

---

### HU-17 · Como administrador quiero ver las garantías y mantenimientos que vencen pronto para contactar al cliente.

**Épica:** E5 Seguimiento y administración · **Estimación:** M (3)

- **Dado** un equipo, **cuando** creo un recordatorio con su motivo y una fecha o unas horas de uso (al menos una de las dos), **entonces** queda guardado (201).
- **Dado** recordatorios con fecha, **cuando** consulto los próximos N días (por defecto 30), **entonces** veo el equipo, el cliente, su teléfono, el motivo y la fecha; primero los vencidos y luego los más cercanos.
- **Dado** un recordatorio por horas de uso, **cuando** lo consulto, **entonces** veo las horas de uso en lugar de la fecha.
- **Dado** que ya llamé al cliente, **cuando** borro el recordatorio, **entonces** sale de la lista (204).
- **Dado** recordatorios de otra empresa, **cuando** consulto, **entonces** no aparecen en mi lista.

**Contrato**
- GET /api/reminders/upcoming?days. Salida: List<ReminderResponseDto>
- GET /api/reminders/{id}. Salida: ReminderResponseDto
- POST /api/reminders. Entrada: CreateReminderRequestDto. Salida: ReminderResponseDto (201)
- DELETE /api/reminders/{id} (204)

---

### HU-18 · Como dueño de un taller quiero usar el sistema desde internet y desde mi celular para trabajar sin instalar nada.

**Épica:** E7 Plataforma y despliegue · **Estimación:** L (5)

- **Dado** el sistema desplegado en la nube (Vercel + Render + Neon, todo HTTPS), **cuando** abro el enlace público, **entonces** puedo iniciar sesión desde el celular o la computadora.
- **Dado** la base de datos en Neon, **cuando** se reinicia el servidor, **entonces** los datos siguen guardados y las migraciones se aplican solas al arrancar.
- **Dado** el código en el repositorio, **cuando** reviso los archivos, **entonces** no hay contraseñas ni claves guardadas (se usan variables de entorno).
- **Dado** el repositorio, **cuando** corro `docker compose up --build`, **entonces** se levantan la BD, la API y la web con un solo comando.
- **Dado** un push a `main`, **cuando** GitHub Actions compila y revisa todo, **entonces** Render y Vercel despliegan solos; si la CI falla, Render no despliega.

**Contrato**
- Sin endpoint nuevo: tarea de infraestructura. GET /health para el health check de Render.

---

### HU-19 · Como comprador final quiero crear una cuenta y vincular mi equipo con el código privado que me dio el taller para guardar su información.

**Épica:** E6 Cuenta del comprador · **Estimación:** L (5)

- **Dado** datos válidos, **cuando** creo mi cuenta con correo y contraseña, **entonces** puedo iniciar sesión y mi cuenta no queda enlazada a la ficha de cliente de ningún taller.
- **Dado** un código de verificación y un código de dueño válidos, **cuando** vinculo el equipo, **entonces** aparece en mis equipos (201) y ese código del dueño ya no se puede volver a usar.
- **Dado** un código de transferencia vigente (HU-25), **cuando** vinculo el equipo, **entonces** pasa a mi cuenta y sale de la del dueño anterior.
- **Dado** solo el código público del QR, **cuando** intento vincular, **entonces** no puedo hacerlo (400).
- **Dado** 5 intentos fallidos seguidos, **cuando** intento otra vez, **entonces** la cuenta se bloquea 15 minutos (429).
- **Dado** un equipo de otra cuenta, **cuando** lo consulto, **entonces** recibo un error 404.

**Contrato**
- POST /api/auth/customer-register. Entrada: RegisterCustomerRequestDto. Salida: CustomerLoginResponseDto (201)
- POST /api/auth/customer-login. Entrada: CustomerLoginRequestDto. Salida: CustomerLoginResponseDto
- POST /api/me/devices. Entrada: LinkDeviceRequestDto. Salida: CustomerDeviceResponseDto (201)
- GET /api/me/devices?page&pageSize y GET /api/me/devices/{id}. Salida: CustomerDeviceResponseDto

---

### HU-20 · Como comprador final quiero agregar información y fotos a mi equipo y decidir si se ven en el QR para venderlo por mi cuenta.

**Épica:** E6 Cuenta del comprador · **Estimación:** L (5)

- **Dado** que no activé «mostrar a compradores», **cuando** un tercero escanea el QR, **entonces** no ve mi información.
- **Dado** que activé «mostrar a compradores», **cuando** un tercero escanea el QR, **entonces** ve los accesorios, la descripción y las fotos públicas, pero nunca mi nombre ni mi contacto.
- **Dado** una fecha de compra futura, **cuando** guardo, **entonces** recibo un error 400.
- **Dado** un archivo (foto JPG, PNG, WEBP o HEIC, o factura PDF) de hasta 10 MB, **cuando** lo subo, **entonces** se guarda (201); los PDF siempre son privados (400 si lo marco público); máximo 10 archivos por equipo.
- **Dado** mis archivos privados, **cuando** los abro, **entonces** solo yo puedo verlos, con mi sesión.
- **Dado** un taller o distribuidor, **cuando** intenta ver mi información, **entonces** no puede verla.

**Contrato**
- PUT /api/me/devices/{id}. Entrada: UpdateCustomerDeviceRequestDto. Salida: CustomerDeviceResponseDto con Warnings (200)
- POST /api/me/devices/{id}/files. Entrada: archivo (multipart) + isPublic. Salida: CustomerDeviceFileResponseDto (201)
- GET /api/me/devices/{id}/files/{fileId}. Salida: el archivo (solo el dueño)
- DELETE /api/me/devices/{id}/files/{fileId} (204)
- GET /api/public/device-files/{id}. Salida: la foto pública (solo si el dueño la comparte)

---

### HU-21 · Como administrador quiero ver cuánto facturó mi taller en un periodo y qué técnico hizo cada trabajo para tomar decisiones.

**Épica:** E5 Seguimiento y administración · **Estimación:** M (3)

- **Dado** órdenes cerradas y pagos registrados, **cuando** consulto un rango de fechas, **entonces** veo el total facturado, el total cobrado y el total por técnico.
- **Dado** un rango, **cuando** agrupo por día o por mes, **entonces** veo los totales de cada periodo.
- **Dado** una fecha inicial mayor que la final, un rango de más de un año o un groupBy distinto de day o month, **cuando** consulto, **entonces** recibo un error 400.
- **Dado** que soy Recepción o Técnico, **cuando** intento consultar, **entonces** recibo un error 403.

**Contrato**
- GET /api/income-reports?from&to&groupBy. Salida: IncomeReportResponseDto

---

### HU-22 · Como comprador quiero reportar un certificado que no coincide con el estado real del equipo para que el taller lo revise, sin crear una cuenta.

**Épica:** E4 Certificados y verificación QR · **Estimación:** M (3)

- **Dado** un certificado, **cuando** envío un reporte con el motivo (EstadoDistinto, NivelIncorrecto, DatosErroneos, PosibleFalsificacion u Otro), una descripción de al menos 20 caracteres, mi nombre y mi correo, **entonces** recibo un código de seguimiento (201).
- **Dado** mi código de seguimiento, **cuando** subo pruebas (fotos o PDF), **entonces** quedan adjuntas al reporte; si el reporte ya fue resuelto, recibo 409.
- **Dado** mi código de seguimiento, **cuando** consulto el reporte, **entonces** veo su estado (Recibido, EnRevision, Aceptado o Rechazado) y la explicación del taller.
- **Dado** un mismo correo que ya envió el máximo de reportes del día, **cuando** envía otro, **entonces** recibe un error 429.

**Contrato**
- POST /api/public/certificates/{code}/reports. Entrada: CreateReportRequestDto. Salida: ReportResponseDto (201)
- POST /api/public/reports/{trackingCode}/attachments. Entrada: archivo (multipart). Salida: AttachmentResponseDto (201)
- GET /api/public/reports/{trackingCode}. Salida: PublicReportStatusResponseDto

---

### HU-23 · Como administrador quiero revisar y resolver los reportes de mis certificados para corregir errores y mantener la confianza en el taller.

**Épica:** E4 Certificados y verificación QR · **Estimación:** M (3)

- **Dado** reportes de mis certificados, **cuando** consulto la lista, **entonces** los veo filtrados por estado, paginados, con sus pruebas para descargar.
- **Dado** un reporte Recibido, **cuando** lo paso a revisión, **entonces** queda EnRevision (204); si no estaba Recibido, recibo 409.
- **Dado** un reporte, **cuando** lo acepto o lo rechazo con una explicación de al menos 10 caracteres, **entonces** queda resuelto (204); si lo acepto puedo revocar el certificado en el mismo paso.
- **Dado** que yo emití el certificado reportado, **cuando** intento resolver su reporte, **entonces** recibo un error 403.
- **Dado** que soy Técnico, **cuando** abro un reporte de un certificado mío, **entonces** puedo verlo, pero no resolverlo.

**Contrato**
- GET /api/reports?status&certificateId&page&pageSize. Salida: PagedResponseDto<ReportSummaryResponseDto>
- GET /api/reports/{id}. Salida: ReportDetailResponseDto
- GET /api/reports/{id}/attachments/{attachmentId}. Salida: el archivo
- PUT /api/reports/{id}/review (204)
- PUT /api/reports/{id}/resolve. Entrada: ResolveReportRequestDto (204)

---

### HU-24 · Como administrador quiero definir cuántos días dura un certificado y la escala de puntajes de cada nivel para adaptarlos a mi taller.

**Épica:** E5 Seguimiento y administración · **Estimación:** S (1)

- **Dado** que soy Admin, **cuando** cambio la vigencia a un valor de 1 a 365 días, **entonces** los nuevos certificados vencen con esa vigencia (204).
- **Dado** una escala con los 4 niveles, sin huecos ni traslapes, de 0 a 100 y en orden (Reprobado < Regular < Bueno < Excelente), **cuando** la guardo, **entonces** se usa para validar los puntajes de HU-14.
- **Dado** una escala con huecos o traslapes, **cuando** intento guardarla, **entonces** recibo un error 400.
- **Dado** que soy Técnico o Recepción, **cuando** consulto los ajustes, **entonces** los veo, pero si intento cambiarlos recibo 403.

**Contrato**
- GET /api/certificate-settings. Salida: CertificateSettingsResponseDto
- PUT /api/certificate-settings. Entrada: UpdateCertificateSettingsRequestDto (204)

---

### HU-25 · Como comprador final quiero pasarle mi equipo al nuevo dueño cuando lo venda para que el certificado quede a su nombre.

**Épica:** E6 Cuenta del comprador · **Estimación:** M (3)

- **Dado** un equipo de mi cuenta, **cuando** genero un código de transferencia, **entonces** lo veo una sola vez y vence en 7 días (201).
- **Dado** ese código, **cuando** el comprador lo usa para vincular el equipo (HU-19), **entonces** el equipo pasa a su cuenta y sale de la mía.
- **Dado** un código ya usado o vencido, **cuando** alguien intenta usarlo, **entonces** recibe un error 400.
- **Dado** la transferencia hecha, **cuando** alguien escanea el QR, **entonces** ya no ve mis fotos ni mi información.

**Contrato**
- POST /api/me/devices/{id}/transfer. Salida: TransferCodeResponseDto (201)

---

### HU-26 · Como comprador final quiero cambiar mis datos y mi contraseña para mantener mi cuenta al día y segura.

**Épica:** E6 Cuenta del comprador · **Estimación:** S (1)

- **Dado** mi cuenta, **cuando** abro «Mis datos», **entonces** veo mi nombre, correo, teléfono y la fecha en que creé la cuenta.
- **Dado** un nombre válido, **cuando** cambio mi nombre o mi teléfono, **entonces** se guardan (200) y el saludo muestra el nombre nuevo.
- **Dado** un nombre vacío, **cuando** intento guardar, **entonces** recibo un error 400 con el detalle del campo.
- **Dado** mi contraseña actual correcta y una nueva de al menos 8 caracteres con mayúscula y número, **cuando** la cambio, **entonces** se guarda (204).
- **Dado** una contraseña actual incorrecta, o una nueva igual a la actual, **cuando** intento cambiarla, **entonces** recibo un error 400.
- **Dado** que soy empleado de un taller, **cuando** intento usar estos endpoints, **entonces** recibo un error 403.

**Contrato**
- GET /api/me/account. Salida: CustomerProfileResponseDto
- PUT /api/me/account. Entrada: UpdateCustomerProfileRequestDto. Salida: CustomerProfileResponseDto (200)
- PUT /api/me/account/password. Entrada: ChangeCustomerPasswordRequestDto (204)

---

### HU-27 · Como usuario quiero que mi sesión se cierre sola si dejo la página sin usar para que nadie use mi cuenta en una computadora compartida.

**Épica:** E1 Identidad, empresa y seguridad · **Estimación:** S (1)

- **Dado** que pasan 14 minutos sin mover el mouse, teclear, tocar ni desplazarme, **cuando** sigo sin actividad, **entonces** veo el aviso «¿Sigue ahí?» con una cuenta regresiva de 60 segundos.
- **Dado** el aviso, **cuando** pulso «Seguir conectado», **entonces** la sesión continúa.
- **Dado** el aviso, **cuando** llega a 0, **entonces** se cierra la sesión y el login me explica que fue por inactividad.
- **Dado** varias pestañas abiertas, **cuando** uso una de ellas, **entonces** ninguna se cierra (la actividad se comparte entre pestañas).

**Contrato**
- Sin endpoint: frontend (`shared/hooks/useIdleLogout.ts`). Aplica al personal del taller y a los compradores.

---

### HU-28 · Como administrador quiero publicar el perfil de mi taller con su dirección y ubicación en el mapa para que los clientes me encuentren.

**Épica:** E8 Catálogo de talleres y soporte · **Estimación:** M (3)

- **Dado** que soy Admin, **cuando** guardo la descripción, ciudad, dirección, teléfono, WhatsApp, horario y la ubicación marcada en el mapa, **entonces** se guarda el perfil (204).
- **Dado** que activo «aparecer en el catálogo», **cuando** me falta la ciudad, la dirección, el teléfono o la ubicación, **entonces** recibo un error 400.
- **Dado** un WhatsApp con letras o coordenadas fuera de rango, **cuando** guardo, **entonces** recibo un error 400.
- **Dado** que desactivo «aparecer en el catálogo», **cuando** alguien busca talleres, **entonces** mi taller ya no aparece.

**Contrato**
- GET /api/enterprises/me/profile. Salida: WorkshopProfileDto
- PUT /api/enterprises/me/profile. Entrada: WorkshopProfileDto (204)

---

### HU-29 · Como persona con un equipo dañado quiero buscar talleres certificados en un mapa, sin crear una cuenta, para elegir dónde repararlo.

**Épica:** E8 Catálogo de talleres y soporte · **Estimación:** M (3)

- **Dado** talleres que activaron su perfil público, **cuando** abro el catálogo, **entonces** los veo en una lista y en un mapa, primero los que tienen más certificados vigentes.
- **Dado** que busco por nombre o filtro por ciudad o tipo, **cuando** consulto, **entonces** veo solo las coincidencias, paginadas.
- **Dado** un taller, **cuando** abro su ficha, **entonces** veo su descripción, dirección, horario, su ubicación en el mapa, su WhatsApp y los tipos de equipo que atiende.
- **Dado** un taller que no activó su perfil, **cuando** abro su ficha, **entonces** recibo un error 404.

**Contrato**
- GET /api/public/workshops?search&city&type&page&pageSize. Salida: PagedResponseDto<PublicWorkshopResponseDto>
- GET /api/public/workshops/cities. Salida: List<string>
- GET /api/public/workshops/{id}. Salida: PublicWorkshopDetailResponseDto

---

### HU-30 · Como administrador quiero ver mi plan, el cobro del mes y pagarlo con tarjeta o transferencia para mantener mi taller al día.

**Épica:** E5 Seguimiento y administración · **Estimación:** L (5)

- **Dado** mi empresa, **cuando** abro «Mi plan y pagos», **entonces** veo el plan, el precio mensual, si el mes está Pagado, Pendiente o Vencido (fecha límite: día 10), el uso de usuarios y órdenes contra el límite del plan y el historial de pagos.
- **Dado** una tarjeta válida, **cuando** la guardo como método de pago, **entonces** solo se guardan la marca y los últimos 4 dígitos; el número completo y el CVC nunca salen del navegador (204).
- **Dado** una tarjeta vencida o sin los 4 dígitos, **cuando** intento guardarla, **entonces** recibo un error 400.
- **Dado** un método de pago guardado, **cuando** pago el mes, **entonces** queda registrado como Pagado (201, modo demostración: no hay cobro real). Si es por transferencia, se exige el número de referencia.
- **Dado** el mes ya pagado, **cuando** intento pagar otra vez, **entonces** recibo un error 409. Sin método de pago, recibo 400.
- **Dado** otro plan, **cuando** cambio de plan, **entonces** se aplica (204); si mis usuarios u órdenes del mes no caben en el plan nuevo, recibo 409.
- **Dado** el mes vencido, o a 3 días o menos de la fecha límite, **cuando** uso el sistema, **entonces** veo un aviso arriba de todas las pantallas.
- **Dado** que soy Recepción o Técnico, **cuando** intento entrar, **entonces** recibo un error 403.

**Contrato**
- GET /api/billing. Salida: BillingSummaryResponseDto
- PUT /api/billing/payment-method. Entrada: UpdatePaymentMethodRequestDto (204)
- POST /api/billing/pay. Entrada: PaySubscriptionRequestDto. Salida: SubscriptionPaymentResponseDto (201)
- PUT /api/billing/plan. Entrada: ChangePlanRequestDto (204)
- Tabla nueva: SubscriptionPayments (con EnterpriseId, un pago por mes y empresa).

---

### HU-31 · Como usuario del sistema quiero saber cómo contactar a soporte si tengo un problema con la página para que me ayuden rápido.

**Épica:** E8 Catálogo de talleres y soporte · **Estimación:** S (1)

- **Dado** que soy personal del taller, **cuando** abro «Soporte» en el menú, **entonces** veo el WhatsApp, el correo, el horario de atención y las respuestas a los problemas frecuentes.
- **Dado** que soy comprador, **cuando** abro «Ayuda», **entonces** veo cómo funciona mi cuenta, de dónde salen los códigos, las preguntas frecuentes y el contacto de soporte.
- **Dado** que pulso el botón de WhatsApp, **cuando** se abre la conversación, **entonces** ya trae un mensaje inicial con mi nombre.

**Contrato**
- Sin endpoint: frontend (`shared/utils/support.ts` y `SupportCard`).
