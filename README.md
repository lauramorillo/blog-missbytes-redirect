# Redirección `blog.missbytes.com` → `missbytes.com/blog`

Repositorio estático mínimo para **GitHub Pages** que provee **certificado HTTPS gratuito** a `https://blog.missbytes.com` y redirige automáticamente todas las URLs históricas del antiguo WordPress (`?p=<id>`, `?page_id=18`, `?cat=<id>`, `/feed/` y `/slug/`) a sus rutas equivalentes en **`https://missbytes.com`**.

## Configuración

1. Sube este repositorio a GitHub (por ejemplo `lauramorillo/blog-missbytes-redirect`, público).
2. En **Settings → Pages**:
   - **Source:** `Deploy from a branch` → rama `main` / carpeta `/ (root)`.
   - **Custom domain:** `blog.missbytes.com` y activa **Enforce HTTPS**.
3. En el panel DNS de **Hostalia** para `missbytes.com`:
   - Crea (o sustituye) el registro para el subdominio `blog` como **`CNAME`** apuntando a **`lauramorillo.github.io`**.
