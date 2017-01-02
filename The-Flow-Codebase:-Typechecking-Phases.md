Flow is designed to work on very large JavaScript codebases. In order to scale, it needs to parallelize the work of typechecking. Here is a rough list of the most interesting that run during `flow check`.

* Parsing
* Local inference
* Merge