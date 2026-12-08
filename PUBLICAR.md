# Publicar en madihub.com

La página ya está en internet.

- https://madihub.com
- https://www.madihub.com

Al abrirlas sale «Conoce personas y queda en actividades» y el aviso «Solo para mayores de 18 años». Términos y privacidad están en el mismo sitio, con el aviso de BORRADOR.

En Cloudflare el proyecto se llama `madihub-web` (Workers y Pages). Ese nombre ya está comprobado en pantalla. Los dominios siguen siendo `madihub.com` y `www.madihub.com`.

Se subió la carpeta del Escritorio `madihub-web-publico` (solo los cinco archivos de la página). No se subió el repositorio de la app.

## Si cambias un texto

El archivo `wrangler.jsonc` usa el nombre `madihub-web`. Tiene que coincidir con el proyecto de Cloudflare. Si lo dejas distinto, un despliegue crea otro proyecto.

GitHub todavía no está conectado. La página salió por una subida manual. Para que publique sola, en el proyecto: Settings → Builds → el botón negro GitHub.

1. Entra en GitHub como Lexm01. Escribe tú la contraseña. No uses «Continue with Google».
2. Autoriza solo el repositorio `madihub-web`. No elijas `QUEDAMOS` ni «todos los repositorios».
3. Rama de producción: `main`.
4. Sin comando de compilación. El comando de publicación se queda en `npx wrangler deploy`.
5. No pulses GitLab, Origin, Create token ni Delete.

Cuando conectes GitHub y aceptes un cambio en `main`, Cloudflare publica solo en `madihub.com`. Un cambio que todavía no aceptaste no sale en esa dirección.

`madihub.app` no se usa para esta página. El registro TXT de Brevo que ya está en `madihub.com` no se borra.
