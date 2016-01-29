# Sobel-Operator
> tagged with: [#IVC](IVC), [#BV1](BV1)

Sobel-Operator berechnet die [Steigung](steigung) auf Basis einer 3×3-Nachbarschaft.

Differenz ![\delta_y = g_1 + 2g_2 + g_3 - g_5 - 2g_6 - g_7](https://latex.codecogs.com/gif.latex?%5Cdelta_y%20%3D%20g_1%20%2B%202g_2%20%2B%20g_3%20-%20g_5%20-%202g_6%20-%20g_7)

Differenz ![\delta_x = g_1 + 2g_0 + g_7 - g_3 - 2g_4 - g_5](https://latex.codecogs.com/gif.latex?%5Cdelta_x%20%3D%20g_1%20%2B%202g_0%20%2B%20g_7%20-%20g_3%20-%202g_4%20-%20g_5)

Magnitude ![|\nabla g_{ij}| = \sqrt{\delta_y^2 + \delta_x^2}](https://latex.codecogs.com/gif.latex?%7C%5Cnabla%20g_%7Bij%7D%7C%20%3D%20%5Csqrt%7B%5Cdelta_y%5E2%20%2B%20%5Cdelta_x%5E2%7D)

Winkel ![\sphericalangle g_{ij} = \arctan2(\delta_y, \delta_x)](https://latex.codecogs.com/gif.latex?%5Csphericalangle%20g_%7Bij%7D%20%3D%20%5Carctan2%28%5Cdelta_y%2C%20%5Cdelta_x%29)  

![sobel](img/sobel.png)



***

* [Go to Overview](Home)
* See also [Canny-Edge-Detector](canny-edge-detector)
* See also [Scharr-Operator](scharr-operator)
* Previous: [Slope](steigung)
* Next: [Spaltlampenverfahren](slit-illumination)
