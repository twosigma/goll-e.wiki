TODO Add diagrams.


# purpose and scope of the content language

The content language does...
* declare nodes.
* declare a nodes' inputs and outputs.
* declare connections between nodes' inputs and outputs.
* describe the nesting of nodes.
* assign metadata to nodes.
* do all of this in a human-editable format.

The content language does not...
* describe the positions of elements.
* describe the sizes of elements.
* describe the styles of elements.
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

A node can have inputs (to which connections will point) and outputs (from which connections will point). These are declared inside of the node's block, one to a line, in the formats `>my_input_name` and `<my_output_name`, respectively.

Example: a node with three inputs and two outputs
```
Alpha {
	>my_first_input
	>my_second_input
	>my_third_input
	<my_first_output
	<my_second_output
}
```

## metadata

A node can also have key-value metadata, declared inside of the node's block, one key to a line, in the format `"my_key": "my_value"`.

Example: a node with two items of metadata
TODO write example

The values can only be strings.


# connections 
TODO write this.


# containment and scoping
TODO Write this.


## Nodes are containers.
TODO Write this.


## Connections can't break containers.

In light of the nesting of nodes, there are some restrictions on which nodes can share connections. The following three types of connections are the only permissible types:

* a connection from an output of node A to an input of node B, where A and B are siblings
* a connection from an input of node A to an input of node B, where A contains B
* a connection from an output of node A to an output of node B, where B contains A

Example: a set of nested nodes with all of the possible connections (excluding reflexive connections and default inputs and outputs)
```
Alpha {
	>my_input
	<my_output

	Bravo {
		>my_input
		<my_output
	}

	Charlie {
		>my_input
		<my_output
	}

	// sibling connections
	Bravo<my_output -> Charlie>my_input
	Charlie<my_output -> Bravo>my_input

	// parent-to-child connections
	Alpha>my_input -> Bravo>my_input
	Alpha>my_input -> Charlie>my_input

	// child-to-parent connections
	Bravo<my_output -> Alpha<my_output
	Charlie<my_output -> Alpha<my_output
}

Delta {
	>my_input
	<my_output
}

// connections between top-level sibling nodes
Alpha<my_output -> Delta>my_input
Delta<my_output -> Alpha>my_output
```
