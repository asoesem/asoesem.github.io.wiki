El blog tiene soporte para escribir expresiones matemáticas usando LaTeX. Tanto para expresiones en línea como en modo deplegable se debe escribir el código LaTeX entre dos signos de dólar: `$$latex$$`.

# Modo en Línea

Para expresiones en línea, simplemente se integra el código LaTeX en la misma redacción del párrafo. Para expresiones en línea, simplemente se escribe el código LaTeX en una línea separada.

Por ejemplo, el modo en línea sería algo así:

```markdown
Recordemos que el Teorema de Pitágoras establece que $$a^2 + b^2 = c^2$$.
```

> Recordemos que el Teorema de Pitágoras establece que $$a^2 + b^2 = c^2$$.

# Modo en Desplegable

Mientras que el modo deplegable luce algo así:

```markdown
Recordemos que el Teorema de Pitágoras establece que:

$$a^2 + b^2 = c^2$$
```

> Recordemos que el Teorema de Pitágoras establece que:
>
> $$a^2 + b^2 = c^2$$

# Ecuaciones Numeradas

Si se desea enumerar las ecuaciones, se deben utilizar los tradicionales entornos `begin{equation}`, `\begin{gather}`, `begin{align}`

```markdown
Recordemos que el Teorema de Pitágoras establece que:

$$\begin{equation}a^2 + b^2 = c^2\end{equation}$$
```

> Recordemos que el Teorema de Pitágoras establece que:
>
> $$\begin{equation}a^2 + b^2 = c^2\end{equation} \qquad (1)$$

# MathJax

La implementación actual de LaTeX del sitio web está basada en la librería de JavaScript llamada [MathJax][0]. La librería tiene soporte para las funciones más populares de LaTeX, pero tiene soporte para un numeroso, pero limitado, número de paquetes.

Ver listado de [comandos soportados][1].

A manera de ejemplo, consideremos los comandos `cancel` y `cancelTo`, ambos del paquete de LaTeX llamando [cancel][2]. Dicho paquete está soportado por MathJax, y para usarlo se debe importar usando el comando `\require`, antes de usar el comando, como se muestra a continuación.

```markdown
$$\require{cancel}$$
```

Luego, podrás utilizar el comando donde lo necesistes en tus expresiones de LaTeX:

```text
$$\frac{2 \times \cancel{3}}{\cancel{3}} = 2$$
```

```math
\frac{2 \times \bcancel{3}}{\bcancel{3}} = 2
```

# Documentación Adicional

El soporte de LaTeX en el sitio de asoesem.org está implementado con la librería MathJax, enconces, consulta la [documentación oficial][1] para más detalles.

[0]: https://docs.mathjax.org/en/latest/
[1]: https://docs.mathjax.org/en/latest/input/tex/macros/index.html
[2]: http://mirrors.ctan.org/macros/latex/contrib/cancel/cancel.pdf