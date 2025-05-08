El blog corre utilizando un programa llamado [Jekyll](https://jekyllrb.com), que es el que se encarga de compilar todos los artículos y convertirlos a HTML.

Como lo más probable es que la mayoría de nuestros usuarios usen Windows, esta guía está escrita para ellos.

# Instalar Ruby

Jekyll utiliza el lenguaje de programación [Ruby](https://www.ruby-lang.org/es/), así que el primer paso será descargar los instaladores e instalar el motor de Ruby.

[Descargar instalador de Ruby](https://rubyinstaller.org)

La version recomendada es la 3.1.x.

En el menú de descargas, asegúrate de descargar de la sección llamada "With DevKit" (con el kit de desarrollo). Además, verás archivos para diferentes tipos de procesadores (arm, x64, x86, etc). Si tienes un procesador Intel o similar de 64 bits, descarga el x64. Si tienes un procesador Intel, pero no estás seguro de si es de 64-bits, puedes descargar el x86. Descarga ARM solo si tu procesador es un ARM.

Asegúrate de escoger todas las casillas cuando el instalador te pregunte qué deseas instalar.

Al final, el instalador te preguntará si deseas correr "ridik install". Debes escoger esa casilla y ejecutar el final del instalador.

Cuando el instalador te pregunte cuáles opciones del kit de desarrollo instalar, las opciones predeterminadas funcionarán siempre que incluyan `MSYS2` y `MINGW` (Lo comprenderás cuando el instalador te lo pregunte). Este componente del instalador contiene compiladores y otros programas necesarios para que Jekyll pueda compilar el sitio web.

# Instalar Jekyll

Cuando el instalador termine, busca en el menú de Windows por un programa llamado CMD o Línea de Comandos del Sistema. Simplemente abre el menu de Windows y escribe `cmd` para localizar el programa. Abre dicho programa y escribe el siguiente comando en la línea de comandos para instalar Jekyll:

```text
gem install jekyll bundler
```

Una vez que el programa esté instalado, puedes verificar la instalación exitosa corriendo el comando:

```text
jekyll -v
```

Verás una salida como:

> jekyll 4.4.1

Indicando la versión del programa Jekyll que acabas de instalar.

# Descargar Github Desktop

A fin de poder subir los cambios que realices al sitio web, necesitarás Github Desktop, una aplicación que te permite subir y descargar archivos directamente del repositorio de la asociación, más específicamente del repositorio que contiene el sitio web de ASOESEM.

[Descargar Github Desktop](https://desktop.github.com/download/)

Cuando Github Desktop corra te va a pedir tus credenciales de Github y una vez adentro, te va a preguntar cuál repositorio de código deseas descargar. Escoge el repositorio de asoesem de entre la lista de repositorios para ser clonado localmente en tu computadora.

## Clonar el Repositorio de Asoesem

Cuando Github Desktop te pregunte donde deseas clonar el repositorio, asegúrate de escoger una ruta lo más corta posible, idealmente que no tenga espacios en blanco en su nombre. Por ejemplo, el directorio "C:\repositorios" es un buen lugar para clonar repositorios, por su nombre corto y sencillo.

Si lo haces así, el repositorio del sitio web quedará en la ruta:

```txt
C:\repositorios\asoesem.github.io
```

# Ejecutar Jekyll

Ahora que ya tienes el repositorio descargado, puedes regresar a tu linea de comandos de Windows y vas a ejecutar el siguiente comando para ubicarte el directorio en donde clonaste el repositorio de asoesem.

```txt
cd C:\repositorios\asoesem.github.io
```

El comando `cd` significa "cambiar directorio". Una vez ubicados en el directorio en donde está el código del sitio web, debes correr el siguiente comando para construir el sitio la primera vez:

```
ridk enable
bundle install
```

Este comando instalará los componentes especiales de jekyll que el sitio de la asoesem está usando, como el soporte de APA, el soporte para figuras, y algunos otros.

Una vez que este comando haya completado la configuración inicial del sitio web, podrás ejecutar un servidor con el sitio web localmente mediante correr el siguiente comando:

```txt
set JEKYLL_ENV=development
bundle exec jekyll serve --watch --force_polling
````

Este comando convierte tu computador en un servidor de jekyll que servirá el sitio web de la asociación localmente. Podrás acceder al sitio si vas a tu navegador de internet a la dirección:

```txt
http://127.0.0.1:4000/
```

La opción `—watch` nos asegura que con solo cambiar algún artículo en el directorio `_posts` el sitio se actualizará de inmediato y con solo refrescar tu navegador verás los cambios reflejados de inmediato.

Todos estos cambios solo serán visibles localmente en tu computador, y no subirán al repositorio oficial a menos que así se lo solicites a Github Desktop.

# Descargar Visual Studio Code

Para editar los archivos de markdown se recomienda descargar [Visual Studio Code](https://code.visualstudio.com/download), que es un moderno editor de código que permite editar archivos de este tipo con mucha facilidad.

# Sincronizar Repositorio

Puedes usar la aplicación de Github Desktop para sincronizar tus archivos con el repositorio. Si haces cambios, puedes subir esos cambios al repositorio y si otras personas han hecho cambios al repositorio los puedes descargar localmente por medio de descargar la última versión del código.