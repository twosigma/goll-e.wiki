The procedure for installing and executing the GOLL-E server on your UNIX machine is as follows:

1. Clone the GOLL-E repository and navigate into the cloned directory.
1. Ensure that you have Node.js and NPM installed.
1. Run `npm run bootstrap` to install Gulp, Bower, and Jison globally.
1. Run `npm install` to install the remaining build and back-end dependencies locally.
1. Run `bower install` to install the front-end dependencies.
1. Run `gulp ci` to build the product and run the tests, or `gulp build` to skip the tests.
1. Run `npm start` to run the server.
1. Verify that the server is running by visiting your GOLL-E instance at localhost:3000 in Google Chrome.
