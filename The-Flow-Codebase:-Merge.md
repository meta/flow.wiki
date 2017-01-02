After the local inference phase, each module has been typechecked, but it's imports and exports are still unchecked. The merge phase is when we connect each module's exports to the modules that import them. Many of the constraints (aka flows) that the local inference phase set up were waiting for more information before firing. For example, consider the code

    import foo from './foo';
    export var myNum = foo * 1;

The local inference phase will set up the flow `foo ~> AssertArithmeticOperandT`. Then, in the merge phase we suddenly see that `./foo`'s default export is a boolean. This triggers a `BoolT ~> AssertArithmeticOperandT` flow, which emits an error about using a boolean in an arithmetic operation.

So the merge phase basically just processes a lot of hanging constraints. The code to process these constraints lives in [`/src/typing/flow_js.ml`](https://github.com/facebook/flow/blob/master/src/typing/flow_js.ml)