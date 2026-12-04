# Guía completa: pasar WikiSeek a tu cuenta personal y mantenerlo tú mismo

Esta guía tiene dos partes.

- **Parte A** se hace **una sola vez**: crear la cuenta personal, publicar el sitio y retirar el antiguo.
- **Parte B** se hace **cada vez** que quieras añadir un artículo o corregir algo.

Todo se hace desde el navegador. No hace falta instalar Git, ni usar la terminal.

---

# Parte A — La mudanza (una vez, 15 minutos)

## A.1 Crear la cuenta personal

1. Entra en <https://github.com/signup>.
2. Correo: `rogerabantomarin@gmail.com` (el que elegiste).
3. Contraseña larga y distinta de las demás. Guárdala en un lugar seguro.
4. **Username**: `rogerabantomarin`. Es público y define la dirección del sitio:
   `https://rogerabantomarin-eng.github.io/wikiseek/`
   Si estuviera ocupado, añade algo corto: `rogerabantomarin-md`, `rabanto-md`. Avísame y actualizo los archivos.
5. Verifica el correo cuando GitHub te escriba.

> Si ya tienes una cuenta personal y solo cambiaste el correo, salta al paso A.2.

## A.2 Crear el repositorio

1. Arriba a la derecha: **+ → New repository**.
2. **Repository name**: `wikiseek` (exacto, en minúsculas).
3. Visibilidad: **Public**.
4. No marques «Add a README» ni nada más.
5. **Create repository**.

## A.3 Subir el sitio

1. En el repositorio vacío, pulsa **uploading an existing file** (o **Add file → Upload files**).
2. Abre la carpeta `wikiseek-personal` en tu computadora y **arrastra su contenido**, no la carpeta:
   `index.html`, `libros`, `articulos`, `documentos`, `assets`, `investigacion`, `metadata`, `fuentes`,
   `sitemap.xml`, `robots.txt`, `.nojekyll`, `CITATION.cff`, `README.md`, `GUIA-GITHUB.md`, `como-publicar.md`.
3. Espera a que terminen de subir los 25 MB (puede tardar varios minutos).
4. Abajo, en «Commit changes», escribe: `Migración a cuenta personal y protocolos de investigación`.
5. **Commit changes**.

> Si el navegador se atora con tantos archivos, sube en dos tandas: primero `libros`, `assets` e `investigacion`; después `documentos`, `articulos` y los archivos sueltos.

## A.4 Activar la web

1. **Settings** (arriba en el repositorio) → menú izquierdo: **Pages**.
2. En «Build and deployment»: **Source: Deploy from a branch**.
3. **Branch: `main`** y carpeta **`/ (root)`**. **Save**.
4. Espera 1–2 minutos y recarga. Arriba aparecerá: «Your site is live at…».
5. Abre `https://rogerabantomarin-eng.github.io/wikiseek/` y comprueba:
   - La portada carga.
   - El menú tiene **Investigación**.
   - `…/investigacion/` lista los tres protocolos y los PDF descargan.

## A.5 Retirar el sitio de la universidad

**Solo cuando el nuevo funcione.** Entra en el repositorio antiguo, el de tu cuenta de la universidad:

- **Opción rápida:** Settings → abajo del todo, **Danger Zone → Delete this repository**. Escribe el nombre para confirmar. El sitio de la universidad deja de existir.
- **Opción conservadora:** Settings → **Change repository visibility → Private**. Con cuenta gratuita eso también apaga el sitio público, y conservas el contenido por si acaso.

## A.6 Limpiar el correo institucional de la cuenta

Si vas a seguir usando la cuenta de la universidad:

1. Entra en `github.com/settings/emails`.
2. **Add email address** → `rogerabantomarin@gmail.com` (o `roabama@gmail.com`).
3. Verifícalo.
4. En la lista, **Set as primary**.
5. Elimina de la lista la dirección institucional (la que empieza por tu usuario de la universidad).

Si no vas a usarla más, con borrar el repositorio (A.5) es suficiente.

## A.7 Comprobar que quedó bien

