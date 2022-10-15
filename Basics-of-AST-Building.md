Let us ponder a simple C++ function, and how we would generate an AST purely via operator overloading and type substitution
```cpp
T f(const U& arg0, V& arg1, Z arg2)
{
    arg1 *= 5;
    arg2 += arg0;
    someGlobal = arg2;
    return arg0+arg2;
}
```

Our grammar for the interior of a function probably looks something like this
```
S -> s S
s -> Expression s
```

Consing function ASTs/declarations
```
template<StringLiteral identifier, Type... parameterTypes>
class Function;
```

Treat all functions as void, let the return type be a "special" first reference argument, exchange `return value` for an `=` assignment into the returnval, then only keep void returns.
```cpp
void f(T& retval, const U& arg0, V& arg1, Z arg2)
{
    arg1 *= 5;
    arg2 += arg0;
    someGlobal = arg2;
    retval = arg0+arg2;
    return;
}
```

AST of the function would be, where each Assignment would be to a modifiable reference argument
```
Statement
|         \
Assignment  Statement
            |         \
            Assignment  Statement....
```

However:
- its not enough to keep track of all accessible variables and function's side effects, code would have to be pure functional
- this would reorganise our code when codegenning
- Reflection alone won't be able to generate the output we want

# How to tackle AST building

Take for example this:
```
arg1 *= 5;
```
would generate an AST node
```
AssignMultiply("arg1",Constant(5))
```
great but where do we store it?

We could make `arg1` store its own current AST expression chain, however this would lose the chain of previous computations if:
- reassigned
- computation was performed under flow control
Also, again this has the side-effect of reorganizing our code. Some of this could be solved with SSA but the result looks nothing like the original.

# The only way

So the only way to generate the AST without changing what the code looks like (only via operator overloads) and its ordering, is to use a "global" variable, more precisely to use a threadlocal static, like outputting to `stdout` (except better because `reflexpr(this)` is illegal).

Then our AST looks like this:
```
Statement
|         \
Expression Statement
            |         \
            Expression Statement....
```

We need to actually "run" the function to compute the AST, and the function cannot be `constexpr` or `consteval` because of the reliance on that global var.

# BONUS ROUND: Scoping

We cannot actually record AST nodes' references to variables "by name" like so:
```
AssignMultiply("arg1",Constant(5))
```

Because we'd run into problems in this case
```cpp
float x = 3.f;
{
   float x = 2.f;
   return x;
}
```

Therefore each variable needs to store its own name inside itself when its constructor runs, but it also needs an UUID of some sort to be used as a handle for referencing.

The variable would need to store its own name because no amount of Reflection in C++ could give you the original variable name of the argument that's being passed to a function (which is what an overloaded operator is). 