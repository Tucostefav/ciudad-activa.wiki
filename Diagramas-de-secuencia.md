# Diagramas de secuencia

Muestran el recorrido real de los datos entre la página, el servicio y Firebase. No hay un servidor propio en medio: las reglas de Firestore validan cada lectura y escritura.

> El diagrama de **creación de un reporte** se agrega cuando el CRUD de reportes (pull request #3) quede integrado en `develop`.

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
