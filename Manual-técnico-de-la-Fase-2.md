# Manual técnico — Fase 2

Este documento describe cómo quedó construida la Fase 2 de CiudadActiva: la autenticación con Firebase, el perfil con rol en Cloud Firestore, la protección de las rutas por rol y el CRUD de reportes en tiempo real.

> **Estado de la fase.** Todo lo que se describe aquí está integrado en la rama `develop`: autenticación, perfil y guards por rol, CRUD de reportes y reglas de Firestore por dueño y por rol (publicadas en el proyecto `ciudadactiva-ec5e3`).

## 1. Arquitectura

CiudadActiva es una app móvil híbrida (Ionic + Angular, empaquetada con Capacitor) que se conecta **directamente** a Firebase con AngularFire. No hay un servidor propio: la identidad la maneja Firebase Authentication, los datos viven en Cloud Firestore y la seguridad la imponen las reglas de Firestore, que se evalúan del lado de Google.

```mermaid
flowchart LR
    subgraph Dispositivo
        APP["App CiudadActiva<br/>Ionic + Angular"]
        PREF[("Capacitor Preferences<br/>sesión local")]
    end

    subgraph Firebase
        AUTH["Authentication<br/>correo y contraseña"]
        FS[("Cloud Firestore<br/>+ firestore.rules")]
        HOST["Hosting"]
    end

    subgraph GitHub
        REPO["Repositorio"]
        GHA["GitHub Actions<br/>deploy.yml"]
    end

    APP -->|AngularFire: registro e inicio de sesión| AUTH
    APP -->|AngularFire: perfil y datos| FS
    APP --> PREF
    REPO -->|push a main| GHA
    GHA -->|web| HOST
```

### Capas de la app

| Capa | Carpeta | Responsabilidad |
|---|---|---|
| Páginas y componentes | `src/app/pages`, `src/app/components` | Muestran datos y reciben lo que hace el usuario. No llaman a Firebase directamente. |
| Servicios | `src/app/services` | Única frontera con Firebase y con el almacenamiento del dispositivo. |
| Modelos | `src/app/models` | Interfaces y tipos (`User`, `SessionData`, `UserRole`, `Report`, `ReportStatus`, `StatusHistory`, `Category`) y las constantes de estados (`enums.ts`). |
| Guards | `src/app/guards` | Deciden si una ruta se puede abrir según la sesión y el rol. |
| Reglas | `firestore.rules` | Autoridad final sobre quién lee o escribe cada documento. |

### Servicios de la Fase 2

| Servicio | Qué hace |
|---|---|
| `AuthService` | Registro, inicio y cierre de sesión con Firebase Authentication. Lee el perfil del usuario en `users/{uid}`. Al abrir la app, `init()` restaura la sesión guardada y la cruza con Firebase. |
| `SessionService` | Mantiene en memoria (con un *signal* de Angular) el perfil del usuario con su rol. Lo usan los guards y el menú lateral. |
| `StorageService` | Guarda y lee la sesión en el dispositivo con Capacitor Preferences (clave `ca_session`). |
| `auth-errors.ts` | Traduce los códigos de error de Firebase a mensajes en español para los toasts. |
| `DataService` | CRUD de reportes y lecturas en tiempo real de `reports`, `categories` y `report_status_history`. Detalle en el [catálogo de endpoints de datos](Catálogo-de-endpoints-de-datos). |

## 2. Flujo de autenticación

### Registro

1. El usuario llena nombre completo, correo, contraseña y confirmación en `RegisterPage`.
2. El formulario valida: nombre de al menos 3 caracteres, correo válido, contraseña de al menos 6 caracteres y que las dos contraseñas coincidan.
3. `AuthService.register()` crea la cuenta con `createUserWithEmailAndPassword()`.
4. Con el `uid` que devuelve Firebase, crea el documento `users/{uid}` con `full_name`, `email`, `role: 'citizen'` y `created_at`.
5. Guarda la sesión en el dispositivo y lleva al usuario a Inicio.

**Desde la app solo se registran ciudadanos.** Los roles de funcionario municipal y administrador se asignan desde la consola de Firebase o los cambia un administrador. Las reglas de Firestore rechazan cualquier perfil nuevo que no sea `citizen`, aunque alguien modifique la app.

### Inicio de sesión

1. `LoginPage` valida el correo y que la contraseña tenga al menos 6 caracteres.
2. `AuthService.login()` llama a `signInWithEmailAndPassword()`.
3. Lee el perfil en `users/{uid}` para conocer el rol.
4. Si el usuario no tiene perfil, se cierra su sesión en Firebase y se muestra *"Tu cuenta no tiene un perfil asignado. Contacta al administrador."*
5. Si todo está bien, guarda `uid`, `full_name`, `email` y `role` en el dispositivo y lleva a Inicio.

