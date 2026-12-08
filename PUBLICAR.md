# Publicar en madihub.com

La página ya está en internet.

- https://madihub.com
- https://www.madihub.com

Al abrirlas sale «Conoce personas y queda en actividades» y el aviso «Solo para mayores de 18 años». Términos y privacidad están en el mismo sitio, con el aviso de BORRADOR.

En Cloudflare el proyecto se llama `aged-snow-af8a` (Workers y Pages). El nombre interno no importa: lo que ve la gente es `madihub.com`.

Se subió la carpeta del Escritorio `madihub-web-publico` (solo los cinco archivos de la página). No se subió el repositorio de la app.

## Si cambias un texto

GitHub todavía no publica solo. Para que un cambio se vea en la web hay que volver a subir esos archivos en Cloudflare, en el mismo proyecto, con «New deployment».

Cuando quieras que GitHub publique solo:

1. Entra en GitHub como Lexm01.
2. En Cloudflare, conecta solo el repositorio `madihub-web`. No elijas `QUEDAMOS`.
3. Rama `main`. Sin comando de compilación. Carpeta de salida: `/`.

`madihub.app` no se usa para esta página. El registro TXT de Brevo que ya está en `madihub.com` no se borra.
