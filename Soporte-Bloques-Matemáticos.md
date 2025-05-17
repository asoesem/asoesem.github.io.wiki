El blog soporta la creación de bloques matemáticos para definiciones, axiomas, postulados, teoremas, corolarios, lemas y demostraciones. Estos se desplegarán en la forma de elegantes cajas de colores al mejor estilo del paquete tcolorbox de LaTeX.

* Definiciones usando el bloque `definition`.
* Axiomas usando el bloque `axiom`.
* Postulados usando el bloque `postulate`.
* Teoremas usando el bloque `theorem`.
* Corolarios usando el bloque `corollary`.
* Lemas usando el bloque `lemma`.
* Demostraciones usando el bloque `proof`.

Por ejemplo:

```text
{% theorem title="Teorema de Pitágoras" label=teo-pitag%}
Escribe acá la definición del teorema
{% endtheorem %}
```

También es posible referenciar un bloque previamente creado usando el comando `{% block_ref etiqueta %}`.

Por ejemplo, se puede referenciar el teorema previamente creado de la siguiente manera.

> Considerando la definición del {% block_ref teo-pitag %}, podemos ver que...