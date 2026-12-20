# Para streamers y mods

## Crear tu canal (solo el streamer, una vez)
1. Entra con Twitch en la página: https://doomsama.github.io/Bingo-s-streamers/
2. Pulsa **Crear mi canal**.
3. Aparecerá la pestaña **Mod** junto a **Mi cartón**.

Tu link para viewers es: `https://doomsama.github.io/Bingo-s-streamers/?c=TU_USUARIO_DE_TWITCH`

## Panel de Mod

**Formato y patrón.** Elige 5x5 o 3x9 y el patrón de la ronda. *Cambiar de formato reinicia la ronda.*

**Aprobar frases de viewers.** Si está en **sí**, las frases que escriban los viewers quedan en **Por aprobar** hasta que las aceptes (**Aprobar**) o las rechaces (✕).

**Generador de frases.** Agrega frases sugeridas al pool: **Generar 10 al azar** o **Agregar todas**. No borra ni duplica las que ya agregaron los viewers. También puedes escribir tus propias frases. Las sugerencias cambian según el idioma de la página.

**Frases y votos.**
- Ves cuántos votos tiene cada frase.
- **Aceptar** confirma que pasó. **Quitar** deshace la confirmación.
- **✕** retira la frase del pool.

**Nueva ronda.** Borra cartones, votos, frases cantadas y ganadores. **Se conservan** los perfiles y el pool de frases, y a cada participante se le suma una ronda jugada.

## Moderación
Filtros automáticos, modo protegido, palabras prohibidas, bloqueos, confirmación de ganadores, reportes y registro de acciones: mira la guía de [[Moderacion]].

## Moderadores
En la sección **Moderadores** del panel:
- **Agregar mod:** escribe el usuario de Twitch y pulsa **Agregar mod**. La persona tendrá acceso al panel cuando inicie sesión en la página.
- **Moderador principal:** solo el **streamer** puede nombrar moderadores principales (**Agregar como principal**), hasta **10**.
- **Quitar mods (✕):** pueden hacerlo el **streamer** y los **moderadores principales**. Solo el streamer puede quitar a un moderador principal.

> **Importante:** la API de Twitch no permite saber quién es "Lead Moderator" en tu canal, así que la página no puede detectarlo sola. Los moderadores principales se nombran dentro de la propia página, aunque ya lo sean en Twitch. Los mods tampoco se importan de Twitch: hay que agregarlos aquí.

## Overlay para OBS
1. En la pestaña **Mod**, en **Link del overlay para OBS**, pulsa **Copiar**. Solo lo ven el streamer y los moderadores principales.
2. En OBS: **Fuentes → + → Navegador** (Browser Source). Pega el link en **URL**. Como punto de partida, usa ancho `700` y alto `800`, y ajusta a tu escena.
3. El fondo es transparente. Se actualiza solo cada pocos segundos.

El overlay muestra el patrón, la **última frase confirmada**, las que ya pasaron, las que están en votación y el ganador.

**El link es privado.** Lleva un código aleatorio: quien lo tenga puede ver tu overlay, así que no lo muestres en pantalla ni lo compartas. Si se filtra, pulsa **Generar link nuevo**: el anterior deja de funcionar y tendrás que actualizar OBS. Para el overlay en inglés, el link termina en `&lang=en`.

## Branding (imágenes propias)
En **Mod → Branding** (streamer y moderadores principales) pega los links de tus imágenes y pulsa **Guardar**. Se ven dentro de **tu canal**; las pantallas de inicio siempre muestran el branding de la página.

| Imagen | Tamaño | Notas |
|---|---|---|
| **Header** | 1600×400 px | PNG, JPG o WebP, idealmente bajo 500 KB. En celular se recorta un poco por los lados: pon lo importante al centro. |
| **Logo** | 512×512 px | PNG con fondo transparente. También sale en el overlay. |

Acepta un link `https://…` a una imagen. Déjalo vacío para quitarla.

---
Volver al [[Home]] · [[Privacidad y seguridad]] · [[Problemas frecuentes]]