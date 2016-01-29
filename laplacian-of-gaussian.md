# Laplacian of Gaussian
> tagged with: [#BV1](BV1)

Laplacian of Gaussian (LoG) ist die Formel ![\nabla^2(f(x, y, \sigma) \ast g(x, y)) = \nabla^2(f(x, y, \sigma)) \ast g(x, y) = h(x, y) \ast g(x, y)](https://latex.codecogs.com/gif.latex?%5Cnabla%5E2%28f%28x%2C%20y%2C%20%5Csigma%29%20%5Cast%20g%28x%2C%20y%29%29%20%3D%20%5Cnabla%5E2%28f%28x%2C%20y%2C%20%5Csigma%29%29%20%5Cast%20g%28x%2C%20y%29%20%3D%20h%28x%2C%20y%29%20%5Cast%20g%28x%2C%20y%29), wobei ![f(x, y, \sigma) = e^{- \frac{x^2 + y^2}{2\sigma^2}}](https://latex.codecogs.com/gif.latex?f%28x%2C%20y%2C%20%5Csigma%29%20%3D%20e%5E%7B-%20%5Cfrac%7Bx%5E2%20%2B%20y%5E2%7D%7B2%5Csigma%5E2%7D%7D), also ein [Gauß-Filter](gauss-filter), ist. Eine Annäherung des LoG kann durch die [DoG](difference-of-gaussians) erfolgen.  



***

* [Go to Overview](Home)
* See also [Marr-Hildreth-Operator](marr-hildreth-operator)
* Previous: [Laplace-Operator](laplace-operator)
* Next: [Lauflängenkodierung](lauflaengenkodierung)
