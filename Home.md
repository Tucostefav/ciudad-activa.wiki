# CiudadActiva

**GovTech Istmo S.A.** — App móvil de reportes ciudadanos de incidencias urbanas.

Los ciudadanos reportan incidencias de su ciudad (baches, alumbrado, basura, etc.) y los funcionarios municipales les dan seguimiento hasta resolverlas. La app está hecha con Ionic + Angular y Capacitor, y usa Firebase (Authentication, Cloud Firestore y Hosting) sin un servidor propio.
Proyecto de la asignatura **Desarrollo de Aplicaciones Móviles (EID 1022)**.

## Documentación de la Fase 2 (Parcial 2)

| # | Documento | Estado |
|---|---|---|
| 1 | [Manual técnico de la Fase 2](Manual-técnico-de-la-Fase-2) | Publicado (arquitectura, autenticación, rutas por rol y estructura del CRUD) |
| 2 | [Diagramas de secuencia](Diagramas-de-secuencia) | Publicado (crear reporte, cambiar estado, cancelar, inicio de sesión, registro y apertura de la app) |
| 3 | [Diccionario de datos](Diccionario-de-datos) | Publicado (`users`, `categories`, `reports`, `report_status_history`, índices y sesión local) |
| 4 | [Reglas de seguridad explicadas](Reglas-de-seguridad) | Publicado (reglas por dueño y por rol, 36 casos probados en el emulador local) |
| 5 | [Manual de usuario (avance)](Manual-de-usuario) | Publicado (cuenta, crear, ver, cancelar y cambiar el estado de reportes) |
| 6 | [Catálogo de endpoints de datos](Catálogo-de-endpoints-de-datos) | Publicado (operaciones de `DataService` y `AuthService`) |
| 7 | Evidencia de gestión | Se publica al cierre de los Sprints 3 y 4 |

## Más información

- Repositorio: [Tucostefav/ciudad-activa](https://github.com/Tucostefav/ciudad-activa)
- Instalación y comandos: [README](https://github.com/Tucostefav/ciudad-activa#readme)
- Diseño de la Fase 1 (arquitectura, modelo de datos y diagramas): carpeta [`docs/`](https://github.com/Tucostefav/ciudad-activa/tree/develop/docs)
