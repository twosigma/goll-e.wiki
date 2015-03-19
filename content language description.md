**TODO** Add diagrams.


# purpose and scope of the content language

The content language does...
* declare vertices.
* declare input and output ports on vertices.
* declare edges between ports.
* describe the nesting of vertices.
* assign metadata to vertices.
* assign styling classes to vertices.
* do all of this in a human-editable format.

The content language does not...
* describe the positions of elements.
* describe the sizes of elements.
* describe the styles of elements.
* describe the styles of classes of nodes.
* get written by any component of GOLL-E.


# vertices

Vertices are the principal elements of a graph. They provide a point of attachment for ports, which in turn provide a point of attachment for edges. 

Specify a vertex by typing `vertex` and then the name of the vertex.

Example: one node
```
vertex Alpha
```

Example: five nodes
```
vertex Alpha
vertex Bravo
vertex Charlie
vertex Delta
vertex Echo
```


# contents of a vertex

Vertices with contents take the form of curly-brace bound blocks.

Example: a vertex with some unspecified contents
```
vertex Alpha {
    // Some contents go here.
}
```

Let's look at what contents a vertex can have.


## input and output ports

A vertex can have inputs (to which edges point) and outputs (from which edges point). The class of elements consisting of inputs and outputs is called ports. Ports are declared inside of a vertex's block, one to a line, in the formats `input my_input_name` and `output my_output_name`.

Example: a vertex with three inputs and two outputs
```
vertex Alpha {
    input my_first_input
    input my_second_input
    input my_third_input
    output my_first_output
    output my_second_output
}
```

## metadata

A vertex can have attributes in the form of key-value metadata, declared inside of the vertex's block, one key to a line, in the format `attribute "my_key": "my_value"`.

Example: a node with two items of metadata
```
vertex Arthur {
    attribute "table_shape": "round"
    attribute "nicknames": "Art, Your Majesty, Dingus"
}
```

Note that the values can only be strings.


## classes

Classes in the graph content language work like classes in HTML, in that they provide names to which we may attach styles in a separate style sheet. Classes are declared inside of a vertex's block, one to a line, in the format `class "my_class_name"`.

**TODO** Add a link to the document describing the style language.

Example: a vertex with two classes
```
vertex New_Brunswick_1 {
    class "server"
    class "critical"
}
```


# edges

An edge connects two ports and is rendered as an arrow.

Declare an edge between vertices using the keyword `edge`, the name of the edge, and an arrow expression using the operator `->` to specify the source and target of the edge, in the format `edge myEdge sourceVertex -> targetVertex`.

Example: two vertices and an edge between them
```
vertex Yankee
vertex Zulu
edge myEdge Yankee -> Zulu
```

Declaring edges in this way causes the edges to use the unnamed default inputs and outputs of those vertices.

In order to declare edges between specific ports of nodes, specify an output port on the left-hand side of the arrow expression and/or an input port on the right-hand side. The address of a port is the address of its vertex, a dot, and then the name of the port (example: `myVertex.myPort`).

Example: two vertices and three edges that use named ports
```
vertex Yankee {
    input my_input
    output my_output
}

vertex Zulu {
    input my_input
    output my_output
}

edge firstEdge Yankee.my_output -> Zulu.my_input
edge secondEdge Yankee -> Zulu.my_input
edge thirdEdge Zulu.my_output -> Yankee
```

Similarly to how metadata and classes are declared on vertices, they can be declared on edges.

Example: an edge with an metadata attribute and a class
```
vertex Romeo
vertex Sierra
edge Tango Romeo -> Sierra {
    attribute "tempo": "allegro"
    class "dance"
}
```


# containment and scoping

The content language differs from other graph description languages in an important way: subgraphs can exist inside of containers.


## containment: Vertices are containers.

The language makes no distinction between vertices and containers. A vertex might contain other elements or it might contain none. The syntax for contained elements is identical to the syntax of top-level elements, aside from being inside of the containing vertex's block.

