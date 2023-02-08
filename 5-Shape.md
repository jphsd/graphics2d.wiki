# Shape

Paths are interesting but ultimately are limited in what they can describe. Shapes supply the next level of abstraction. Think of a circle with a hole in it (a doughnut or the letter 'o') - two paths are required to describe it.

The [shape](https://pkg.go.dev/github.com/jphsd/graphics2d#Shape) type provides the ability group multiple paths. All paths [added](https://pkg.go.dev/github.com/jphsd/graphics2d#Shape.AddPath) to a shape will be forced closed when rendered.