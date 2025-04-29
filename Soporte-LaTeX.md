El blog tiene soporte para escribir expresiones matemáticas usando LaTeX. Tanto para expresiones en línea como en modo deplegable se debe escribir el código LaTeX delimitado entre dos signos de dólar: `$$ $$`. Si los colocas en medio de tu texto, será una expresión en línea, si los colocas en una línea aparte será modo desplegable.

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

Nótese que se deja una línea vacía antes de la expresión delimitada de LaTeX. El resultado luce de la siguiente manera:

> Recordemos que el Teorema de Pitágoras establece que:
>
> $$a^2 + b^2 = c^2$$

# Expresiones multilínea

En ciertas ocasiones puede ser útil desarrollar una expresión matemática que ocupa múltiples lineas. Para tal propósito puedes usar `\begin{aligned} \end{aligned}`, que servirá para expresiones multilínea que se puede alinear en algún punto.

```text
$$\begin{aligned}
\cos(43^{\circ}) &= \dfrac{a}{27^{\circ}} \\
27^{\circ}\cos(43^{\circ}) &= a
\end{aligned}$$
```

El punto de alineamiento se define con el ámpersand `&`. Un retorno de carro (o una nueva línea) se define con dos líneas invertidas `\\`.

```math
\begin{aligned}
\cos(43^{\circ}) &= \dfrac{a}{27^{\circ}} \\
27^{\circ}\cos(43^{\circ}) &= a
\end{aligned}
```

Si necesitas dejar más espacio entre dos líneas, puedes configurar el tamaño del espacio al definir el retorno de carro, por ejemplo `\\[10pt]` dejára 10 puntos antes de escribir la siguiente línea.

# Ecuaciones

Los entornos `equation` y `equation*` en LaTeX, que forman parte del paquete `amsmath`, se utilizan para mostrar una ecuación. En el caso de `equation`, la ecuación será numerada, mientras que si usas `equation*` su numeración se suprime.

```markdown
Recordemos que el Teorema de Pitágoras establece que:

$$\begin{equation}
   a^2 + b^2 = c^2
\end{equation}$$
```

Que luce como:

```math
\begin{equation}
   a^2 + b^2 = c^2 \qquad (1)
\end{equation}
```

# Múltiples ecuaciones centradas

Los entornos `gather` y `gather*` en LaTeX, que forman parte del paquete `amsmath`, se utilizan para mostrar un grupo de ecuaciones. Su propósito principal es centrar cada línea del grupo de ecuaciones de forma independiente. En el caso de `gather`, cada ecuación será numerada, mientras que si usas `gather*` su numeración se suprime.

```text
$$\begin{gather}
  a^2 + b^2 = c^2 \\
  x^2 + b^2 = 1
\end{gather}$$
```

Que luciría como:

```math
\begin{gather}
  a^2 + b^2 = c^2 \qquad (1) \\
  x^2 + b^2 = 1   \qquad (2)
\end{gather}
```

# Ecuación Larga

Que puede definir usando el entorno `equation` en combinación con el entorno `split`:

```tex
$$\begin{equation}
    \begin{split}
        a^2 = b^2 + c^2 - 2bc \cdot \cos(\alpha) \\
        a^2 + 2bc \cdot \cos(\alpha) = b^2 + c^2 \\
        2bc \cdot \cos(\alpha) = b^2 + c^2 - a^2 \\
        \cos(\alpha) = \frac{b^2 + c^2 - a^2}{2bc}
    \end{split}
\end{equation}$$
```

Que luciría de la siguiente manera:

```math
\begin{equation}
    \begin{split}
        a^2 = b^2 + c^2 - 2bc \cdot \cos(\alpha) \\
        a^2 + 2bc \cdot \cos(\alpha) = b^2 + c^2 \\
        2bc \cdot \cos(\alpha) = b^2 + c^2 - a^2 \\
        \cos(\alpha) = \frac{b^2 + c^2 - a^2}{2bc}
    \end{split} \qquad (1)
\end{equation}
```

# Múltiples ecuaciones alineadas

Se pueden definir usando los entornos `align` y `align*`. De nuevo, con `align` las ecuaciones son numeradas, con `align*` no.

El siguiente ejemplo muestra un sistema de ecuaciones alineado en el igual:

