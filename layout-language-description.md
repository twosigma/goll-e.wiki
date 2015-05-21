# purpose and scope of the layout language

The layout language does...

* describe the positions of vertices, ports, and edge routing points in a human-editable format.
* reflect manual edits made to the layout of a graph.
* do this in a human-editable format.

The layout language does not...

* reflect the automatically generated portion of the layout of a graph.
* reflect the positions of elements that have not been moved manually.
* declare vertices.
* declare ports.
* declare edges.
* describe the nesting of containers.
* assign metadata to elements.
* assign styling classes to elements.
* describe the sizes of elements.
* describe the styles of elements.


# positioning vertices

To position a vertex, give its name and then a pair of Cartesian coordinates separated by a space

Example: a position for a vertex
```
Norway 50 -5
```


# positioning ports

There are two types of positions for port: along a side of a vertex and on a corner of a vertex.

To position a port along a side of a vertex, give the fully qualified path of the port, then the capital first letter of the cardinal direction corresponding to the side of the vertex, then a percentage indicating a relative distance down or to the right along the side.

Example: an input positioned near the top-left corner of a vertex and an output positioned just below the midpoint of the right side of a vertex
```
TopLevelVertex>MyVertex.my_input N 10%
TopLevelVertex.my_output E 55%
```

For corners it is similar, however we must keep in mind that there two ways to specify the same corner position.

Example: an input positioned directly on the top-left corner of a vertex.
```
MyVertex.my_input N 0%
MyVertex.my_other_input E 0%
```
Both of those specify the same position on a vertex.


## positioning edges

Edges can be manually laid out by specifying routing points in cartesian coordinates. The coordinate system for an edge has as its x axis the line from the source port to the target port, and as its y axis the line perpendicular to the x axis. The scale of the coordinate system uses the distance between the ports as the unit length. Thus, the point (0, 0) is equidistant from the two ports, the point (0.5, 0) is on the target port, and the point (-0.5, 0) is on the source port.

Example: three routing points for an edge
```
MyEdge {
  -0.25 1
  0 0.1
  0.2 -2
}
```


## positions inside of containers

To give a nested element a position, give its fully qualified path using `>` as a scoping operator.

Example: a position for a vertex nested two levels deep
```
UK>Wales>Cardiff 0 2
```
