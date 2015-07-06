_Esta página es una introducción a las funciones básicas de VisiCut. Para su instalación y configuración, lea [Instalando VisiCut](https://github.com/BCN3D/BCN3D-VisiCut/wiki/Instalando-Visicut)._

Cuando abres VisiCut esto es lo primero que se ve.

![](http://gdurl.com/YqVL)

###Escogiendo un archivo y tipo de material

1, Navega a `File<Open...` y escoge cualquier archivo compatible con VisiCut (discutido [aquí](https://github.com/BCN3D/BCN3D-VisiCut/wiki/Archivos-compatibles)). También puedes importar varios archivos a la vez y ahorrar tiempo.

2, En la esquina derecha superior, selecciona el material que estas usando junto a el espesor (en mm).

![](http://gdurl.com/s650)

![](http://gdurl.com/t24F)

Escogiendo el material y el espesor correcto cambia los valores de poder y velocidad a los que están guardado en su configuración de VisiCut.

###Cambiando la posición, ángulo y tamaño de la imagen

1, Haz clic en la imagen para cambiar la posición y un clic adicional para cambiar el angulo.

2, Arrastra desde las esquinas o los lados para cambiar el tamaño.

![](http://gdurl.com/dJid)

![](http://gdurl.com/tqLD)

3, Navega a la pestaña de `Position` para cambiar los valores en absolutos.

![](http://gdurl.com/Ef-K)

![](http://gdurl.com/AK-7)

La Ignis está programada con la esquina de arriba a la izquierda como el cero , o `Reference Point`, **esta opción no la cambies.**

###Mapping

El mapping determina cuales partes del archivo son cortadas, marcadas o grabadas.

1, Haz clic en el archivo para escoger su mapping.

2, Abre la pestaña de `Mapping` y el menú desplegable con todas las opciones disponible. 

![](http://gdurl.com/Whwp)

3, Escoge entre:

`One profile for everything`

La opción más sencilla, escoge entre cortar, marcar, o grabar y lo aplica a todo el archivo.

`Saved mapping`

Estas opciones son mappings avanzados que se han guardado en VisiCut. Un ejemplo puede ser cortar azul, grabar negro y marcar rojo. Para crear uno nuevo, usa `Advanced mapping...` o `Map by single property...` y para borrar, lea [Edit Default Mappings...](https://github.com/BCN3D/BCN3D-VisiCut/wiki/Configuraci%C3%B3nes#edit-default-mappings).

`Map by single property...`

Genera un mapping a basa de características del archivo como color o geometría. Nota que no todo tipo de archivo funciona con esta opción (para más información haz clic [aquí](https://github.com/BCN3D/BCN3D-VisiCut/wiki/Archivos-compatibles)).

`Advanced mapping...`

Genera un mapping a base de capas en el archivo.

4, Verifica la vista previa del mapping generada en el área de trabajo. Es posible que VisiCut no lea su archivo correctamente y produzca algún error.

Cuando VisiCut abre algunos archivos SVG para cortar, puede que detecte solo el perímetro del dibujo y no los detalles de adentro. Causa que al tratar de cortar o marcar un dibujo como este:

![](http://gdurl.com/blVh)

Se vea así:

![](http://gdurl.com/XOb5)

Para arreglar esto, haz clic en el botón de configuración de mapping.

![](http://gdurl.com/Xz9S)

Si la opción de `Use outline` está marcada, cámbiala y luego oprima `Save`.

![](http://gdurl.com/Xb1P)

![](http://gdurl.com/jgDE)

Por fin, el archivo se debería ver así:

![](http://gdurl.com/FBly)

###Usando la Ignis

1, Por último, manda el archivo para ser cortado, marcado o grabado a la Ignis haciendo clic en el botón de `Execute`.

![](http://gdurl.com/ZZc2)

2, Ahora el archivo debería estar cargado en la Ignis, oprima el joystick para empezarlo y ya está!