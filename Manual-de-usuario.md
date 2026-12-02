# Manual de usuario (avance de la Fase 2)

CiudadActiva permite a los ciudadanos reportar incidencias de su ciudad (baches, alumbrado, basura, etc.) y a los funcionarios municipales darles seguimiento hasta resolverlas.

Este avance cubre:

- El acceso a la app: crear una cuenta, iniciar sesión, moverse por el menú y cerrar sesión (secciones 1 a 4).
- Para el **ciudadano**: crear un reporte, ver sus reportes, seguir su avance y cancelarlo (secciones 5 a 8).
- Para el **funcionario municipal**: ver los reportes entrantes y cambiar su estado (secciones 9 y 10).

## 1. Iniciar sesión

Al abrir la app aparece la pantalla **Iniciar sesión**.

1. Escribe tu **correo electrónico**.
2. Escribe tu **contraseña** (mínimo 6 caracteres).
3. Pulsa **Entrar**.

<img src="images/fase-2/01-login.png" alt="Pantalla de inicio de sesión" width="280">

Si el correo o la contraseña no son correctos, la app muestra un aviso en rojo y te deja intentarlo de nuevo:

<img src="images/fase-2/02-login-error.png" alt="Aviso de correo o contraseña incorrectos" width="280">

La sesión queda guardada en el teléfono: si cierras la app y la vuelves a abrir, entras directo sin escribir tus datos otra vez.

## 2. Crear una cuenta

Si todavía no tienes cuenta:

1. En la pantalla de inicio de sesión pulsa **Crear cuenta**.
2. Escribe tu **nombre completo** (mínimo 3 caracteres).
3. Escribe tu **correo electrónico**.
4. Escribe una **contraseña** de al menos 6 caracteres y **repítela**.
5. Pulsa **Registrarme**.

<img src="images/fase-2/03-registro.png" alt="Formulario de registro" width="280">

Si todo está bien, aparece el aviso **"Cuenta creada. ¡Bienvenido a CiudadActiva!"** y entras a la pantalla de Inicio.

<img src="images/fase-2/04-inicio.png" alt="Pantalla de Inicio después de crear la cuenta" width="280">

> Las cuentas que se crean desde la app son de **ciudadano**. Las cuentas de funcionario municipal y de administrador las asigna el equipo que administra la app.

## 3. Pantalla de Inicio y menú

La pantalla de **Inicio** te saluda por tu nombre, muestra tu rol y te da accesos directos según ese rol.

Para ver todas las opciones, toca el ícono **☰** de la esquina superior izquierda. Se abre el menú lateral con tu nombre, tu rol y las opciones que te corresponden:

<img src="images/fase-2/05-menu.png" alt="Menú lateral de un ciudadano" width="280">

| Opción del menú | Ciudadano | Funcionario municipal | Administrador |
|---|:---:|:---:|:---:|
| Inicio | ✔ | ✔ | ✔ |
| Mis reportes | ✔ | | |
| Reportes entrantes | | ✔ | |
| Mapa | ✔ | ✔ | ✔ |
| Administración | | | ✔ |
| Cerrar sesión | ✔ | ✔ | ✔ |

Si intentas abrir una pantalla que no corresponde a tu rol, la app te devuelve a Inicio.

## 4. Cerrar sesión

1. Abre el menú lateral (**☰**).
2. Pulsa **Cerrar sesión**.

La app borra la sesión del teléfono y vuelve a la pantalla de inicio de sesión.

<img src="images/fase-2/06-sesion-cerrada.png" alt="Pantalla de inicio de sesión después de cerrar sesión" width="280">

## 5. Mis reportes (ciudadano)

Abre el menú (**☰**) y elige **Mis reportes**, o pulsa **Ver mis reportes** en Inicio. La pantalla tiene tres pestañas:

