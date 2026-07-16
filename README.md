# PracHub — Cliente (Frontend)

SPA de PracHub construida con **React 18 + Vite + TailwindCSS**. Consuma la API
REST del backend de PracHub y se despliega en **Vercel**.

> Este repositorio contiene **solo el frontend**. El backend (API Express +
> MySQL) vive en un repositorio independiente (`PracHub-server`). Ver la guía
general de arquitectura y despliegue combinado en el repositorio principal
(`PracHub`) o en su propio `DEPLOYMENT.md`.

---

## Stack

- **React 18** + **Vite 7** (SPA, build estático)
- **TailwindCSS 3** para estilos
- **TanStack Query 5** para estado del servidor
- **Zustand** para estado de autenticación (`store/authStore.js`)
- **React Router 7** con *route guards* en `components/routing/`
- **Axios** para llamadas HTTP
- **jsPDF** para exportación de CV en el navegador

## Requisitos

- Node.js **20.19.0** o superior
- El backend de PracHub corriendo (local o desplegado) para consumir la API

## Puesta en marcha (desarrollo)

```bash
npm install
cp .env.example .env      # PowerShell: Copy-Item .env.example .env
npm run dev               # http://localhost:5173
```

> Nunca subas `.env` al repositorio (ya está en `.gitignore`).

## Variables de entorno

Solo se exponen al navegador las variables con prefijo `VITE_`. Plantilla en
[`.env.example`](.env.example).

| Variable | Descripción |
|---|---|
| `VITE_API_URL` | URL base de la API backend. Debe terminar en `/api`. Ej. local: `http://localhost:4000/api`; prod: `https://<backend>.up.railway.app/api`. |
| `VITE_ADMIN_PORTAL_KEY` | Clave de primera barrera del portal de administradores. Debe coincidir con `ADMIN_ACCESS_SECRET` del backend. No es un secreto fuerte: la autorización real depende del JWT. |

## Scripts

| Comando | Acción |
|---|---|
| `npm run dev` | Servidor de desarrollo de Vite (`http://localhost:5173`) |
| `npm run build` | Build de producción → `dist/` |
| `npm run preview` | Previsualiza el build de producción |
| `npm test` | Tests con Vitest (headless) |
| `npm run test:watch` | Vitest en modo watch |
| `npm run lint` | ESLint |

## Estructura

```
src/
├── components/      # layout (AppShell, Sidebar, TopBar), routing guards, ErrorBoundary
├── hooks/           # Hooks de TanStack Query (useOffers, useApplications, ...)
├── pages/           # Páginas lazy-loaded
├── services/        # Clientes HTTP (apiBase.js es la base compartida)
├── store/           # Zustand — authStore
└── utils/           # format.js y utilidades
```

Convenciones clave:

- **Route guards**: usar los de `components/routing/` (`PrivateRoute`,
  `CompanyRoute`, `AdminRoute`, `StudentRoute`). No crear guards *inline*.
- **Servicios**: importar `API_URL`, `getToken`, `authHeaders` y `parseResponse`
  desde `services/apiBase.js`. Las funciones leen el token internamente.
- **TanStack Query**: las `queryFn` **no** deben recibir el token como
  argumento.
- **Navegación**: usar `AppShell` para todas las páginas autenticadas.

## Tests

```bash
npm test        # Vitest + Testing Library
npm run lint
```

CI: [`.github/workflows/ci.yml`](.github/workflows/ci.yml) ejecuta lint → tests →
build en cada PR/push a `main`/`develop`.

## Despliegue

Ver [`DEPLOYMENT.md`](DEPLOYMENT.md) para el despliegue paso a paso en **Vercel**.
Resumen rápido:

1. Importar este repositorio en Vercel (raíz = este repo, sin subdirectorio).
2. Framework: **Vite**. Install: `npm ci`. Build: `npm run build`. Output: `dist`.
3. Variables: `VITE_API_URL` y `VITE_ADMIN_PORTAL_KEY` (Preview y Production).
4. `vercel.json` ya incluye `outputDirectory: "dist"` y el rewrite SPA para que
   las recargas directas no devuelvan 404.
