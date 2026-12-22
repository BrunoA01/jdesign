# jdesign.ar

Catálogo de carteras en 3D. Es una web estática que se aloja con GitHub Pages.

- **Web para clientes:** https://brunoa01.github.io/jdesign/
- **Panel para cargar carteras:** https://brunoa01.github.io/jdesign/#panel (pide una clave)

## Archivos

- `index.html`: la página, el visor 3D y el editor.
- `catalogo.json`: marca, contacto y resumen de cada cartera.
- `carteras/`: un archivo por cartera, con sus fotos y accesorios.
- `three.min.js`: biblioteca 3D (three.js 0.159.0, licencia MIT).

El panel guarda haciendo commits en `main` con una clave de GitHub limitada a este repositorio. La clave queda solo en el navegador de quien la usa: nunca hay que subirla acá. Antes de cambiar algo a mano, traé los últimos cambios.
