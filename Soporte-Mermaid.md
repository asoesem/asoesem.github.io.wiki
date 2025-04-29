Nuestro sitio web soporta la creación de [diagramas mermaid](https://mermaid.js.org/). Para crear un diagrama de mermaid, simplemente se debe colocar los comandos de mermaid dentro del siguiente delimitador:

```text
{% mermaid %}

{% endmermaid %}
```

Mermaid soporta un gran número diferente de diagramas, entre los que se encuentran gráficos de barras, circulares, mapas mentales, diagramas de flujo, de secuencia, de clases, entidad, relación y muchos más.

Consulta la [documentación](https://mermaid.js.org/ecosystem/tutorials.html) para ver más ejemplos. También puedes probar el [editor de diagramas](https://mermaid.live/edit) para ver cómo se ven algunos de estos tipos de diagramas.


# Ejemplo 1: Diagrama Circular

```text
{% mermaid %}
pie title ¿Qué no tiene Voldemort?
         "Amigos" : 2
         "Familia" : 3
         "Nariz" : 45
{% endmermaid %}
```

```mermaid
pie title ¿Qué no tiene Voldemort?
         "Amigos" : 2
         "Familia" : 3
         "Nariz" : 45
```

Ejemplo 2: Mapa Mental

```text
```mermaid
mindmap
  root((Mapa mental))
    Orígenes
      Larga historia
      ::icon(fa fa-book)
      Popularización
      El autor británico de psicología popular Tony Buzan
    Investigación
      Sobre efectividad<br/>y características
      Sobre Creación Automática
        Usoss
            Técnicas creativas
            Plenación estratégica
            Mapeo de argumentos
    Herramientas
      Lápiz y papel
      Mermaid
```

```mermaid
mindmap
  root((Mapa mental))
    Orígenes
      Larga historia
      ::icon(fa fa-book)
      Popularización
      El autor británico de psicología popular Tony Buzan
    Investigación
      Sobre efectividad<br/>y características
      Sobre Creación Automática
        Usoss
            Técnicas creativas
            Plenación estratégica
            Mapeo de argumentos
    Herramientas
      Lápiz y papel
      Mermaid
```