The code consists of three major parts:

* front-end Javascript that forms the visualization part of the application (found in the `lib` directory),
* the lexer (found in the `jison` directory),
* tests (found in the `test` directory), and
* the Express server that serves a web page on which that front-end code runs (found in the `examples` directory).

Branches of interest are as follows:

* `master`, which will contain demo-ready versions of the application
* `develop`, which is where we integrate feature branches into a working version of the application
* various feature branches, which come and go as their features are begun and completed

Other branches are misplaced and/or waiting to be pruned.

In `lib/models`, you'll find model classes that describe a graph. In `lib/layout`, you'll find the automatic layout algorithms. In `lib/viewcomponents`, you'll find the React JS components that form the rendered graph.