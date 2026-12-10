# modo-playa-admin

## Contexto de trabajo

Si existe un workspace con AGENTS.md en los directorios padre, leerlo explícitamente antes de editar y seguir sus referencias. Una raíz Git anidada puede impedir la herencia automática. Fuera de ese entorno, este archivo y el README deben ser suficientes para trabajar.

## Aplicación y límites

- Angular standalone, Ionic y Capacitor; panel administrativo de alojamientos.
- Mantener módulos de lodgings, contacts, users, profile y dashboard.
- Conservar aliases legacy contacs mientras los contratos los requieran.
- Formularios y modelos deben corresponder con DTOs de la API compatible.
- Respetar ownership y los flujos diferenciados de propietario y SUPERADMIN.
- Seguir uploads backend, confirmación, defaults, selección y eliminación de media.

## Desarrollo y verificación

- npm ci instala; npm start inicia; npm run build compila.
- npm run test:ci ejecuta la configuración de navegador de CI.
- npm run e2e:owner y npm run e2e:superadmin verifican flujos específicos.
- Revisar requisitos de fixtures/cuentas antes de ejecutar e2e; no usar producción por defecto.
- Consultar ARCHITECTURE y DEVELOPMENT para integración y estructura.

## Ramas y checks

- `dev` es la rama de trabajo: `feat/*` y `fix/*` salen de `dev`; `release/X.Y.Z` va a `main`.
- `dev` y `main` se actualizan por PR con merge commit y los checks `verify` y `branch-policy`. Sin push directo, force-push ni borrado.
- Los PR no despliegan ni publican; no hay despliegue automatizado de este panel.

## Restricciones

- No duplicar reglas críticas de negocio ni autorización del backend en el cliente.
- La validación de formulario complementa la validación del servidor.
- No inventar un segundo flujo de media ni transferir credenciales de almacenamiento al navegador.
- Validar cambios de API contra modo-playa-api-cloud o la implementación compatible seleccionada.
- Diferenciar verificación web y comportamiento Android en cambios nativos.

## Releases

- En `release/X.Y.Z`: `npm version X.Y.Z --no-git-tag-version --allow-same-version`, notas en la sección `## X.Y.Z` de `CHANGELOG.md` y `node scripts/release.mjs check release/X.Y.Z`.
- `release.yml` valida el commit integrado en `main` y publica el tag y la GitHub Release. No mueve tags ni duplica; `0.0.0` no se publica.
- `sync-dev.yml` abre `fix/sync-main-<sha>` hacia `dev` con auto-merge. Requiere el secret `DEV_SYNC_PAT`; sin él falla e indica cómo abrir el PR a mano.
