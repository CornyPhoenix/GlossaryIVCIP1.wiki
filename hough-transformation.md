# Hough-Transformation
> tagged with: [#BV1](BV1), [#Wichtig](Wichtig)

Hough-Transformation ist ein robustes globales Verfahren zur Erkennung von Geraden, Kreisen oder beliebigen anderen parametrisierbaren geometrischen Figuren in einem binären Gradientenbild, also einem [Schwarz-Weiß-Bild](binaerbild), nach einer [Kantenerkennung](kantenerkennung).

Dabei werden von einem Ursprung aus gesehen alle möglichen Kombinationen eines Winkel ![\gamma \in [0, \pi]](https://latex.codecogs.com/gif.latex?%5Cgamma%20%5Cin%20%5B0%2C%20%5Cpi%5D) analysiert und zu jedem [Pixel](pixel) das Auftreten einer bestimmten Distanz ![r](https://latex.codecogs.com/gif.latex?r) gemessen, indem diese anhand der Pixel und des Winkels ausgerechnet wird mit ![r = x_k \cos(\gamma) + y_k \sin(\gamma)](https://latex.codecogs.com/gif.latex?r%20%3D%20x_k%20%5Ccos%28%5Cgamma%29%20%2B%20y_k%20%5Csin%28%5Cgamma%29). Das Resultat ist ein 2D-Array in welchem für jeden Winkel und jede Distanz festgehalten wird, wie viele Pixel dazu passen.  



***

* [Go to Overview](Home)
* Previous: [Hotelling Transform](karhunen-lo-ve-transformation)
* Next: [HSB](hsb)