Example: a set of six vertices with two levels of nesting
```
vertex Golf {
    vertex Hotel {
        vertex India
        vertex Juliet
    }
    vertex Kilo
}
vertex Lima
```


## scoping: Edges can't escape containers.

In light of the nesting of vertices, there are some restrictions on which vertices can share connections. A container defines a scope for edges. The following three types of edges are the only permissible types:

* an edge from an output of vertex A to an input of vertex B, where A and B are siblings
* an edge from an input of vertex A to an input of vertex B, where A contains B
* an edge from an output of vertex A to an output of vertex B, where B contains A

Example: a set of nested vertices with all of the possible egdes between them (including reflexive edges and default ports)
```
vertex Alpha {
    input my_input
    output my_output

    vertex Bravo {
        input my_input
        output my_output
    }

    vertex Charlie {
        input my_input
        output my_output
    }

    // reflexive edges
    edge myEdge01 Bravo -> Bravo
    edge myEdge02 Bravo.my_output -> Bravo
    edge myEdge03 Bravo -> Bravo.my_input
    edge myEdge04 Bravo.my_output -> Bravo.my_input
    edge myEdge05 Charlie -> Charlie
    edge myEdge06 Charlie.my_output -> Charlie
    edge myEdge07 Charlie -> Charlie.my_input
    edge myEdge08 Charlie.my_output -> Charlie.my_input

    // sibling edges
    edge myEdge09 Bravo.my_output -> Charlie.my_input
    edge myEdge10 Bravo.my_output -> Charlie
    edge myEdge11 Bravo -> Charlie.my_input
    edge myEdge12 Bravo -> Charlie
    edge myEdge13 Charlie.my_output -> Bravo.my_input
    edge myEdge14 Charlie.my_output -> Bravo
    edge myEdge15 Charlie -> Bravo.my_input
    edge myEdge16 Charlie -> Bravo

    // parent-to-child edges
    edge myEdge17 Alpha.my_input -> Bravo.my_input
    edge myEdge18 Alpha.my_input -> Bravo
    edge myEdge19 Alpha -> Bravo.my_input
    edge myEdge20 Alpha -> Bravo
    edge myEdge21 Alpha.my_input -> Charlie.my_input
    edge myEdge22 Alpha.my_input -> Charlie
    edge myEdge23 Alpha -> Charlie.my_input
    edge myEdge24 Alpha -> Charlie

    // child-to-parent edges
    edge myEdge25 Bravo.my_output -> Alpha.my_output
    edge myEdge26 Bravo.my_output -> Alpha
    edge myEdge27 Bravo -> Alpha.my_output
    edge myEdge28 Bravo -> Alpha
    edge myEdge29 Charlie.my_output -> Alpha.my_output
    edge myEdge30 Charlie.my_output -> Alpha
    edge myEdge31 Charlie -> Alpha.my_output
    edge myEdge32 Charlie -> Alpha
}

vertex Delta {
    input my_input
    output my_output
}

// reflexive edges
edge myEdge33 Alpha -> Alpha
edge myEdge34 Alpha.my_output -> Alpha
edge myEdge35 Alpha -> Alpha.my_input
edge myEdge36 Alpha.my_output -> Alpha.my_input
edge myEdge37 Delta -> Delta
edge myEdge38 Delta.my_output -> Delta
edge myEdge39 Delta -> Delta.my_input
edge myEdge40 Delta.my_output -> Delta.my_input

// sibling edges
edge myEdge41 Alpha.my_output -> Delta.my_input
edge myEdge42 Alpha.my_output -> Delta
edge myEdge43 Alpha -> Delta.my_input
edge myEdge44 Alpha -> Delta
edge myEdge45 Delta.my_output -> Alpha.my_input
edge myEdge46 Delta.my_output -> Alpha
edge myEdge47 Delta -> Alpha.my_input
edge myEdge48 Delta -> Alpha
```
