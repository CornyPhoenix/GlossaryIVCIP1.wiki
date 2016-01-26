# Fourier-Transformation
> tagged with: [#BV1](BV1)

Fourier-Transformation (FT) wandelt die Intensitätswerte eines [Bildes](bild) in Frequenzen um. Für den diskreten Fall ist die Formel:

![G_{uv} = \frac1{MN} \sum\limits_{m = 0}^{M - 1} \sum\limits_{n = 0}^{N - 1} g_{mn} e^{-2\pi i \left(\frac{mu}{M} + \frac{nv}{N}\right)}](https://latex.codecogs.com/gif.latex?G_%7Buv%7D%20%3D%20%5Cfrac1%7BMN%7D%20%5Csum%5Climits_%7Bm%20%3D%200%7D%5E%7BM%20-%201%7D%20%5Csum%5Climits_%7Bn%20%3D%200%7D%5E%7BN%20-%201%7D%20g_%7Bmn%7D%20e%5E%7B-2%5Cpi%20i%20%5Cleft%28%5Cfrac%7Bmu%7D%7BM%7D%20%2B%20%5Cfrac%7Bnv%7D%7BN%7D%5Cright%29%7D)

Die FT macht aus einem diskreten Signal ein kontinuierliches, welches erneut [quantisiert](quantisierung) werden kann. Die FT ist *linear*, d.h. ![F(a \cdot g + b \cdot h) = a \cdot F(g) + b \cdot F(h)](https://latex.codecogs.com/gif.latex?F%28a%20%5Ccdot%20g%20%2B%20b%20%5Ccdot%20h%29%20%3D%20a%20%5Ccdot%20F%28g%29%20%2B%20b%20%5Ccdot%20F%28h%29) und *symmetrisch*, d.h. ![G_{-u, -v} = G_{u,v}](https://latex.codecogs.com/gif.latex?G_%7B-u%2C%20-v%7D%20%3D%20G_%7Bu%2Cv%7D). Siehe dazu auch die [Eulersche Formel](eulersche-formel).  



***

* [Go to Overview](Home)
* See also [DFT](dft)
* See also [Faltung](faltung)
* See also [Fast Fourier-Transform](fast-fourier-transform)
* See also [Frequenz-Spektrum](frequenz-spektrum)
* See also [Korrelation](korrelation)
* See also [Kosinustransformation](kosinustransformation)
* Previous: [Form-konservierendes Abtasttheorem](form-konservierendes-abtasttheorem)
* Next: [Frequency Domain](frequency-domain)