| Pestaña | Muestra |
|---|---|
| **Activos** | Reportes en Recibido, En revisión o En atención. |
| **Cerrados** | Reportes Resueltos, Rechazados o Cancelados. |
| **Todos** | Todos tus reportes. |

Si todavía no has creado ninguno, aparece el mensaje *"Todavía no tienes reportes en esta lista."*

<img src="images/fase-2/07-mis-reportes-vacio.png" alt="Mis reportes sin reportes" width="280">

La lista se actualiza sola: si un funcionario cambia el estado de tu reporte, lo ves al momento sin recargar.

## 6. Crear un reporte

1. En **Mis reportes**, pulsa el botón **+** de la esquina inferior derecha.
2. Escribe un **título** corto (hasta 80 caracteres).
3. Elige la **categoría** (por ejemplo, Baches o Alumbrado público).
4. Si quieres, agrega una **descripción** (hasta 500 caracteres).
5. Indica la **ubicación**: pulsa **Usar mi ubicación actual** para que la app la tome del GPS, o escribe la latitud y la longitud a mano.
6. Pulsa **Enviar reporte**.

<img src="images/fase-2/08-nuevo-reporte.png" alt="Formulario de nuevo reporte lleno" width="280">

Si todo está bien, aparece el aviso **"Reporte enviado con éxito"** y vuelves a la lista, donde ya está tu reporte en estado **Recibido**:

<img src="images/fase-2/09-reporte-enviado.png" alt="Aviso de reporte enviado y lista con el reporte nuevo" width="280">
<img src="images/fase-2/10-mis-reportes.png" alt="Lista con dos reportes" width="280">

> Si falta el título, la categoría o la ubicación, la app muestra *"Completa el título, la categoría y la ubicación."* y marca los campos que faltan.

## 7. Ver el detalle y el avance de un reporte

Toca un reporte de la lista para ver su detalle: categoría, título, estado, descripción, quién lo reportó, la fecha y la ubicación. Abajo está el **Historial de estados**.

<img src="images/fase-2/11-detalle-reporte.png" alt="Detalle de un reporte recién creado" width="280">

Cuando el funcionario municipal cambia el estado, el detalle se actualiza solo y el historial muestra el cambio, quién lo hizo y cuándo:

<img src="images/fase-2/19-seguimiento-ciudadano.png" alt="Detalle del reporte con el cambio a En revisión en el historial" width="280">

Los estados por los que pasa un reporte son:

| Estado | Qué significa |
|---|---|
| **Recibido** | El reporte llegó y espera que lo revisen. |
| **En revisión** | Un funcionario lo está evaluando. |
| **En atención** | El municipio está trabajando en la incidencia. |
| **Resuelto** | La incidencia se solucionó. |
| **Rechazado** | El municipio no lo va a atender (por ejemplo, porque no le corresponde). |
| **Cancelado** | Lo cancelaste tú. |

## 8. Cancelar un reporte

Puedes cancelar un reporte tuyo mientras esté en **Recibido** o **En revisión**. Cuando ya está **En atención**, el botón deja de aparecer.

1. Abre el detalle del reporte.
2. Pulsa **Cancelar reporte**.
3. Confirma con **Sí, cancelar** (o pulsa **No** para dejarlo como está).

<img src="images/fase-2/12-cancelar-confirmacion.png" alt="Confirmación para cancelar el reporte" width="280">

Aparece el aviso **"El reporte fue cancelado"** y el estado cambia a **Cancelado**:

<img src="images/fase-2/13-reporte-cancelado.png" alt="Reporte cancelado" width="280">

El reporte no se borra: sigue en tu lista, en la pestaña **Cerrados**.

<img src="images/fase-2/14-reportes-cerrados.png" alt="Pestaña Cerrados con el reporte cancelado" width="280">

## 9. Reportes entrantes (funcionario municipal)

Si tu cuenta es de funcionario municipal, abre el menú (**☰**) y elige **Reportes entrantes**. Ahí ves los reportes de todos los ciudadanos, con el nombre de quien lo reportó, en tres pestañas:

