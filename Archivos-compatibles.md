_Aquí se explica que formatos de archivo son compatible con VisiCut, para el procedimiento, lea [Navegando Visicut](https://github.com/diegohuyke/BCN3DCut/wiki/Navegando-Visicut)._

VisiCut puede abrir estos tipos de archivos:

Archivo | Cortar | Marcar | Grabar
:--- | :---: | :---: | :---:
SVG, Parametric SVG | X | X | X
PNG, JPEG, BMP |  |  | X
DXF | X | X | 
EPS | X | X | X
PLF | X | X | X
Inkscape | X | X | X

###SVG, Parametric SVG (imágenes vectoriales)

Puedes cortar, marcar y grabar.

Usando SVG usualmente produce los mejores resultados porque utiliza más detalle en trazados.

VisiCut no puede abrir archivos en SVG con texto, tienes que convertir el texto en curvas antes de abrirlo.

En adición, utilizando formatos SVG puedes definir diferentes preferencias por color RGB.  Por ejemplo, cortar líneas rojas, grabar líneas azules, etc.  Para hacer esto escoge bajo `Mapping<Map by single property...<Map by Color`.  VisiCut puede detectar los colores en el archivo y te deja cambiar la configuración para cada uno.

![](http://gdurl.com/LyBX)

###PNG, JPEG, BMP (imágenes rasterizadas)

Solo puedes grabar.

VisiCut convierte los archivos en blanco y negro y genera un mapa de grabado.  No sea necesario convertir una imagen a blanco y negro fuera de VisiCut.

No se puede cortar/marcar porque el programa no puede detectar líneas en este tipo de archivo.  Simplemente puede cortar el borde de la imagen.  Por ejemplo si tratas de cortar una imagen de un gato de 10cm x 10cm, cortarás en vez un cuadrado vacío de 10cm x 10cm.

###DXF

Puedes cortar y marcar.

También se puede grabar pero estás limitado a grabar las líneas del archivo con un grosor generado por Viscut mismo.  Mientras más grande se haga la imagen, más grande el grosor.

###EPS (Postscript)

Puedes cortar, marcar y grabar.

Idéntico a archivos SVG en como VisiCut los abre.  Puedes hacer cualquier función de la láser y hasta dividir funciones a base de color.

###PLF (Portable Laser File, generado por VisiCut)

Puedes cortar, marcar y grabar.

Para producir un archivo PLF (Portable Laser File) guarda tu trabajo de VisiCut en `File<Save As...`. Este tipo de archivo está diseñado para trabajar solo con VisiCut pero lleva el beneficio de que guarda el tamaño y la posición del corte/grabado/marcado exactamente como se ve en el programa.

###Inkscape (extensión)

Puedes cortar, marcar y grabar.

Para más información, lea [como instalar y usar la extensión de Inkscape](https://github.com/BCN3D/BCN3D-VisiCut/wiki/Instalando-y-usando-la-extensi%C3%B3n-de-Inkscape) o [como crear capas de mapping con Inkscape](https://github.com/BCN3D/BCN3D-VisiCut/wiki/Creando-capas-de-mapping-con-Inkscape).