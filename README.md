# Movilidad y descarga

Página estática (un solo `index.html`) con rutinas de movilidad para complementar CrossFit:
Lumbar, Cuádriceps, Muñecas, Rodilla (tendón rotuliano) y Cuerpo completo. Cada ejercicio tiene dosis, cómo hacerlo,
video que se reproduce dentro de la página, link a fotos (Google Imágenes), y un check de "Hecho".

## Ver en local
Abrí `index.html` en el navegador. No necesita build ni dependencias.

## Publicar en Vercel
- Con la CLI: `npx vercel` (preview) y `npx vercel --prod` (producción).
- O subilo a un repo de GitHub e importalo en vercel.com → Add New → Project.
  Framework preset: "Other". Sin build command. Output: la raíz.