### Al abrir la app

Antes de mostrar la primera pantalla (`provideAppInitializer`), `AuthService.init()`:

1. Recupera la sesión guardada en Capacitor Preferences.
2. Consulta a Firebase si el usuario sigue autenticado.
3. Si Firebase ya no lo reconoce (sesión cerrada o token vencido), borra la sesión local para que los guards lo manden al login.

### Cierre de sesión

Desde el menú lateral, **Cerrar sesión** llama a `AuthService.logout()`: cierra la sesión en Firebase, borra la sesión del dispositivo y vuelve al login.

### Mensajes de error

| Código de Firebase | Mensaje al usuario |
|---|---|
| `auth/email-already-in-use` | Ese correo ya está registrado. |
| `auth/invalid-email` | El correo no es válido. |
| `auth/weak-password` | La contraseña debe tener al menos 6 caracteres. |
| `auth/invalid-credential`, `auth/wrong-password`, `auth/user-not-found` | Correo o contraseña incorrectos. |
| `auth/user-disabled` | Esta cuenta está deshabilitada. |
| `auth/too-many-requests` | Demasiados intentos. Espera un momento y vuelve a intentar. |
| `auth/network-request-failed` | No hay conexión a internet. |
| `app/profile-not-found` | Tu cuenta no tiene un perfil asignado. Contacta al administrador. |
| Cualquier otro | Ocurrió un error inesperado. Intenta de nuevo. |

Los tres códigos de credenciales muestran el mismo mensaje a propósito: así no se revela si un correo está registrado.

## 3. Rutas y guards por rol

| Ruta | Página | Guard | Quién entra |
|---|---|---|---|
| `/login` | `LoginPage` | — | Público |
| `/register` | `RegisterPage` | — | Público |
| `/home` | `HomePage` | `authGuard` | Cualquier usuario con sesión |
| `/map` | `MapPage` | `authGuard` | Cualquier usuario con sesión |
| `/reports` | `ReportsPage` | `roleGuard` | `citizen` |
| `/reports/new` | `ReportsFormPage` | `roleGuard` | `citizen` |
| `/reports/:id` | `ReportsDetailPage` | `authGuard` | Cualquier usuario con sesión; Firestore solo entrega el reporte al dueño, al funcionario y al administrador |
| `/management` | `ManagementPage` | `roleGuard` | `officer` |
| `/admin` | `AdminPage` | `roleGuard` | `admin` |

- `authGuard`: si no hay sesión, redirige a `/login`.
- `roleGuard`: si no hay sesión, redirige a `/login`; si el rol no está en `data.roles` de la ruta, redirige a `/home`.
- El rol que usan los guards es el **real**: viene del perfil en Firestore que se leyó al iniciar sesión, ya no de un valor simulado como en la Fase 1.
- El menú lateral muestra solo las opciones del rol de la sesión.

Los guards solo ordenan la navegación. **La seguridad real está en las reglas de Firestore**: aunque alguien abra una ruta manipulando la app, Firestore vuelve a comprobar el rol en cada lectura y escritura.

## 4. Estructura del CRUD de reportes

### Piezas

| Pieza | Archivo | Papel en el CRUD |
|---|---|---|
| `ReportsPage` | `pages/reports` | **Leer (lista)** del ciudadano: sus reportes en tiempo real, con pestañas Activos, Cerrados y Todos. Botón **+** para crear. |
| `ReportsFormPage` | `pages/reports-form` | **Crear**: formulario reactivo (título, categoría, descripción, latitud y longitud) con botón para tomar la ubicación del GPS. |
| `ReportsDetailPage` | `pages/reports-detail` | **Leer (detalle)** por id, historial de estados, **actualizar** estado (funcionario) y **cancelar** (ciudadano dueño). |
| `ManagementPage` | `pages/management` | **Leer (lista)** del funcionario: todos los reportes, con pestañas Pendientes, En atención y Cerrados. |
| `ReportCardComponent` | `components/report-card` | Tarjeta de un reporte: categoría, título, estado con color y fecha (y el nombre del ciudadano en la vista del funcionario). |
| `EmptyStateComponent` | `components/empty-state` | Mensaje cuando una lista está vacía o el reporte no se encuentra. |
| `DataService` | `services/data.service.ts` | Única puerta a Firestore para los reportes. |
| `enums.ts` | `models/enums.ts` | Etiquetas y colores de cada estado, `NEXT_STATUS` (a qué estado puede pasar el funcionario) y `CANCELLABLE_STATUS` (cuándo puede cancelar el ciudadano). |

