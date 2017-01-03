The heart of Flow is [`/src/typing/flow_js.ml`](https://github.com/facebook/flow/blob/master/src/typing/flow_js.ml). This is the file in which constraints (aka flows) are processed.

# Intro to Flows

Let's say Flow's [local inference phase](https://github.com/facebook/flow/wiki/The-Flow-Codebase:-Local-inference) visits the AST and sees the code `1 * 'hello'`. The type inference algorithm knows that multiplication always results in a number, so it says the result has the type `NumT` (Flow's internal type for numbers). However, it also emits two constraints

1. That the left operand is a number. Since Flow knows that `1` is a number, we write this as 

  ```
NumT (Literal 1) ~> AssertArithmeticOperandT
```

2. That the right operand is a number. Since Flow knows that `'hello'` is a string, we write this as

  ```
StrT (Literal 'hello') ~> AssertArithmeticOperandT
```

[`/src/typing/flow_js.ml`](https://github.com/facebook/flow/blob/master/src/typing/flow_js.ml) has a function called `flow`. It consists of a very long pattern match (if you're new to OCaml, that's just a very fancy switch case), which says what happens when TypeA flows to TypeB (`TypeA ~> TypeB`). For the above example, it has some code that looks like

```
    match (l, u) with
    ...
    | _, AssertArithmeticOperandT _ when numeric l -> ()
    | _, AssertArithmeticOperandT _ ->
      add_output cx ~trace (FlowError.EArithmeticOperand (reason_of_t l))
```

So when `NumT ~> AssertArithmeticOperandT`, `NumT` is `l` (short for lower) and `AssertArithmeticOperandT` is `u` (short for upper). Since `NumT` is numeric, nothing happens. But when there is a non-number lower, like `StrT`, an error will be output.

# Definition types and use types

All flows represent a definition type (def type) flowing into a use type. For example, a function call is represented as the flow `FunT ~> CallT`.

All types are defined in the file [`src/typing/type.ml`](https://github.com/facebook/flow/blob/master/src/typing/type.ml).

## Definition types

Definition types are usually what people talk about when they talk about the type systems. Data flow analysis tracks data as it flows through your program. Definition types are the types for that data. There's `StrT` to represent strings, `NumT` to represent numbers, `ObjT` to represent objects, `FunT` to represent functions, etc.

## Use types

Use types are less intuitive. They represent the various ways you use data in your program. You can call a function, which is represented by `CallT`. You can write `x+y` (addition or string concatenation), which is represented by `AdderT`. You can access a property in an object, which is represented by `GetPropT`

## Using definition types as use types

Sometimes you have code like `(123: number)`. This would generate the flow `NumT ~> UseT (NumT)`, which asserts that the expression `123` has the type `number`. `NumT` is a definition type normally, but if you wrap it with `UseT` you can turn it into a `UseT`