# Panel de administración: todavía no

Este repositorio no lleva el panel. No se crea otro repositorio todavía.

Cuando de verdad haga falta un panel web, será otro proyecto, con estas reglas:

- Repositorio privado distinto, tampoco el de la app (`madihub-app`).
- Dirección prevista: `admin.madihub.app`.
- Cloudflare Access delante: la página pide un correo autorizado antes de mostrarse. No queda abierta en internet.
- Entra con una cuenta de administrador, igual que el administrador del celular. La clave secreta `service_role` no va en el navegador.
- Quien edite el panel no es dueño del proyecto de Supabase.
- Primero se prueba en un proyecto de prueba, no con las personas reales.
- Tú aceptas los cambios antes de publicarlos.

Hasta entonces no se toca Supabase, ni Brevo, ni `madihub.app` para este trabajo.