```text
$$\begin{align}
  2x + 3y &= 7 \\
  x - y   &= 1
\end{align}$$
```

El punto de alineamiento se define con el ámpersand `&`. Un retorno de carro (o una nueva línea) se define con dos líneas invertidas `\\`. Además, si necesitas dejar más espacio entre dos líneas, puedes configurar el tamaño del espacio al definir el retorno de carro, por ejemplo `\\[10pt]` dejára 10 puntos antes de escribir la siguiente línea.

Que luce de la siguiente manera

```math
\begin{align}
  2x + 3y &= 7  \qquad (1) \\
  x - y   &= 1  \qquad (2)
\end{align}
```

De nuevo, si se desea enumerar la totalidad de la ecuación en vez de cada línea, se puede combinar con `split`, y si no se desea numeración del todo, se puede usar `align*`.

# Etiquetar y referenciar ecuaciones

También es posible etiquetar una ecuación con el comando `\label` y referenciarla luego en el texto con el comando `\eqref`. El siguiente ejemplo es una demostración.

```text
$$
\begin{equation} \label{eq:pitagoras}
  a^2 + b^2 = c^2
\end{equation}
$$

La ecuación $$\eqref{eq:pitagoras}$$ demuestra que...
```

Que luce como:

```math
\begin{equation}
  a^2 + b^2 = c^2 \qquad (1)
\end{equation}
```

> La ecuación (1) demuestra que...

# Paquetes soportados

La implementación actual de LaTeX del sitio web está basada en la librería de JavaScript llamada [MathJax][0]. La librería tiene soporte para las funciones más populares de LaTeX, pero tiene soporte para un numeroso, pero limitado, número de paquetes.

Ver listado de [comandos soportados][1].

Con la configuración actual del sitio, los paquetes [ams][3], [newcommand][4], [require][5], [autoload][6], [configmacros][7], y [noundefined][8], se cargan de forma predeterminada. Las extensiones restantes (excepto física y colorv2) se cargan automáticamente cuando es necesario, o puedes usar el comando `\require` para cargar cualquiera de ellas explícitamente.

A manera de ejemplo, consideremos los comandos `cancel` y `cancelTo`, ambos del paquete de LaTeX llamando [cancel][2]. Dicho paquete está [soportado por MathJax][9], y para usarlo se debe importar usando el comando `\require`, antes de usar el comando, como se muestra a continuación.

```markdown
$$\require{cancel}$$
```

Luego, podrás utilizar el comando donde lo necesites en tus expresiones de LaTeX:

```text
$$\frac{2 \times \cancel{3}}{\cancel{3}} = 2$$
```

# Configuración MathJax

La configuración actual del MathJax del sitio web de la asoesem se encuentra en el archivo [_layouts/default.html](https://github.com/asoesem/asoesem.github.io/blob/main/_layouts/default.html#L30)

Al día de hoy se conserva, mayoritariamente, la configuración predeterminada con algunas personalizaciones menores.

```js
<script>
    MathJax = {
      tex: {
        tags: 'ams'
      },
      svg: {
        fontCache: 'global'
      },
    };
</script>
```

# Documentación adicional

El soporte de LaTeX en el sitio de asoesem.org está implementado con la librería MathJax, entonces, consulta la [documentación oficial][1] para más detalles.

[0]: https://docs.mathjax.org/en/latest/
[1]: https://docs.mathjax.org/en/latest/input/tex/macros/index.html
[2]: http://mirrors.ctan.org/macros/latex/contrib/cancel/cancel.pdf
[3]: https://docs.mathjax.org/en/latest/input/tex/extensions/ams.html#tex-ams
[4]: https://docs.mathjax.org/en/latest/input/tex/extensions/newcommand.html#tex-newcommand
[5]: https://docs.mathjax.org/en/latest/input/tex/extensions/require.html#tex-require
[6]: https://docs.mathjax.org/en/latest/input/tex/extensions/autoload.html#tex-autoload
[7]: https://docs.mathjax.org/en/latest/input/tex/extensions/configmacros.html#tex-configmacros
[8]: https://docs.mathjax.org/en/latest/input/tex/extensions/noundefined.html#tex-noundefined
[9]: https://docs.mathjax.org/en/latest/input/tex/extensions/cancel.html#cancel