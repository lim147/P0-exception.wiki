This page introduces how to run our project. It contains the set up of the running environment as well as the interfaces of exception handling.

[[_TOC_]]


### Environment:
P0 compiler with exception handling is implemented with python and wabt. To run it, you will need to have the latest version(i.e. `1.0.28`) of wabt, as well as python3, installed.

- Option 1: `4TB3 Jupyter Hub` server has set up the proper environment, so you can simply upload the whole 'P0' folder from our repo to `4TB3 Jupyter Hub`. Then run the code in [testing](https://gitlab.cas.mcmaster.ca/cs4tb3-winter22/group-12/-/wikis/Testing) to see how exceptions are handled in our project.

- Option 2: Install the latest wabt on your local machine following the steps available https://github.com/WebAssembly/wabt ; make sure you also have python 3 and jupyter-notebook installed. Then you can run 'P0' the same way as above.

### How to compile input string with exception handling:
- Use `compileString` function the same as the assignment.
- Use `!wat2wasm --enable-exceptions filename.wat` to compile the wat file to wasm file. Don't forget the tag `--enable-exceptions` as it's required in WebAssembly exception handling.
- Use `runwasm(filename.wasm)` to run it. Only `runwasm` supports exception handling, other two functions `runwasmer` and `runpywasm` do not support exception handling.

### How Exceptions are handled:
- The complete interface examples are available in [P0.P0_Interface_Tests](https://gitlab.cas.mcmaster.ca/cs4tb3-winter22/group-12/-/blob/master/P0/P0_Interface_Test.ipynb) notebook.
- The implementation details can be seen in [Implementation](https://gitlab.cas.mcmaster.ca/cs4tb3-winter22/group-12/-/wikis/Implementation) wiki page.



### Translation Scheme 
| S              | code(S)                                                             |                        |
|---------------|--------------------------------------------------------------------|-----------------------|
| `throw i`       | `throw $ei` | `$ei` is an exception tag added by the compiler automaticly |
| `try S; catch i₁; S₁; …; catch iₙ; Sₙ`    | `try code(S)` <br> `catch $ei₁;` <br> `drop;` <br> `code(S₁)` <br>`…` <br> `catch $eiₙ;` <br> `drop;` <br> `code(Sₙ)` <br> `catch_all` <br> `end` <br> | note that `drop` is to pop out the exception tag 1| note that `drop` is to pop out the exception tag |


The below are some examples:


#### Explicit Exceptions:
- `throw` can be parsed following the grammar: `'throw' i` where i is integer that represents the exception tag. In the WebAssembly Code, tag `$ei` will be created accordingly.

    e.g.

    Input String:
    ```
    compileString("""
    procedure sqrt(x: integer) → (r: integer)
        if x < 0 then throw 39 
        else 
            r := 1
            while (r × r) ≤ x do
                r := r + 1
            r := r - 1
    program test
        var a: integer
            a ← sqrt(15)
            write(a)
    """) 
    ```

    WebAssembly Code:
    ```
    (module
    (import "P0lib" "write" (func $write (param i32)))
    (import "P0lib" "writeln" (func $writeln))
    (import "P0lib" "read" (func $read (result i32)))
    (tag $e39 (param i32))
    (func $sqrt (param $x i32) (result i32)
    (local $r i32)
    (local $0 i32)
    local.get $x
    i32.const 0
    i32.lt_s
    if
    i32.const 39
    throw $e39
    else
    ...
    )
    (func $program
    ...
    )
    (memory 1)
    (start $program)
    )
    ```

- `try-catch` can be parsed following the grammar: `'try' {'catch' i statementSuite}` where different statement can be executed based on the exception tag `i` being caught.

    e.g.

    Input String:
    ```
    compileString("""
    procedure foo(x: integer) → (r: integer)
        if x < 0 then throw 0
        else 
            if x < 10 then throw 10
            else r := x 
    program test
        var x, a: integer
        try
            x ← read()
            a ← foo(x)
            write(a)
        catch 0
            write(-1)
        catch 10
            write(5)
    """, 'multicatch.wat')
    ```
    
    WebAssembly Code:
    ```
    (module
    (import "P0lib" "write" (func $write (param i32)))
    (import "P0lib" "writeln" (func $writeln))
    (import "P0lib" "read" (func $read (result i32)))
    (tag $e10 (param i32))
    (tag $e0 (param i32))
    (func $foo (param $x i32) (result i32)
    (local $r i32)
    (local $0 i32)
    local.get $x
    i32.const 0
    i32.lt_s
    if
    i32.const 0
    throw $e0
    else
    local.get $x
    i32.const 10
    i32.lt_s
    if
    i32.const 10
    throw $e10
    else
    local.get $x
    local.set $r
    end
    end
    local.get $r
    )
    (func $program
    (local $x i32)
    (local $a i32)
    (local $0 i32)
    try
    call $read
    local.set $x
    local.get $x
    call $foo
    local.set $a
    local.get $a
    call $write
    catch $e0
    drop
    i32.const -1
    call $write
    catch $e10
    drop
    i32.const 5
    call $write
    catch_all
    end
    )
    (memory 1)
    (start $program)
    )
    ```
    

#### Implicit Exceptions:

**We pick there arbitrary numbers `110`, `111` and `112` to match three pre-defined exception types and use them in the implicit exception handling:**

|  Integer Exception Tag |    Exception    | Pre-defined Exception Keyword in P0 |
|------------------------|-----------------|-------------------------------------|
| 110  | Index out of bound | `indexoutofbound` |
| 111  | Division by 0 | `zerodiv` |
| 112  | Mod by 0 | `zeromod` |



- `Index Out Of Bound`: for expression arr[i], the `if-else` will be added to compare i with array's lower and upper bounds. If i is out of bound, throw the pre-defined exception tag `110`.
   
    To capture the exception, we `catch indexoutofbound` where `indexoutofbound` is the pre-defined exception keyword which matches to integer exception tag `110`.

    e.g.

    Input String:
    ```
    compileString("""
    var a: [1..2] → integer
    program fool
        var i: integer
        a[1] := 1; a[2] := 2
        try
            i ← read()
            write(a[i])
        catch indexoutofbound
            write(110)
    """, 'badindex.wat')
    ```
    
    WebAssemblyCode:
    ```
    (module
    (import "P0lib" "write" (func $write (param i32)))
    (import "P0lib" "writeln" (func $writeln))
    (import "P0lib" "read" (func $read (result i32)))
    (tag $e110 (param i32))
    (func $program
    (local $i i32)
    (local $0 i32)
    i32.const 0
    i32.const 1
    i32.store
    i32.const 4
    i32.const 2
    i32.store
    try
    call $read
    local.set $i
    local.get $i
    i32.const 1
    i32.lt_s
    if (result i32)
    i32.const 1
    else
    local.get $i
    i32.const 3
    i32.ge_s
    end
    if
    i32.const 110
    throw $e110
    else
    local.get $i
    i32.const 1
    i32.sub
    i32.const 4
    i32.mul
    i32.const 0
    i32.add
    i32.load
    call $write
    end
    catch $e110
    drop
    i32.const 110
    call $write
    catch_all
    end
    )
    (memory 1)
    (start $program)
    )
    ```

- `Div or Mod by 0`: for expression `x div y` or `x mod y`, the `if-else` will be added to compare y with 0. If y is 0, throw the pre-defined exception tag `111` for div; or `112` for `mod`.

    To capture the exception, we use `catch zerodiv` or `zeromod `where `zerodiv` and `zeromod` are the pre-defined exception keywords which match to integer exception tags `111` and `112` respectively.


    e.g. 

    Input String:
    ```
    compileString("""
    program fool
        var a, x: integer
        try
            x ← read()
            a := 10 div x
            write(a)
        catch zerodiv
            write(111)
    """, 'divby0.wat')
    ```
    
    WebAssembly Code:
    ```
    (module
    (import "P0lib" "write" (func $write (param i32)))
    (import "P0lib" "writeln" (func $writeln))
    (import "P0lib" "read" (func $read (result i32)))
    (tag $e111 (param i32))
    (func $program
    (local $a i32)
    (local $x i32)
    (local $0 i32)
    try
    call $read
    local.set $x
    local.get $x
    i32.const 0
    i32.eq
    if
    i32.const 111
    throw $e111
    else
    i32.const 10
    local.get $x
    i32.div_s
    local.set $a
    local.get $a
    call $write
    end
    catch $e111
    drop
    i32.const 111
    call $write
    catch_all
    end
    )
    (memory 1)
    (start $program)
    )
    ```
    





