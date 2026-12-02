# Catálogo de endpoints de datos

CiudadActiva no tiene una API REST propia. Los "endpoints" de la app son los métodos de `DataService` (y de `AuthService` para la cuenta), que hablan directo con Cloud Firestore mediante AngularFire. Cada operación pasa por las [reglas de seguridad](Reglas-de-seguridad).

Código: [`src/app/services/data.service.ts`](https://github.com/Tucostefav/ciudad-activa/blob/develop/src/app/services/data.service.ts)

## Resumen

| Operación | CRUD | Colección | Quién la usa | Página |
|---|---|---|---|---|
| `createReport(data, user)` | Crear | `reports` | Ciudadano | Nuevo reporte (`ReportsFormPage`) |
| `getReportsByOwner(uid)` | Leer (lista) | `reports` | Ciudadano | Mis reportes (`ReportsPage`) |
| `getReports()` | Leer (lista) | `reports` | Funcionario | Reportes entrantes (`ManagementPage`) |
| `getReport(id)` | Leer (detalle) | `reports` | Dueño, funcionario y administrador | Detalle (`ReportsDetailPage`) |
| `getStatusHistory(reportId)` | Leer (lista) | `report_status_history` | Dueño, funcionario y administrador | Detalle (`ReportsDetailPage`) |
| `getCategories()` | Leer (lista) | `categories` | Todos | Formulario, listas y detalle |
| `changeStatus(report, newStatus, officer)` | Actualizar | `reports` + `report_status_history` | Funcionario | Detalle (`ReportsDetailPage`) |
| `cancelReport(id)` | Borrado lógico | `reports` | Ciudadano dueño | Detalle (`ReportsDetailPage`) |

Todas las lecturas son **en tiempo real**: devuelven un `Observable` que vuelve a emitir cada vez que el dato cambia en Firestore.

## Crear

### `createReport(data: NewReport, user: SessionData): Promise<string>`

Crea un reporte nuevo con `addDoc` y devuelve el id que genera Firestore.

| Campo | Valor | Origen |
|---|---|---|
| `title` | Texto sin espacios al inicio ni al final | Formulario |
| `category_id` | Id de la categoría elegida | Formulario |
| `description` | Texto (puede quedar vacío) | Formulario |
| `latitude`, `longitude` | Números | Formulario o GPS del dispositivo |
| `owner_uid` | `uid` del usuario con sesión | Sesión |
| `owner_name` | Nombre del usuario con sesión | Sesión |
| `status` | `received` | Fijo |
| `created_at`, `updated_at` | `serverTimestamp()` | Servidor de Firestore |

Regla que aplica: `reports` → `create`. Firestore exige que `owner_uid` sea el `uid` de quien escribe y que el estado sea `received`.

## Leer

### `getReportsByOwner(uid: string): Observable<Report[]>`

Reportes del ciudadano, del más reciente al más antiguo.

- Consulta: `where('owner_uid', '==', uid)` + `orderBy('created_at', 'desc')`.
- Usa el índice compuesto `owner_uid` ASC + `created_at` DESC.
- El filtro por `owner_uid` es obligatorio: sin él, la regla de lectura rechaza la consulta.

### `getReports(): Observable<Report[]>`

Todos los reportes, del más reciente al más antiguo (`orderBy('created_at', 'desc')`). Solo la pueden ejecutar el funcionario y el administrador.

### `getReport(id: string): Observable<Report | undefined>`

Un reporte por su id (`docData` sobre `reports/{id}`). Si no existe o la regla lo rechaza, el detalle muestra *"No se encontró el reporte o no tienes permiso para verlo."*

### `getStatusHistory(reportId: string): Observable<StatusHistory[]>`

Cambios de estado de un reporte, del más antiguo al más reciente.

- Consulta: `where('report_id', '==', reportId)` + `orderBy('changed_at', 'asc')`.
- Usa el índice compuesto `report_id` ASC + `changed_at` ASC.

### `getCategories(): Observable<Category[]>`

Categorías ordenadas por nombre (`orderBy('name')`). Se usan para el selector del formulario y para mostrar el nombre de la categoría en las tarjetas y el detalle.

## Actualizar

### `changeStatus(report: Report, newStatus: ReportStatus, officer: SessionData): Promise<void>`

El funcionario cambia el estado. Las dos escrituras van en un mismo `writeBatch`, así que se guardan las dos o ninguna.

| Escritura | Documento | Campos |
|---|---|---|
| `update` | `reports/{report.id}` | `status = newStatus`, `updated_at = serverTimestamp()` |
| `set` | `report_status_history/{id nuevo}` | `report_id`, `old_status`, `new_status`, `changed_by_user_id`, `changed_by_name`, `changed_at = serverTimestamp()` |

Reglas que aplican: `reports` → `update` (rol `officer`, solo cambian `status` y `updated_at`) y `report_status_history` → `create` (rol `officer`, a su propio nombre).

Estados a los que la app deja pasar en cada paso (`NEXT_STATUS` en `src/app/models/enums.ts`):

| Estado actual | Puede pasar a |
|---|---|
| `received` (Recibido) | `in_review` |
| `in_review` (En revisión) | `in_progress` o `rejected` |
| `in_progress` (En atención) | `resolved` |
| `resolved`, `rejected`, `cancelled` | — (estados finales) |

## Borrar (borrado lógico)

### `cancelReport(id: string): Promise<void>`

El ciudadano cancela su reporte. **No se borra el documento**: se actualiza `status = cancelled` y `updated_at = serverTimestamp()`. Así se conserva el reporte y su historial.

Regla que aplica: `reports` → `update`. Solo el dueño, y solo si el reporte está en `received` o `in_review` (`CANCELLABLE_STATUS`).

## Cuenta de usuario (`AuthService`)

| Operación | Servicio | Qué hace |
|---|---|---|
| `register(email, password, fullName)` | Authentication + `users` | Crea la cuenta y el perfil `users/{uid}` con rol `citizen`. |
| `login(email, password)` | Authentication + `users` | Inicia sesión y lee el perfil con el rol. |
| `logout()` | Authentication | Cierra la sesión en Firebase y borra la sesión del dispositivo. |
| `getProfile(uid)` | `users` | Lee el perfil de un usuario. |

## Lectura en tiempo real

Las lecturas usan `collectionData` y `docData` de AngularFire. Las páginas convierten esos `Observable` en *signals* con `toSignal`, que se suscribe al abrir la página y se da de baja sola al cerrarla. Por eso, cuando el funcionario cambia un estado, la lista y el detalle que tiene abiertos el ciudadano se actualizan sin recargar.

## Manejo de errores

| Operación | Si falla, el usuario ve |
|---|---|
| `createReport` | *No se pudo guardar el reporte. Intenta de nuevo.* |
| `changeStatus` | *No se pudo cambiar el estado.* |
| `cancelReport` | *No se pudo cancelar el reporte.* |
| `getReport` | *No se encontró el reporte o no tienes permiso para verlo.* |
