_Usando múltiples capas en VisiCut permite distinguir partes de un archivo para diferentes tipos de mapping. Usando la extensión Lasercut Path de Inkscape hace el proceso más fácil, aprende a instalar y usarla [aquí](https://github.com/BCN3D/BCN3D-VisiCut/wiki/Instalando-y-usando-la-extensi%C3%B3n-de-Inkscape). El proceso es idéntico en Illustrator, menos el beneficio de usar la extensión._

_En los pasos (1)-(3) creas un archivo con capas listas para funcionar en VisiCut. Puedes [descargar la plantilla .svg para Inkscape](https://github.com/BCN3D/BCN3D-VisiCut/archive/Plantilla-Inkscape.zip) o la [plantilla de Illustrator](https://github.com/BCN3D/BCN3DIgnis-VisiCut/blob/Plantilla-Illustrator/plantilla_visicut.ait?raw=true) y brincar estos pasos. **Las dos plantillas ya tienen las capas y el tamaño de 900mm X 600mm de área de trabajo definidas**. Hay más información [aquí](https://github.com/BCN3D/BCN3D-VisiCut/wiki/Plantillas-de-Inkscape-e-Illustrator)._

_Los pasos (7)-(11) muestran como crear un mapping avanzado que lee las capas del archivo. [La versión más actualizada](https://github.com/BCN3D/BCN3D-VisiCut/wiki/Configuraciones#download-recommended-settings) de configuraciones ya contiene este mapping. Si usas la plantilla o los mismos nombres de capa, no tienes que seguir estos pásos y puedes solo seleccionar la opción de `Grabar, marcar y cortar por capas` bajo `Saved mapping` en el menú desplegable._

![](http://gdurl.com/AQdi)

(1) Abre Inkscape y crea un documento nuevo. En la izquierda arriba está la lista de capas en el documento. Si no aparece, oprima el botón de mostrar capas en la barra de la derecha. Se ve así: ![](http://gdurl.com/xbjC).

![](http://gdurl.com/Fvo3)

![](http://gdurl.com/dROH)

![](http://gdurl.com/7BE6)

(2) Puedes cambiar el nombre de la capa haciendo doble clic en el nombre.

![](http://gdurl.com/lq99)

![](http://gdurl.com/5CA6)

Cambia el nombre a uno fácil de organizar para el mapping luego.

(3) En la barra de menús, selecciona `Capa<Añadir capa...` y crea más capas para los diferentes tipos de mapping.

![](http://gdurl.com/PmwH)

![](http://gdurl.com/xLiL)

![](http://gdurl.com/gyO8)

(4) En este punto, deberías tener un archivo en Inkscape idéntico a [esta plantilla](https://github.com/BCN3D/BCN3D-VisiCut/archive/Plantilla-Inkscape.zip). Selecciona la capa apropiada para cada mapping y dibuja ahí. Por ejemplo si quieres cortar un circulo, primero selecciona la capa de `Cortar` y después dibuja el circulo.  Para grabar un rectángulo, selecciona la capa de `Grabar`.

![](http://gdurl.com/SjPs)

(5) Exporta el trabajo a VisiCut usando la extensión de Lasercut Path. Si no sabes hacer esto, lee [como instalar y usar la extensión de Inkscape](https://github.com/BCN3D/BCN3D-VisiCut/wiki/Instalando-y-usando-la-extensi%C3%B3n-de-Inkscape) o sencillamente guarda su trabajo en formato .svg y ábrelo en VisiCut manualmente.

(6) Ahora, nos cambiamos a VisiCut y deberías ver esto.

![](http://gdurl.com/20-4)

(7) En el menú desplegable de mapping, selecciona `Advanced mapping...`.

![](http://gdurl.com/ZoGP)

![](http://gdurl.com/PWgT)

(8) Haz doble clic en el botón de `Everything`. En la proxima ventana, navega a `Everything<WHERE Group/Layer` y selecciona la primera de las tres capas. Si encuentras un error donde VisiCut no te reconoce las capas, trata usando la [plantilla .svg](https://github.com/BCN3D/BCN3D-Inkscape/archive/Plantilla.zip) con los mismos dibujos. 

![](http://gdurl.com/TmG3)

![](http://gdurl.com/Qo1f)

(9) En el menú desplegable bajo `Profile`, selecciona la opción correcta para la capa. Por ejemplo, en la capa de `Cortar`, selecciona `Cut`.

![](http://gdurl.com/HPEV)

(10) Repite esto con las otras dos capas hasta que se vea así.

![](http://gdurl.com/dzo6)

(11) Guarda el mapping con el botón de abajo a la derecha y en el futuro estará junto a los otros `Saved mapping`.

![](http://gdurl.com/gAge)

(12) Ya está listo para enviar a la Ignis, ejecuta el archivo!