### Las cuatro operaciones

| Operación | Método | Firestore | Quién |
|---|---|---|---|
| Create | `createReport()` | `addDoc` en `reports`, siempre con `status = received` y `owner_uid` de la sesión | Ciudadano |
| Read | `getReportsByOwner()`, `getReports()`, `getReport()`, `getStatusHistory()` | `collectionData` / `docData` (tiempo real) | Según el rol |
| Update | `changeStatus()` | `writeBatch`: actualiza el reporte y crea el registro del historial | Funcionario |
| Delete | `cancelReport()` | Borrado lógico: `updateDoc` con `status = cancelled` | Ciudadano dueño |

### Tiempo real

Las páginas no piden los datos una sola vez: se suscriben. `DataService` devuelve `Observable` de AngularFire y cada página los convierte en *signals* con `toSignal`, que se dan de baja solos al cerrar la página. Cuando algo cambia en Firestore, la lista o el detalle se vuelven a pintar sin recargar. Así el ciudadano ve el cambio de estado que hace el funcionario en el mismo momento.

### Confirmaciones y mensajes

- Cambiar el estado y cancelar piden confirmación con `ion-alert` antes de escribir.
- El resultado de cada operación se informa con un toast en español (verde si salió bien, rojo si falló, amarillo si falta un dato).
- Mientras se guarda, los botones se deshabilitan y el de enviar muestra un spinner, para evitar envíos dobles.

### Seguridad del CRUD

La app solo muestra los botones que corresponden (por ejemplo, **Cancelar reporte** solo al dueño y solo en Recibido o En revisión), pero quien decide es Firestore: las [reglas de seguridad](Reglas-de-seguridad) comprueban el dueño y el rol en cada lectura y escritura, y se probaron caso por caso.

## 5. Configuración de Firebase

- La configuración web de Firebase **no se sube al repositorio**. `scripts/set-env.mjs` genera `src/environments/environment.ts` y `environment.prod.ts`:
  - En local, a partir de un archivo `.env` (plantilla en `.env.example`) con `npm run env`.
  - En el pipeline, a partir de los secretos de GitHub.
- Con `FIREBASE_USE_EMULATORS=true` la app se conecta a los emuladores locales de Authentication (puerto 9099) y Firestore (puerto 8080). Así se prueba sin tocar los datos reales. La versión de producción nunca usa emuladores.

## 6. Decisiones y su justificación

| Decisión | Por qué |
|---|---|
| Sin backend propio | El alcance se resuelve con los servicios gestionados de Firebase y las reglas de seguridad, con menos complejidad y costo. Es lo que pide el curso. |
| Perfil en `users/{uid}` con el `uid` como id del documento | No hace falta un campo extra para enlazar la cuenta de Authentication con el perfil, y las reglas pueden comparar `request.auth.uid` directamente. |
| Registro siempre como `citizen` | Evita que alguien se dé permisos de funcionario o administrador al crear su cuenta. Lo imponen las reglas, no solo la app. |
| Sesión guardada con Capacitor Preferences | El rol se lee una vez al iniciar sesión y no en cada pantalla; además, la sesión persiste al cerrar y reabrir la app. |
| Contrastar la sesión local con Firebase al abrir la app | Si la cuenta se cerró en otro lado, la app no deja al usuario dentro con una sesión vieja. |
| Mismo mensaje para todos los errores de credenciales | No revela qué correos están registrados. |
| Borrado lógico (`cancelled`) en lugar de borrar reportes | Se conserva el reporte y su historial para consulta y estadísticas. Las reglas prohíben el borrado físico. |
| Cambio de estado e historial en un `writeBatch` | Las dos escrituras se guardan juntas o ninguna; no puede quedar un estado nuevo sin su registro en el historial. |
| `owner_name` y `changed_by_name` copiados en el documento | Las listas y el historial muestran el nombre sin leer `users` por cada fila (menos lecturas y reglas más simples). |
| Fechas de reportes con `serverTimestamp()` | La fecha la pone el servidor de Firestore y no depende del reloj del teléfono. |
| Consultas con índice compuesto | Firestore exige un índice cuando se filtra por un campo y se ordena por otro (`owner_uid` + `created_at`, `report_id` + `changed_at`). |
| Angular 21.2 | AngularFire 21 (versión estable) todavía no soporta Angular 22. |
| Plan Spark (gratuito) de Firebase | El proyecto no necesita facturación. Como Firebase Storage no está disponible en ese plan, las fotos de la Fase 3 se guardarán comprimidas en Firestore. |
