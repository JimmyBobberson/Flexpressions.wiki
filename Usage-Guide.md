The main way to use Flexpressions is with Whiteboard: a special, simple syntax for constructing expressions. 
This page covers most Flexpressions use cases, but there is also an [[Advanced Usage Guide]], and many implementation details and API features are omitted from this basic guide.



## How To Use Whiteboard to Compose Expressions, and How to Use Functions

It's simple! There are just a few things to keep in mind:
- All coefficients are doubles
- All powers/degrees are ints
- All independent variables are [[Flex Variables]] (e.g., Flex.x, Flex.y)

Here's the high-level summary for [[Flex Variables]]. Normally, on paper, you would just write "x." However, to overcome limitations imposed by the compiler, expressions use "Flex variables" instead. It's just a little bit of boilerplate. Yes, it also means you can only use the 4 independent variables that Flex supports (x, y, z, t). 



Doubles, ints, [[Flex Variables]], and [[Monomial (MonoEx)]] are all considered _terms_. A [[Polynomial (PolyEx)]] is just a series of terms. All of the aforementioned are mathematical _expressions_. None of these rules stray from regular old algebra (besides only allowing ints as powers, but that is a rule for polynomials anyways!). 

You can use the following operators to compose expressions with Whiteboard:
```
+, -, - (unary), *
```
These operators work exactly how you would expect. Any expressions can be added to each other, subtracted from one another, or multiplied with each other. The result is some new expression, either a [[Polynomial (PolyEx)]] or a [[Monomial (MonoEx)]] (typically the former). Of course, with Whiteboard, you don't need to worry about what objects are important when! 

Two additional operators are more restricted in their usage, but the first one is highly important:
```
^, /
```
As stated, all powers are ints, so you can use `^` to take any expression to an int power. A crucial rule for the `^` operator is you must wrap it in parenthesis to overcome the compiler's order of operations! Additionally, the maximum power supported for any one variable is 255. You can also divide any expression by a double, but not the other way around, and expressions cannot be divided by one another. This would produce rational functions, which are not polynomials. 



Again, the result of these operators is some sort of expression. Here are some examples:

```
PolyEx quadratic = Flex.x ^ 2;                   // creates x^2 
PolyEx cubic = (Flex. z ^ 3) + 2 * (Flex.z) + 7; // creates z^3 + 2z + 7
PolyEx 2D = Flex.x + Flex.y / 2;                 // creates x + 0.5y
MonoEx single = Flex.t;                          // creates t. Not recommended to create monomials directly
```



I told you it was easy! We can also put these Whiteboard expressions into [Functions] directly:

```
Function f = (Flex.x ^ 2) + (Flex.y ^ 2); // creates f(x, y) = x^2 + y^2. 
Function g = new Function(cubic, "g");    // creates g(z) = z^3 + 2z + 7. constructor allows custom function name, while first param takes 
                                          // an expression, which could be written in whiteboard or just be a reference to another expression. 
```



What a good bridge. Now that we know how to compose expressions, we can talk about evaluating them. Functions are used to evaluate expressions at specific points (specific input values for the expression's independent variables). Let's continue to use `f` and `g` from the previous snippet. 

On paper, for a function f(x) = x^2, you would write f(2) = 4. Instead of using parenthesis, Flexpressions are evaluated using the array index operator `[]`. Note that expressions by themselves cannot be evaluated, but Functions can. Here's how this looks:

```
double fResult = f[1,2] // computes f(1, 2), aka 1^2 + 2^2, which is 5. 
double gResult = g[3]   // computes g(3), aka 3^3 + 2(3) + 7, which is 40.
```



Functions adapt to the variables they contain. Even though f contains x and y, and g contains z, you are able to evaluate the functions by only taking into account the variables you know the function contains. If a function only contains x and z, you would pass inputs the same way you would for f, which only takes x and y. Flex variables are always ordered _x, y, z, t_. Polynomial expressions are also ordered similarly. You must pass inputs in this order as well. 
_For more info on this and other technical stuff, take a peek at the other pages in this wiki._



You can change the expression attached to a function at any time by modifying the Expression parameter:
```
g.Expression = Flex.y ^ 99;
```



Okay, one more thing. All objects (expressions + functions) can be printed (or more generally, represented as strings) just fine:
```
Console.WriteLine(quadratic);           // "x^2"
Console.WriteLine(Function.Cubic);      // "f(x) = x^3"      
Console.WriteLine(Flex.t + Flex.x + 6); // "x + t + 6" (note: sorted)
Console.WriteLine(g);                   // "y^99" 
```


***


Congrats! You now know how to use Whiteboard. To get the most out of Flexpressions, take a look at the [[Advanced Usage Guide]]!




