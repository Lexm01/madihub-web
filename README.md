# Sitio público de MadiHub

Esta carpeta es solo la página de presentación: inicio, términos y privacidad.

No es la app del celular. No va aquí el panel de administración.

## Qué no se sube

- Claves, archivos `.env` y contraseñas.
- El repositorio de la app (`QUEDAMOS`).
- Acceso a Supabase, Brevo o la cuenta de Cloudflare.

El contacto es un enlace de correo. No hace falta la clave de Brevo.

## Dominios

- `madihub.com` y `www.madihub.com`: esta página.
- `madihub.app`: reservado para la app. No se usa en este sitio.
- El registro TXT de Brevo que ya está en `madihub.com` no se borra.

## Cómo se publica

Cloudflare Pages, proyecto `madihub-web`, conectado a este repositorio.
La rama `main` es la que sale a internet.

GitHub no dejó proteger `main` en este repositorio privado (la cuenta gratuita responde que no puede). Por eso, cuando invites a alguien, no le des permiso de administrador. Si le das escritura, esa persona puede publicar directo en `main`. Lo más seguro en este plan es que te envíe los cambios y tú los pongas en `main`.

## Si alguien más va a editar el sitio

1. Antes, activa la verificación en dos pasos en GitHub, Cloudflare, Supabase y Brevo. Los pasos están en `CUENTAS.md`.
2. Esa persona usa su propia cuenta de GitHub.
3. La invitas solo a este repositorio, con permiso de escritura, no como administradora.
4. No la invites al repositorio `QUEDAMOS`.
5. No le des tu usuario, ni Supabase, ni Brevo, ni la clave de Cloudflare.
6. Si se va, la quitas de este repositorio. El sitio sigue en tu Cloudflare.

El panel de administración queda para otro momento. Léelo en `PANEL-ADMIN.md` antes de empezarlo.
