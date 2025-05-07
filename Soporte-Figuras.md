El sistema soporta la inclusión de figuras con su respectiva leyenda que pueden ser referenciadas posterior a su creación.

# Crear una Figura

Para crear una figura se utiliza el siguiente comando en el texto del artículo:

```text
{% figure [caption:"Título de la Figura"] label:etiqueta %}
Contenido de la figura (markdown)
{% endfigure %}
```

# Referenciar una Figura

Una vez creada, una figura puede ser debidamente referenciada utilizando su etiqueta utilizando el comando:

```text
{% figref etiqueta %}
```

# Ejemplo de Uso

El siguiente es un ejemplo concreto en donde se crea una figura alrededor de una imagen, se titula "Círculo unitario" y se le asigna una etiqueta `unit-circ` que se utiliza para referenciarla luego.

```markdown
{% figure caption:"Círculo unitario" label:unit-circ %}
![Círculo unitario]({{site.baseurl}}/images/unit-circ.png)
{% endfigure %}

En la {% figref unit-circ %} se puede ver que...
```

El comando `figref` nombrará la figura por número y creará un enlace a la misma.
