**TODO** Add diagrams.


# purpose and scope of the content language

The content language does...
* declare nodes.
* declare a nodes' inputs and outputs.
* declare connections between nodes' inputs and outputs.
* describe the nesting of nodes.
* assign metadata to nodes.
* assign styling classes to nodes.
* do all of this in a human-editable format.

The content language does not...
* describe the positions of elements.
* describe the sizes of elements.
* describe the styles of elements.
* describe the styles of classes of nodes.
* get written by any component of GOLL-E.


# nodes

Nodes are the first-class elements in the content language. Specify a node simply by giving it a name on its own line.

Example: one node
```
Alpha
```

Example: five nodes
```
Alpha
Bravo
Charlie
Delta
Echo
```


# parts of a node

Nodes with parts take the form of curly-brace bound blocks.

Example: a node with some unspecified parts
```
Alpha {
    // Some parts go here.
}
```

Let's look at what parts a node can have.


## inputs and outputs

A node can have inputs (to which connections will point) and outputs (from which connections will point). These are declared inside of the node's block, one to a line, in the formats `+my_input_name` and `-my_output_name`, respectively.

Example: a node with three inputs and two outputs
```
Alpha {
    +my_first_input
    +my_second_input
    +my_third_input
    -my_first_output
    -my_second_output
}
```

## metadata

A node can also have key-value metadata, declared inside of the node's block, one key to a line, in the format `"my_key": "my_value"`.

Example: a node with two items of metadata
```
Arthur {
    "table_shape": "round"
    "nicknames": "Art, Your Majesty, Dingus"
}
```

The values can only be strings.


## classes

Classes work like classes in HTML, in that they provide names to which to attach styles in a separate style sheet. Classes are declared inside of a node's block, one to a line, in the format `.my_class_name`.

**TODO** Add a link to the document describing the style language.

Example: a node with two classes
```
New_Brunswick_1 {
    .server
    .critical
}
```


# connections

Declare simple connections between nodes with the operator `->`, in the format `FromNode -> ToNode`.

Example: two nodes that share a connection
```
Yankee
Zulu
Yankee -> Zulu
```

Declaring connections in this way causes the connections to use the unnamed default inputs and outputs of those nodes.

In order to declare connections between specific inputs and outputs of nodes, specify an output on the left-hand side of the connection and/or an input on the right-hand side.

Example: two nodes with three connections that use named inputs and outputs
```
Yankee {
    +my_input
    -my_output
}

Zulu {
    +my_input
    -my_output
}

Yankee-my_output -> Zulu+my_input
Yankee -> Zulu+my_input
Zulu-my_output -> Yankee
```


# containment and scoping

The content language differs from other graph description languages in an important way - subgraphs can exist inside of containers.


## containment: Nodes are containers.

The language makes no distinction between nodes and containers. A node might contain other nodes or it might contain none. The syntax for contained nodes is identical to the syntax of top-level nodes, aside from being inside of the block of another node.

Example: a set of six nodes with two levels of nesting
```
Golf {
    Hotel {
        India
        Juliet
    }
    Kilo
}
Lima
```


## scoping: Connections can't break containers.

In light of the nesting of nodes, there are some restrictions on which nodes can share connections. A container defines a scope for connections. The following three types of connections are the only permissible types:

* a connection from an output of node A to an input of node B, where A and B are siblings
* a connection from an input of node A to an input of node B, where A contains B
* a connection from an output of node A to an output of node B, where B contains A

Example: a set of nested nodes with all of the possible connections between them (including reflexive connections and default inputs and outputs)
```
Alpha {
    +my_input
    -my_output

    Bravo {
        +my_input
        -my_output
    }

    Charlie {
        +my_input
        -my_output
    }

    // reflexive connections
    Bravo -> Bravo
    Bravo-my_output -> Bravo
    Bravo -> Bravo+my_input
    Bravo-my_output -> Bravo+my_input
    Charlie -> Charlie
    Charlie-my_output -> Charlie
    Charlie -> Charlie+my_input
    Charlie-my_output -> Charlie+my_input

    // sibling connections
    Bravo-my_output -> Charlie+my_input
    Bravo-my_output -> Charlie
    Bravo -> Charlie+my_input
    Bravo -> Charlie
    Charlie-my_output -> Bravo+my_input
    Charlie-my_output -> Bravo
    Charlie -> Bravo+my_input
    Charlie -> Bravo

    // parent-to-child connections
    Alpha+my_input -> Bravo+my_input
    Alpha+my_input -> Bravo
    Alpha -> Bravo+my_input
    Alpha -> Bravo
    Alpha+my_input -> Charlie+my_input
    Alpha+my_input -> Charlie
    Alpha -> Charlie+my_input
    Alpha -> Charlie

    // child-to-parent connections
    Bravo-my_output -> Alpha-my_output
    Bravo-my_output -> Alpha
    Bravo -> Alpha-my_output
    Bravo -> Alpha
    Charlie-my_output -> Alpha-my_output
    Charlie-my_output -> Alpha
    Charlie -> Alpha-my_output
    Charlie -> Alpha
}

Delta {
    +my_input
    -my_output
}

// reflexive connections
Alpha -> Alpha
Alpha-my_output -> Alpha
Alpha -> Alpha+my_input
Alpha-my_output -> Alpha+my_input
Delta -> Delta
Delta-my_output -> Delta
Delta -> Delta+my_input
Delta-my_output -> Delta+my_input

// sibling connections
Alpha-my_output -> Delta+my_input
Alpha-my_output -> Delta
Alpha -> Delta+my_input
Alpha -> Delta
Delta-my_output -> Alpha+my_input
Delta-my_output -> Alpha
Delta -> Alpha+my_input
Delta -> Alpha
```
