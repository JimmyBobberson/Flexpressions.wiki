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

| Parameter | type | get | set |
| :--- |:---|:--- |:--- |
| Expression | [[Polynomial (PolyEx)]] | Access the polynomial associated with `this`. | Set the polynomial associated with `this`. |
| NumVars | `int` | Access the number of variables `this` function is dependent on. | n/a |
| Name | `string` | Access the name associated with `this`. | Set the name associated with `this`. |

## Methods

