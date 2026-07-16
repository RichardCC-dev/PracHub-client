# Despliegue del cliente en Vercel

Guía para publicar el **frontend** de PracHub (React + Vite) en **Vercel**.
Este repositorio se despliega por separado del backend (ver `PracHub-server`).

> El backend debe estar desplegado primero (o al menos tener su URL pública) para
> poder configurar `VITE_API_URL`.

## 1. Arquitectura

```text
Navegador ──HTTPS──> Vercel (este repo: React + Vite)
                        │
                        │  VITE_API_URL=https://<backend>.up.railway.app/api
                        v
                     Railway: backend PracHub + MySQL
```

## 2. Requisitos previos

1. Este repositorio disponible en GitHub.
2. Cuenta de [Vercel](https://vercel.com/).
3. URL pública del backend desplegado (Railway), p. ej.
   `https://prachub-api-production.up.railway.app`.
4. Node.js **20.19.0** o superior para validar localmente.

Validar antes de publicar:

```bash
npm ci
npm run lint
npm test
npm run build
```

## 3. Variables de entorno

Configurar en Vercel para los entornos **Preview** y **Production**:

| Variable | Valor |
|---|---|
| `VITE_API_URL` | `https://<backend>.up.railway.app/api` (debe terminar en `/api`, sin doble barra) |
| `VITE_ADMIN_PORTAL_KEY` | El mismo valor de `ADMIN_ACCESS_SECRET` del backend |

`VITE_*` se incrusta en el bundle del navegador al construir. Cambiar estas
variables requiere un redeploy. `VITE_ADMIN_PORTAL_KEY` no es un secreto fuerte:
es una primera barrera del portal; la autorización real depende del JWT y del
backend.

Plantilla: [`.env.example`](.env.example).

## 4. Importar y desplegar en Vercel

1. En Vercel, **Add New → Project** e importar este repositorio de GitHub.
2. **Root Directory:** dejar la raíz del repo (no hay subdirectorio — este repo
   ya es solo el cliente).
3. Framework Preset: **Vite** (Vercel lo detecta automáticamente; si no, elegirlo).
4. Valores de build:
   - **Install Command:** `npm ci`
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
5. Agregar `VITE_API_URL` y `VITE_ADMIN_PORTAL_KEY` (sección 3) para Preview y
   Production.
6. **Deploy.**

Referencia oficial: [Vite on Vercel](https://vercel.com/docs/frameworks/frontend/vite).

## 5. SPA y deep links (vercel.json)

PracHub es una SPA con rutas como `/offers`, `/cv-builder`, `/admin`,
`/login/student`. Para que una recarga directa no devuelva 404, este repo incluye
[`vercel.json`](vercel.json) con un rewrite hacia `index.html`:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "outputDirectory": "dist",
  "rewrites": [
    { "source": "/((?!api/).*)", "destination": "/index.html" }
  ]
}
```

`outputDirectory: "dist"` le indica a Vercel que el build de Vite genera los
archivos estáticos en `dist/` (Vercel por defecto busca `public`). Sin esta
clave, el build completa pero Vercel reporta *"No Output Directory named dist
found"*. No se necesita acción extra; al desplegar, Vercel aplica el rewrite. (Se excluye
`/api/` por si en el futuro se añade un proxy, aunque en producción las llamadas
van directas al backend en Railway.)

## 6. Verificación posterior al despliegue

- [ ] La landing page carga en el dominio de Vercel.
- [ ] `VITE_API_URL` termina en `/api` y apunta al backend de Railway (no a
      `localhost`).
- [ ] Una recarga directa de `/login/student`, `/offers` y `/admin` no da 404.
- [ ] El navegador no muestra errores de CORS (el backend debe tener `CLIENT_URL`
      con este dominio exacto).
- [ ] Registro e inicio de sesión funcionan.
- [ ] El dashboard carga datos desde el backend.
- [ ] El flujo de postulación funciona.

## 7. Solución de problemas

### Error de CORS
El backend rechaza el origen. El backend debe permitir el dominio exacto de
Vercel (sin `/` final) en su allowlist de CORS (p. ej. variable
`CORS_ORIGIN` o `CLIENT_URL` en Railway). Verificar que el backend no tenga
hardcodeado `http://localhost:5173` como único origen permitido. Reiniciar el
backend tras cambiar la variable. No usar `*` porque el backend trabaja con
`credentials: true`.

### 404 al recargar una ruta
Confirmar que `vercel.json` está en la raíz del repo y redeployar.

### "No Output Directory named dist found"
El build de Vite completa pero Vercel no encuentra la salida porque por defecto
busca `public/`. Confirmar que `vercel.json` incluye
`"outputDirectory": "dist"` (ver sección 5).

### Doble barra en la URL de la API (`//auth/...`)
`VITE_API_URL` termina en `/` o le falta `/api`. El valor correcto termina en
`/api` sin barra final, p. ej. `https://<backend>.up.railway.app/api`.
Corregirlo en Vercel (Preview y Production) y redeployar.

### Las llamadas van a localhost
`VITE_API_URL` quedó con el valor local. Corregirlo en Vercel (Preview y
Production) y redeployar (es una variable de build).

### El portal de admin no abre
Verificar que `VITE_ADMIN_PORTAL_KEY` coincida con `ADMIN_ACCESS_SECRET` del
backend.

## 8. Referencias

- [Vercel — Vite](https://vercel.com/docs/frameworks/frontend/vite)
- [Vercel — Environment variables](https://vercel.com/docs/environment-variables)
