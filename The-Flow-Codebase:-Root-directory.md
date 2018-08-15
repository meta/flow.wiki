At the time of writing, the root directory of https://github.com/facebook/flow looks like this:

## What's in the Flow binary

* [`/src`](https://github.com/facebook/flow/tree/master/src) - this is where all the code for Flow lives.
* [`/hack`](https://github.com/facebook/flow/tree/master/hack) - this is all the code that we share with Hack. It is vendored in from [facebook/hhvm](https://github.com/facebook/hhvm/tree/master/hphp/hack)
* [`/lib`](https://github.com/facebook/flow/tree/master/lib) - every file in this directory is a libdef that is part of the built-in flow libdefs. They're compiled into the Flow binary itself.

## Tests
* [`/tests`](https://github.com/facebook/flow/tree/master/tests) - these are our old-school tests. They're run with the `/runtests.sh` script
* [`/newtests`](https://github.com/facebook/flow/tree/master/newtests) - these are our new tests. They're run with `/tool test`

## Tool
We're sticking a bunch of our scripts into a single CLI, cleverly named "tool". Tool is written in JavaScript, using Flow and Babel.

* [`/packages/flow-dev-tools/src/`](https://github.com/facebook/flow/tree/master/packages/flow-dev-tools/src) - the code for tool
<!-- * `/flow-typed` - additional libraries needed to typecheck the directory -->

## Misc

* [`/js`](https://github.com/facebook/flow/tree/master/js) - code needed to compile Flow's OCaml code into JavaScript, for things like flowtype.org/try
* [`/resources`](https://github.com/facebook/flow/tree/master/resources) - mainly scripts for CI
* [`/scripts`](https://github.com/facebook/flow/tree/master/scripts) - umm...scripts?
* [`/website`](https://github.com/facebook/flow/tree/master/website) - The source for flowtype.org