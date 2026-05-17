
## Introduction

The main way to use Flexpressions is with Whiteboard: a special, simple syntax for constructing expressions. If Flexpressions was perfect, this guide would feel pointless, as the tool doesn't seek to make new structures but rather adapt structures from standard algebra.

This page covers most Flexpressions use cases, but there is also an [[Advanced Usage Guide]], and many implementation details and API features are omitted from this basic guide.

## Using Whiteboard

### The Basics

It's simple! There are just a few things to keep in mind:
- All coefficients are doubles
- All powers/degrees are ints (0 to 255 only)
- All independent variables are [[Flex Variables]] (e.g., Flex.x, Flex.y)

Here's the high-level summary for [[Flex Variables]]. Normally, on paper, you would just write "x." However, to overcome limitations imposed by the compiler, expressions use "Flex variables" instead. Yes, it also means you can only use the 4 independent variables that Flex supports (x, y, z, t). It's just a little bit of necessary boilerplate (that has some benefits, but I digress).

Doubles, [[Flex Variables]], and [[Monomial (MonoEx)]] are all considered _terms_. A [[Monomial (MonoEx)]] is just a double times some variables each taken to some power. A [[Polynomial (PolyEx)]] is just a series of terms. All of the aforementioned are mathematical _expressions_. None of these rules stray from regular old algebra (besides only allowing positive integer powers, but that is a rule for polynomials anyways!). 

### Operators

You can use the following operators to compose expressions with Whiteboard:
```
+, -, - (unary), *
```
These operators work exactly how you would expect. Any expressions can be added to each other, subtracted from one another, or multiplied with each other. The result is some new expression, either a [[Polynomial (PolyEx)]] or a [[Monomial (MonoEx)]] (typically the former). Of course, with Whiteboard, you don't need to worry about what objects are important when! 

Two additional operators are more restricted in their usage, but the first one is highly important:
```
^, /
```
As stated, all powers are ints, so you can use `^` to take any expression to an int power. A crucial rule for the `^` operator is you must wrap it in parenthesis to overcome the compiler's order of operations! 

You can also divide any expression by a double with `/`, but not the other way around, and expressions cannot be divided by one another. This would produce rational functions, which are not polynomials. 

### Example Usage

Again, the result of these operators is some sort of expression. Here are some examples:

```
PolyEx quadratic = Flex.x ^ 2;                   // creates x^2. (okay to skip parenthesis since it is all alone)
PolyEx cubic = (Flex. z ^ 3) + 2 * Flex.z + 7;   // creates z^3 + 2z + 7
PolyEx twoDim = Flex.x + Flex.y / 2;             // creates x + 0.5y (fractions not supported)
PolyEx single = Flex.t + Flex.t;                 // creates 2t
```
[[Polynomials (PolyEx)]] handle combining like terms and ordering expressions so no worries there! 

### A Note on Expressions

Sorry to burst your bubble, but (for the most part) all you can do with lone polynomials is operations with other expressions. That said, now that we know how to compose expressions, we can talk about evaluating them.

## Functions

### How and What

I told you Whiteboard was easy! We can put Whiteboard expressions into [[Functions]] directly:

```
Function f = (Flex.x ^ 2) + (Flex.y ^ 2); // creates f(x, y) = x^2 + y^2. 

Function g = new Function(cubic, "g");    // creates g(z) = z^3 + 2z + 7. constructor allows custom function name, while first param takes 
                                          // an expression, which could be written in whiteboard or just be a reference to another expression. 
```

[[Functions]] are used to evaluate expressions at specific points (specific input values for the expression's independent variables). Let's continue to use `f` and `g` from the previous snippet. 

On paper, for a function f(x) = x^2, you would write f(2) = 4. Instead of using parenthesis, Flexpressions are evaluated using the array index operator `[]`. Note that expressions by themselves cannot be evaluated, but [[Functions]] are used to evaluate expressions. Here's how this looks:

```
double fResult = f[1,2]; // computes f(1, 2), aka 1^2 + 2^2, which is 5. 

double gResult = g[3];   // computes g(3), aka 3^3 + 2(3) + 7, which is 40.
```

### Dynamic Behavior

Functions adapt to the variables they contain. Even though `f` contains _x_ and _y_, and `g` only contains _z_, you are able to evaluate the functions by only taking into account the variables you know the function contains. You must pass inputs in the following fixed order: _x, y, z, t._ Polynomials also sort themselves based on this order.

```
Function p = Flex.x + Flex.z;

double fResult = f[2, 1]; // a function of x and y. 
                          // x = 2, y = 1

double pResult = p[6, 7]; // a function of x and z.
                          // x = 6, z = 7 (no y value)

double gResult = g[9];    // a function of z.
                          // z = 9 (no x, y, or t)

// Even though the functions have different variables, you pass them in the same way. Just stick to the fixed ordering (x,y,z,t)! 

```
_For more info on this and other technical stuff, take a peek at the other pages in this wiki._

You can change the expression attached to a function at any time by modifying the Expression parameter:
```
g.Expression = Flex.y ^ 99;
```

## String Stuff

Okay, one more thing. All objects (expressions + functions) can be printed (or more generally, represented as strings) just fine:
```
Console.WriteLine(quadratic);           // "x^2"
Console.WriteLine(Function.Cubic);      // "f(x) = x^3"      
Console.WriteLine(Flex.t + Flex.x + 6); // "x + t + 6" (note: sorted)
Console.WriteLine(g);                   // "g(y) = y^99" (note: this used to be a function of z, but we changed it!)
```

## End

Congrats! You now know how to use Whiteboard, write up expressions, and evaluate functions.

To get the most out of Flexpressions, take a look at the [[Advanced Usage Guide]]!

```
Function heinousPoly = ( 13 * ( Flex.x ^ 7 ) * ( Flex.y ^ 4 ) )
			                - ( 8 * ( Flex.z ^ 5 ) * ( Flex.t ^ 9 ) )
/*You can*/		            + ( 42 * ( Flex.x ^ 2 ) * Flex.y * ( Flex.z ^ 3 ) * ( Flex.t ^ 2 ) )
/*really*/		            - ( 256 * ( Flex.y ^ 12 ) )
/*do whatever.*/            + ( ( ( Flex.x ^ 5 ) * ( Flex.t ^ 6 ) ) ^ 2)
					        + 123;
```




