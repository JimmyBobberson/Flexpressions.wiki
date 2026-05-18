## Overview

```
public class Function
```

A function holds a [[Polynomial (PolyEx)]] and can evaluate it at different points. Functions can also be differentiated and converted to string.

## Quickstart

## Construction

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

The Function class also provides static access to some common functions:

| Static Member/Method | Return Type | Description / Math Equivalent |
| :--- | :--- | :--- |
| `Zero` | `Function` | The constant function yielding `0`. |
| `Linear` | `Function` | A standard 1D linear function ($f(x) = x$). |
| `Quadratic` | `Function` | A standard 1D quadratic function ($f(x) = x^2$). |
| `Cubic` | `Function` | A standard 1D cubic function ($f(x) = x^3$). |
| `Linear2D` | `Function` | A 2D plane function ($f(x, y) = x + y$). |
| `Linear3D` | `Function` | A 3D space function ($f(x, y, z) = x + y + z$). |
| `ConstantFunctionFor(double num)` | `Function` | Creates a constant function equal to `num`. |

## Parameters

## Functions

