# Pedilleria — Sitio público (soporte + privacidad)

Páginas estáticas para cumplir requisitos de App Store / Google Play (URL de soporte y política de privacidad).

## Cómo desplegar en GitHub Pages

### Opción A — Repo dedicado (recomendado)

1. Crea un repo nuevo en GitHub: `pedilleria-soporte` (público).
2. Sube el contenido de esta carpeta:
   ```bash
   cd /Users/jojurdi/nginx/Pedilleria/web
   git init
   git add .
   git commit -m "Sitio público de soporte y privacidad"
   git branch -M main
   git remote add origin https://github.com/<TU_USUARIO>/pedilleria-soporte.git
   git push -u origin main
   ```
3. En el repo de GitHub: **Settings → Pages → Source: Deploy from a branch → Branch: main / (root)**.
4. Espera ~1 min. Tu URL será:
   - Soporte: `https://<TU_USUARIO>.github.io/pedilleria-soporte/`
   - Privacidad: `https://<TU_USUARIO>.github.io/pedilleria-soporte/privacy.html`

### Opción B — Carpeta `docs/` del repo principal

Si prefieres no crear repo aparte:

1. Mueve `web/` a `docs/` en el repo principal de Pedilleria.
2. **Settings → Pages → Source: Deploy from a branch → Branch: main / `/docs`**.

## Antes de subir, edita

- Reemplaza `soporte@pedilleria.com` por tu correo real (en ambos archivos).
- Si usas un dominio propio (ej. `pedilleria.com`), configúralo en **Settings → Pages → Custom domain** y crea un archivo `CNAME` en esta carpeta con el dominio.

## URLs para App Store Connect

| Campo en App Store Connect | URL |
|---|---|
| URL de soporte | `https://<TU_USUARIO>.github.io/pedilleria-soporte/` |
| URL de política de privacidad | `https://<TU_USUARIO>.github.io/pedilleria-soporte/privacy.html` |
| URL de marketing | (déjalo vacío o usa la misma de soporte) |
