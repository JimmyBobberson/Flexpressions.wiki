# Overview

```
public class Function
```

A `Function` holds a [[Polynomial (PolyEx)]] and can evaluate it at different points. `Functions` can also be differentiated and represented as `strings`.
# Manual

## Quickstart

Create Functions using Whiteboard and evaluate them with the array index operator `[]`. 

```
Function myFunction = 6 * (Flex.x ^ 3) + 2 * (Flex.x ^ 2) + 7; // f(x) = 6x^3 + 2x^2 + 7
double input = 16;

Console.WriteLine(myFunction[input]);                          // f(16)

myFunction.Expression = Flex.t ^ 5 + Flex.y;                   // f(y, t) = y + t^5 (matches fixed order of variables)
Function myDerivative = myFunction.Derivative(Flex.t);         // f'(t) = 5t^4

Console.WriteLine(myDerivative[input]);                        // f'(16)

```

## Construction

### Creating Functions

You can construct Function objects with Whiteboard:

```
Function f = Flex.x ^ 2; 
```

Or use one of the explicit constructors:

```
Function(PolyEx poly, [string functionName])

Function(MonoEx mono, [string functionName]) 

Function(Function other)
```

All constructors ultimately initialize the object with a [[Polynomial (PolyEx)]]. Constructors that do not pass a functionName will use a default name. The same applies for composition with Whiteboard. The copy constructor copies the name from the source Function.

### Static Construction

The Function class provides static access to some common functions. All of the following return a Function.

| Static Member/Method | Description / Math Equivalent |
| :--- |:--- |
| `Zero` | The constant function yielding `0`. |
| `Linear` | A standard 1D linear function ($f(x) = x$). |
| `Quadratic` | A standard 1D quadratic function ($f(x) = x^2$). |
| `Cubic` | A standard 1D cubic function ($f(x) = x^3$). |
| `Linear2D` | A 2D plane function ($f(x, y) = x + y$). |
| `Linear3D` | A 3D space function ($f(x, y, z) = x + y + z$). |
| `ConstantFunctionFor(double num)` | Creates a constant function equal to `num`. |

## Parameters

### Basic Parameters

| Parameter | Type | get | set |
| :--- |:---|:--- |:--- |
| Expression | `PolyEx` | Access the [[Polynomial (PolyEx)]]associated with `this`. | Set the polynomial associated with `this`. |
| NumVariables | `int` | Access the number of variables `this` function is dependent on. | n/a |
| Name | `string` | Access the name associated with `this`. | Set the name associated with `this`. |
| Signature | `string` | Access this function's signature as a string, i.e. `"f(x)"`. | n/a |
| Variables | `Flex[]` | Create an array which contains each variable present in the function, in appropriate sorted order | n/a |


## Operators

### Function Evaluation

Functions are evaluated using the array index operator `[]`:

```
double this[params double[] inputs]
```

`inputs` accepts a variable number of inputs. If the number of inputs does not match `NumVars`, an `ArgumentException` will be thrown. 

`inputs` takes inputs in the order of variables defined by [[Flex Variables]], omitting the variables not present in the function. The idea is to input variables just as you would write it on a whiteboard. If you have a function $f(z) = z^3$, you only need to pass in the value for $z$, and must neglect all other variables, since the function only depends on $z$. Likewise, if you have a function $f(x, y) = x + y$, you only need to pass in $x$ and $y$, and should pretend no other variables exist.

```
Function cube = Flex.z ^ 3;
Function plane = Function.Linear2D; 

double outputSum = cube[2] + plane[1,2];
```

When calling the array index operator to evaluate a function, consider the following:
- Which variables are present in my function?
- What is the ordering of variables? (note: it never changes!) 

### Casts

| From | To | Implicit/Explicit | Notes |
| :--- | :--- |:--- | :--- |
| `PolyEx` | `Function` | Implicit | Creates a new `Function` using the `PolyEx`|
| `MonoEx` | `Function` | Implicit | Creates a new `Function` using the `MonoEx` as a `PolyEx`|
| `double` | `Function` | Implicit | Creates a new `Function` using the `double` as a `MonoEx`|
| `Flex` | `Function` | Implicit | Creates a new `Function` using the `Flex` as a `MonoEx`|


## Methods

### General Methods

| Method | Return Type | Returns | 
| :--- | :--- |:--- |
| `ContainsVariable(Flex variable)` | `bool` | `true` if the variable is present in this function, `false` otherwise |

### Calculus Methods

| Method | Return Type | Returns | 
| :--- | :--- |:--- |
| `Differentiate([Flex changeInVariable], [int order])` | `Function` | this `Function` as the higher-order derivative or partial derivative of itself prior to the function call, with respect to `changeInVariable` (mutates this). Omitting `order` uses 1, and omitting `changeInVariable` uses the first variable present in the function based on sorted order (convenient for single variable functions) |
| `Derivative([Flex changeInVariable], [int order])` | `Function` | A new `Function` which is the higher-order derivative or partial derivative of this `Function` with respect to `changeInVariable`. Omitting `order` uses 1, and omitting `changeInVariable` uses the first variable present in the function based on sorted order (convenient for single variable functions) |
| `Gradient()` | `Function[]` | An array of `Functions` where each element is a derivative of this `Function` with respect to one of the variables it contains, following standard variable ordering |

### String Methods

| Method | Return Type | Returns | 
| :--- | :--- |:--- |
| `ToString()` | `string` | A string representing the function equation, e.g. `"f(x) = x^2"` |
| `ExpressOutput(params double[] inputs)` | `string` | A `string` representing the function equation at a specific point, e.g. `"f(2) = 4"` |

_Note: For ExpressOutput, pass inputs as described for the array index operator `[]` (used for evaluating a function) _

# Implementation Stuff

### A Note On Variables

`Functions` have fallback behavior for when their associated polynomial has no independent variables.

Case 1: The function was constructed with a constant polynomial expression. In this case, the function will recognize itself as being dependent on some default variable.

```
Function horizontal = 2;

Console.WriteLine(horizontal); // prints "f(x) = 2"
```

Case 2: The function's Expression parameter is used to change the function's associated polynomial to a constant expression. In this case, the function will recognize itself as being dependent on the variables it used last. 


```
Function radius = (Flex.x ^ 2) + (Flex.y ^ 2);
radius.Expression = 3;

Console.WriteLine(radius); // prints "f(x, y) = 3"
```


### Misc

`Functions` use the common "exponentiation by squaring" algorithm to take something to the power of `n` in `log(n)` time.

The default name for functions is `f` and the default variable is `"x"` or `Flex.x`. 

