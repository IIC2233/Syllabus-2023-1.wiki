## Preparando Instalación

En caso de contar con un computador Mac con procesador Apple M1 o superior (M1Pro, M1Ultra o M2), la instalación de PyQt5 defiriere a la instalación original ya que algunas librerías utilizadas para la instalación, no soportan la arquitectura ARM de estos chips.


El primer paso para instalar esta librería, es ir a `Aplicaciones` >> `Utilidades`, una vez aquí debes clonar *(copiar y pegar)* la aplicación `Terminal` y colocarle algún nombre que te permita identificar la nueva terminal. En la siguiente imagen aparece una referencia de como debería verse este proceso.

<img src="https://lh3.googleusercontent.com/drive-viewer/AJc5JmT2--tr1Zplmh43Bx36xf0ZtgXeGXuwwYjChwvC4tnx9Du2iGYrpvjTQ9SATqkheYPYp7brujE=w3024-h1614" width="500">

---
**:warning: Importante:** Antes de continuar,  asegúrate que la aplicación Terminal esté completamente cerrada.

---

Con la nueva terminal, debes hacer *click derecho* e ir a `Obtener información`, acá aparecerá esta ventana y debes asegurarte que la casilla `Abrir con Rosetta` esté marcada. En caso de que no tengas Rosetta instalado, puedes seguir [esta guía](https://support.apple.com/es-cl/HT211861) de Apple.

Una vez listo puedes cerrar esta ventana y utilizar la terminal normalmente. Esta nueva terminal puede acceder a todos los programas que la otra terminal tenía acceso. (Ver [consideración muy importante](#bangbang-consideración-muuuuuy-importante) para mayor información)

<img src="https://lh3.googleusercontent.com/drive-viewer/AJc5JmTCIgrYsK5x8N4F1Z1T6z11pNvNq92gC7-jE7R9N4kpEbvY4D3r6ERW9GS_AOcBbyNsD8uocGE=w3024-h1614" width="250" >

## Instalando PyQt5

Con la nueva terminal lista, deberá abrirla y seguir los pasos para instalar PyQt5 indicados en [Softwares Obligatorios](/wiki/software-obligatorio#pyqt5httpspypiorgprojectpyqt5) :
Brew nos dará una mano (el archivo es pesado y toma un tiempo en instalarse):

```
brew install pyqt5 --with-python3
```

Sin embargo, si el método no parece funcionar, siempre puedes intentar abrir la terminal y ejecutar:

```
pip3 install pyqt5
```


### Configuración de PyQt5

Para verificar que la librería se instaló correctamente, puedes crear un nuevo archivo python e importarla con la siguiente línea:

```python
import PyQt5
```

## :bangbang: Consideración muuuuuy importante

Esta nueva terminal que utilizamos para instalar PyQt5 utiliza `Rosetta` para su funcionamiento. En términos simples, permite que los programa (o librerías) no adaptados para procesadores ARM puedan funcionar de igual forma traduciendo sus instrucciones. Mayor información [aquí](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment).

PyQt5 y cualquier otro programa o librería instalados a través de la terminal con Rosetta, **solo  estarán disponibles mediante esta terminal**. Lo que quiere decir que si utilizas tu terminal original e intentas revisar si PyQt5 está instalado, obtendrás un error.

:bulb: Por lo anterior, las tareas o cualquier programa que utilice PyQt5 **deberán ser ejecutadas a través de la nueva terminal** y no con la terminal original, ni la terminal de VSCode.
