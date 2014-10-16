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

To position a top-level node, give its name and then a pair of Cartesian coordinates in parentheses.

Example: a position for a top-level node
```
Norway (50, -5)
```


## positions inside of containers

To give a nested node a position (relative to its container), give its fully qualified path using `>` as a connector and then give a pair of coordinates as above.

Example: a position for a node nested two levels deep
```
UK>Wales>Cardiff (0, 2)
```


# positioning inputs and outputs

There are two types of positions for inputs and outputs: along sides of nodes and on corners of nodes.

To position an input or an output along a side of a node, give the fully qualified path of the input or output, then the capital first letter of the cardinal direction corresponding to the side, then a percentage indicating a relative distance down or to the right along the edge.

Example: an input positioned near the top-left corner of a node and an output positioned just below the midpoint of the right side of a node
```
TopLevelNode>MyNode+my_input N 10%
TopLevelNode-my_output E 55%
```

To position an input or an output on a corner of a node, follow the syntax above, but give the letters for an ordinal direction and omit the percentage.

Example: an input positioned on the bottom-left corner of a node
```
MyNode+my_input SW
```
