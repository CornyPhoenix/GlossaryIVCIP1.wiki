# Bildrestauration
> tagged with: [#BV1](BV1)

Bildrestauration kann durch Minimieren des [MSE](mse) durchgeführt werden. Dazu verwenden wir eine Pseudoinverse ![(H^T H)^{-1} H^T](https://latex.codecogs.com/gif.latex?%28H%5ET%20H%29%5E%7B-1%7D%20H%5ET), welche den Filter ![H](https://latex.codecogs.com/gif.latex?H) ausgleichen soll, der das Bild primär zerstört hat. Ist ![H](https://latex.codecogs.com/gif.latex?H) sogar invertierbar, kann gleich ![H^{-1}](https://latex.codecogs.com/gif.latex?H%5E%7B-1%7D) verwendet werden.  

![imagerestau](img/imagerestau.png)



***

* [Go to Overview](Home)
* Previous: [Bildrate](bilder-pro-sekunde)
* Next: [Bildsegmentierung](bildsegmentierung)
