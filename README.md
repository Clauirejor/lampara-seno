# Lámparas de comedor impresas en 3D

- **Lámpara Seno**: dos ondas de luz desfasadas que suben y bajan con motor. Maqueta: https://clauirejor.github.io/lampara-seno/
- **Ondas en el agua**: tres anillos hexagonales escalonados, fijos. Maqueta: https://clauirejor.github.io/lampara-seno/ondas/

## Lámpara Seno

Lámpara de comedor hecha con impresión 3D. Tiene dos ondas de luz LED desfasadas y sube y baja con un motor escondido en una caja del techo.

**Maqueta 3D interactiva:** https://clauirejor.github.io/lampara-seno/

![Vista previa](esquema/vista_previa_lampara.png)

## Qué hay en el repositorio

| Carpeta | Contenido |
|---|---|
| `index.html` | Maqueta 3D: los mecanismos de pared, la subida y bajada, la vista por dentro, el despiece y la lista de piezas |
| `descargas/piezas.enc` | STL y generadores, cifrados (AES-256). Se descargan desde la web con contraseña: pídesela al autor |
| `esquema/` | Esquema eléctrico completo (PDF, PNG y SVG) |
| `GUIA-MONTAJE.md` | Cantidades a imprimir, ajustes, montaje y lista de compra |
| `vendor/` | three.js r128, para que la web funcione sin depender de servidores externos |

## Ondas en el agua

Todo está en la carpeta `ondas/`: la maqueta (`index.html`), el esquema eléctrico (`esquema/`), la guía (`GUIA-ONDAS.md`) y las piezas cifradas (`descargas/ondas.enc`), que se abren con la misma contraseña.

## Aviso

La parte de 230 V tiene que cumplir el REBT. Si no la haces con seguridad, que la conecte un electricista.
