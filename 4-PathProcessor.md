# PathProcessor

The PathProcessor interface forms the core of the operations that can be performed on a path.

```
type PathProcessor interface {
     Process(p *Path) []*Path
}
```

The Process() function takes a path (closed or otherwise) and returns a slice of paths (again, closed or otherwise) derived from the supplied path.

The most important processor is the [Stroke](https://github.com/jphsd/graphics2d/wiki/4.1-Stroke) processor. This converts any path to its outline. For a closed path, two closed paths will be generated and for an open path, a single closed path.

Other processors include [Snip](https://github.com/jphsd/graphics2d/wiki/4.2-Snip) and [Dash](https://github.com/jphsd/graphics2d/wiki/4.3-Dash).