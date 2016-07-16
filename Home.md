Para exportar la aplicación web a Android se han seguido los siguientes pasos.
La instalación de Cordova está documentada en su página web: https://cordova.apache.org/docs/en/latest/guide/cli/index.html

En primer lugar, se ha creado un proyecto Cordova y se ha configurado para Android.

```
$ cordova create appCordova com.AppCessibleTour AppCessibleTour

$ cd appCordova

$ cordova platform add android --save
```
Como este proyecto está hecho en Polymer, ya tenemos instalado bower y creado un fichero __bower.json__. Sin embargo, la aplicación Cordova está vacía y necesita de ese fichero. Así que es necesario hacer `bower init` dentro de la carpeta __www__ del proyecto Cordova. Los comandos serían los siguientes:

```
$ cd www

$ bower init
```

Una vez creado este fichero se abre el que teníamos en nuestro proyecto Polymer y se copian las dependencias. De esta forma, solo con hacer `bower install` se descargarían todos los componentes que tenemos en el proyecto y se instalarían dentro de la carpeta bower components dentro de www.

Dentro de la carpeta www debe ir el código fuente de la aplicación web que queremos que Cordova transforme en una aplicación Android.

Una vez llegados hasta aquí, se puede compilar la aplicación Cordova para tener una primera versión de la aplicación móvil. Para ello el comando es el siguiente:
