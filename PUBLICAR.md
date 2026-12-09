# Publicar en madihub.com

La página ya está en internet.

- https://madihub.com
- https://www.madihub.com

Al abrirlas sale «Conoce personas y queda en actividades» y el aviso «Solo para mayores de 18 años». Términos y privacidad están en el mismo sitio, con el aviso de BORRADOR.

En Cloudflare el proyecto se llama `madihub-web` (Workers y Pages). Ese nombre ya está comprobado en pantalla. Los dominios siguen siendo `madihub.com` y `www.madihub.com`.

Se subió la carpeta del Escritorio `madihub-web-publico` (solo los cinco archivos de la página). No se subió el repositorio de la app.

## Si cambias un texto

El archivo `wrangler.jsonc` usa el nombre `madihub-web`. Tiene que coincidir con el proyecto de Cloudflare. Si lo dejas distinto, un despliegue crea otro proyecto.

GitHub ya está conectado. En Settings → Builds se ve el repositorio `madihub-web`, la rama `main`, el comando de compilación vacío y la publicación `npx wrangler deploy`. Cloudflare solo tiene permiso sobre `madihub-web`. No ve `madihub-app` ni el resto de repositorios.

Cuando aceptas un cambio en `main`, Cloudflare publica solo en `madihub.com`. Un cambio que todavía no aceptaste no sale en esa dirección.

Si algún día hay que volver a conectar, entra como Lexm01, escribe tú la contraseña y no uses «Continue with Google». Autoriza solo `madihub-web`. No elijas `madihub-app` ni «todos los repositorios». No pulses GitLab, Origin, Create token ni Delete.

`madihub.app` no se usa para esta página. El registro TXT de Brevo que ya está en `madihub.com` no se borra.
