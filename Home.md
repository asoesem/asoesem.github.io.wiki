¡Bienvenido(a) al wiki de asoesem.org!

* [Crear nuevo autor](crear-autor.md)

Esta guía explicará cómo publicar artículos en el blog.

# Registrar un nuevo autor

Toda persona que vaya a publicar un artículo en el blog debe ser primero registrada como autor por medio de crearle un archivo de markdown (extensión `.md`) con su nombre de usuario en el directorio llamado `_authors`. 

El nombre del archivo seguirá el siguiente patrón:

```text
nombrecorto.md
```

Donde "nombre corto" es el nombre del usuario. Se recomienda usar la primera letra del nombre y su apellido, para evitar conflictos de nombres en el futuro con personas que tengan nombres iguales. Por ejemplo, para una autora llamada María Brenes, su nombre de usuario sería `mbrenes`. 

No use letras tildadas (á,é,í,ó,ú), la letra ñ, o caracteres especiales en el nombre de este archivo. Esto es importante porque el nombre del usuario será parte del URL para acceder a la página del autor. Por ejemplo:

```text
https://asoesem.org/autores/mbrenes
```

Entonces, si el apellido de la persona contiene letras con tilde, reemplácelas por letras sin tilde. O si tiene una letra ñ, reemplácela por una n. Por ejemplo, para el autor llamado Marcos Castañeda define su usuario como `mcastaneda`, y para la autora llamada Laura Víquez, defina su usuario como `lviquez`.

## Frontmatter

El archivo de autor contendrá algunos metadatos en su front matter y una breve descripción del autor. Por ejemplo, el archivo `mbrenes.md` luciría como se muestra a continuación:

```yaml
---
username: mbrenes
name: María Brenes
image: '/images/104.jpg'
---
Investigadora de la Escuela de la Matemática.
```

Donde:

* `username` (requerido): nombre corto del autor. Debe corresponder con el nombre del archivo. Se recomienda usar la primera letra del nombre seguida del apellido.
* `nombre` (requerido): nombre del autor.
* `image` (requerido): fotografía del autor o, en su defecto, alguna clase de avatar que desee usar para representarlo en los artículos. La imagen debe ser de 400 x 400 píxeles.

La descripción se escribe en markdown y debe ser de una sola oración.

# Crear Nuevo Artículo

Todo nuevo artículo debe colocarse en la carpeta llamada `_posts`. El artículo se debe escribir en un archivo en [formato markdown][0], y el archivo debe tener una extensión `.md`. El nombre del archivo debe ser de la siguiente manera:

```text
aaaa-mm-dd-nombre-del-articulo.md
```

Donde:

