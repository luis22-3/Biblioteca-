# 📘 Historias de Usuario – Biblioteca Virtual de Venta de Libros

---

## [HU-001] Registro y autenticación de usuarios

### 📖 Historia de Usuario  
**Como** nuevo usuario,  
**Quiero** registrarme con mi correo y contraseña,  
**Para** poder acceder al catálogo y realizar compras.

### 🔁 Flujo Esperado  
1. El usuario ingresa sus datos (nombre, correo, contraseña).  
2. El sistema valida que el correo no esté registrado.  
3. Se crea la cuenta y se envía un correo de confirmación.  
4. El usuario puede iniciar sesión con sus credenciales.  

### ✅ Criterios de Aceptación  
- [ ] Endpoint: `POST /v1/auth/register`  
- [ ] Debe retornar un token de sesión y los datos del usuario.  
- [ ] Contraseña encriptada con Argon2 o BCrypt.  
- [ ] Validar formato de correo electrónico.  

### 🧪 Casos de Prueba  
- Registro exitoso → 201 Created  
- Correo repetido → 409 Conflict  
- Contraseña inválida → 400 Bad Request  

### ✅ Definición de Hecho  
- [ ] Usuario guardado correctamente.  
- [ ] Validaciones y token funcional.  
- [ ] Endpoint documentado en OpenAPI.  

---

## [HU-002] Consulta del catálogo de libros

### 📖 Historia de Usuario  
**Como** usuario,  
**Quiero** consultar el catálogo de libros disponibles,  
**Para** elegir los libros que quiero comprar.

### 🔁 Flujo Esperado  
1. El usuario accede al catálogo.  
2. El sistema consulta los libros desde el servicio `/v1/books`.  
3. Se muestran los resultados con filtros (autor, categoría, precio, año).  

### ✅ Criterios de Aceptación  
- [ ] Endpoint: `GET /v1/books`  
- [ ] Permite filtrar y paginar resultados.  
- [ ] Devuelve título, autor, categoría, año y precio.  
- [ ] Incluye manejo de errores (404 si no existen resultados).  

### 🧪 Casos de Prueba  
- Consulta con filtros válidos → 200 OK  
- Sin resultados → mensaje “No hay libros disponibles”  

### ✅ Definición de Hecho  
- [ ] Listado devuelto correctamente.  
- [ ] Paginación y filtros funcionales.  
- [ ] Endpoint probado y documentado.  

---

## [HU-003] Detalle de libro

### 📖 Historia de Usuario  
**Como** usuario,  
**Quiero** ver los detalles completos de un libro,  
**Para** conocer su descripción y decidir si comprarlo.

### 🔁 Flujo Esperado  
1. El usuario selecciona un libro.  
2. El sistema consulta `/v1/books/{id}`.  
3. Se muestran autor, año, descripción, precio, stock y reseñas.

### ✅ Criterios de Aceptación  
- [ ] Endpoint: `GET /v1/books/{id}`  
- [ ] Devuelve información completa del libro.  
- [ ] Retorna 404 si el libro no existe.  

### 🧪 Casos de Prueba  
- ID válido → Detalle mostrado.  
- ID inexistente → Error 404.  

### ✅ Definición de Hecho  
- [ ] Respuesta JSON estructurada.  
- [ ] Endpoint documentado y probado.  

---

## [HU-004] Creación de pedidos y pagos

### 📖 Historia de Usuario  
**Como** usuario autenticado,  
**Quiero** crear un pedido con los libros seleccionados,  
**Para** pagar y recibirlos en mi biblioteca virtual.

### 🔁 Flujo Esperado  
1. El usuario agrega libros al carrito.  
2. El sistema calcula subtotal, impuestos y total.  
3. Se crea el pedido con estado `pending`.  
4. Al confirmar el pago, el pedido cambia a `paid`.  

### ✅ Criterios de Aceptación  
- [ ] Endpoint: `POST /v1/orders`  
- [ ] Valida disponibilidad de stock.  
- [ ] Genera licencia digital por cada libro pagado.  
- [ ] Integra con pasarela de pago (fakepay).  

### 🧪 Casos de Prueba  
- Compra exitosa → 201 Created  
- Sin stock → 409 Conflict  
- Pago fallido → 402 Payment Failed  

