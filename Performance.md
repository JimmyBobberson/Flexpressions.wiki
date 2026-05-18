# Runtime Battery Output

Below are the results of a custom stress test for various operations.

### Specs and Details

Intel Core Ultra 9 185H, Windows 11.
Run without debugging, .NET 10.

Output as of 5/17/2026. These aren't carefully selected; I just ran it once and took the results.

### Runtime

````
Whiteboard Allocation          | 100,000 ops | Total: 220  ms | Per Op: 2200.00 ns
Mutable Builder Allocation     | 100,000 ops | Total: 54   ms | Per Op: 540.00 ns
Evaluation f[x,y,z]            | 100,000 ops | Total: 74   ms | Per Op: 740.00 ns
Partial Derivative (df/dx)     | 100,000 ops | Total: 20   ms | Per Op: 200.00 ns
Gradient Vector                | 100,000 ops | Total: 122  ms | Per Op: 1220.00 ns
Equality Check (==)            | 100,000 ops | Total: 136  ms | Per Op: 1360.00 ns
````

### Memory

````
Whiteboard Allocation          | 10,000 ops | Per Op: 1288.00 Bytes
Mutable Builder Allocation     | 10,000 ops | Per Op: 672.00 Bytes
Evaluation f[x,y,z]            | 10,000 ops | Per Op: 384.00 Bytes
Partial Derivative (df/dx)     | 10,000 ops | Per Op: 464.00 Bytes
Gradient Vector                | 10,000 ops | Per Op: 1960.00 Bytes
````

### Battery Code

I did not write the testbenches; they are totally AI-generated. See Tests.cs in the repository if you're curious what is actually running behind the scenes. 