* `aaaa`: representa cada uno de los dígitos del año (por ejemplo: 2025).
* `mm`: representa los dígitos del mes: `01`-`12.
* `dd`: representa el día del mes: `01`-`31`.
* `nombre-de-artículo`: es el nombre corto del artículo. 

**Recomendaciones para el nombre del artículo:**

Usa solo letras minúsculas de la 'a'-'z'. No use caracteres tildados (á,é,í,ó,ú), ni la letra ñ, ni caracteres especiales o de puntuación, salvo el guion corto, como se ve en el ejemplo.

El siguiente es un ejemplo del nombre de un artículo:

```text
2025-04-25-como-escribir-un-doc-apa-en-latex.md
```

Es importante seguir estos lineamientos porque el nombre del archivo será parte del URL para acceder al artículo una vez publicado en el sitio. Por ejemplo:

```text
https://asoesem.org/articulos/como-escribir-un-doc-apa-en-latex
``` 

Si se usan caracteres especiales o letras con signos de puntuación, este URL, aunque funcionará, se formateará de una forma ilegible para el usuario, que es algo indeseable en el nombre localizador de un artículo del blog.

## Frontmatter

Todo artículo comienza con una sección de metadatos, conocida como el front matter. Esta sección contiene algunos de los siguientes atributos:

* `layout` (requerido): definir su valor como `post` para artículos de blog.
* `title` (requerido): título del artículo tal como aparecerá en el blog.
* `description` (opcional): Una breve descripción del contenido del artículo.
* `date`(requerido): fecha en formato `aaaa-mm-ddTHH:mm:ss-06-00`.
* `author`(requerido): nombre de autor según se definió en el directorio _authors
* `image` (requerido): una imagen de 800x600 píxeles que represente el artículo.
* `tags` (requerido): una lista de etiquetas, separadas por comas, y que representan las categorías del artículo.
* `toc` (opcional): si deseas que el artículo tenga índice de contenidos, define su valor a: true.
* `commissions` (opcional): una lista de comisiones a las que pertenece el artículo.
* `featured` (opcional): si el artículo es destacado (debería aparecer en la página principal de asoesem.org) cambia su valor a: true
* `comments` (opcional): si el artículo debería aceptar comentarios de los lectores, cambia su valor a: true
* `share` (opcional): si el artículo debería mostrar botones para compartir el artículo en redes sociales, cambia su valor a true.
* `video_embed` (opcional): si el artículo es un video de YouTube, en esta propiedad colocas el URL embebible del video.

Omitir los valores opcionales es el equivalente a definirlos como false o como cadenas o listas vacías. Entonces, para las propiedades opcionales, cuando no se necesitan, es mejor no definirlas del todo.

### Ejemplo de front matter

```yaml
---
layout: post
title: Cómo Escribir un Documento APA en LaTeX
description: Guía sobre como escribir documentos en formato APA 7 usando LaTeX.
date: 2025-04-25T16:00:00-06:00
author: edalorzo
image: '/images/61.png'
tags: [apa,latex]
commissions: [cofoma]
featured: true
toc: true
---
```


# Markdown

Todo artículo del blog se escribe en formato [markdown][0]. Consulte la [guía][0] para aprender como formatear el texto de diferentes maneras.

# Soporte LaTeX

El blog tiene soporte para escribir expresiones matemáticas usando LaTeX. Tanto para expresiones en línea como en modo deplegable se debe escribir el código LaTeX entre dos signos de dólar: `$$latex$$``.

Para expresiones en línea, simplemente se integra el código LaTeX en la misma redacción del párrafo. Para expresiones en línea, simplemente se escribe el código LaTeX en una línea separada.

Por ejemplo, el modo en línea sería algo así:

```markdown
Recordemos que el Teorema de Pitágoras establece que $$a^2 + b^2 = c^2$$.
```

> Recordemos que el Teorema de Pitágoras establece que $$a^2 + b^2 = c^2$$.

Mientras que el modo deplegable luce algo así:

```markdown
Recordemos que el Teorema de Pitágoras establece que:

$$a^2 + b^2 = c^2$$
```

> Recordemos que el Teorema de Pitágoras establece que:
>
> $$a^2 + b^2 = c^2$$

Si se desea enumerar las ecuaciones, se deben utilizar los tradicionales entornos `begin{equation}`, `\begin{gather}`, `begin{align}`

```markdown
Recordemos que el Teorema de Pitágoras establece que:

$$\begin{equation}a^2 + b^2 = c^2\end{equation}$$
```

> Recordemos que el Teorema de Pitágoras establece que:
>
> $$\begin{equation}a^2 + b^2 = c^2\end{equation} \qquad (1)$$


# Referencias APA

En el directorio `_bibliography` se pueden definir archivos de fuentes bibliográficas en formato BibTeX. 

