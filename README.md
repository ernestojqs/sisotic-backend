# SISOTIC — Backend

> 🌐 **Idiomas:** Español (este archivo) · [English](README.en.md)

Backend en Go que expone una API **GraphQL** para un sistema de gestión de soporte técnico institucional (OTIC). Permite administrar el inventario de equipos, hacer seguimiento de diagnósticos y reparaciones, registrar transferencias entre dependencias y controlar el acceso de los técnicos mediante roles y permisos por módulo.

## ¿De qué va el proyecto?

El sistema modela el flujo completo de un departamento de soporte tecnológico:

- **Equipos (Devices):** registro de dispositivos con código de activo, serial, modelo, dependencia a la que pertenecen y estado de soporte (`pending` → `process` → `completed` → `delivered`).
- **Diagnósticos técnicos (TechnicalDiagnosis):** evaluación realizada al equipo, con observaciones y tareas derivadas.
- **Tareas (Task):** acciones a ejecutar sobre un equipo, asignadas a un área de trabajo (`JobArea`) y a un autor.
- **Evidencias de transferencia (TransferEvidence):** trazabilidad cuando un equipo cambia de dependencia o se entrega al usuario receptor.
- **Dependencias / Cargos (CollegeDependency, JobArea, JobTitle):** estructura organizativa de la institución.
- **Usuarios y permisos:** autenticación con contraseña (Argon2), bloqueo por intentos fallidos, roles (`admin`, `user`) y permisos granulares por módulo y operación (`create` / `read` / `update` / `delete`).
- **Códigos de verificación, observaciones, registro de actividad de resolvers y subida de archivos.**

## 🧭 Por dónde empezar — lee el schema GraphQL

> **Si es la primera vez que abres este proyecto, empieza siempre por aquí.**

El **schema GraphQL es el punto centralizado del dominio**: define todos los tipos, las operaciones y los contratos que el backend expone. Toda la lógica de negocio (entidades, relaciones, validaciones a nivel de tipo, paginación, autorización por resolver) gira alrededor del schema, y los modelos Go (`models/`) y los resolvers (`resolvers/`) se generan o se escriben **a partir de él**. Entender el schema antes que el código es la forma más rápida de comprender qué hace el sistema.

**Orden de lectura sugerido:**

1. **[schema/schema.gql](schema/schema.gql)** — punto de entrada raíz (`Query` y `Mutation`).
2. **[schema/types.gql](schema/types.gql)** — tipos transversales (`SystemInfo`, `ChangeLog`).
3. **[schema/scalars.gql](schema/scalars.gql)** y **[schema/directives.gql](schema/directives.gql)** — scalars personalizados (`Email`, `DateTime`, `Latitude`…) y directivas (`@paginate`, `@sort`, `@search`).
4. **[schema/objectTypes/](schema/objectTypes/)** — un subdirectorio por entidad de dominio. Cada uno contiene la misma estructura:
   - `type.gql` — definición del tipo y sus campos.
   - `input.gql` — inputs para mutaciones.
   - `enum.gql` — enums asociados a la entidad.
   - `queries.gql` — operaciones de lectura.
   - `mutations.gql` — operaciones de escritura.

   Un buen recorrido para entender el flujo principal del negocio:
   [device/](schema/objectTypes/device/) → [technical_diagnosis/](schema/objectTypes/technical_diagnosis/) → [task/](schema/objectTypes/task/) → [transfer_evidence/](schema/objectTypes/transfer_evidence/) → [user/](schema/objectTypes/user/).

Una vez tengas claro qué hay en el schema, los archivos de [models/](models/) y [resolvers/objectTypes/](resolvers/objectTypes/) se vuelven mucho más fáciles de seguir, porque son la implementación directa de lo que el schema declara.

## Stack técnico

