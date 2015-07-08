La IGNIS tiene tres modos de funcionamiento: cortar, marcar y grabar. La siguiente tabla muestra algunos materiales con sus capacidades correspondiente.

Material      | Cortar | Marcar | Grabar
:--- | :---: | :---: | :---:
Carton (7 mm) | X | X | X
Caucho (0,5 mm) | X | X | 
Madera (5 mm) | X | X | X
Metacrilato (3 mm) | X | X | X
Papel | X | X | 

Para una lista completa y actualizada, haz clic [aquí](https://github.com/BCN3D/BCN3D-VisiCut/wiki/%C2%BFQu%C3%A9-materiales-se-pueden-cortar,-marcar-o-grabar%3F).
##Cortar

El láser sigue un trazado de lineas vectorial y traspasa por completo el material. Abajo hay piezas de un cubo que han sido cortadas y luego ensambladas.

![Las piezas cortadas](http://gdurl.com/A73J)

![El cubo ensamblado](http://gdurl.com/lOHP)

Cortando deja un borde quemado en el material que se reduce cuando encuentras los mejores valores de poder y velocidad.

![](http://gdurl.com/3yjH)

##Marcar

Básicamente lo mismo que el corte, pero sin traspasar el material. Deja un marcado de lineas en la superficie.

![](http://gdurl.com/iC3Y)

##Grabar

Convierte una imagen en un mapa de bits y la graba en la superficie.

![](http://gdurl.com/484v)

![](http://gdurl.com/WaQe)

El DPI, o puntos por pulgadas (dots per inch), determina la resolución de la imagen que se corta, marca o graba. Cuando se corta o marca el valor original de VisiCut es 500, mientras con grabados es 200. Cambiando estos números, además de cambiar la resolución, cambia la potencia y la velocidad necesaria. Esto se debe al láser estar disparando una cantidad diferente de puntos y calentando el material diferentemente. En general, si subes el DPI debes bajar el poder pero la cantidad no siempre es exacta u obvia. Si subes el DPI (puntos por pulgada) puedes aumentar la resolución pero alargas el tiempo de trabajo.