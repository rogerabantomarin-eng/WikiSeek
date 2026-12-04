# Cómo publicar en WikiSeek (versión fácil)

**Solo hay que hacer una cosa: crear un archivo de texto aquí, en `fuentes/`.**

GitHub hace el resto solo: genera la página del artículo, la tarjeta de la
portada, el enlace del menú, la entrada del buscador y el `sitemap.xml`.

## Los tres pasos, desde el teléfono

1. En el repositorio, pulsa **Add file → Create new file**.
2. Escribe el nombre, por ejemplo `efectos-extrapiramidales.md`, pega el texto
   (formato de abajo) y pulsa **Commit changes**.
3. Espera uno o dos minutos y recarga la web. Ya está publicado.

No hay que tocar `index.html`, ni el menú, ni `CITATION.cff`, ni ramas.

## Formato

Copia este bloque y cámbialo. Lo único obligatorio es el título; si no pones
cabecera, se usa el nombre del archivo como título.

```markdown
---
titulo: Efectos adversos extrapiramidales y síndrome neuroléptico maligno
categoria: Temas
tipo: Artículo
resumen: Una frase que resuma el artículo; es lo que se ve en la portada y en Google.
menu: Extrapiramidales
fecha: 2026-12-04
etiquetas: EPS, NMS, antipsicóticos
---

Primer párrafo del artículo. Los párrafos se separan con una línea en blanco.

## Un apartado

El texto normal. Se puede usar **negrita**, *cursiva* y [enlaces](https://ejemplo.org).

- Una lista con guiones
- Otro punto

1. Una lista numerada
2. Segundo punto

> Una cita o un resumen destacado.

## Referencias

- Autor. *Título*. Revista. Año;volumen:páginas. doi:...
```

### Campos de la cabecera

| Campo | Para qué sirve | Valores |
|---|---|---|
| `titulo` | Título del artículo | texto libre |
| `categoria` | Dónde aparece en el menú y en la portada | `Temas`, `Fármacos`, `Nootrópicos`, `Referencia` |
| `tipo` | Etiqueta pequeña | `Artículo`, `Informe`, `Índice` |
| `resumen` | Frase de la tarjeta y de Google | una o dos frases |
| `menu` | Texto corto del menú lateral | 1–4 palabras (opcional) |
| `fecha` | Fecha que se muestra | `AAAA-MM-DD` (opcional) |
| `etiquetas` | Palabras del buscador | separadas por comas (opcional) |

## Reglas de la casa

- Un archivo, un tema.
- Las referencias van al final, con DOI cuando exista.
- Nada de datos de pacientes: ni iniciales, ni fechas, ni lugares reconocibles.

## Si algo sale mal

- Abre la pestaña **Actions** del repositorio y mira el último trabajo
  «Publicar artículos». Si está en rojo, el mensaje dice qué archivo falló.
- GitHub guarda cada cambio: **History** → elige la versión anterior → **Revert**.
