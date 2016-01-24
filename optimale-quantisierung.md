# Optimale Quantisierung

Optimale Quantisierung *Annahme:* Wahrscheinlichkeitsdichte für kontinuierliche Grauwerte und Nummern der Quantisierungsstufen N sind bekannt. 

 *Ziel:* Minimiere den [MSE](mse) für die Quantisierung ![d_q](https://latex.codecogs.com/gif.latex?d_q) durch Wahl der optimalen Intervalgrenzen ![z_n](https://latex.codecogs.com/gif.latex?z_n) und optimalen diskreten Repräsentativen ![q_n](https://latex.codecogs.com/gif.latex?q_n). 

 Lösung für optimale Quantisierung: ![z_n = \frac12(q_{n-1} + q_n)\;\text{for } n = 1 \dots N - 1 \text{ when } p(z_n) > 0](https://latex.codecogs.com/gif.latex?z_n+%3D+%5Cfrac12%28q_%7Bn-1%7D+%2B+q_n%29%5C%3B%5Ctext%7Bfor+%7D+n+%3D+1+%5Cdots+N+-+1+%5Ctext%7B+when+%7D+p%28z_n%29+%3E+0).  

![optquanti](img/optquanti.png)



***

* [Go to Overview](Home)
* Previous: [Octree](octree)
* Next: [PAL-Standard](pal-standard)
