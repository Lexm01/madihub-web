# Sitio público de MadiHub

Esta carpeta es solo la página de presentación: inicio, términos y privacidad.

No es la app del celular. No va aquí el panel de administración.

## Qué no se sube

- Claves, archivos `.env` y contraseñas.
- El repositorio de la app (`madihub-app`).
- Acceso a Supabase, Brevo o la cuenta de Cloudflare.

El contacto es un enlace de correo. No hace falta la clave de Brevo.

## Dominios

- `madihub.com` y `www.madihub.com`: esta página.
- `madihub.app`: reservado para la app. No se usa en este sitio.
- El registro TXT de Brevo que ya está en `madihub.com` no se borra.

## Cómo se publica

La página ya se ve en `madihub.com` y en `www.madihub.com`. En Cloudflare el proyecto se llama `madihub-web` (comprobado en pantalla). `wrangler.jsonc` usa ese mismo nombre. GitHub está conectado solo a este repositorio: al aceptar un cambio en `main`, Cloudflare publica solo. Los detalles están en `PUBLICAR.md`.

El repositorio es público. En la cuenta gratuita de GitHub, solo así se puede cerrar `main`. La app sigue en el repositorio privado `madihub-app`.

`main` exige un pull request para quien no sea el administrador. Tú puedes publicar. Quien colabore no. No le des permiso de administrador.

## Si alguien más va a editar el sitio

1. La verificación en dos pasos ya está activada en GitHub, Cloudflare, Supabase y Brevo. Los pasos siguen en `CUENTAS.md`.
2. Esa persona usa su propia cuenta de GitHub.
3. La invitas solo a este repositorio, con permiso de escritura, no como administradora.
4. No la invites al repositorio `madihub-app`.
5. No le des tu usuario, ni Supabase, ni Brevo, ni la clave de Cloudflare.
6. Si se va, la quitas de este repositorio. El sitio sigue en tu Cloudflare.

El panel de administración queda para otro momento. Léelo en `PANEL-ADMIN.md` antes de empezarlo.
