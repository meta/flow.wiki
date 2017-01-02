Flow is designed to work on very large JavaScript codebases. In order to scale, it needs to parallelize the work of typechecking. Here is a rough list of the most interesting that run during `flow check`. The phases are kicked off in [`/src/services/inference/types_js.ml`](https://github.com/facebook/flow/blob/master/src/services/inference/types_js.ml).

* [Parsing](https://github.com/facebook/flow/wiki/The-Flow-Codebase:-Parsing)
* [Local inference](https://github.com/facebook/flow/wiki/The-Flow-Codebase:-Local-inference)
* [Merge](https://github.com/facebook/flow/wiki/The-Flow-Codebase:-Merge)