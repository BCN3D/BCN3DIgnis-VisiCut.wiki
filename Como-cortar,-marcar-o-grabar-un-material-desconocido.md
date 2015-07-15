_Cuando uses la Ignis, es posible que las configuraciones de cortar, marcar o grabar guardadas para algún material no funcionen correctamente.  Igual puede que quieras añadir un material o un grosor que [no esta en la biblioteca de materiales](https://github.com/BCN3D/BCN3D-VisiCut/wiki/A%C3%B1adiendo-materiales). Para esto será necesario jugar con los valores de poder y velocidad hasta encontrar una combinación que funcione. No hay ninguna forma sencilla de hallar estos valores pero aquí encontrarás un procedimiento básico con sugerencias para ayudar._

El corte ideal debería ser rápido sin quemar la plancha del material demasiado, pero al menos un poco de quemaduras es imposible evitar.

(1) Luego de [haber creado el listado del material nuevo](https://github.com/BCN3D/BCN3D-VisiCut/wiki/A%C3%B1adiendo-Materiales) en VisiCut, asegura abrir algún archivo con el mapping apropiado que sirva de prueba.  Para esto, el archivo de ejemplo `block.svg` funciona bien.

![](http://gdurl.com/80dQ)

Es simplemente un cuadrado que permite hacer cortes de prueba rápidamente.

(2) Navega a la pestaña de `Laser Settings` y mira los valores de poder y velocidad.

![](http://gdurl.com/ceXW)

![](http://gdurl.com/c-bh)

(3) El resto del proceso depende de como el material responde a los cortes que tratas.

* Si el láser no corta a través del material, sube el poder o baja la velocidad.

* Si el láser quema el material, baja el poder o sube la velocidad.

_Saber si cambiar el poder o la velocidad no es obvio pero ayuda mucho mirar la superficie del material._

Un corte ideal debería dejar un angulo recto en la superficie sin quemar los bordes. En general quieres hacer un corte perfecto lo más rápido posible, por lo cual es preferible subir la velocidad antes de bajar el poder.

![](http://gdurl.com/eKFM)

Una vista por el lado se vería como un rectángulo perfecto.

![](http://gdurl.com/rAH3)

Si el láser ha pasado con demasiado poder produce un angulo en la superficie donde ha quemado más que en el fondo del material. Además quemará los bordes.

![](http://gdurl.com/Ar4Y)

![](http://gdurl.com/uTyi)

En este caso, deberías bajar el poder.

Si no tiene suficiente poder el láser, se quedará el fondo sin cortar.

![](http://gdurl.com/fi9P)

![](http://gdurl.com/Nnuj)

En este caso, deberías subir el poder o bajar la velocidad.

También es posible tener los dos problemas, donde produces el angulo en la superficie pero no cortas el material enteramente.

![](http://gdurl.com/PqXL)

Aquí, deberías bajar la potencia y la velocidad para llegar a un corte perfecto.

(4) Cambia los valores de acuerdo a los resultados de las pruebas y guarda la configuración.

![](http://gdurl.com/nzff)

![](http://gdurl.com/M4d2)

(5) Haz clic en `Execute` y prueba las configuraciones nuevas hasta llegar a una combinación ideal.