# Checklo

Aplicación web para que parejas gestionen tareas diarias compartidas, registren su cumplimiento y pagos en bolivianos (Bs), y vean los cambios sincronizados en tiempo real.

## Funcionalidades

- **Autenticación con sesión por cookies**: registro (`/signup`), inicio y cierre de sesión (`/login`), verificación de sesión (`/auth/me`) y protección de rutas mediante `router.beforeEach`.
- **Espacio de pareja e invitaciones**: creación de espacio compartido, envío de invitaciones por correo con enlace/token (`?invite=<token>`), unión con token, vista de miembros y eliminación del espacio.
- **Calendario mensual de tareas diarias**: navegación por mes y día, creación de tareas con título, descripción opcional, precio en `Bs` y límite de cumplimiento, además de marcado de tareas completadas y pagadas (editable solo por quien creó la tarea).
- **Sincronización en tiempo real (SSE)**: conexión `EventSource` a `/events` con reconexión automática ante eventos `task.*` (`created`, `updated`, `deleted`, `done`, `undone`, `paid`, `unpaid`).
- **Perfil de usuario**: resumen de cuenta, rol dentro de la pareja, fecha de creación y cierre de sesión.

## Stack

- **Vue 3** + **TypeScript** + **Vite 8**
- **Vue Router 5** con rutas generadas por archivo (`vue-router/vite`, `src/pages/`)
- **Pinia** para manejo de estado (`auth`, `couple`, `tasks`, `user`)
- **Tailwind CSS v4** (`@tailwindcss/vite`) + **Lucide Vue** (`@lucide/vue`)
- **Oxlint**, **ESLint**, **Oxfmt** y **vue-tsc**

## Requisitos

- Node.js `^20.19.0` o `>=22.12.0`
- [pnpm](https://pnpm.io/)

## Variables de entorno

El archivo `.env` define la URL del backend:

```env
VITE_API_URL=https://checkco.onrender.com
```

Variables opcionales para sobreescribir rutas del API:

| Variable | Valor por defecto |
| --- | --- |
| `VITE_AUTH_ME_PATH` | `/auth/me` |
| `VITE_COUPLE_PATH` | `/couples/me` |
| `VITE_CREATE_COUPLE_PATH` | `/couples` |
| `VITE_COUPLE_INVITE_PATH` | `/couples/invite` |
| `VITE_COUPLE_JOIN_PATH` | `/couples/join` |

## Desarrollo

Instalar dependencias:

```sh
pnpm install
```

Iniciar el servidor de desarrollo:

```sh
pnpm dev
```

Compilar para producción (ejecuta `type-check` y `vite build` en paralelo):

```sh
pnpm build
```

Previsualizar el build de producción:

```sh
pnpm preview
```

Otros scripts disponibles:

```sh
pnpm type-check  # Verificación de tipos con vue-tsc
pnpm lint        # Oxlint + ESLint (--fix)
pnpm format      # Formateo de src/ con oxfmt
```

## Estructura

```text
src/
├── pages/
│   ├── (auth)/          # login.vue y signup.vue
│   ├── (home).vue       # Layout autenticado con barra de navegación
│   └── (home)/          # index.vue (pareja), calendar.vue y me.vue
├── router/routes.ts     # Router con guard de sesión y soporte de ?invite=
├── stores/              # Pinia stores: auth, couple, tasks y user
└── styles/base.css      # Tema de Tailwind v4 y utilidades de botones
```
