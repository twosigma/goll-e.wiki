**TODO** Add diagrams.


# purpose and scope of the layout language

The layout language does...

* describe the positions of vertices, inputs, and outputs in a human-editable format.
* reflect manual edits made to the layout of a graph.
* get written by GOLL-E.

The layout language does not...

* reflect the automatically generated layout of a graph.
* reflect the positions of elements that have not been moved manually.
* declare vertices.
* declare veritces' inputs and outputs.
* declare connections between vertices' inputs and outputs.
* describe the nesting of vertices.
* assign metadata to vertices.
* assign styling classes to vertices.
* describe the sizes of elements.
* describe the styles of elements.
* describe the styles of classes of vertices.


# positioning vertices

To position a top-level vertex, give its name and then a pair of Cartesian coordinates separated by a space.

Example: a position for a top-level vertex
```
Norway 50 -5
Charlie 0 10
```


## positions inside of containers

Because veritces can be contained within other vertices (containers) we must specify a vertex's absolute path in order to specify its position within a container. 

Example: Vertex Bravo contained within container Alpha.
```
Alpha > Bravo 40 -40
```


# positioning inputs and outputs

To position an input or an output along a side of a vertex, give the fully qualified path of the input or output, then the capital first letter of the cardinal direction corresponding to the side, then a percentage indicating a relative distance down or to the right along the edge.

Example: an input positioned near the top-left corner of a vertex, an input directly on the top-left corner of a vertex, and an output positioned just below the midpoint of the right side of a vertex
```
TopLevelVertex > MyVertex.my_input N 10%
TopLevelVertex.my_output E 55%
```

For corners it is similar, however we must keep in mind that there two ways to specify the same corner position.

Example: an input positioned directly on the top-left corner of a vertex.
```
TopLevelVertex.my_input N 0%
TopLevelVertex.my_input E 0%
```
Both of those specify the same position within a vertex.