# Contexto del proyecto

Proyecto personal de Ana Paula (Santa Fe, Argentina). Hace CrossFit y una rutina de fuerza de
piernas de 2 días por semana. Esta app es su guía de movilidad para usar en el celular en el box.

## Idioma y tono
- Todo el contenido en español rioplatense (voseo: "hacé", "llevá", "apoyá").
- Tono directo, claro, como un entrenador par. Nada de emojis.

## Estructura
- `index.html`: la app completa. HTML + CSS + JS inline, sin dependencias ni build.
  - Los datos están en el array `Z` dentro del `<script>`: una entrada por zona
    (`id`, `name`, `color`, `time`, `when`, `lead`, `ex`, `tips`).
  - Cada ejercicio en `ex` es `[nombre, dosis, cómo hacerlo, búsqueda en inglés, id de YouTube]`.
    La búsqueda en inglés arma el link a Google Imágenes. El id de YouTube se reproduce
    embebido en un `<dialog>` dentro de la página (vacío = sin botón de video).
  - La zona activa se refleja en el hash de la URL (`#lumbar`, `#cuadriceps`, `#munecas`, `#rodilla`, `#completo`).
  - Timer: `tparse` lee la dosis ("2×30 seg por lado", "5 min", "1 min de pausa") y arma series,
    lados y descanso. Si la dosis no tiene "seg" ni empieza con "N min", no aparece el botón Timer.
    Al terminar suena, vibra y marca el ejercicio como hecho.
  - Los ejercicios hechos se guardan en `localStorage` con la clave `mov-done` (solo en ese navegador).
- `vercel.json`: config mínima para hosting estático.
- `docs/rutina-piernas.md`: la rutina de fuerza de piernas (contexto para futuras páginas).
- `extras/Rutina_piernas_Ana_Paula.xlsx`: la planilla de la rutina de piernas.

## Reglas para cambios
- Mantener mobile-first: tiene que verse bien a 360px, botones de al menos 44px.
- Mantener modo claro y oscuro (`light-dark()` en `:root`).
- Escapar cualquier texto que se inserte en HTML (ya existe la función `esc`).
- Si se agregan imágenes propias, guardarlas en `/img` y referenciarlas por ruta relativa.

## Ideas pendientes (si Ana las pide)
- Agregar fotos o GIFs propios por ejercicio en lugar de links a búsquedas.
- Sumar la rutina de piernas (Día A / Día B) como otra sección, con los kilos por semana.
- Sincronizar los "Hecho" entre dispositivos (requiere backend, por ejemplo Vercel KV o Supabase).

## Deploy
`npx vercel --prod` desde la raíz, o push a GitHub con el proyecto conectado en Vercel.
