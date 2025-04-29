El blog tiene soporte para escribir expresiones matemáticas usando LaTeX. Tanto para expresiones en línea como en modo deplegable se debe escribir el código LaTeX entre dos signos de dólar: `$$latex$$``.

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

# Documentación Adicional

El soporte de LaTeX en el sitio de asoesem.org está implementado con la librería MathJax, enconces, consulta la [documentación oficial](https://docs.mathjax.org/en/latest/) para más detalles.

Ver listado de [comandos soportados](https://docs.mathjax.org/en/latest/input/tex/macros/index.html).