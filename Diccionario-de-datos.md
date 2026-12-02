# Diccionario de datos

CiudadActiva guarda sus datos en Cloud Firestore, organizados en colecciones de documentos. No hay claves foráneas reales: un documento se relaciona con otro guardando su `id` en un campo.

Este diccionario recoge las colecciones que usa la app en la Fase 2. El diseño completo (con el diagrama entidad-relación de todas las colecciones) está en [`docs/modelo-datos.md`](https://github.com/Tucostefav/ciudad-activa/blob/develop/docs/modelo-datos.md).

> Los campos de `reports` y `report_status_history` de esta fase (`owner_name`, `created_at`, `updated_at`, el estado `cancelled` y el historial de cambios) se documentan aquí cuando el CRUD de reportes (pull request #3) quede integrado en `develop`.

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

## Sesión guardada en el dispositivo

No es una colección de Firestore, pero forma parte de los datos de la Fase 2. Se guarda con Capacitor Preferences en la clave `ca_session` (tipo `SessionData`):

| Campo | Tipo | Descripción |
|---|---|---|
| `uid` | string | `uid` del usuario. |
| `full_name` | string | Nombre que se muestra en el menú. |
| `email` | string | Correo del usuario. |
| `role` | string | Rol que usan los guards y el menú lateral. |

Se crea al registrarse o iniciar sesión y se borra al cerrar sesión, o al abrir la app si Firebase ya no reconoce al usuario.
