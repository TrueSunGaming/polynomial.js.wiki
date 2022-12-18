# Class: Expression

Syntax:
```js
new Expression(args: number[]); // Parts of an expression in the form a+bx+cx^2+...
```

## Properties
```js
Expression.parts: number[] // Parts of an expression in the form a+bx+cx^2+...
Expression.copy: Expression // (getter) A clone of the expression.
Expression.str: string // (getter) Converts an expression to a string.
Expression.html: string // (getter) Converts an expression to a string of HTML with <sup> elements for exponents.
```
## Methods
```js
Expression.toString(): string // Converts an expression to a string.
Expression.toHTML(): string // Converts an expression to a string of HTML with <sup> elements for exponents.
Expression.add(expr: Expression): Expression // Adds expr to the expression.
Expression.sub(expr: Expression): Expression // Subtracts expr from the expression.
Expression.multSingle(coef: number, pow: number): Expression // Multiplies the expression by a monomial expression.
Expression.divSingle(coef: number, pow: number): Expression // Divides the expression by a monomial expression.
Expression.mult(expr: Expression): Expression // Mutliplies the expression by expr.
Expression.div(expr: Expression): Expression // Divides the expression by expr.
Expression.equal(expr: Expression): boolean // Returns whether or not the expression and expr are equal.
Expression.trim(): Expression // Removes any zeros past the last term in the expression.
Expression.pow(pow: number): Expression // Exponentiates the expression to integer power pow. Does nothing if not a positive integer or 0. A power of 0 returns 1.
```
## Static Properties
```js
static Expression.ZERO: Expression // An expression representing zero.
static Expression.ONE: Expression // An expression representing one.
static Expression.X: Expression // An expression representing the variable x.
```
## Static Methods
```js
static Expression.single(coef: number, pow: number): Expression // Creates a monomial expression with coefficient coef and power pow.
```
