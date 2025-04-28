# Administración de Autores

# Crear un nuevo autor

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
