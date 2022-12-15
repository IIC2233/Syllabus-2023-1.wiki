# Interfaces de Desarrollo

> Basado en el tutorial para IIC2233 (semestre 2015-2) por Patricio López Juri ([@mrpatiwi](https://github.com/mrpatiwi)) y actualizado (semestre 2020-2) por Dante Pinto [@Drpinto1](https://github.com/Drpinto1)).

Ante cualquier duda o problema con la instalación, haz click [aquí](https://github.com/IIC2233/syllabus/issues/new?labels=Setup&body=-%20**Sistema%20Operativo%3A**%0A-%20**Programa%20a%20instalar%3A**%0A%0A-%20Foto%20del%20error%3A%0A%0A-%20Descripción%20del%20problema%3A) para crear una _issue_ en el foro del curso, indicándonos en el título tu sistema operativo y el programa que intentas instalar y explicando, en la descripción, tu problema con el mayor detalle posible.

Probablemente en el curso de _Introducción a la Programación_ aprendieron a utilizar IDLE o HackerRank para programar en Python, sin embargo, para este curso estas herramientas no serán suficientes, pues necesitarán escribir una gran cantidad de líneas de código, distribuídas en múltiples archivos, para cada programa que creen. Por lo anterior, necesitarán instalar una interfaz de desarrollo ([IDE](https://en.wikipedia.org/wiki/Integrated_development_environment)) que les ayude a programar, ejecutar y _debuggear_ sus códigos de manera más eficiente.

Existe una gran cantidad de opciones para editores de texto e interfaces de desarrollo, pero los profesores del curso (en conjunto con los ayudantes jefes), eligieron tres de las mejores opciones; a continuación, puedes encontrar una acotada lista de ventajas y desventajas de cada una de ellas, junto con sus respectivos tutoriales de instalación. Para hacerte una mejor idea de las diferencias entre cada editor, te recomendamos instalar más de uno, y quedarte con el que más te guste, sin embargo las 3 opciones ofrecen una gran cantidad de paquetes (con los que comenzarás a familiarizarte en este tutorial) y facilidad para programar en muchos lenguajes además de python, por lo que si encuentras uno que te acomode, podrás mantenerlo para tus demás cursos de computación.

<!-- ######################################################################################################## -->
<!-- ########################################### SUBLIME #################################################### -->
<!-- ######################################################################################################## -->

## [Sublime Text 3](https://www.sublimetext.com/)

### Ventajas:
* Es la opción más rápida y ligera de esta lista, por lo anterior probablemente sea la mejor opción para computadores antiguos o lentos.
* Maneja de mejor manera los archivos extremadamente grandes.
* La versión gratuita contiene todas las funcionalidades del programa.

### Desventajas:
* Es un software de pago, por lo que ocasionalmente aparecerá una notificación invitando a comprar el programa.
* La ejecución de código Python directamente desde el editor no funciona correctamente con los _input_ de texto de Python.

### Instalación
#### Windows & macOS
Puedes descargar el instalador desde la página oficial de sublime text [aquí](https://www.sublimetext.com/3)

#### Linux

* Distribuciones Debian-Like:

  `wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | sudo apt-key add -`

  `sudo apt-get install apt-transport-https`

  `echo "deb https://download.sublimetext.com/ apt/stable/" | sudo tee /etc/apt/sources.list.d/sublime-text.list`

  `sudo apt-get update`

  `sudo apt-get install sublime-text`

* Distribuciones Arch-Like:

  `curl -O https://download.sublimetext.com/sublimehq-pub.gpg && sudo pacman-key --add sublimehq-pub.gpg && sudo pacman-key --lsign-key 8A8F901A && rm sublimehq-pub.gpg`

  `echo -e "\n[sublime-text]\nServer = https://download.sublimetext.com/arch/stable/x86_64" | sudo tee -a /etc/pacman.conf`

  `sudo pacman -Syu sublime-text`


### Configuración
Puedes agregar funcionalidades a ST3 instalando diferentes paquetes. Para hacer lo anterior, debes abrir el programa (puedes hacerlo desde la terminal con el comando `subl`) y seguir los siguientes pasos:

* Presiona `Ctrl + Shift + P` (`Cmd + Shift + P` en macOS) para abrir la paleta de comandos.
* Escribe o pega en la barra de texto `Package Control: Install Package` y presiona `Enter` para instalar el administrador de paquetes.
* Lo primero que instalaremos será un _linter_, lo que corresponderá a un paquete que revisará que la sintaxis de los códigos esté correcta, para esto debemos abrir la paleta de comandos (`Ctrl + Shift + P`), entrar al administrador de paquetes (`Package Control: Install Package`) y e instalar `SublimeLinter-pycodestyle` (haciendo doble clic en el paquete o seleccionándolo y presionando `Enter`).
* Luego de lo anterior, instalaremos un paquete que nos permitirá corregir automáticamente el estilo de nuestros códigos, para hacer esto debemos seguir las mismas instrucciones que en el paso anterior, pero esta vez instalando `AutoPEP8`.
* Finalmente, para que los dos paquetes anteriores funcionen correctamente debemos instalar el ```pycodestyle```, para ello debemos ejecutar lo siguiente en la terminal o línea de comandos: ```pip3 install pycodestyle```

<!-- ######################################################################################################## -->
<!-- ########################################### VSCode ##################################################### -->
<!-- ######################################################################################################## -->


## [Visual Studio Code](https://code.visualstudio.com/)

### Ventajas:
* Es la opción más personalizable de esta lista en términos de apariencia.
* Tiene integrado un _debugger_, que puede ser muy útil. 

### Desventajas:
* La terminal que se abre al ejecutar un programa puede no encontrarse en el directorio correcto, causando que el programa ejecutado falle.
* Inicialmente la gran cantidad de opciones en pantalla pueden ser intimidantes para un nuevo usuario.
* Por defecto, el _linter_ no se ejecuta automáticamente, lo que puede ser molesto si está aprendiendo las reglas de PEP8.

### Instalación
#### Windows, Linux & macOS
Puedes descargar el instalador desde la página oficial de VSCode [aquí](https://code.visualstudio.com/Download)

### Configuración
Al igual que en el caso de Sublime, puedes agregar funcionalidades a VSC instalando diferentes paquetes y extensiones. Para hacer lo anterior, debes abrir el programa (puedes hacerlo desde la terminal con el comando `code`) y seguir los siguientes pasos:

* Presiona `Ctrl + P` para ejecutar un comandos.
* Escribe o pega en la barra de texto `ext install ms-python.python` y presiona `Enter` para instalar la extensión de Python.
* Teniendo la extensión, puedes seleccionar tu versión de Python en la barra de estado (sector inferior izquierdo)
* Presiona `Ctrl + Shift + P` para abrir la paleta de comandos.
* Escribe o pega el comando `Python: Select Linter` y selecciona `pycodestyle`
* Luego del paso anterior, aparecerá una notificación indicando que `pycodestyle` no se encuentra instalado, por lo que debes seleccionar `instalar`.
* Finalmente, crea un nuevo archivo Python y selecciona la versión de python que deseas utilizar (3.7.x); ahora, cada vez que guardes un archivo, se ejecutará el Linter y te mostrará tus errores de formato.


## Otras

Existen otras interfaces de desarrollo comunes, además de las dos mencionadas, sin embargo a lo largo de los distintos semestres del curso hemos tenido problemas concretos con varias de ellas. Dicho esto, puedes usar la interfaz que prefieras, sin embargo, el equipo docente **no se hará responsable** y probablemente **no pueda asistirte si tienes problemas** con una interfaz distinta de las mencionadas.

Algunas interfaces notables, que se han usado en versiones anteriores del curso, son:

* Atom
* PyCharm
* Vim

<!-- ######################################################################################################## -->
<!-- ########################################### ATOM ####################################################### -->
<!-- ######################################################################################################## 

## [Atom](https://atom.io/)

### Ventajas:
* El paquete `teletype` de Atom, es el preferido por mucha gente al momento de editar código simultáneamente en equipo.
* Es un software _Open Source_.
* Tiene herramientas de GitHub integradas, sin embargo, no te recomendamos hacer uso de estas hasta que ya tengas un conocimiento más avanzado de _Git_. 

### Desventajas:
* Es el más lento de los editores de la lista.
* Existe un _bug_ asociado al _linter_ de Atom, que genera molestas alertas que, hasta la fecha de creación de este tutorial, no ha sido arreglado.

### Instalación
#### Windows

Descarga [el instalador más reciente](https://github.com/atom/atom/releases/latest) disponible.

Personalizando Atom:
```
echo "Para avisarnos y corregirnos el código"
pip install --upgrade pylint pep8 flake8

echo "Lo integramos con Atom"
apm install linter linter-pylint linter-pep8 linter-flake8

echo "Para poder ejeutar código"
apm install script

echo "Para autocompletar mientras programamos"
apm install autocomplete-python

echo "Embellecedor de código cada vez que guardamos"
pip install --upgrade autopep8
apm install atom-beautify
```

#### macOS

Descarga [el instalador más reciente](https://github.com/atom/atom/releases/latest) disponible.

Si tienes `brew` disponible:
```
brew cask install atom
```

Personalizando Atom:
```
# Para avisarnos y corregirnos el código
pip3 install --upgrade pylint pep8 flake8

# Lo integramos con Atom
apm install linter linter-pylint linter-pep8 linter-flake8

# Para poder ejecutar código
apm install script

# Para autocompletar mientras programamos
apm install autocomplete-python

# Embellecedor de código cada vez que guardamos
pip3 install --upgrade autopep8
apm install atom-beautify
```

#### Linux

* Si tienes una distribución Debian-*Like*: Sigue las instruccíones del [repositorio oficial](https://github.com/atom/atom#debian-linux-ubuntu)
* Si tienes una distribución Arch-*Like*: 
```
yaourt -S atom-editor
```

Personalizando Atom:
```
# Para avisarnos y corregirnos el código
sudo pip3 install --upgrade pylint pep8 flake8

# Lo integramos con Atom
sudo apm install linter linter-pylint linter-pep8 linter-flake8

# Para poder ejeutar código
sudo apm install script

# Para autocompletar mientras programamos
sudo apm install autocomplete-python

# Embellecedor de código cada vez que guardamos
sudo pip3 install --upgrade autopep8
sudo apm install atom-beautify
```
-->

<!-- 
OLD SUBLIME TUTORIAL: 

### Configuración de usuario
Para efectos de este curso, PEP8 nos dice que debemos utilizar como máximo 80 caracteres por línea, por lo que debemos ir a `Preferences -> Settings` y modificar el archivo de la derecha que se llama `Preferences.sublime-settings--User` y pegar el siguiente `JSON`:

```JSON
{
    "ignored_packages":
    [
        "Vintage"
    ],
    "theme": "Adaptive.sublime-theme",
    "rulers": [80],
    "translate_tabs_to_spaces": true,
}
```
Guardando el archivo al cerrarlo.

### Instalación de Anaconda
`Anaconda` es un paquete extremadamente útil que nos permite autocompletar las funciones, documentación y nos destaca errores entre otras cosas. Para instalarlo simplemente debemos abrir el instalador de paquetes con apretando en Windows y Linux:

`Ctrl + Shift + P`

Mientras que se debe apretar lo siguiente en MacOS:

`Cmd + Shift + P`

Hacer enter en `Package Control: Install Package` y buscar `Anaconda`, al cual finalmente le damos enter para instalar el paquete.

Adicionalmente, queremos utilizar un linter que no es el de `Anaconda`, por lo que desactivaremos el que viene con este paquete, yendo a `Preferences->Package Settings->Anaconda->Settings--User` y pegamos el siguiente JSON:

```JSON
{
    "anaconda_linting": false
}
```
Guardando el archivo al cerrarlo.

### Linters
Para poder hacer uso de los linters en Sublime se debe instalar el paquete `SublimeLinter` de la misma manera que se instaló `Anaconda`. Luego de esto, debemos instalar `SublimeLinter-pycodestyle` en la consola de comandos (Terminal o Cmd) mediante el siguiente comando:

```
pip3 install pycodestyle
```

### Auto PEP8
Finalmente, el último paquete que queremos agregar es un autocorrector de PEP8, por lo que debemos instalar el paquete `AutoPEP8` de la misma manera que instalamos `Anaconda`. Para hacer uso de este paquete simplemente debemos presionar `Ctrl + Shift + 8` tanto en Windows como en MacOS y Linux, lo cual formateará nuestro código en la mayor medida posible para cumplir con los estándares de PEP8. -->