# Manual de usuario (avance de la Fase 2)

CiudadActiva permite a los ciudadanos reportar incidencias de su ciudad (baches, alumbrado, basura, etc.) y a los funcionarios municipales darles seguimiento hasta resolverlas.

Este avance cubre el acceso a la app: crear una cuenta, iniciar sesión, moverse por el menú y cerrar sesión.

> Las secciones para **crear, ver y cancelar reportes** se agregan cuando el CRUD de reportes (pull request #3) quede integrado en la app.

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

## 5. Mensajes que puedes ver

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
