If you run `flow --help` you'll see a list of commands.

```
$ flow --help
Usage: flow [COMMAND] 

Valid values for COMMAND:
  ast             Print the AST
  autocomplete    Queries autocompletion information
  check           Does a full Flow check and prints the results
  check-contents  Run typechecker on contents from stdin
  coverage        Shows coverage information for a given file
  find-module     Resolves a module reference to a file
  force-recheck   Forces the server to recheck a given list of files
  gen-flow-files  EXPERIMENTAL: Generate minimal .js.flow files for publishing to npm.
  get-def         Gets the definition location of a variable or property
  get-importers   Gets a list of all importers for one or more given modules
  get-imports     Get names of all modules imported by one or more given modules
  init            Initializes a directory to be used as a flow root directory
  ls              Lists files visible to Flow
  port            Shows ported type annotations for given files
  server          Runs a Flow server in the foreground
  start           Starts a Flow server
  status          (default) Shows current Flow errors by asking the Flow server
  stop            Stops a Flow server
  suggest         Shows type annotation suggestions for given files
  type-at-pos     Shows the type at a given file and position
  version         Print version information
```

 The code for each command lives in `/src/commands`. The code in this directory mainly just parses the CLI arguments and then calls into libraries. 

Usually, each command is represented by a single file in `/src/commands`. For example, the source for `flow ls` lives in `/src/commands/lsCommand.ml`. However, there are a few exceptions. For example, `flow start`, `flow check`, and `flow server` are very similar commands, so they all live together in `/src/commands/serverCommands.ml`.