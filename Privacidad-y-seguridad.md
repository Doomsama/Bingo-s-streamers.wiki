# Privacidad y seguridad

- El **login** lo maneja Twitch a través de Supabase. La página **nunca ve tu contraseña**.
- Tu **correo** queda solo en el sistema de login, no en las tablas del juego, y nadie más lo ve.
- Lo que sí es visible es información pública de Twitch: tu usuario, tu nombre para mostrar y tu avatar.
- Sin iniciar sesión **no se puede leer** el estado de ningún juego (frases, cantadas, ganadores). Quien inicia sesión en un canal puede ver las frases y ganadores de ese canal, porque lo necesita para jugar.
- El overlay se lee solo con su **link secreto** (puedes generar uno nuevo desde el panel de Mod cuando quieras).
- Las reglas del juego (un cartón por persona, cartón bloqueado, quién puede confirmar frases, validación del bingo) las **aplica el servidor**, no el navegador.
- Puedes **borrar tus datos** cuando quieras desde el pie de la página (**Borrar mis datos**). Ver también las [reglas y la política de privacidad](https://doomsama.github.io/Bingo-s-streamers/legal.html).
- Los mods dejan un **registro de acciones** que solo ven el streamer y los moderadores principales, y se conserva 90 días.
- Los ganadores y las frases de viewers solo salen en el overlay después de que un mod los aprueba o confirma. Más detalles en [[Moderacion]].
- Recomendación para quien administra: activa la verificación en dos pasos en Supabase y en GitHub, y nunca publiques la clave `service_role` ni el Client Secret de Twitch.

---
Volver al [[Home]]