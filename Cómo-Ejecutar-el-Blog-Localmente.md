El blog corre utilizando un programa llamado [Jekyll](https://jekyllrb.com), que es el que se encarga de compilar todos los artículos y convertirlos a HTML.

Como lo más probable es que la mayoría de nuestros usuarios usen Windows, esta guía está escrita para ellos.

# Instalar Ruby

Jekyll utiliza el lenguaje de programación [Ruby](https://www.ruby-lang.org/es/), así que el primer paso será descargar los instaladores e instalar el motor de Ruby.

[Descargar instalador de Ruby](https://rubyinstaller.org)

En el menú de descargas, asegúrate de descargar de la sección llamada "With DevKit" (con el kit de desarrollo). Además, verás archivos para diferentes tipos de procesadores (arm, x64, x86, etc). Si tienes un procesador Intel o similar de 64 bits, descarga el x64. Si tienes un procesador Intel, pero no estás seguro de si es de 64-bits, puedes descargar el x86. Descarga ARM solo si tu procesador es un ARM.

Asegúrate de escoger todas las casillas cuando el instalador te pregunte qué deseas instalar.

Al final, el instalador te preguntará si deseas correr "ridik install". Debes escoger esa casilla y ejecutar el final del instalador.

Cuando el instalador te pregunte cuáles opciones del kit de desarrollo instalar, las opciones predeterminadas funcionarán siempre que incluyan `MSYS2` y `MINGW` (Lo comprenderás cuando el instalador te lo pregunte). Este componente del instalador contiene compiladores y otros programas necesarios para que Jekyll pueda compilar el sitio web.

# Instalar Jekyll

Cuando el instalador termine, busca en el menu de windows por un programa llamado CMD, que es la línea de comandos del sistema. Abre el programa y escribe el siguiente comando para instalar Jekyll

```text
gem install jekyll bundler
```

Una vez que el programa esté instalado puedes verificar la instalación corriendo el comando:

```text
jekyll -v
```

# Descargar Github Desktop

A fin de poder subir los cambios que realices al sitio web, necesitarás Github Desktop, una aplicación que te permite subir y descargar archivos directamente del repositorio de la asociación.

[Descargar Github Desktop](https://desktop.github.com/download/)


