Flow is designed to work on very large JavaScript codebases. In order to scale, it needs to parallelize the work of typechecking. Here is a rough list of the most interesting that run during `flow check`.

* [Parsing](https://github.com/facebook/flow/wiki/The-Flow-Codebase:-Parsing)
* [Local inference](https://github.com/facebook/flow/wiki/The-Flow-Codebase:-Local-inference)
* [Merge](https://github.com/facebook/flow/wiki/The-Flow-Codebase:-Merge)