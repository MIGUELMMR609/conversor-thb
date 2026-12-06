# Euro ⇄ Bat

Conversor EUR ⇄ THB para el móvil. Sitio estático (sin servidor) desplegado en Render como *Static Site*.

- Tipo de cambio: referencia del BCE vía https://api.frankfurter.dev/v1/latest?from=EUR&to=THB (CORS abierto, sin clave).
- Sin conexión usa el último tipo guardado en el móvil.
- Se puede añadir a la pantalla de inicio del iPhone (Safari → Compartir → Añadir a pantalla de inicio).

Render: Static Site, publish directory `.`, sin build command.