Para aprender cómo crear fuentes bibliográficas te recomendamos leer la [Guía de BibTeX](https://bibtex.eu/es/). A continuación se muestra un ejemplo de cómo luce una entrada en el archivo de fuentes bibliográficas en formato BibTeX.

Considere un archivo `referencias.bib` que contiene dos fuentes:

```bibtex
@book{KENNY,
  title={Breve historia de la filosofía occidental},
  author={Kenny, Anthony},
  year={2005},
  publisher={Paidós}
}

@book{STEWART,
  author   = {Stewart, James},
  title    = {Cálculo de una Variable, Trascendentes Tempranas},
  year      = 2018,
  edition   = 8,
  publisher = {Cengage Learning Editores},
  address   = {México D.F.}
}
```    

En este caso, KENNY y STEWART son identificadores de la fuente bibliográfica. La primera entrada corresponde a un libro llamado “Breve historia de la filosofía occidental”, de Anthony Kenny, publicado en el 2005 por el editorial Paidós. Y la segunda entrada es del libro “Cálculo de una Variable, Trascendentes Tempranas” de James Stwewart, publicado en el 2018 por Cenage Learning Editores.

El archivo de fuentes bibliográficas puede contener múltiples entradas como esta, para diferentes tipos de fuentes.

## Paráfrasis 

Al escribir un artículo en markdown, se puede utilizar el comando `{% cite id-ref %}` para referenciar alguna fuente cuyo identificador es `id-ref`.

### Parentética:

```markdown
Se ha demostrado que la comprensión de los conceptos fundamentales del cálculo 
diferencial es crucial para abordar problemas de optimización complejos en 
diversas áreas aplicadas  {% cite STEWART %}
```

### Narrativa

Para crear la cita narrativa, el escritor del artículo mencionará el nombre de la fuente manualmente, y al incluir la referencia adaptará el comando de cita para suprimir al autor.

```markdown
Según Stewart  {% cite ruby -A %}, la comprensión sólida de los conceptos fundamentales del 
cálculo diferencial es indispensable para resolver problemas complejos de 
optimización en diversas aplicaciones.
```

Que produce una salida como:

> Se ha demostrado que la comprensión de los conceptos fundamentales del cálculo  diferencial es crucial para abordar problemas de optimización complejos en diversas áreas aplicadas (Stewart, 2018).

La opción `-A` suprime la inclusión del autor. También se puede especificar como `--suppress_author `

Que produce una salida como:

> Según Stewart (2018), la comprensión sólida de los conceptos fundamentales del  cálculo diferencial es indispensable para resolver problemas complejos de optimización en diversas aplicaciones.

## Cita textual

Para la cita textual, simplemente se debe incluir la referencia a la(s) página(s) en la fuente. 

### Parentética

Por ejemplo:

```markdown
La autora afirma que "la topología proporciona un marco abstracto 
poderoso para entender la continuidad y la convergencia en espacios 
no euclidianos" {% cite GARCIA -l 45 %}.
```

Que produce una salida como:

> La autora afirma que "la topología proporciona un marco abstracto  poderoso para entender la continuidad y la convergencia en espacios 
no euclidianos" (García, 2020, p. 45).

La opción `-l` permite indicar la página o páginas en la fuente. Alternativamente, se puede especificar como `--locator`.

### Narrativa

Por ejemplo:

```markdown
García {% cite GARCIA -A %} señala que "la topología proporciona un marco abstracto  poderoso para entender la continuidad y la convergencia en espacios no euclidianos" (p. 45).
```

Que produce la salida:

> García (2020) señala que "la topología proporciona un marco abstracto poderoso para entender la continuidad y la convergencia en espacios no euclidianos" (p. 45).

## Referencias

Para que se despliegue la lista de obras referenciadas en tu artículo, simplemente coloca el siguiente código en tu artículo, en el punto donde deseas incrustar las referencias.

```text
# Referencias

{% bibliography --cited %}
```

El ejemplo anterior solo incluye obras citadas, y de forma predetermina se buscarán en el archivo `_bibliography/references.bib`. Si deseas citar obras en algún otro archivo dentro del directorio `_bibliography`, puedes pasar un parámetro adicional al comando para indicar cual archivo utilizar para buscar las fuentes.

En el siguiente ejemplo se incluyen referencias bibliográficas que se obtendrán del archivo `_bibligraphy/secundario.bib`.

```text
# Referencias

{% bibliography --file secundario --cited %}
```

También es posible citar fuentes de diferentes archivos. El siguiente ejemplo, cita a Stewart usando un archivo de fuentes llamado `_bibliography/primario.bib`:

```
[...] para abordar problemas de optimización complejos en diversas áreas aplicadas {% cite STEWART --file primario %}
```

# Configuración

TBD

[0]: https://docs.github.com/es/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax