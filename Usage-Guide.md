The main way to use Flexpressions is with Whiteboard: a special, simple syntax for constructing expressions. 

## How To Use Whiteboard

It's simple! There are just a few things to keep in mind:
- All coefficients are doubles
- All powers/degrees are ints
- All independent variables are [[Flex Variables]] (e.g., Flex.x, Flex.y)

Doubles, ints, [[Flex Variables]], and [[Monomial (MonoEx)]] are all considered _terms_. A polynomial is just a series of terms. All of the aforementioned are mathematical _expressions_. None of these rules stray from regular old algebra (besides only allowing ints as powers, but that is a rule for polynomials!). 

You can use the following operators to compose expressions with Whiteboard:
```
+, -, - (unary), *
```
These operators work exactly how you would expect. Any expressions an be added to each other, subtracted from one another, or multiplied with each other. The result is some new expression, either a [[Polynomial (PolyEx)]] or a [[Monomial (MonoEx)]]. Of course, with Whiteboard, you don't need to worry about what objects are important when! 

Two additional operators are more restricted in their usage, but the first one is very important:
```
^, /
```
As stated, all powers are ints, so you can use `^` to take any expression to a power. An important rule for the `^` operator is you must wrap it in parenthesis to overcome the compiler's order of operations! You can also divide any expression by a double, but not the other way around, and expressions cannot be divided by one another. This would produce rational functions, which are not polynomials. 

Again, the result of these operators is some sort of Expression. Here are some examples:

```
PolyEx quadratic = Flex.x ^ 2; // creates x^2 
PolyEx cubic = (Flex. z ^ 3) + 2 * (Flex.z) + 7; // creates z^3 + 2z + 7
PolyEx 2D = Flex.x + Flex.y / 2; // creates x + 0.5y
MonoEx single = Flex.t; // creates t. Not recommended to create monomials directly
```

I told you it was easy! We can also put these Whiteboard expressions into functions directly:

```
Function f = (Flex.x ^ 2) + (Flex.y ^ 2); // creates f(x) = x^2 + y^2;
Function g = new Function(single, "g"); // creates g(t) = t;
```




