## Overview

```
public class Function
```

A function holds a [[Polynomial (PolyEx)]] and can evaluate it at different points. Functions can also be differentiated and converted to string.

## Quickstart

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

All constructors ultimately initialize the object with a [[Polynomial (PolyEx)]]. Constructors that do not pass a functionName will use a default name (f). The same applies for composition with Whiteboard. The copy constructor copies the name from the source Function.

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
| NumVars | `int` | Access the number of variables `this` function is dependent on. | n/a |
| Name | `string` | Access the name associated with `this`. | Set the name associated with `this`. |

### Function Evaluation

Functions are evaluated using the array index operator `[]`:

```
double this[params double[] inputs]
```

`inputs` accepts a variable number of inputs. If the number of inputs does not match `NumVars`, an `ArgumentException` will be thrown. 

`inputs` takes inputs in the order of variables defined by [[Flex Variables]], omitting the variables not present in the function. The idea is to input variables just as you would write it on a whiteboard. If you have a function ($f(z) = z^3$), you only need to pass in the value for z, and must neglect all other variables, since the function only depends on z. Likewise, if you have a function ($f(x, y) = x + y$), you only need to pass in x and y, and can pretend any other variables don't exist.

```
Function cube = Flex.z ^ 3;
Function plane = Function.Linear2D; 

double outputSum = cube[2] + plane[1,2];
```

When calling the array index operator to evaluate a function, consider the following:
- Which variables are present in my function?
- What is the ordering of variables? (note: it never changes!) 

## Methods

### General Methods

| Method | Return Type | Returns | 
| :--- | :--- |:--- |
| `ExpressOutput(params double[] inputs)` | `string` | A `string` representing the function equation at a specific point |
| `ContainsVariable(Flex variable)` | `bool` | `true` if the variable is present in this function, `false` otherwise |

Note: For ExpressOutput, pass inputs as described for the array index operator `[]` (used for evaluating a function) 

### Calculus Methods

| Method | Return Type | Returns | 
| :--- | :--- |:--- |
| `Derivative(Flex changeInVariable)` | `Function` | The derivative or partial derivative `Function` of this function with respect to `changeInVariable` |
| `Derivative(int order, Flex changeInVariable)` | `Function` | The higher-order derivative or partial derivative of this `Function` with respect to `changeInVariable` |
| `Gradient()` | `Function[]` | An array of `Function`s where each element is a derivative of this `Function` with respect to one of the variables it contains, following standard variable ordering |

## Operators

### Casts
