# Problemas frecuentes

| Qué pasa | Qué hacer |
|---|---|
| `invalid client` al iniciar sesión | El Client ID o el Client Secret de Twitch en Supabase no coinciden con los de tu app de Twitch. Verifica que el tipo de cliente sea **Confidential** y pega de nuevo ambos valores. |
| El login no regresa a la página | Revisa **Authentication → URL Configuration** en Supabase: la dirección de la página debe estar como **Site URL** y en **Redirect URLs** (con `**` al final). |
| "No pude leer tu canal" | Falta correr el parche de permisos de lectura (`bingo-parche-permisos.sql`). |
| Overlay: "link inválido o renovado" | El link se regeneró o está mal copiado. Copia el link actual desde el panel Mod. |
| Mis imágenes no aparecen | Revisa el nombre exacto (distingue mayúsculas), que estén en la carpeta principal y espera uno o dos minutos tras subirlas a GitHub. |
| "Esa frase no está permitida" | La frase tiene un link, un correo, un @usuario, un teléfono o una palabra prohibida del canal. Escríbela de otra forma. |
| "Llegaste al límite de frases por ahora" | Hay un máximo de 3 frases por hora y una cada 15 segundos. Espera un poco. |
| "Modo protegido" | El streamer o un mod congeló las frases y los cartones nuevos. Vuelve a intentarlo más tarde. |
| Mi bingo no sale en pantalla | Un mod debe **confirmar** al ganador primero. |
| No puedo votar | Primero debes **bloquear** tu cartón, y solo se votan frases de tu cartón que aún no estén confirmadas. |
| El pool está vacío | Un mod debe usar el **Generador de frases** o agregar frases a mano. Los viewers también pueden escribir las suyas. |
| Dejó de responder después de días sin uso | En el plan gratis de Supabase un proyecto puede pausarse por inactividad. Reactívalo desde su panel. |

---
Volver al [[Home]]