| Pestaña | Muestra |
|---|---|
| **Pendientes** | Reportes en Recibido o En revisión. |
| **En atención** | Reportes en los que ya se está trabajando. |
| **Cerrados** | Reportes Resueltos, Rechazados o Cancelados. |

<img src="images/fase-2/15-reportes-entrantes.png" alt="Lista de reportes entrantes del funcionario" width="280">

## 10. Cambiar el estado de un reporte (funcionario municipal)

1. Toca el reporte en **Reportes entrantes**.
2. En **Cambiar estado** aparecen solo los estados a los que puede pasar el reporte desde el estado actual.

   <img src="images/fase-2/16-detalle-funcionario.png" alt="Detalle del reporte con el botón En revisión" width="280">

3. Pulsa el estado nuevo y confirma con **Sí, cambiar**.

   <img src="images/fase-2/17-cambiar-estado-confirmacion.png" alt="Confirmación para cambiar el estado" width="280">

4. Aparece el aviso **"Estado actualizado a ..."**, el estado del reporte cambia y el historial registra tu nombre y la hora del cambio.

   <img src="images/fase-2/18-estado-actualizado.png" alt="Estado actualizado a En revisión con su historial" width="280">

| Estado actual | Puedes pasarlo a |
|---|---|
| Recibido | En revisión |
| En revisión | En atención o Rechazado |
| En atención | Resuelto |
| Resuelto, Rechazado o Cancelado | — (ya está cerrado) |

## 11. Mensajes que puedes ver

| Mensaje | Qué significa y qué hacer |
|---|---|
| Revisa el correo y la contraseña (mínimo 6 caracteres). | Falta un dato o la contraseña es muy corta. Complétalos. |
| Correo o contraseña incorrectos. | Los datos no coinciden con ninguna cuenta. Revísalos. |
| Ese correo ya está registrado. | Ya existe una cuenta con ese correo. Inicia sesión con él. |
| El correo no es válido. | Revisa que el correo esté bien escrito. |
| La contraseña debe tener al menos 6 caracteres. | Elige una contraseña más larga. |
| Las contraseñas no coinciden. | Escribe la misma contraseña en los dos campos. |
| Demasiados intentos. Espera un momento y vuelve a intentar. | Hubo muchos intentos fallidos seguidos. Espera unos minutos. |
| No hay conexión a internet. | Revisa tu conexión y vuelve a intentar. |
| Tu cuenta no tiene un perfil asignado. Contacta al administrador. | La cuenta existe pero no tiene perfil en la app. Pide ayuda al administrador. |
| Reporte enviado con éxito | El reporte quedó guardado en estado Recibido. |
| Completa el título, la categoría y la ubicación. | Falta un dato obligatorio del reporte. |
| No se pudo guardar el reporte. Intenta de nuevo. | Firestore no aceptó el reporte. Revisa los datos y vuelve a enviarlo. |
| Este dispositivo no permite obtener la ubicación. | El navegador o el teléfono no tiene GPS disponible. Escribe la ubicación a mano. |
| No se pudo obtener la ubicación. Escríbela a mano. | No diste permiso de ubicación o el GPS no respondió. |
| No hay categorías cargadas. Pide al administrador que las cree. | Todavía no hay categorías en la app; no se puede crear el reporte. |
| El reporte fue cancelado | Tu reporte quedó en estado Cancelado. |
| No se pudo cancelar el reporte. | Firestore no aceptó la cancelación (por ejemplo, porque el reporte ya pasó a En atención). |
| Estado actualizado a "..." | (Funcionario) El cambio de estado quedó guardado. |
| No se pudo cambiar el estado. | (Funcionario) El cambio no se guardó. Vuelve a intentar. |
| No se encontró el reporte o no tienes permiso para verlo. | El reporte no existe o no es tuyo. |
