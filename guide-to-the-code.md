The code consists of these major parts:

* front-end Javascript that forms the visualization part of the application (found in the `lib` directory),
* the Jison code that generates the parsers (found in the `jison` directory),
* tests (found in the `test` directory), and
* the Express server that serves a web page on which that front-end code runs as well as a simple file IO service for graph files (found in the `server` directory).

To break down the lib directory further, its contents are as follows:

* `lib/models` contains classes for describing a graph and its layout and styles
* `lib/layout` contains automatic layout algorithms
* `lib/viewcomponents` contains React.js components that render a graph in SVG in the browser
* `lib/utilities` contains various tools that provide things like an event system, a drag event shim for SVG, and mathematical transformations on coordinates


Branches of interest are as follows:

* `master`, which contains released versions of the application
* `develop`, which is where we integrate feature branches into a working version of the application
* various feature branches, which come and go as their features are begun and completed
