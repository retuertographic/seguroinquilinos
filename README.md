# Seguro para inquilinos — Retuerto y Asociados

Web nicho de Retuerto y Asociados, Correduría de Seguros, centrada **exclusivamente en el seguro para inquilinos**.
Copia parcial de la web matriz ([retuertoyasociados.com](https://retuertoyasociados.com), repositorio `rya`):
misma estética, distribución y maquetación (mismo `assets/styles.css`, `site.js`, cabecera, menú y pie).

## Qué es propio de esta web y qué enlaza a la matriz

- **Propio**: la portada (`index.html`), orientada al seguro para inquilinos, con formulario de presupuesto del CRM,
  y el **blog** (`blog/` + `_actualidad/`), con artículos solo sobre el seguro para inquilinos.
- **Enlaza a la matriz**: todo lo demás (elementos del menú, enlaces del pie, Conócenos, Asistencia, diccionario,
  páginas legales, versión EN…). Para no duplicar contenido, esos enlaces apuntan a `site.matriz`
  (`_config.yml`), salvo «Inicio» y «Blog», que son de esta web.

## Blog: añadir o programar artículos

- Un archivo Markdown por artículo en `_actualidad/`, con nombre `AAAA-MM-DD-slug.md` y este front matter:

  ```yaml
  ---
  title: "Título para Google | Retuerto y Asociados"
  description: "Resumen de 1-2 frases."
  date: 2027-03-05            # día de publicación
  permalink: /blog/slug/
  imagen: "seguro-inquilinos" # foto de assets/img: <imagen>-400/800.webp y <imagen>-cab-768/1280/1920.webp
  imagen_alt: "Descripción de la foto"
  posicion: "50% 50%"         # encuadre de la foto de cabecera (opcional)
  titulo: "Título visible del artículo"
  ---
  ```
- Los artículos con fecha futura no se publican hasta su día (`future: false`): la tarea diaria
  `.github/workflows/publicar-articulos.yml` reconstruye la web cuando toca. La portada («Lo último en nuestro Blog»),
  el blog, el sitemap, `llms.txt` y el feed RSS se actualizan solos.
- Para enlazar a otro artículo: `{% include enlace.html a="slug" t="texto" %}` (si aún no está publicado, queda como texto).
- La categoría por defecto es «Seguro para inquilinos» y la plantilla es `_layouts/articulo.html` (cabecera con foto,
  fecha, botones de compartir y llamada a la acción).

## Publicación

- GitHub Pages (Deploy from a branch). Sin dominio propio: https://retuertographic.github.io/seguroinquilinos/
- Con dominio propio: crear el archivo `CNAME` y cambiar `url` y `baseurl` en `_config.yml`.
- Probar en local: `jekyll build` (Jekyll 3.10, como GitHub Pages) o `bundle exec jekyll serve` con la gema `github-pages`.