- **Lenguaje:** Go 1.23.1
- **Framework GraphQL:** [`github.com/pjmd89/gogql`](https://github.com/pjmd89/gogql) — incluye generador de tipos (`gqlgenerate`), directivas y manejo de autorización.
- **Persistencia:** MongoDB vía [`github.com/pjmd89/mongomodel`](https://github.com/pjmd89/mongomodel) (driver oficial `go.mongodb.org/mongo-driver`).
- **HTTP / HTTPS:** servidor propio del framework con soporte para múltiples hosts virtuales, certificados locales y Let's Encrypt.
- **Hash de contraseñas:** Argon2 (`goutils/systemutils`).
- **Endpoints expuestos:** GraphQL (`/`), archivos estáticos (`/files/`), WebSocket (`/ws`), REST para PDFs (`/pdf`).

## Estructura del repositorio

```
.
├── main.go                 # Bootstrap: registra ObjectTypes, Scalars, Directivas y arranca el servidor
├── schema/                 # Definición GraphQL embebida (schema.gql, types.gql, objectTypes/, directives/, scalars.gql)
├── models/                 # Structs Go con tags bson + gql (generados por gqlgenerate)
│   └── enums/              # Enumeraciones de dominio (roles, estados, plataformas, etc.)
├── resolvers/
│   ├── objectTypes/        # Resolvers por tipo (user, device, task, ...)
│   ├── directives/         # Directivas GraphQL: @paginate, @sort, @search
│   └── scalars/            # Scalars personalizados: Email, PhoneNumber, DateTime, Latitude, Longitude, GeoAddress, ID
├── lib/
│   ├── auth.go             # Matriz de autorización (rol → tipo → resolver)
│   ├── permissions.go      # Verificación de permisos por usuario
│   ├── config.go           # Carga de configuración
│   ├── edge.go             # Helpers para tipos Edge (paginación tipo cursor)
│   ├── generateauth/       # Generación automática de la matriz de auth desde el schema
│   ├── gql_errors/         # Errores GraphQL tipados
│   └── utils/              # Sesiones, Argon2, utilidades
└── etc/                    # Configuración (config.json, http.json, db.json, certs, logs)
```

> Los archivos con cabecera `Generado por gqlgenerate` se regeneran a partir del schema. Las modificaciones manuales deben hacerse fuera de la zona de regeneración (resolvers, `lib/`, etc.).

## Configuración

Toda la configuración vive en `etc/`:

- **`config.json`** — rutas de los archivos de configuración HTTP/DB y de los logs.
- **`http.json`** — puertos, hosts, certificados y rutas (`gql`, `file`, `websocket`, `rest`). Cookie de sesión: `OTIC_SESSION`.
- **`db.json`** — conexión a MongoDB (host, puerto, usuario, password, base `otic`).

Los certificados TLS de desarrollo se esperan en `etc/http/certs/localhost/{cert.pem,key.pem}`.

## Cómo ejecutarlo

Requisitos:
- Go 1.23+
- MongoDB corriendo en `127.0.0.1:27017` (o ajustar `etc/db.json`)
- Certificados en `etc/http/certs/localhost/` si se mantiene HTTPS habilitado
- [Delve (`dlv`)](https://github.com/go-delve/delve) para depurar — recomendado

```bash
go mod download
```

### Ejecución recomendada: depuración con Delve

El proyecto incluye [.vscode/launch.json](.vscode/launch.json) con la configuración **`SISOTIC - go`**, que arranca el servidor en modo debug con los build tags `debugmode` y `generateauth` activos. Estos tags habilitan logs verbosos y la regeneración automática de la matriz de autorización a partir del schema, por lo que es la forma preferida de ejecutar el backend durante el desarrollo.

**Desde VS Code:** abre la pestaña *Run and Debug*, selecciona **`SISOTIC - go`** y pulsa ▶ (o `F5`). VS Code lanzará Delve usando esa configuración.

**Desde la terminal**, replicando exactamente el `launch.json`:

```bash
dlv debug --build-flags="-tags=debugmode generateauth" .
```

### Ejecución sin debugger

Si solo quieres correrlo (sin breakpoints ni los tags de desarrollo):

```bash
go run .
```

Por defecto el servidor escucha en `:8080` (HTTP) y `:8443` (HTTPS). El endpoint GraphQL se sirve en `/`.

## Autenticación y autorización

1. El cliente inicia sesión vía mutación de login y recibe la cookie `OTIC_SESSION`.
2. Cada petición pasa por `OnAuthorizate` ([main.go:106](main.go#L106)), que:
   - Resuelve la sesión a partir del `SessionID`.
   - Verifica que el rol del usuario esté permitido para el resolver según la matriz `lib.Auth`.
   - Para usuarios no `admin`, valida además permisos granulares por módulo (`create` / `read` / `update` / `delete`) usando `user.CheckPermissions`.
3. Las contraseñas se almacenan hasheadas con Argon2; los logins fallidos se acumulan en `failedLogins` y pueden bloquear la cuenta (`isLocked`).

## Convenciones del schema

- Todos los tipos persistibles tienen su contraparte **`Edge<Type>`** para listados paginables (estilo Relay).
- Los listados usan las directivas `@paginate`, `@sort` y `@search` registradas en `init()`.
- Los IDs son `ObjectID` de MongoDB serializados con un scalar `ID` custom.

## Logs

- `etc/error.log` — log del sistema (errores y advertencias internas).
- `etc/access.log` — log de accesos HTTP.

El nivel de detalle depende de `debugmode` (`goutils/systemutils/debugmode`).
