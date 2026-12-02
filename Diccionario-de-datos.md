# Diccionario de datos

CiudadActiva guarda sus datos en Cloud Firestore, organizados en colecciones de documentos. No hay claves foráneas reales: un documento se relaciona con otro guardando su `id` en un campo.

Este diccionario recoge las colecciones que usa la app en la Fase 2: `users`, `categories`, `reports` y `report_status_history`. El diseño completo (con el diagrama entidad-relación de todas las colecciones) está en [`docs/modelo-datos.md`](https://github.com/Tucostefav/ciudad-activa/blob/develop/docs/modelo-datos.md).

**Campos nuevos de la Fase 2:** el perfil completo en `users` (con `role`), y en `reports` los campos `owner_uid`, `owner_name`, `status`, `created_at` y `updated_at`, más la colección `report_status_history`.

## `users`

Un documento por usuario. **El id del documento es el `uid` de Firebase Authentication**, por eso no hace falta un campo aparte para enlazar la cuenta con el perfil.

| Campo | Tipo | Obligatorio | Descripción y regla |
|---|---|---|---|
| (id del documento) | string | Sí | `uid` que entrega Firebase Authentication al registrarse. |
| `full_name` | string | Sí | Nombre completo. En el formulario, mínimo 3 caracteres; se guarda sin espacios al inicio ni al final. |
| `email` | string | Sí | Correo con el que se registró. |
| `role` | string | Sí | `citizen`, `officer` o `admin`. Al registrarse desde la app siempre es `citizen`. |
| `created_at` | number | Sí | Fecha de registro en milisegundos (`Date.now()`). |

**Ejemplo:**

```json
{
  "full_name": "Ana Pérez",
  "email": "ana@correo.com",
  "role": "citizen",
  "created_at": 1764720000000
}
```

### Roles

| Valor | En la app | Puede |
|---|---|---|
| `citizen` | Ciudadano | Crear reportes, ver los suyos y seguir su avance. |
| `officer` | Funcionario municipal | Ver los reportes entrantes y cambiar su estado. |
| `admin` | Administrador | Administrar la app; las reglas le permiten cambiar el rol de otros usuarios. |

## `categories`

Catálogo de tipos de incidencia. Se consulta desde la app y se administra desde la consola de Firebase.

| Campo | Tipo | Obligatorio | Descripción y regla |
|---|---|---|---|
| (id del documento) | string | Sí | Identificador que genera Firestore. |
| `name` | string | Sí | Nombre de la categoría (por ejemplo, *Baches* o *Alumbrado público*). |
| `description` | string | No | Texto de ayuda para el ciudadano. |

## `reports`

Un documento por incidencia reportada.

| Campo | Tipo | Obligatorio | Descripción y regla |
|---|---|---|---|
| (id del documento) | string | Sí | Identificador que genera Firestore al crear el reporte. |
| `owner_uid` | string | Sí | `uid` del ciudadano que creó el reporte. Las reglas exigen que sea el de quien escribe y lo usan para decidir quién puede leerlo o cancelarlo. |
| `owner_name` | string | Sí | Copia del nombre del ciudadano. Se guarda aquí para no leer `users` en cada tarjeta de la lista. |
| `category_id` | string | Sí | Id del documento de `categories`. |
| `title` | string | Sí | Resumen corto de la incidencia. El formulario permite hasta 80 caracteres; las reglas exigen que no esté vacío. |
| `description` | string | No | Detalle de la incidencia, hasta 500 caracteres. Si el ciudadano no escribe nada se guarda vacío. |
| `latitude` | number | Sí | Latitud de la incidencia (de -90 a 90). Se llena con el GPS del dispositivo o a mano. |
| `longitude` | number | Sí | Longitud de la incidencia (de -180 a 180). |
| `status` | string | Sí | Estado del reporte (ver la tabla de estados). Siempre nace en `received`. |
| `created_at` | timestamp | Sí | Fecha de creación. La pone el servidor de Firestore (`serverTimestamp()`). |
| `updated_at` | timestamp | Sí | Fecha del último cambio de estado o de la cancelación (`serverTimestamp()`). |

> En `users`, `created_at` es un número en milisegundos; en `reports` y `report_status_history` las fechas son de tipo **timestamp** de Firestore, puestas por el servidor para que no dependan del reloj del teléfono.

**Ejemplo:**

```json
{
  "owner_uid": "yrdfJRv6bFkw1IZu7nGOQVEgP3C7",
  "owner_name": "Ana Pérez",
  "category_id": "baches",
  "title": "Hueco frente a la escuela",
  "description": "Hueco grande en el carril derecho, frente a la entrada de la escuela.",
  "latitude": 8.982379,
  "longitude": -79.519868,
  "status": "in_review",
  "created_at": "2 de diciembre de 2026, 10:50 (timestamp)",
  "updated_at": "2 de diciembre de 2026, 10:51 (timestamp)"
}
```

### Estados de un reporte

| Valor | En la app | Quién lo pone |
|---|---|---|
| `received` | Recibido | La app, al crear el reporte. |
| `in_review` | En revisión | Funcionario municipal. |
| `in_progress` | En atención | Funcionario municipal. |
| `resolved` | Resuelto | Funcionario municipal. |
| `rejected` | Rechazado | Funcionario municipal. |
| `cancelled` | Cancelado | El ciudadano dueño, solo desde `received` o `in_review`. Es el borrado lógico: el reporte no se elimina. |

```mermaid
flowchart LR
  received([Recibido]) --> in_review([En revisión])
  in_review --> in_progress([En atención])
  in_progress --> resolved([Resuelto])
  in_review --> rejected([Rechazado])
  received -. ciudadano .-> cancelled([Cancelado])
  in_review -. ciudadano .-> cancelled
```

## `report_status_history`

Un documento por cada cambio de estado que hace el funcionario. Se escribe en el mismo `writeBatch` que actualiza el reporte.

| Campo | Tipo | Obligatorio | Descripción y regla |
|---|---|---|---|
| (id del documento) | string | Sí | Identificador que genera Firestore. |
| `report_id` | string | Sí | Id del reporte en `reports`. |
| `old_status` | string | Sí | Estado que tenía el reporte antes del cambio. |
| `new_status` | string | Sí | Estado al que pasó. |
| `changed_by_user_id` | string | Sí | `uid` del funcionario. Las reglas exigen que sea el de quien escribe. |
| `changed_by_name` | string | Sí | Copia del nombre del funcionario, para mostrarlo en el detalle. |
| `changed_at` | timestamp | Sí | Momento del cambio (`serverTimestamp()`). |

No se modifica ni se borra. La cancelación que hace el ciudadano no crea registro aquí: queda en el propio reporte (`status` y `updated_at`).

**Ejemplo:**

```json
{
  "report_id": "ZpILIMXXk2aPHCDg6a98",
  "old_status": "received",
  "new_status": "in_review",
  "changed_by_user_id": "fXCyaTjGSednUGpDznMUQx8sIzYm",
  "changed_by_name": "Marta Ríos",
  "changed_at": "2 de diciembre de 2026, 10:51 (timestamp)"
}
```

## Índices compuestos

Las consultas que filtran por un campo y ordenan por otro necesitan un índice compuesto. Están en [`firestore.indexes.json`](https://github.com/Tucostefav/ciudad-activa/blob/develop/firestore.indexes.json) y se publican junto con las reglas.

| Colección | Campos | Consulta que lo usa |
|---|---|---|
| `reports` | `owner_uid` ASC, `created_at` DESC | Mis reportes (`getReportsByOwner`) |
| `report_status_history` | `report_id` ASC, `changed_at` ASC | Historial del detalle (`getStatusHistory`) |

## Sesión guardada en el dispositivo

No es una colección de Firestore, pero forma parte de los datos de la Fase 2. Se guarda con Capacitor Preferences en la clave `ca_session` (tipo `SessionData`):

| Campo | Tipo | Descripción |
|---|---|---|
| `uid` | string | `uid` del usuario. |
| `full_name` | string | Nombre que se muestra en el menú. |
| `email` | string | Correo del usuario. |
| `role` | string | Rol que usan los guards y el menú lateral. |

Se crea al registrarse o iniciar sesión y se borra al cerrar sesión, o al abrir la app si Firebase ya no reconoce al usuario.
