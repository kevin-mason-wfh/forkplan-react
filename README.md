# Forkplan Web (React)

React + Vite web version of the Forkplan iPhone app, using the same backend REST API, with import/export.

```bash
npm install
npm run dev        # http://localhost:5173  (/api proxied to the backend)
npm run build      # -> dist/
```
- Backend: `FORKPLAN_API` (dev proxy target, defaults to the dev API in the iOS `Debug.xcconfig`).
- Hosting (AWS Amplify): a rewrite rule `/api/<*>` → `<backend URL>/<*>` (200) proxies API calls, so no CORS setup is needed.
- Deploys: merge to `main` → dev; publish a GitHub Release → production (with approval). See [docs/PRODUCTION_SETUP.md](docs/PRODUCTION_SETUP.md).
- `VITE_IMAGE_BASE` (optional): S3 bucket URL for recipe photos.
- Routing uses hash URLs (`/#/recipes`), so no SPA rewrite is needed.
