At the time of writing, the root directory of https://github.com/facebook/flow looks like this:

## What's in the Flow binary

* `/src` - this is where all the code for Flow lives.
* `/hack` - this is all the code that we share with Hack. It is vendored in from https://github.com/facebook/hhvm/tree/master/hphp/hack
* `/lib` - every file in this directory is a libdef that is part of the built-in flow libdefs. They're compiled into the Flow binary itself.

## Tests
* `/tests` - these are our old-school tests. They're run with the `/runtests.sh` script
* `/newtests` - these are our new tests. They're run with `/tool test`

## Tool
We're sticking a bunch of our scripts into a single CLI, cleverly named "tool". Tool is written in JavaScript, using Flow and Babel.

* `/tsrc` - the code for tool
* `/flow-typed` - additional libraries needed to typecheck the directory

## Misc

* `/js` - code needed to compile Flow's OCaml code into JavaScript, for things like flowtype.org/try
* `/resources` - mainly scripts for CI
* `/scripts` - umm...scripts?
* `/website` - The source for flowtype.org