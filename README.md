# Madrid Symphony Pops Orchestra — Sitio estático

Clon estático de la web WordPress (ignacioflongo.wpcomstaging.com), listo para GitHub + Vercel.
Generado el 2026-06-11 a partir del backup .wpress.

## Publicar en Vercel

1. **Subir a GitHub**
   ```
   cd "esta-carpeta"
   git init
   git add .
   git commit -m "Sitio estático MSPO"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/mspo-web.git
   git push -u origin main
   ```
2. **Vercel**: en [vercel.com](https://vercel.com) → Add New Project → importa el repo.
   - Framework Preset: **Other**
   - Build Command: *(vacío)* · Output Directory: *(vacío, raíz)*
   - Deploy. Listo.

## Cambios respecto al WordPress original

- **Email de contacto** actualizado a `eddycostamar@gmail.com` (igual que en la web actual).
- **Formulario de contacto**: Contact Form 7 necesita PHP, así que ahora envía por [FormSubmit](https://formsubmit.co) a `eddycostamar@gmail.com`.
  - ⚠️ El **primer envío** llegará como email de FormSubmit pidiendo activar el correo. Confírmalo una vez y los siguientes llegarán normalmente.
  - Tras enviar, redirige a `/contacto/gracias/` (página nueva).
- Página **404** personalizada.
- Eliminados los enlaces a la API de WordPress (wp-json, xmlrpc, feeds RSS) que ya no existen.
- `vercel.json` con `trailingSlash: true` para mantener las URLs tipo WordPress (`/contacto/`).

## Qué NO funciona en estático

- Panel de administración de WordPress (ya no es necesario).
- Comentarios de blog (no había activos).

## Editar contenido

Edita los `index.html` de cada carpeta (una por página). Los estilos están en `wp-content/uploads/fusion-styles/`.