- [ ] `https://rogerabantomarin-eng.github.io/wikiseek/` responde y se ve la portada.
- [ ] `…/investigacion/` abre y los tres PDF descargan.
- [ ] El menú aparece igual en libros, artículos y documentos.
- [ ] No queda ningún enlace que apunte al sitio antiguo.
- [ ] El sitio antiguo ya no responde.

---

# Parte B — Mantenerlo tú (cada vez)

## B.1 La receta de 5 minutos

Está resumida en [`como-publicar.md`](como-publicar.md). En corto:

1. Copia `articulos/_plantilla.html`, renómbralo y edita el texto.
2. Añade el enlace en la barra lateral (bloque «Temas») y una tarjeta en `index.html`.
3. **Add file → Upload files** en GitHub, arrastra los archivos y haz commit.
4. Espera un minuto y recarga con `Ctrl + F5`.

## B.2 Editar un archivo que ya existe

1. Entra al archivo en GitHub (por ejemplo `articulos/glosario.html`).
2. Icono del **lápiz** (Edit this file).
3. Corrige lo que haga falta.
4. **Commit changes**. Escribe qué cambiaste.

## B.3 Volver atrás si algo se rompe

1. En el repositorio, pestaña **History** (o **Commits**).
2. Entra al commit anterior al error.
3. Copia el contenido del archivo bueno y pégalo en el actual, o usa **Revert** si GitHub te lo ofrece.

## B.4 Añadir un PDF o una imagen

1. **Add file → Upload files**.
2. Arrastra el PDF a la carpeta que corresponda (`documentos/`, `investigacion/protocolos/`).
3. Commit. Enlázalo desde el HTML con `<a href="documentos/mi-informe.pdf">`.

## B.5 Problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| La página da 404 tras activar Pages | Aún no compiló | Espera 2 minutos y recarga |
| Enlaces rotos por mayúsculas | GitHub distingue mayúsculas | Renombra el archivo exactamente como el enlace |
| El sitio se ve viejo | Caché del navegador | `Ctrl + F5` (o recarga forzada en el móvil) |
| Archivos que empiezan por `_` no cargan | Falta `.nojekyll` | Comprueba que `.nojekyll` está en la raíz |
| «File is too large» | Más de 100 MB | Comprime el PDF |

## B.6 Reglas que conviene no romper

- **Nada de datos de pacientes.** Ni iniciales, ni fechas, ni lugares que permitan identificarlos.
- **Un artículo, un archivo.** Si crece, se parte.
- **Referencias al final**, con DOI cuando exista.
- **Si un resultado es negativo, se publica igual.** Es lo que hace creíble lo demás.

---

# Apéndice: si cambias de username

Si al final el usuario de GitHub no es `rogerabantomarin`, hay dos formas de arreglar todas las direcciones:

1. **En Windows**: abre PowerShell en la carpeta y ejecuta
   ```powershell
   .\configurar-url.ps1 -Url "https://TU-USUARIO.github.io/wikiseek"
   ```
2. **A mano**: busca y reemplaza `https://rogerabantomarin-eng.github.io/wikiseek` en los archivos `.html`, `.xml`, `.txt`, `.md` y `.cff`.

Después vuelve a subir los archivos modificados.

---

# Apéndice: qué hay dentro del paquete

| Carpeta / archivo | Contenido |
|---|---|
| `index.html` | Portada con buscador y tarjetas |
| `libros/` | Fichas de los tres libros, portadas y muestras |
| `articulos/` | Artículos, glosario, notas y **`_plantilla.html`** |
| `documentos/` | Informes en PDF, DOCX y TXT |
| `investigacion/` | **Nuevo**: protocolos y convocatoria a residentes |
| `assets/` | Estilos, buscador y recursos |
| `metadata/` | Fichas para ORCID, Google Scholar, tiendas, ISBN |
| `.nojekyll` | Imprescindible: sin él, GitHub oculta parte del contenido |
| `sitemap.xml`, `robots.txt` | Para que Google indexe el sitio |
| `CITATION.cff` | Cómo citar el sitio |
