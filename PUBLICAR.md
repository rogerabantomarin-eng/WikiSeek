# Publicar en wikiseek (2 minutos, desde la tablet)

No hay que tocar el menú, ni la portada, ni `CITATION.cff`, ni ramas. Solo crear
un archivo de texto y darle a **Commit changes**. GitHub hace el resto.

## El enlace directo (guárdalo en favoritos)

**Artículo nuevo:**
<https://github.com/rogerabantomarin-eng/wikiseek/new/main/fuentes>

**Subir un archivo (PDF, imagen):**
<https://github.com/rogerabantomarin-eng/wikiseek/upload/main/documentos>

Esos dos enlaces abren el editor **ya dentro de la carpeta correcta**. No hay que
buscar menús ni escribir rutas.

## Los pasos

1. Abre el enlace de «Artículo nuevo».
2. En el campo del nombre escribe: `mi-articulo.md` (sin espacios, en minúsculas).
3. Pega el texto. Si quieres título, resumen y fecha bonitos, empieza con este bloque:

   ```markdown
   ---
   titulo: Efectos adversos extrapiramidales y síndrome neuroléptico maligno
   categoria: Temas
   resumen: Una frase que resuma el artículo.
   menu: Extrapiramidales
   fecha: 2026-12-04
   ---

   Primer párrafo…
   ```

   Si no pones el bloque, funciona igual: el título será el nombre del archivo.
4. Baja del todo y pulsa **Commit changes**; en la ventana que sale, otra vez
   **Commit changes**.
5. Espera 1–2 minutos y recarga la web. Ya está publicado.

## Si algo no aparece

- **Actions** (pestaña del repositorio) → el trabajo «Publicar artículos» debe
  estar en verde. Si está en rojo, ábrelo: el mensaje dice qué archivo falló.
- En la tablet, si no ves los botones, activa **«Sitio de escritorio»** en el menú
  del navegador.

## Qué hace el robot

Al guardar un archivo en `fuentes/`, el flujo de GitHub ejecuta `scripts/generar.py`,
que crea `articulos/<nombre>.html`, añade la tarjeta en la portada, el enlace en el
menú lateral, la entrada del buscador y la línea del sitemap. Los artículos que ya
existen no se tocan.
