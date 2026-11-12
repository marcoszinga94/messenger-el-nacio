# Messenger El Nacio

> Mensajería instantánea estilo MSN para una institución educativa, con servidor propio, clientes de escritorio y panel de administración.

[![Compilar clientes](https://github.com/marcoszinga94/mz-messenger-el-nacio/actions/workflows/build-windows.yml/badge.svg)](https://github.com/marcoszinga94/mz-messenger-el-nacio/actions/workflows/build-windows.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Node](https://img.shields.io/badge/Node-24-339933?logo=node.js&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-5-000000?logo=fastify&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-2-24C8D8?logo=tauri&logoColor=white)

![Captura del cliente](docs/screenshot.png)

## Características

- Chat privado 1 a 1 en tiempo real con Socket.IO y salas de curso o grupos de alumnos.
- Lista de contactos con solicitudes, apodos, bloqueos y estados de presencia.
- Historial local y en servidor con retención configurable.
- Entrega de mensajes offline al reconectar.
- Zumbidos con límite antiabuso, emoticones clásicos y sonidos.
- Envío de archivos e imágenes de hasta 25 MB, notas de voz, formato de texto y fondos por conversación.
- Juegos (dados, ta-te-tí y piedra, papel o tijera) y guiños animados.
- Aviso automático de nuevas versiones con enlace a la release.
- Panel de administración de usuarios, invitaciones, salas, ajustes y auditoría; registro con código de invitación.

## Stack

| Capa | Tecnología |
| --- | --- |
| Servidor | Node 24, Fastify 5, Socket.IO, SQLite (`node:sqlite`), JWT (`jose`) + `scrypt` |
| Cliente de escritorio | Tauri 2 + React 19 + Vite + TypeScript |
| Estado y almacenamiento local | Zustand + Dexie |
| Panel de administración | React + Vite, servido por el servidor |
| Código compartido | Tipos, esquemas Zod, protocolo de socket y emoticones |

## Estructura del proyecto

```text
.
├── apps/
│   ├── server/           # API REST, Socket.IO, panel estático y retención
│   ├── admin/            # SPA del panel de administración
│   └── desktop/          # Cliente Tauri + React
├── packages/shared/      # Tipos, validaciones y protocolo común
├── packaging/arch/       # PKGBUILD, .desktop e icono para Arch
├── docs/                 # Guía de despliegue en Windows y captura
├── .env.example
├── pnpm-workspace.yaml
└── package.json
```

## Puesta en marcha

### Requisitos

- Node.js 24+ y pnpm 11+.
- Rust y las dependencias de Tauri solo para compilar el cliente de escritorio.
- Plugins de GStreamer para sonidos y zumbidos en Linux.

### Instalación

```bash
pnpm install
cp .env.example .env
pnpm dev:server
```

En otras terminales:

```bash
pnpm dev:admin      # panel en http://localhost:5174
pnpm dev:desktop    # cliente en http://localhost:1420
```

En el primer arranque se crea el administrador inicial. Si no se define `ADMIN_PASSWORD`, la contraseña se guarda en `data/ADMIN-CREDENTIALS.txt`.

### Variables de entorno

| Variable | Uso | Obligatoria |
| --- | --- | --- |
| `PORT` | Puerto local del servidor | No |
| `HOST` | Interfaz de escucha del servidor | No |
| `DATA_DIR` | Carpeta de base SQLite, secreto y backups | No |
| `PUBLIC_URL` | URL pública para enlaces de descarga | No |
| `RELEASES_URL` | Página de releases del cliente | No |
| `UPDATE_REPO` / `UPDATE_API_BASE` | Repositorio y API para avisar de versiones nuevas | No |
| `CORS_ORIGINS` | Orígenes permitidos adicionales | No |
| `ADMIN_USER` | Usuario del administrador inicial | No |
| `ADMIN_PASSWORD` | Contraseña del administrador inicial | No |
| `RETENTION_DAYS` | Días de retención del historial | No |

## Scripts

| Comando | Descripción |
| --- | --- |
| `pnpm dev` | Servidor, panel y cliente en paralelo. |
| `pnpm dev:server` | Solo el servidor. |
| `pnpm dev:admin` | Solo el panel de administración. |
| `pnpm dev:desktop` | Solo el cliente de escritorio. |
| `pnpm build` | Compila servidor, panel y cliente. |
| `pnpm start` | Ejecuta el servidor compilado. |
| `pnpm test` | Pruebas del servidor. |
| `pnpm typecheck` | Typecheck de todos los paquetes. |

## Despliegue

La guía completa está en `docs/DEPLOY-WINDOWS.md`. El resumen: compilar, copiar `apps/server/dist/index.js` y `apps/admin/dist`, ejecutar el servidor con `DATA_DIR` y `ADMIN_DIST`, poner Caddy delante para HTTPS y programar backups de la base SQLite.

Los instaladores se publican en [Releases](https://github.com/marcoszinga94/mz-messenger-el-nacio/releases/latest). El workflow compila el instalador de Windows en cada tag `v*`. En Arch Linux y derivados también se puede usar `packaging/arch`.

## Estado del proyecto

Versión 0.1.2. Clientes de Windows (NSIS) y Linux (AppImage, deb, rpm, paquete Arch y portable) compilados con Tauri.

## Licencia

Sin licencia definida. Proyecto educativo; todos los derechos reservados por el autor hasta definir una licencia.

## Autor

Marcos Zingaretti — https://github.com/marcoszinga94
