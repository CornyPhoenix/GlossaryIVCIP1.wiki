# Faltung
> tagged with: [#BV1](BV1), [#Math](Math)

Faltung ist eine mathematische Operation, bei der zwei Funktionen miteinander überlagert werden. Sie ist wichtig um lineare Operationen wie [Filter](filter) zu beschreiben.

Formel für 1D: ![(f \ast g)(x) = \int\limits_{-\infty}^\infty f(r) \cdot g(x - r)\; dr](https://latex.codecogs.com/gif.latex?%28f%20%5Cast%20g%29%28x%29%20%3D%20%5Cint%5Climits_%7B-%5Cinfty%7D%5E%5Cinfty%20f%28r%29%20%5Ccdot%20g%28x%20-%20r%29%5C%3B%20dr)

Formel für 2D: ![(f \ast g)(x) = \int\limits_{-\infty}^\infty \int\limits_{-\infty}^\infty f(r, s) \cdot g(x - r, y - s)\; dr\, ds](https://latex.codecogs.com/gif.latex?%28f%20%5Cast%20g%29%28x%29%20%3D%20%5Cint%5Climits_%7B-%5Cinfty%7D%5E%5Cinfty%20%5Cint%5Climits_%7B-%5Cinfty%7D%5E%5Cinfty%20f%28r%2C%20s%29%20%5Ccdot%20g%28x%20-%20r%2C%20y%20-%20s%29%5C%3B%20dr%5C%2C%20ds)

Die Faltung ist [assoziativ](assoziativgesetz), [kommutativ](kommutativgesetz) und [distributiv](distributivgesetz). Außerdem gibt es das Gesetz der *Dualität* der Faltung zur [Fourier-Transformation](fourier-transformation), sodass eine Faltung zweier Funktionen der [Raumdomäne](raumdomaene) gleich der Multiplikation in der [Frequenzdomäne](frequenzdomaene) ist.  



***

* [Go to Overview](Home)
* See also [Canny-Edge-Detector](canny-edge-detector)
* See also [Filter](filter)
* See also [Korrelation](korrelation)
* Previous: [Eulersche Formel](eulersche-formel)
* Next: [Farbmodelle](farbmodelle)
