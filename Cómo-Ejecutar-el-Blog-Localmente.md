El blog de ASOESEM corre sobre una plataforma llamada [Jekyll](https://jekyllrb.com). 

Para explicarlo de una forma sencilla, Jekyll es una especie de compilador que toma toda la información de configuración del sitio web, además de los artículos escritos en markdown y crea una versión del sitio en páginas HTML. Estas páginas pueden ser subidas luego a un servidor de Internet para ser servidas a los usuarios alrededor del mundo.

Actualmente Github se responsabiliza del proceso de compilar y desplegar el sitio web en los servidores de Github. No obstante, es perfectamente posible correr el sitio web localmente por medio de descargar las herramientas de compilación de Jekyll.

Esta guía explica como conseguirlo en Windows.

# Instalar Ruby

Jekyll está implementando en el lenguaje de programación [Ruby](https://www.ruby-lang.org/es/). Así que el primer paso consiste en descargar los instaladores de Ruby.

[Descargar instalador de Ruby](https://rubyinstaller.org)

La version recomendada es la 3.1.x. With DevKit, donde "x" es cualquier número que representa el último release de la versión 3.1 (por ejemplo, 3.1.7).

En el menú de descargas, asegúrate de descargar de la sección llamada "With DevKit" (con el kit de desarrollo). El Kit de Desarrollo contiene compiladores adicionales para algunos paquetes especiales que usa Jekyll en blog de ASOESEM.

En la lista de instaladores verás archivos para diferentes tipos de procesadores (arm, x64, x86, etc). Es muy probable que tengas un procesador Intel o similar de 64 bits, entonces descarga el archivo que termina en x64.

Asegúrate de marcar todos las componentes de instalación cuando corras el instalador.

Al final, el instalador te preguntará si deseas correr "ridik install". Debes escoger esa casilla y ejecutar el final del instalador para completar el proceso de instalar el Kit de Desarrollo, lo cual tomará algunos minutos más.

Cuando el instalador te pregunte cuáles opciones del kit de desarrollo instalar (`MSYS2` y `MINGW`), simplemente oprime entrada.

# Instalar Jekyll

Cuando el instalador termine, busca en el menú de Windows por un programa llamado CMD o Línea de Comandos del Sistema. Simplemente abre el menu de Windows y escribe `cmd` para localizar el programa. Abre dicho programa y escribe el siguiente comando en la línea de comandos para instalar Jekyll:

```text
ridk enable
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
bundle install
```

Este comando instalará los componentes especiales de jekyll que el sitio de la asoesem está usando, como el soporte de APA, el soporte para figuras, y algunos otros. Solo necesitarás correrlo la primera vez.

## Ejecutar el Sitio Web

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