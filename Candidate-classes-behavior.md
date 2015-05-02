**This is not an official document.**

This is an attempt to spec out how classes should behave under Flow.
In particular, I'm interested in implementing ES6 classes and introducing idioms for class use under ES5.

Interfaces
==========

JavaScript reserves `interface` and `implements` as a keywords, so something like `$interface` and `$implements` should be used to avoid name collisions in the distant future.
An interface should imply how its implementors can be used, not the structure underlying the implementors.
An ES6 class or a function may implement an interface, but a plain old object cannot--use Flow's `type`s instead.

The following syntax mirrors ES6 classes, but the semantics differ:

```js
$interface I {
  field: string;
  static field: string;
  method(): string;
  static method(): string;
}
```

The entry `method(): string` is sugar for `method: void => string`, and the entry `static method(): string` is sugar for `static method: void => string`.

Consider a couple of implementors:

```js
class A $implements I {
  constructor(s: string) {
    this.field = s;
  }
  method() { return this.field; }
  static method() { return "method on A"; }
}
A.field = "field on A";

function B(s: string) $implements I {
  this.field = s;
}
B.field = "field on B";
B.prototype.method = function () { return this.field; };
B.method = function () { return "method on B"; };
```

The `$implements I` implies that the following exist `A.field`, `B.field`, `A.method`, and `B.method`.
Additionally, given `var a = new A("a")` and `var b = new B("b")`, then `a.field`, `b.field`, `a.method`, and `b.method` exist.
Whether the references are resolved locally or somewhere up the prototype chain is irrelevant.
For instance, the following works fine:

```js
class C extends A $implements I {
  constructor() {
    super("");
    this.method = function () { return "override"; };
  }
}
```

The `$interface` syntax parallels that of ES6 classes, but has different semantics.
That may seem confusing, but ES6's objects admit

```js
var d = {
  field: "field on d",
  method() { return "method on d"; }
};
```

The `$interface` syntax is therefore more in line with ES6 generally, not just ES6 classes.

The `typeof` Operator
=====================

Given an interface and a class:

```js
$interface I<T> {
  f: T;
  static create(t: T): I<T>;
}

function A(f: string) $implements I<string> {
  this.f = f;
}
A.create = function (s) { return new A(s); }
```

The Flow signature `function k(a: A): A` implies that `k` maps an instance of `A` to an instance of `A`.
The instance(s) of `A` include the non-static fields of interface `I<string>`, `{ f: string }`.
Each instances also carries a `constructor` property that references `A`.
This is the typical case.

What if I want to provide a class to a function instead of an instance?
The `typeof` operator references types literally instead of prescribing an instance.
Consider the parameter `K`:

```js
k<T>(K: typeof I<T>, p: T): I<T> {
  return K.create(p);
}
```

The parameter `K` has all of the static properties of `I<T>` (`create`).
Further, an instantiation of `K` has all of the non-static properties of `I<T>` (`f`).

An interface with purely static or with purely non-static members overlaps with `type`s.
Given `$interface I { static a: number }`, `$interface J { a: number }`, and `type T = { a: number }`, the parameter type to the following function is redundant: `function f(k: J | T): void ...`.
The expression `typeof I` is excluded from the union because `x = new X()` for some `X $implements I` implies that `x` has an empty object shape, whereas `new k()` is a type error.

Legacy Class Interoperability
=============================

Under ES5, classes are simply functions upon which `new` operates.
Construction of an instance with the `new` operator should instruct Flow that the operand to `new` is a class.
Extending from a function should instruct Flow that the function is a class.

Extending a Function
--------------------

I see nothing in the ES6 specification that excludes extending from a function, e.g.

```js
function Base(x: number) {
  this.x = x;
}
Base.prototype.squared = function(): number {
  return this.x * this.x;
}

class Derived extends Base {
  constructor(x: number) {
    super(x);
  }
  cubed(): number {
    return this.squared() * this.x;
  }
}
```

This construction should be supported.

Given class `Base`, `var b = Base()` is an error.
Unfortunately, many JSers have decided that classes should admit construction without a `new` operator, e.g.

```js
function Bummer() {
  if (typeof this !== 'object') { return new Bummer(arguments); }
  // ...
}
```

The "exists `class K extends Bummer` or "exists `new Bummer()`" iff not exists `var b = Bummer()`" constraint could be relaxed later under community pressure to detect the `Bummer` constructor as a class declaration idiom.
Personally, I would lobby against admitting `new`less class instantiation, but it will show up in the issue tracker.

Extending Without ES6
---------------------

Most inheritance schemes under ES5 propagate prototype properties, but do not bother with statics.
This contradicts the behavior of ES6.
Implement interfaces under ES5.
Flow should take care of verifying signatures up the prototype chain.
For instance,

```js
var utils = require("utils");

$interface AI {
  method(): string;
  static method(): string;
}

function A() $implements AI {
  method() { return "a"; }
  anotherMethod() { return 5; }
  static method() { return "A"; }
  static anotherMethod() { return 6; }
}

function B() $implements AI {
  static method() { return "A"; }
}
utils.inherits(B, A);
// OK (`method` and `static method` have been provided)

function C() $implements AI {}
utils.inherits(C, A);
// NG (`utils.inherits` doesn't provide `static method`)
