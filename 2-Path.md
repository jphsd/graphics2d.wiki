# Path

Paths are the fundamental object in the graphics2d package.

Each path represents a single 1-dimensional trajectory on the 2d plane.

## Step
A path is composed of zero or more [steps](https://pkg.go.dev/github.com/jphsd/graphics2d#AddStep). Each step represents a part of the trajectory. A path with zero steps is a point.

A step has one or more points in it. The last point is the end location of that part of the trajectory. Steps with more than one point in them represent polynomial curves.

| Number of points | Curve Order |
| --- | --- |
| 1 | Line |
| 2 | Quad |
| 3 | Cubic |
| 4 | Quartic |
| ... | ... |

The additional points, prior to the last one, are called control points. There's no limit to the number of control points that can be specified although there's not much call for curves greater than Pentic.

A path can be [closed](https://pkg.go.dev/github.com/jphsd/graphics2d#Close) which creates a line step from the current point to the beginning of the path. Once a path has been closed, it can no longer be added to. A closed path encompasses an area (assuming the path isn't just a line, in which case the area will be zero).

## Part
Steps and parts are homomorphic and while only steps can be added to an existing path, a slice of parts to be converted into a path using [PartsToPath()](https://pkg.go.dev/github.com/jphsd/graphics2d#PartsToPath).

While a step represents the next part of a trajectory from the current point, a part has both the start and end of the part of the trajectory. When a curve needs to be [split](https://pkg.go.dev/github.com/jphsd/graphics2d/util#SplitCurve), both the start and end are required and parts provide a way to do this easily.