# Reglas de seguridad explicadas

CiudadActiva no tiene un servidor propio: la app lee y escribe directo en Cloud Firestore. Por eso **las reglas de Firestore son la única barrera real de seguridad**. Los guards de la app solo ordenan la navegación; las reglas se evalúan en los servidores de Google en cada lectura y escritura, aunque alguien modifique la app.

Las reglas están en [`firestore.rules`](https://github.com/Tucostefav/ciudad-activa/blob/develop/firestore.rules) y se publican con:

```bash
firebase deploy --only firestore:rules,firestore:indexes --project ciudadactiva-ec5e3
```

## 1. Ideas generales

- **Todo exige sesión.** Ninguna colección se puede leer ni escribir sin un usuario autenticado (`request.auth != null`).
- **El rol lo decide Firestore, no el teléfono.** La función `role()` lee el campo `role` del perfil `users/{uid}` de quien hace la petición. Aunque alguien cambie el rol guardado en su dispositivo, Firestore usa el que está en la base de datos.
- **No se borra nada desde la app.** Los reportes se cancelan (borrado lógico) y el historial no se modifica.
- **Lo que no está declarado, está cerrado.** La última regla niega cualquier colección que no aparezca en el archivo.

## 2. Funciones auxiliares

```
function signedIn() {
  return request.auth != null;
}

// Rol guardado en el perfil del usuario que hace la petición
function role() {
  return get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role;
}

// Solo cambian estos campos cuando se actualiza el estado de un reporte
function onlyStatusChanges() {
  return request.resource.data.diff(resource.data).affectedKeys().hasOnly(['status', 'updated_at']);
}

function validStatus(status) {
  return status in ['received', 'in_review', 'in_progress', 'resolved', 'rejected'];
}
```

| Función | Qué comprueba |
|---|---|
| `signedIn()` | Que la petición venga de un usuario con sesión iniciada. |
| `role()` | Devuelve `citizen`, `officer` o `admin` según el perfil en Firestore. Cada llamada es una lectura del documento `users/{uid}`. |
| `onlyStatusChanges()` | Compara el documento antes (`resource`) y después (`request.resource`) del cambio: solo pueden cambiar `status` y `updated_at`. Así nadie edita el título, la ubicación o el dueño de un reporte. |
| `validStatus()` | Que el estado nuevo sea uno de los del flujo del funcionario. `cancelled` no está en la lista: solo lo pone el ciudadano dueño. |

## 3. `users` — perfiles

```
match /users/{uid} {
  allow read: if signedIn();

  // Al registrarse solo puede crear su propio perfil y siempre como ciudadano
  allow create: if signedIn()
                && request.auth.uid == uid
                && request.resource.data.role == 'citizen';

  // Puede editar sus datos pero no cambiarse el rol;
  // el administrador sí puede cambiar el rol de otros usuarios
  allow update: if signedIn() && (
                  (request.auth.uid == uid
                    && request.resource.data.role == resource.data.role)
                  || role() == 'admin'
                );

  allow delete: if false;
}
```

| Operación | Quién | Condición |
|---|---|---|
| Leer | Cualquier usuario con sesión | — |
| Crear | El propio usuario | El id del documento es su `uid` y el rol es `citizen`. Nadie se registra como funcionario o administrador. |
| Actualizar | El propio usuario | Puede cambiar sus datos, pero el `role` debe quedar igual. |
| Actualizar | Administrador | Puede cambiar cualquier perfil, incluido el rol. |
| Borrar | Nadie | — |

## 4. `categories` — catálogo de incidencias

```
match /categories/{categoryId} {
  allow read: if signedIn();
  allow write: if false;
}
```

Cualquier usuario con sesión las lee (para el formulario y las listas). Nadie las escribe desde la app: se administran desde la consola de Firebase.

## 5. `reports` — reportes

```
match /reports/{reportId} {
  // El ciudadano ve sus reportes; el funcionario y el admin ven todos
  allow read: if signedIn()
              && (resource.data.owner_uid == request.auth.uid
                  || role() in ['officer', 'admin']);

  // Crear: solo a su nombre, en el estado inicial y con los datos mínimos
  allow create: if signedIn()
                && request.resource.data.owner_uid == request.auth.uid
                && request.resource.data.status == 'received'
                && request.resource.data.title is string
                && request.resource.data.title.size() > 0
                && request.resource.data.category_id is string
                && request.resource.data.latitude is number
                && request.resource.data.longitude is number;

  // Actualizar: el funcionario cambia el estado; el dueño solo puede cancelar
  // mientras el reporte no esté en atención (borrado lógico)
  allow update: if signedIn() && onlyStatusChanges() && (
                  (role() == 'officer' && validStatus(request.resource.data.status))
                  || (resource.data.owner_uid == request.auth.uid
                      && request.resource.data.status == 'cancelled'
                      && resource.data.status in ['received', 'in_review'])
                );

  // No se borran reportes: se cancelan
  allow delete: if false;
}
```

| Operación | Quién | Condición |
|---|---|---|
| Leer | Ciudadano | Solo los reportes cuyo `owner_uid` es su `uid`. |
| Leer | Funcionario y administrador | Todos los reportes. |
| Crear | Cualquier usuario con sesión | El `owner_uid` es el suyo, el estado es `received`, hay título no vacío, `category_id` es texto y la latitud y la longitud son números. |
| Actualizar | Funcionario | Solo `status` y `updated_at`, y el estado nuevo es `received`, `in_review`, `in_progress`, `resolved` o `rejected`. |
| Actualizar | Ciudadano dueño | Solo puede pasar su reporte a `cancelled`, y únicamente si está en `received` o `in_review`. |
| Borrar | Nadie | Se usa borrado lógico (`cancelled`). |

**Las reglas no son filtros.** Si un ciudadano pide toda la colección `reports`, Firestore rechaza la consulta completa porque podría devolver reportes ajenos. Por eso la app consulta con `where('owner_uid', '==', uid)`: con ese filtro Firestore puede comprobar que todos los resultados son del usuario.

**Lo que validan las reglas y lo que valida la app:**

- El **orden del flujo** (Recibido → En revisión → En atención → Resuelto, o Rechazado) lo controla la app: el detalle solo muestra al funcionario los botones de los estados siguientes (`NEXT_STATUS`). Las reglas aceptan cualquier estado válido del funcionario.
- Los **límites de longitud** (título de 80 caracteres y descripción de 500) y los **rangos de coordenadas** (-90 a 90 y -180 a 180) los valida el formulario. Las reglas comprueban el tipo de cada campo y que el título no esté vacío.
- El administrador puede leer todos los reportes, pero **no cambia su estado**: esa tarea es solo del funcionario.

## 6. `report_status_history` — historial de estados

```
match /report_status_history/{historyId} {
  allow read: if signedIn()
              && (role() in ['officer', 'admin']
                  || get(/databases/$(database)/documents/reports/$(resource.data.report_id)).data.owner_uid == request.auth.uid);
  allow create: if signedIn()
                && role() == 'officer'
                && request.resource.data.changed_by_user_id == request.auth.uid;
  allow update, delete: if false;
}
```

| Operación | Quién | Condición |
|---|---|---|
| Leer | Funcionario y administrador | Todo el historial. |
| Leer | Ciudadano | Solo el historial de sus reportes: la regla lee el reporte (`get`) y compara su `owner_uid`. |
| Crear | Funcionario | A su propio nombre (`changed_by_user_id` es su `uid`). |
| Modificar o borrar | Nadie | El historial es un registro de auditoría. |

El cambio de estado y su registro en el historial se guardan en un mismo `writeBatch`: Firestore evalúa las dos escrituras y, si una no cumple su regla, no se guarda ninguna.

Cuando el ciudadano cancela su reporte no se escribe en el historial, porque solo el funcionario puede crear registros ahí. La cancelación queda en el propio reporte (`status = cancelled` y `updated_at`).

## 7. Cualquier otra colección

```
match /{document=**} {
  allow read, write: if false;
}
```

Si la app (o alguien desde fuera) intenta usar una colección que no está declarada, por ejemplo `comments`, Firestore la rechaza.

## 8. Cómo se probaron

Las reglas se probaron en el **emulador local de Firebase** (Firebase Local Emulator Suite), que funciona como simulador de reglas: usa el mismo motor que Firestore en la nube y muestra qué regla decidió cada petición. Se eligió el emulador porque `role()` lee el perfil real del usuario: ahí se pueden crear cuentas de prueba con cada rol (ciudadana, otro ciudadano, funcionaria y administrador) sin tocar los datos reales del proyecto.

Pasos:

1. Levantar los emuladores: `firebase emulators:start --only auth,firestore --project ciudadactiva-ec5e3`.
2. Crear las cuentas de prueba y darles su rol en `users/{uid}`.
3. Hacer cada operación con el SDK de Firebase, con la sesión del usuario que corresponde, y anotar si Firestore la permite o la rechaza.
4. Revisar en la pestaña **Firestore → Requests** del emulador qué regla decidió cada petición.

### Resultados

Se probaron 36 casos y **todos dieron el resultado esperado**.

| # | Usuario | Operación | Esperado | Obtenido |
|---|---|---|---|---|
| 1 | Ciudadana | Crear su propio perfil con rol `admin` | Rechazado | Rechazado |
| 2 | Ciudadana | Crear su propio perfil con rol `citizen` | Permitido | Permitido |
| 3 | Ciudadana | Cambiar su nombre | Permitido | Permitido |
| 4 | Ciudadana | Cambiarse el rol a `admin` | Rechazado | Rechazado |
| 5 | Ciudadana | Crear el perfil de otro usuario | Rechazado | Rechazado |
| 6 | Administrador | Cambiar el rol de otro usuario | Permitido | Permitido |
| 7 | Ciudadana | Borrar su perfil | Rechazado | Rechazado |
| 8 | Administrador | Crear una categoría desde la app | Rechazado | Rechazado |
| 9 | Ciudadana | Leer las categorías | Permitido | Permitido |
| 10 | Ciudadana | Crear un reporte propio en `received` | Permitido | Permitido |
| 11 | Ciudadana | Crear un reporte ya `resolved` | Rechazado | Rechazado |
| 12 | Ciudadana | Crear un reporte con el `owner_uid` de otro usuario | Rechazado | Rechazado |
| 13 | Ciudadana | Crear un reporte sin título | Rechazado | Rechazado |
| 14 | Ciudadana | Crear un reporte con coordenadas que no son números | Rechazado | Rechazado |
| 15 | Ciudadana | Listar sus reportes (`where owner_uid`) | Permitido | Permitido |
| 16 | Ciudadana | Listar todos los reportes (sin filtro) | Rechazado | Rechazado |
| 17 | Otro ciudadano | Leer el reporte de la ciudadana | Rechazado | Rechazado |
| 18 | Funcionaria | Listar todos los reportes | Permitido | Permitido |
| 19 | Administrador | Leer un reporte | Permitido | Permitido |
| 20 | Ciudadana | Pasar su reporte a `in_progress` | Rechazado | Rechazado |
| 21 | Otro ciudadano | Cancelar el reporte de la ciudadana | Rechazado | Rechazado |
| 22 | Funcionaria | Cambiar el estado y escribir el historial (batch) | Permitido | Permitido |
| 23 | Funcionaria | Cambiar el título del reporte | Rechazado | Rechazado |
| 24 | Funcionaria | Poner un estado que no existe | Rechazado | Rechazado |
| 25 | Administrador | Cambiar el estado de un reporte | Rechazado | Rechazado |
| 26 | Ciudadana | Escribir en el historial | Rechazado | Rechazado |
| 27 | Funcionaria | Escribir el historial a nombre de otro usuario | Rechazado | Rechazado |
| 28 | Ciudadana | Leer el historial de su reporte | Permitido | Permitido |
| 29 | Otro ciudadano | Leer el historial del reporte de la ciudadana | Rechazado | Rechazado |
| 30 | Ciudadana | Cancelar su reporte en `in_review` | Permitido | Permitido |
| 31 | Ciudadana | Crear un segundo reporte | Permitido | Permitido |
| 32 | Ciudadana | Cancelar su reporte cuando ya está `in_progress` | Rechazado | Rechazado |
| 33 | Funcionaria | Poner un reporte en `cancelled` | Rechazado | Rechazado |
| 34 | Ciudadana | Borrar su reporte (borrado físico) | Rechazado | Rechazado |
| 35 | Funcionaria | Borrar un reporte (borrado físico) | Rechazado | Rechazado |
| 36 | Ciudadana | Escribir en una colección no declarada (`comments`) | Rechazado | Rechazado |

### Evidencia en el emulador

En la vista **Requests** del emulador, cada petición muestra a la izquierda el archivo de reglas con una marca en la regla que decidió: **círculo verde** si la permitió y **círculo rojo** si la rechazó. A la derecha aparecen los datos de la petición (`request.auth`, `request.resource`, etc.). En una escritura Firestore evalúa todas las reglas que coinciden con la ruta; basta con que una la permita.

**Ciudadana crea un reporte con el `owner_uid` de otro usuario → rechazado.** La regla `create` (línea 56) no se cumple porque `request.resource.data.owner_uid` (`1wwytbPo…`, el de Luis) no es igual a `request.auth.uid` (`zrTo9lCC…`, el de Ana).

<img src="images/fase-2/reglas/reglas-01-crear-a-nombre-de-otro.png" alt="Simulador: creación de un reporte a nombre de otro usuario rechazada" width="900">

Quién hizo esa petición: la sesión de Ana, con `uid` `zrTo9lCC…`:

<img src="images/fase-2/reglas/reglas-01b-quien-hace-la-peticion.png" alt="Simulador: datos de autenticación de la petición rechazada" width="900">

**Ciudadana crea su propio reporte → permitido** (línea 56 en verde):

<img src="images/fase-2/reglas/reglas-02-crear-propio.png" alt="Simulador: creación de un reporte propio permitida" width="900">

**Otro ciudadano intenta leer el reporte de Ana → rechazado** (regla `read`, línea 51: no es el dueño ni tiene rol de funcionario o administrador):

<img src="images/fase-2/reglas/reglas-03-leer-reporte-ajeno.png" alt="Simulador: lectura de un reporte ajeno rechazada" width="900">

**Ciudadana intenta pasar su reporte a `in_progress` → rechazado** (regla `update`, línea 67: no es funcionaria y el estado nuevo no es `cancelled`):

<img src="images/fase-2/reglas/reglas-04-ciudadana-cambia-estado.png" alt="Simulador: la ciudadana no puede cambiar el estado" width="900">

**Funcionaria cambia el estado a `in_review` → permitido.** En el mismo batch se permiten la actualización del reporte (línea 67) y la creación del historial (línea 83):

<img src="images/fase-2/reglas/reglas-05-funcionaria-cambia-estado.png" alt="Simulador: la funcionaria cambia el estado del reporte" width="900">

<img src="images/fase-2/reglas/reglas-06-historial.png" alt="Simulador: la funcionaria escribe el historial a su nombre" width="900">

**Ciudadana cancela su reporte en `in_review` → permitido** (borrado lógico):

<img src="images/fase-2/reglas/reglas-07-cancelar.png" alt="Simulador: la ciudadana cancela su reporte" width="900">
