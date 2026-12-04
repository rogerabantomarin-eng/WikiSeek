# Cómo publicar en WikiSeek (3 pasos, desde el teléfono)

Ya no hay que tocar `index.html`, ni el menú, ni `CITATION.cff`, ni ramas.
Escribe un archivo de texto en `fuentes/` y GitHub hace el resto solo.

## 1. Crear el archivo

En el repositorio: **Add file → Create new file**.
Nombre, por ejemplo: `efectos-extrapiramidales.md`.

## 2. Pegar el texto

Copia el bloque de abajo, cámbialo y pégalo. Lo único obligatorio es el título;
si no pones cabecera, se usa el nombre del archivo como título.

```markdown
---
titulo: Efectos adversos extrapiramidales y síndrome neuroléptico maligno
categoria: Temas
tipo: Artículo
resumen: Una frase que resuma el artículo; aparece en la portada y en Google.
menu: Extrapiramidales
fecha: 2026-12-04
etiquetas: EPS, NMS, antipsicóticos
---

Primer párrafo. Los párrafos se separan con una línea en blanco.

## Un apartado

Texto normal, con **negrita**, *cursiva* y [enlaces](https://ejemplo.org).

- Una lista
- Otro punto

> Una cita o un resumen destacado.

## Referencias

- Autor. *Título*. Revista. Año;volumen:páginas. doi:...
```

## 3. Guardar y esperar

**Commit changes**. En uno o dos minutos, GitHub habrá creado la página del
artículo, la tarjeta de la portada, el enlace del menú, la entrada del buscador
y el `sitemap.xml`. Recarga la web con `Ctrl + F5`.

## Qué hace exactamente

El archivo `.github/workflows/publicar.yml` se dispara cuando cambia algo en
`fuentes/` y ejecuta `scripts/generar.py`, que:

1. convierte el Markdown en `articulos/<nombre>.html` con la plantilla;
2. añade la tarjeta en la portada;
3. añade el enlace en el menú lateral de todas las páginas;
4. actualiza el buscador (`assets/search-data.js`) y `sitemap.xml`.

Los artículos que ya existen **no se regeneran**: conservan su diseño. Solo se
crean los nuevos. Si algún día quieres rehacer uno desde su Markdown, bórralo
primero (`articulos/<nombre>.html`) y el siguiente commit lo vuelve a crear.

## Si sale mal

- **Actions** → último trabajo «Publicar artículos». En rojo, el registro dice
  qué archivo falló.
- **History** → versión anterior → **Revert**.
- Si el trabajo no se ejecuta, revisa **Settings → Actions → General**:
  «Workflow permissions» debe permitir *Read and write*.
