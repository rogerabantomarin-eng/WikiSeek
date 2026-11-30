# Cómo publicar un artículo nuevo (5 minutos, sin ayuda de nadie)

Esta es la receta corta. La guía completa —crear la cuenta, activar el sitio, comprobar— está en
[`GUIA-GITHUB.md`](GUIA-GITHUB.md).

## 1. Prepara el archivo

1. Copia `articulos/_plantilla.html` y renómbralo con el nombre del artículo, sin espacios ni tildes:
   `articulos/ansiedad-social.html`.
2. Ábrelo con cualquier editor de texto (Notepad, VS Code, incluso el Bloc de notas) y cambia:
   - El `<title>` y la `<meta name="description">`.
   - `<h1>`, `lede` y `art-meta` (fecha, número de palabras).
   - El contenido dentro de `<div class="prose">`.
3. Guarda.

## 2. Enlázalo en dos sitios

**a) La barra lateral de la propia página**: en el bloque «Temas», añade

```html
<li><a href="ansiedad-social.html">Ansiedad social</a></li>
```

**b) La portada** (`index.html`, en la raíz): copia una tarjeta existente y cámbiale el enlace, el título y la descripción:

```html
<a class="card" href="articulos/ansiedad-social.html" data-cat="temas" data-title="Ansiedad social">
  <span class="card-cat">Temas</span>
  <h2>Ansiedad social</h2>
  <p>Una frase que describa el artículo.</p>
  <span class="card-meta">1.200 palabras · Artículo</span>
</a>
```

## 3. Súbelo a GitHub

1. Entra en `github.com/TU-USUARIO/wikiseek`.
2. **Add file → Upload files**.
3. Arrastra el archivo nuevo (y, si tocaste la portada, también `index.html`).
4. Abajo, escribe qué cambiaste y pulsa **Commit changes**.
5. Espera de uno a dos minutos. Recarga la web con `Ctrl + F5`.

## 4. Comprueba

- Abre `https://TU-USUARIO.github.io/wikiseek/` y busca el artículo en la portada.
- Entra al artículo y comprueba que el menú y el pie funcionan.
- Si algo se ve mal, no entres en pánico: GitHub guarda cada cambio. **History** → elige la versión anterior → **Revert**.

## Reglas de la casa

- Un archivo, un tema. Si el artículo crece, se parte en dos.
- Las referencias van al final, con DOI cuando exista.
- Nada de datos de pacientes: ni iniciales, ni fechas, ni lugares reconocibles.
- Si el artículo contradice algo ya publicado, se dice en el texto y se enlaza.
