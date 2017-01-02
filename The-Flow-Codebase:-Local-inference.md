Local inference runs right after parsing. In this phase, Flow typechecks each file in parallel. While checking file `A.js`, we do not yet know the types exported from file `B.js`. So whenever `A.js` imports things from `B.js`, we stick in these `OpenT` variables and defer the work until the "Merge" phase.

The local inference phase is basically just two AST visitors. The first AST visitor walks the AST and notes which variables are in scope. The second AST visitor walks the AST again and emits all the constraints (aka flows).

The code for the local inference phase lives in [`/src/typing`](https://github.com/facebook/flow/tree/master/src/typing), and is split across a few files.

* [`/src/typing/statement.ml`](https://github.com/facebook/flow/blob/master/src/typing/statement.ml) is the point of entry. Modules are basically a list of statements and declarations, and the visitors are defined in this file.
* [`/src/typing/type_annotation.ml`](https://github.com/facebook/flow/blob/master/src/typing/type_annotation.ml) visits the parts of the AST that represent things like Flow type annotations
* [`/src/typing/class_sig.ml`](https://github.com/facebook/flow/blob/master/src/typing/class_sig.ml) handles classes
* [`/src/typing/func_sig.ml`](https://github.com/facebook/flow/blob/master/src/typing/func_sig.ml) handles functions
* etc. etc.