# Optimale Quantisierung
> tagged with: [#BV1](BV1)

Optimale Quantisierung *Annahme:* [Wahrscheinlichkeitsdichte](wahrscheinlichkeitsdichte) für kontinuierliche Grauwerte und Nummern der Quantisierungsstufen N sind bekannt. 

 *Ziel:* Minimiere den [MSE](mse) für die Quantisierung ![d_q](https://latex.codecogs.com/gif.latex?d_q) durch Wahl der optimalen Intervalgrenzen ![z_n](https://latex.codecogs.com/gif.latex?z_n) und optimalen diskreten Repräsentativen ![q_n](https://latex.codecogs.com/gif.latex?q_n). 

 Lösung für optimale Quantisierung: ![z_n = \frac12(q_{n-1} + q_n)\;\text{for } n = 1 \dots N - 1 \text{ when } p(z_n) > 0](https://latex.codecogs.com/gif.latex?z_n%20%3D%20%5Cfrac12%28q_%7Bn-1%7D%20%2B%20q_n%29%5C%3B%5Ctext%7Bfor%20%7D%20n%20%3D%201%20%5Cdots%20N%20-%201%20%5Ctext%7B%20when%20%7D%20p%28z_n%29%20%3E%200).  

![optquanti](img/optquanti.png)



***

* [Go to Overview](Home)
* Previous: [Optical Flow Constraint Equation](einschraenkungsgleichung-des-optischen-flusses)
* Next: [Optischer Fluss](optischer-fluss)
