# Publicar en madihub.com

El sitio ya está en GitHub: https://github.com/Lexm01/madihub-web

Falta conectarlo a Cloudflare. En el navegador, Cloudflare pidió la contraseña. No la tengo, y no la voy a escribir. Con Google, GitHub ofreció crear una cuenta nueva: se cerró esa pestaña y no se creó.

Haz esto tú, con la cuenta de Cloudflare que ya tiene los dominios.

1. Entra a https://dash.cloudflare.com e inicia sesión.
2. Arriba, Workers y Pages → Crear → Pages → Conectar con Git.
3. Autoriza GitHub y elige solo el repositorio `madihub-web`. No elijas `QUEDAMOS`.
4. Nombre del proyecto: `madihub-web`. Rama de producción: `main`.
5. No pongas comando de compilación. La carpeta de salida es `/` (la raíz, donde está `index.html`).
6. Guarda e implementa.
7. En el proyecto, Dominios personalizados: agrega `madihub.com` y `www.madihub.com`.
8. No borres el registro TXT de Brevo que ya está en `madihub.com`.

Qué debes ver: al abrir https://madihub.com sale «Conoce personas y queda en actividades» y el aviso de que es solo para mayores de 18 años. https://madihub-web.pages.dev muestra lo mismo antes de que el dominio termine de conectar.

`madihub.app` no se usa para esta página.
