Historias de Usuario — Biblioteca Virtual

## Historia de Usuario 1: Registro de usuarios
**ID:** HU-01  
**Título:** Registro de nuevos usuarios  
**Como** usuario nuevo,  
**quiero** poder registrarme en la biblioteca virtual,  
**para** acceder al catálogo de libros y realizar compras.

**Criterios de Aceptación:**  
- El usuario debe poder registrarse ingresando nombre, correo electrónico y contraseña.  
- El sistema debe validar que el correo no esté previamente registrado.  
- Al completar el registro, el sistema debe enviar un correo de confirmación.  

**Prioridad:** Alta  
**Estimación:** 5 puntos

---

## Historia de Usuario 2: Inicio de sesión
**ID:** HU-02  
**Título:** Inicio de sesión en la plataforma  
**Como** usuario registrado,  
**quiero** iniciar sesión con mi correo y contraseña,  
**para** acceder a mi cuenta y realizar compras.

**Criterios de Aceptación:**  
- Debe validar credenciales correctamente.  
- Si los datos son incorrectos, debe mostrar un mensaje de error.  
- La sesión debe mantenerse activa mientras el usuario navegue.  

**Prioridad:** Alta  
**Estimación:** 3 puntos

---

## Historia de Usuario 3: Consulta del catálogo de libros
**ID:** HU-03  
**Título:** Visualización del catálogo  
**Como** usuario autenticado,  
**quiero** visualizar el catálogo de libros disponibles,  
**para** poder elegir los libros que deseo comprar.

**Criterios de Aceptación:**  
- El catálogo debe mostrar título, autor, precio y portada del libro.  
- Debe permitir filtrar por categoría o autor.  
- Los datos deben ser obtenidos desde un servicio web.  

**Prioridad:** Alta  
**Estimación:** 8 puntos

---

## Historia de Usuario 4: Detalle de un libro
**ID:** HU-04  
**Título:** Ver información detallada del libro  
**Como** usuario,  
**quiero** consultar la información completa de un libro,  
**para** decidir si lo compro.

**Criterios de Aceptación:**  
- Debe mostrar sinopsis, reseñas, disponibilidad y precio.  
- El usuario debe poder regresar fácilmente al catálogo.  
- Los datos deben cargarse mediante el servicio web correspondiente.  

**Prioridad:** Media  
**Estimación:** 5 puntos

---

## Historia de Usuario 5: Agregar libros al carrito de compras
**ID:** HU-05  
**Título:** Añadir libros al carrito  
**Como** usuario autenticado,  
**quiero** agregar libros a mi carrito de compras,  
**para** realizar la compra posteriormente.

**Criterios de Aceptación:**  
- Se debe poder agregar uno o varios libros.  
- El carrito debe mostrar cantidad, título y precio total.  
- Los datos deben persistir mientras dure la sesión.  

**Prioridad:** Alta  
**Estimación:** 8 puntos

---

## Historia de Usuario 6: Proceso de compra
**ID:** HU-06  
**Título:** Realizar compra de libros  
**Como** usuario,  
**quiero** realizar la compra de los libros del carrito,  
**para** obtenerlos en formato digital o físico.

**Criterios de Aceptación:**  
- Debe permitir seleccionar método de pago.  
- El sistema debe confirmar la transacción.  
- El usuario debe recibir un comprobante por correo.  

**Prioridad:** Alta  
**Estimación:** 13 puntos

---

## Historia de Usuario 7: Historial de compras
**ID:** HU-07  
**Título:** Consultar historial de compras  
**Como** usuario autenticado,  
**quiero** visualizar mi historial de compras,  
**para** revisar los libros adquiridos previamente.

**Criterios de Aceptación:**  
- Debe mostrar fecha, títulos y montos de cada compra.  
- Debe permitir volver a descargar libros digitales comprados.  
- Los datos se obtienen de un servicio web seguro.  

**Prioridad:** Media  
**Estimación:** 5 puntos

---

## Historia de Usuario 8: Valoración de libros
**ID:** HU-08  
**Título:** Calificar libros comprados  
**Como** usuario autenticado,  
**quiero** poder dejar una valoración y comentario sobre los libros que he comprado,  
**para** ayudar a otros usuarios a tomar mejores decisiones.

**Criterios de Aceptación:**  
- Solo los usuarios que hayan comprado el libro pueden valorarlo.  
- Se debe permitir dejar una calificación de 1 a 5 estrellas.  
- Las valoraciones deben mostrarse en el detalle del libro.  

**Prioridad:** Media  
**Estimación:** 5 puntos
