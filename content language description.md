**TODO** Add diagrams.


# purpose and scope of the content language

The content language does...
* declare nodes.
* declare nodes' inputs and outputs.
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

Declare a simple connection between nodes by first using the keyword conection and then naming the connection followed by specifying the endpoints with the operator `->`, in the format `coonnection ConnectionName FromNode -> ToNode`.

Example: two nodes that share a connection
```
Yankee
Zulu
connection my_connection Yankee -> Zulu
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

connection first_connection Yankee-my_output -> Zulu+my_input
connection second_connection Yankee -> Zulu+my_input
connection third_connection Zulu-my_output -> Yankee
```

Similarly to how metadata and classes are declared on nodes, they can be declared on connections.

Example: a connection with an item of metadata and a class
```
Romeo
Sierra
connection Tango Romeo -> Sierra {
    "tempo": "allegro"
    .dance
}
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
    connection_01 Bravo -> Bravo
    connection_02 Bravo-my_output -> Bravo
    connection_03 Bravo -> Bravo+my_input
    connection_04 Bravo-my_output -> Bravo+my_input
    connection_05 Charlie -> Charlie
    connection_06 Charlie-my_output -> Charlie
    connection_07 Charlie -> Charlie+my_input
    connection_08 Charlie-my_output -> Charlie+my_input

    // sibling connections
    connection_09 Bravo-my_output -> Charlie+my_input
    connection_10 Bravo-my_output -> Charlie
    connection_11 Bravo -> Charlie+my_input
    connection_12 Bravo -> Charlie
    connection_13 Charlie-my_output -> Bravo+my_input
    connection_14 Charlie-my_output -> Bravo
    connection_15 Charlie -> Bravo+my_input
    connection_16 Charlie -> Bravo

    // parent-to-child connections
    connection_17 Alpha+my_input -> Bravo+my_input
    connection_18 Alpha+my_input -> Bravo
    connection_19 Alpha -> Bravo+my_input
    connection_20 Alpha -> Bravo
    connection_21 Alpha+my_input -> Charlie+my_input
    connection_22 Alpha+my_input -> Charlie
    connection_23 Alpha -> Charlie+my_input
    connection_24 Alpha -> Charlie

    // child-to-parent connections
    connection_25 Bravo-my_output -> Alpha-my_output
    connection_26 Bravo-my_output -> Alpha
    connection_27 Bravo -> Alpha-my_output
    connection_28 Bravo -> Alpha
    connection_29 Charlie-my_output -> Alpha-my_output
    connection_30 Charlie-my_output -> Alpha
    connection_31 Charlie -> Alpha-my_output
    connection_32 Charlie -> Alpha
}

Delta {
    +my_input
    -my_output
}

// reflexive connections
connection_33 Alpha -> Alpha
connection_34 Alpha-my_output -> Alpha
connection_35 Alpha -> Alpha+my_input
connection_36 Alpha-my_output -> Alpha+my_input
connection_37 Delta -> Delta
connection_38 Delta-my_output -> Delta
connection_39 Delta -> Delta+my_input
connection_40 Delta-my_output -> Delta+my_input

// sibling connections
connection_41 Alpha-my_output -> Delta+my_input
connection_42 Alpha-my_output -> Delta
connection_43 Alpha -> Delta+my_input
connection_44 Alpha -> Delta
connection_45 Delta-my_output -> Alpha+my_input
connection_46 Delta-my_output -> Alpha
connection_47 Delta -> Alpha+my_input
connection_48 Delta -> Alpha
```
