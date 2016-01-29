# Robert's Cross-Operator
> tagged with: [#IVC](IVC), [#BV1](BV1)

Robert's Cross-Operator berechnet die [Steigung](steigung) auf Basis einer kreuzweisen Grauwert-Differenz-Rechnung.

Differenz ![\delta_1 = g_{i j} - g_{i-1 j-1}](https://latex.codecogs.com/gif.latex?%5Cdelta_1%20%3D%20g_%7Bi%20j%7D%20-%20g_%7Bi-1%20j-1%7D)

Differenz ![\delta_2 = g_{i j-1} - g_{i-1 j}](https://latex.codecogs.com/gif.latex?%5Cdelta_2%20%3D%20g_%7Bi%20j-1%7D%20-%20g_%7Bi-1%20j%7D)

Magnitude ![|\nabla g_{ij}| = \sqrt{\delta_1^2 + \delta_2^2}](https://latex.codecogs.com/gif.latex?%7C%5Cnabla%20g_%7Bij%7D%7C%20%3D%20%5Csqrt%7B%5Cdelta_1%5E2%20%2B%20%5Cdelta_2%5E2%7D)

Winkel ![\sphericalangle g_{ij} = \arctan2(\delta_1, \delta_2)](https://latex.codecogs.com/gif.latex?%5Csphericalangle%20g_%7Bij%7D%20%3D%20%5Carctan2%28%5Cdelta_1%2C%20%5Cdelta_2%29)  

![roberts](img/roberts.png)



***

* [Go to Overview](Home)
* Previous: [RGB](rgb)
* Next: [Rotation](rotation)