### ✅ Definición de Hecho  
- [ ] Pedido registrado y stock actualizado.  
- [ ] Licencias generadas correctamente.  

---

## [HU-005] Consulta de biblioteca personal (licencias)

### 📖 Historia de Usuario  
**Como** usuario autenticado,  
**Quiero** ver los libros que he comprado,  
**Para** acceder a mis licencias digitales.  

### 🔁 Flujo Esperado  
1. El usuario accede a “Mi Biblioteca”.  
2. El sistema consulta `/v1/licenses?userId={id}`.  
3. Se muestran los libros adquiridos con fecha de compra.  

### ✅ Criterios de Aceptación  
- [ ] Endpoint: `GET /v1/licenses`  
- [ ] Retorna títulos, fecha, estado y tipo de licencia.  
- [ ] Permite descargar libros si están disponibles.  

### 🧪 Casos de Prueba  
- Usuario con licencias → 200 OK  
- Usuario sin licencias → lista vacía  

### ✅ Definición de Hecho  
- [ ] Endpoint funcional.  
- [ ] Datos consistentes con las órdenes.  

---

## [HU-006] Transferencia de licencias

### 📖 Historia de Usuario  
**Como** usuario,  
**Quiero** transferir una licencia de libro a otro usuario,  
**Para** compartir legalmente mis libros adquiridos.  

### 🔁 Flujo Esperado  
1. El usuario selecciona un libro transferible.  
2. Crea una solicitud `/v1/transfers`.  
3. El receptor acepta la transferencia.  

### ✅ Criterios de Aceptación  
- [ ] Endpoint: `POST /v1/transfers`  
- [ ] No se puede transferir a sí mismo.  
- [ ] Solo libros activos pueden transferirse.  

### 🧪 Casos de Prueba  
- Transferencia válida → 201 Created  
- Transferencia a sí mismo → 400 Bad Request  

### ✅ Definición de Hecho  
- [ ] Validaciones implementadas.  
- [ ] Eventos generados correctamente.  

---

## [HU-007] Recepción de notificaciones

### 📖 Historia de Usuario  
**Como** usuario,  
**Quiero** recibir notificaciones cuando se complete una compra o transferencia,  
**Para** mantenerme informado sobre mis operaciones.  

### 🔁 Flujo Esperado  
1. El sistema emite evento (`order.paid`, `transfer.accepted`).  
2. El usuario recibe notificación in-app o por correo.  
3. Puede marcarlas como leídas.  

### ✅ Criterios de Aceptación  
- [ ] Endpoint: `GET /v1/notifications`  
- [ ] Endpoint: `POST /v1/notifications/{id}/read`  
- [ ] Soporta tipo in-app y correo.  

### 🧪 Casos de Prueba  
- Notificaciones nuevas → 200 OK  
- Marcar leída → 200 OK  

### ✅ Definición de Hecho  
- [ ] Notificaciones sincronizadas.  
- [ ] Logs generados.  

---

## [HU-008] Administración del catálogo

### 📖 Historia de Usuario  
**Como** administrador,  
**Quiero** agregar, editar y eliminar libros del catálogo,  
**Para** mantener la información actualizada en la plataforma.  

### 🔁 Flujo Esperado  
1. El administrador accede al panel.  
2. Usa los endpoints `/v1/admin/books` para CRUD.  
3. El sistema actualiza la base de datos y responde el cambio.  

### ✅ Criterios de Aceptación  
- [ ] Endpoint: `POST /v1/admin/books`  
- [ ] Endpoint: `PUT /v1/admin/books/{id}`  
- [ ] Endpoint: `DELETE /v1/admin/books/{id}`  
- [ ] Validar ISBN único y campos obligatorios.  

### 🧪 Casos de Prueba  
- Crear libro válido → 201 Created  
- ISBN duplicado → 409 Conflict  
- Eliminar libro inexistente → 404 Not Found  

### ✅ Definición de Hecho  
- [ ] CRUD completo operativo.  
- [ ] Endpoints documentados en Swagger.  

---

## ✅ Conclusión  
Estas historias de usuario representan las funcionalidades principales del sistema **Biblioteca Virtual de Venta de Libros**.  
Cada historia puede implementarse como un servicio web independiente, alineado con las capas definidas en la arquitectura (Auth, Catálogo, Pedidos, Licencias, Transferencias, Notificaciones y Administración).
