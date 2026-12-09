# Verificación en dos pasos

El dueño confirmó el 8 de diciembre de 2026 que ya está activada en GitHub, Cloudflare, Supabase y Brevo. Los pasos de abajo se quedan por si hay que revisarla.

Hazlo tú, en tus cuentas, antes de invitar a alguien. Nadie más puede activarla por ti: cada servicio pide un código de tu teléfono y te muestra códigos de respaldo. Guarda esos códigos en un lugar que solo tú abras.

No le pases esos códigos a la persona que va a editar el sitio.

## GitHub

1. Entra a https://github.com/settings/security
2. En «Two-factor authentication», pulsa Enable.
3. Elige una app de códigos (o una llave) y guarda los códigos de respaldo.
4. Qué debes ver: la página dice que la verificación en dos pasos está activada.

## Cloudflare

1. Entra a https://dash.cloudflare.com/profile/authentication
2. Activa two-factor authentication.
3. Guarda los códigos de respaldo.
4. Qué debes ver: el estado en Authentication queda en activado.

Esta cuenta es la dueña de `madihub.com` y `madihub.app`. La persona del sitio no necesita entrar aquí: Pages publica desde GitHub.

## Supabase

1. Entra a https://supabase.com/dashboard/account/security
2. Activa el segundo factor.
3. Guarda los códigos de respaldo.
4. Qué debes ver: MFA activado en la cuenta.

No hace falta abrir el proyecto de la app para esto. No invites a nadie a Supabase para la página pública.

## Brevo

1. Entra a https://app.brevo.com/profile/information
2. Busca seguridad o two-factor authentication y actívala.
3. Guarda los códigos de respaldo.
4. Qué debes ver: el segundo factor queda encendido en el perfil.

La página pública no usa Brevo. El registro TXT que ya está en `madihub.com` se queda como está.
