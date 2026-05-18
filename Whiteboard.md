## Overview

Whiteboard is the embedded domain-specific language implemented within Flexpressions. It is intended to make math in C# look as close to math on a whiteboard as possible.

## Well, what actually is it?

Strip away the jargon, and Whiteboard actually isn't anything too special. The system is made possible by two things:
- Implicit typecasts
- Custom operators

_(some may say typecasts are a kind of operator, which then means Whiteboard just relies one one thing!)_

## How does it work?

Take the following code snippet:

```
PolyEx polynomial = 4 * (Flex.x ^ 3) + 9 * (Flex.x ^ 2) + 2 * Flex.x + 1; // 4x^3 + 9x^2 + 2x + 1
```

Here's exactly what happens:

1. The runtime processes the right-hand side by order of operations, so parentheses first. Within the parentheses, MonoEx objects are created, specifically `x^3` and `x^2`. 

- _Note: The `^` operator in programming is traditionally the binary `XOR` operator, which has very low priority in the order of operations. As such, things to a power must always be wrapped in parenthesis in Whiteboard._

2. Order of operations continues. Multiplication comes first, and we end up multiplying various MonoEx objects with some doubles, producing new monomials `4x^3` and `9x^2`. Additionally, we multiply a double with a lone Flex variable, producing a new monomial `2x`.

3. We now have a bunch of terms being added together, so go left to right. The first two monomials are added, producing the polynomial `4x^3 + 9x^2`. 

4. Now we have to add the monomial `2x` with the polynomial `4x^3 + 9x^2`. Internally, we just check if the operation involves like terms. If not, just insert it in an appropriate position _(sorting doesn't actually happen yet, but that's unimportant, and the expression was written in a sorted manner anyways)_. We now have a new polynomial `4x^3 + 9x^2 + 2x`.

5. Finally, we have to add a polynomial with a double. This double can easily become a MonoEx with itself as the coefficient and no variables, and then we repeat the process from the previous step. We finally end up with `4x^3 + 9x^2 + 2x + 1.`

Nothing crazy is going on in the background. The only thing to note is that operations between expressions with Whiteboard do create new expressions (the original expressions are unmodified). This aligns with how math generally works and has its own technical benefits but also is the core performance burden associated with Flexpressions.