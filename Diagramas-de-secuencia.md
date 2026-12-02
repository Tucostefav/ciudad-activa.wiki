# Diagramas de secuencia

Muestran el recorrido real de los datos entre la página, el servicio y Firebase. No hay un servidor propio en medio: las [reglas de Firestore](Reglas-de-seguridad) validan cada lectura y escritura.

## Crear un reporte

El ciudadano llena el formulario y la app guarda el reporte con `addDoc`. No hace falta recargar la lista: `ReportsPage` está suscrita a la consulta de Firestore y recibe el reporte nuevo en cuanto se guarda.

```mermaid
sequenceDiagram
  actor U as Ciudadano
  participant P as ReportsFormPage
  participant S as DataService
  participant FS as Cloud Firestore
  participant L as ReportsPage (suscrita)

  Note over L,FS: La lista ya escucha la consulta<br/>where owner_uid == uid, orderBy created_at desc
  U->>P: Título, categoría, descripción y ubicación
  opt Usar mi ubicación actual
    P->>P: navigator.geolocation llena latitud y longitud
  end
  U->>P: Enviar reporte
  P->>P: Valida el formulario reactivo
  alt Formulario inválido
    P->>U: Toast "Completa el título, la categoría y la ubicación."
  else Formulario válido
    P->>S: createReport(data, sesión)
    S->>FS: addDoc(reports, owner_uid, owner_name, status = received, created_at)
    FS->>FS: Reglas: ¿owner_uid es el de quien escribe y el estado es received?
    alt Reglas rechazan o no hay conexión
      FS-->>S: error
      S-->>P: error
      P->>U: Toast "No se pudo guardar el reporte. Intenta de nuevo."
    else Reglas aceptan
      FS-->>S: id del documento
      S-->>P: id
      P->>U: Toast "Reporte enviado con éxito" y vuelve a Mis reportes
      FS-->>L: La consulta emite la lista con el reporte nuevo
      L->>U: Muestra la tarjeta "Recibido" sin recargar
    end
  end
```

## El funcionario cambia el estado

El cambio de estado y el registro en el historial se guardan juntos con un `writeBatch`. El detalle que tenga abierto el ciudadano se actualiza solo.

```mermaid
sequenceDiagram
  actor O as Funcionario
  participant P as ReportsDetailPage
  participant S as DataService
  participant FS as Cloud Firestore
  participant C as Detalle del ciudadano (suscrito)

  O->>P: Pulsa el estado siguiente (por ejemplo, En revisión)
  P->>O: ion-alert "¿Pasar el reporte a ...?"
  O->>P: Sí, cambiar
  P->>S: changeStatus(report, nuevoEstado, funcionario)
  S->>FS: writeBatch: update reports + set report_status_history
  FS->>FS: Reglas: rol officer, solo cambian status y updated_at,<br/>historial a nombre de quien escribe
  FS-->>S: commit correcto
  S-->>P: ok
  P->>O: Toast "Estado actualizado a ..."
  FS-->>P: El reporte y el historial emiten los datos nuevos
  FS-->>C: El ciudadano ve el nuevo estado y la línea del historial
```

## El ciudadano cancela su reporte

```mermaid
sequenceDiagram
  actor U as Ciudadano
  participant P as ReportsDetailPage
  participant S as DataService
  participant FS as Cloud Firestore

  Note over P: El botón solo aparece si el reporte es suyo<br/>y está en Recibido o En revisión
  U->>P: Cancelar reporte
  P->>U: ion-alert "El reporte quedará como cancelado..."
  U->>P: Sí, cancelar
  P->>S: cancelReport(id)
  S->>FS: updateDoc(reports/id, status = cancelled, updated_at)
  FS->>FS: Reglas: ¿es el dueño y el reporte está en received o in_review?
  FS-->>S: ok
  P->>U: Toast "El reporte fue cancelado"
  FS-->>P: El detalle muestra el estado Cancelado
```

## Inicio de sesión

La app se autentica con Firebase Authentication, lee el perfil (con el rol) en Firestore y lo guarda en el dispositivo para no volver a leerlo en cada pantalla.

```mermaid
sequenceDiagram
  actor U as Usuario
  participant P as LoginPage
  participant A as AuthService
  participant FA as Firebase Auth
  participant FS as Cloud Firestore
  participant S as SessionService
  participant ST as StorageService

  U->>P: Correo y contraseña
  P->>P: Valida el formulario
  P->>A: login(email, password)
  A->>FA: signInWithEmailAndPassword()
  FA-->>A: usuario (uid)
  A->>FS: getDoc(users/uid)
  FS->>FS: Reglas: ¿usuario autenticado?
  FS-->>A: perfil con rol
  alt No existe el perfil
    A->>FA: signOut()
    A-->>P: error app/profile-not-found
    P->>U: Toast "Tu cuenta no tiene un perfil asignado..."
  else Perfil encontrado
    A->>S: set(uid, full_name, email, role)
    S->>ST: setSession()
    ST->>ST: Capacitor Preferences (ca_session)
    A-->>P: sesión
    P->>U: Abre Inicio con el menú de su rol
  end
```

Si la contraseña es incorrecta, Firebase devuelve un código como `auth/invalid-credential` y la página muestra el toast *"Correo o contraseña incorrectos."*

## Registro

```mermaid
sequenceDiagram
  actor U as Ciudadano
  participant P as RegisterPage
  participant A as AuthService
  participant FA as Firebase Auth
  participant FS as Cloud Firestore
  participant S as SessionService

  U->>P: Nombre, correo, contraseña y confirmación
  P->>P: Valida el formulario y que las contraseñas coincidan
  P->>A: register(email, password, fullName)
  A->>FA: createUserWithEmailAndPassword()
  FA-->>A: uid
  A->>FS: setDoc(users/uid, role = citizen)
  FS->>FS: Reglas: ¿es su propio uid y el rol es citizen?
  FS-->>A: perfil creado
  A->>S: set(uid, full_name, email, role)
  A-->>P: sesión
  P->>U: Toast "Cuenta creada. ¡Bienvenido a CiudadActiva!" e Inicio
```

## Apertura de la app (sesión guardada)

Se ejecuta antes de que los guards revisen la primera ruta.

```mermaid
sequenceDiagram
  participant APP as App (inicializador)
  participant A as AuthService
  participant S as SessionService
  participant ST as StorageService
  participant FA as Firebase Auth
  participant G as Guards

  APP->>A: init()
  A->>S: restore()
  S->>ST: getSession()
  ST-->>S: sesión guardada o null
  A->>FA: authState()
  FA-->>A: usuario actual o null
  alt Hay sesión local pero Firebase no tiene usuario
    A->>S: clear()
  end
  APP->>G: Primera ruta
  G->>S: isLoggedIn() y getRole()
  G-->>APP: Abre la ruta o redirige a /login o /home
```
