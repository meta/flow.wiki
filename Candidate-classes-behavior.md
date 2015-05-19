**This is not an official document.**

This is an attempt to spec out how classes should behave under Flow.
In particular, I'm interested in implementing ES6 classes and introducing idioms for class use under ES5.

Interfaces
==========

Analogous to Flow's `type T = {...}` syntax, I like `type U = class {...}` for interfaces.
The body syntax parallels that of Flow's objects, but any entry can be prefixed with a `static`.
JavaScript reserves `implements` as a keyword, so `$implements` should be used by *explicit* interface implementors to avoid name collisions in the distant future.

Consider the following interface:

```js
type I = class {
  field: string;
  static field: string;
  method(): string;
  static method(): string;
}
```

For implementor `A` of interface `I`, the following are available:
* `A.field` of type `string` and
* `A.method` of type `void => string`.
Such `A`s may be required with a `typeof I` annotation.

The interface carries no implication of how instance fields and methods are stored.
For instance, the non-static `method` above could be at `A.prototype.method`, but it isn't necessarily.
Taking `var a = new A()`, the non-statics become available and the statics remain available:
* `a.field` of type `string`,
* `a.method` of type `void => string`,
* `a.constructor.field` of type `string`, and
* `a.constructor.method` of type `void => string`.
Such `a`s may be required with an `I` annotation.

Type intersection provides interface extension semantics: `type J = I & class {...}`.
The ES6 analogous `type J = class extends I {...}` can be implemented as sugar someday.

Legacy Class Interoperability
=============================

Under ES5, classes are simply functions upon which `new` operates.
* Construction of an instance with the `new` operator instructs Flow that the operand to `new` is a class.
* Creating a class by extending from a function instructs Flow that the function is a class.
* Appending `$implements I` to a function definition for some interface `I` instructs Flow that the function is a class.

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

A function cannot act like a function *and* a class (`var b = Base(5)` is an error).
Unfortunately, many JSers have decided that classes should admit construction without a `new` operator, e.g.

```js
function Bummer() {
  if (typeof this !== 'object') { return new Bummer(arguments); }
  // ...
}
```

The "exists `class K extends Bummer` or exists `new Bummer()` iff not exists `var b = Bummer()`" constraint could be relaxed later under community pressure to detect the `Bummer` constructor as a class declaration idiom.
Personally, I would lobby against admitting `new`less class instantiation, but it will show up in the issue tracker.

Extending Without ES6
---------------------

Most inheritance schemes under ES5 propagate prototype properties, but do not bother with statics.
This contradicts the behavior of ES6.
Consider

```js
var utils = require("utils");

type AI = class {
  method(): string;
  static method(): string;
}

function A() $implements AI {
  method() { return "a"; }
  anotherMethod() { return 5; }
  static method() { return "A"; }
  static anotherMethod() { return 6; }
}

function B() $implements AI {}
utils.inherits(B, A);
```

The `B` class should be excluded from signature `(typeof A => string)`.
I'm less certain that instances of `B`, say `b`, should be excluded from signature `(A => string)` (`b.constructor.method` is missing), but I'm fine excluding it on the first pass.

Then how about 

```js
function C() $implements AI {}
utils.inherits(C, A);
C.method = function () { return "C"; }

function D() $implements AI {}
utils.inherits(D, A);
D.method = A.method;
```

Should Flow exclude `C` or `D` themselves from signature `(typeof A => string)`?
The `C` and `D` classes do not implement the statics chaining of ES6.
Particularly, I can't use `super` within `C.method` and `D.method`.
Further, `C.super.method` and `D.super.method` are not available.
This excludes `C` and `D` from `(typeof A => string)`.

Should Flow exclude an instance of `C` or `D`, say `c` and `d`, from signature `(A => string)`?
Again, the statics chaining has broken, and I can't call `c.constructor.super.method()` nor `d.constructor.super.method()`.
This breaks my heart, but on the first pass `C` and `D` are excluded from `(A => string)`.

While the `C` and `D` exclusions look extreme (and I expect that they will break stuff, especially Node-streams related stuff), the `AI` interface provides the correct way to incorporate the `utils.inherits` brand of polymorphism.
Rather than `(A => string)` and `(typeof A => string)`, use `(AI => string)` and `(typeof AI => string)`.
The `utils.inherits` word choice is unfortunate.