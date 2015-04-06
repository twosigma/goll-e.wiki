**TODO** Add diagrams.


# purpose and scope of the layout language

The layout language does...

* describe the positions of nodes, inputs, and outputs in a human-editable format.
* reflect manual edits made to the layout of a graph.
* get written by GOLL-E.

The layout language does not...

* reflect the automatically generated layout of a graph.
* reflect the positions of elements that have not been moved manually.
* declare nodes.
* declare nodes' inputs and outputs.
* declare connections between nodes' inputs and outputs.
* describe the nesting of nodes.
* assign metadata to nodes.
* assign styling classes to nodes.
* describe the sizes of elements.
* describe the styles of elements.
* describe the styles of classes of nodes.


# positioning nodes

To position a top-level node, give its name and then a pair of Cartesian coordinates separated by a space.

Example: a position for a top-level node
```
Norway 50 -5
Charlie 0 10
```


## positions inside of containers

**TODO**


# positioning inputs and outputs

To position an input or an output along a side of a node, give the fully qualified path of the input or output, then the capital first letter of the cardinal direction corresponding to the side, then a percentage indicating a relative distance down or to the right along the edge.

Example: an input positioned near the top-left corner of a node, an input directly on the top-left corner of a node, and an output positioned just below the midpoint of the right side of a node
```
TopLevelNode > MyNode.my_input N 10%
TopLevelNode.my_output E 55%
```

For corners it is similar, however keep in mind that for corners there are two ways to specify the same position.

Example: an input positioned directly on the top-left corner of a node.
```
TopLevelNode.my_input N 0%
TopLevelNode.my_input E 0%
```
Both of those specify the same position within a node.