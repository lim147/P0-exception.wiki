
This page contains the implementation details for `P0 compiler - Exception handling`. The code is inside the [P0 folder](https://gitlab.cas.mcmaster.ca/cs4tb3-winter22/group-12/-/tree/master/P0) in our repo.


**The Project is based on the `P0` in Chapter 05's JHub directory.**


[[_TOC_]]

### Change in `SC`
- The following symbols are defined: `THROW`, `TRY`, `CATCH`, `INDEXOUTOFBOUND`, `ZERODIV`, `ZEROMOD` (the last three are the pre-defined exception constants for implicit exception handling)

- The following keywords are added:
    - `'throw'`: THROW 
    - `'try'`: TRY
    - `'catch'`: CATCH
    - `'indexoutofbound'`: INDEXOUTOFBOUND
    - `'zerodiv'`: ZERODIV
    - `'zeromod'`: ZEROMOD
    

### Change in `P0`
- Add `Throw-statement`: `i` is an integer that represents the `exception tag`
    ```
    throw i
    ```
  
- Add `Try-catch-statement`: `S`, `T` are statements; `i` is an integer which represents the `exception tag`
    ```
     try S catch i₁ T₁ catch i₂ T₂ ...
    ```
   In implicit exception, `i` could also be the pre-defined exception keywords: `indexoutofbound`, `zerodiv`, `zeromod`

Therefore, the grammar for `statement` becomes:
```
statement ::=
    ... |
    "throw" integer |
    "try" statementSuite {"catch" (integer|implicitExcp) statementSuite}

implicitExcp ::= 'indexoutofbound' | 'zerodiv' |'zeromod'
```

To implement this grammar:
- Sybmols `THROW` and `TRY` should be added to `FIRSTSTATEMENT` set;
- Function `statement()` should be updated with throw and try-catch statements:
    ```py
    # Parse "throw" statement
    elif SC.sym == THROW:
        getSym();
        if SC.sym == NUMBER:
            n = Const(Int, SC.val); n = CG.genConst(n); getSym()
        else:
            mark("Exception tag expected")
        x = CG.genThrow(n.val) 
    # Parse "try-catch" block:
    # "try" statementSuite {"catch" (integer|implicitExcp) statementSuite}
    # implicitExcp ::= 'indexoutofbound' | 'zerodiv' |'zeromod'
    elif SC.sym == TRY:
        getSym(); t = CG.genTry() 
        x = statementSuite()
        while SC.sym == CATCH:
            getSym()
            if SC.sym == NUMBER:
                n = Const(Int, SC.val); n = CG.genConst(n)
                getSym()
                q = CG.genCatch(n.val) 
                y = statementSuite()
            # The integer exception tag for INDEXOUTOFBOUND, ZERODIV, ZEROMOD is 110, 111, 112 respectively
            elif SC.sym in {INDEXOUTOFBOUND, ZERODIV, ZEROMOD}:
                if SC.sym == INDEXOUTOFBOUND: q = CG.genCatch(110)
                elif SC.sym == ZERODIV: q = CG.genCatch(111)
                else: q = CG.genCatch(112)
                getSym()
                y = statementSuite()
            else:
                mark("Exception tag expected")
        x = CG.genCatchAll() 
    else: mark('statement expected')
    ```

### Change in `CGwat`

CGwat is updated with functions to translate P0 structures to WebAssembly exceptions. The **translation scheme** is available [here](https://gitlab.cas.mcmaster.ca/cs4tb3-winter22/group-12/-/wikis/Usage#translation-scheme).

- Declare exception tags:
    ```python
    # The exception will be integers in WebAssembly
    def __checkTag__(n): 
        global tag, asm 
    	if n not in tag: 
    	    tag += [n] 
    	    asm = asm[:4] + ['(tag $e%s (param i32))' % n] + asm[4:]
    ```
    
- Generate WebAssembly code `throw`:
    ```py
    def genThrow(n):
        __checkTag__(n)
        asm.append('i32.const %s' % n) # 'n' is the index of the tag
        asm.append('throw $e%s' % n) 
    ```    
 
- Generate WebAssembly code `try`:
    ```py
    def genTry():
        asm.append('try')
    ```

- Generate WebAssembly code `catch`: (global variables `implicitExcpHandling`, `endOfTry` are used for implicit exception handling)
    ```py
    def genCatch(n):
        global implicitExcpHandling, endOfTry
        if (implicitExcpHandling == True) and (endOfTry == False):
            endOfTry = True; asm.append('end')
        __checkTag__(n)
        asm.append('catch $e%s' % n) # 'n' is the index of the tag
        asm.append('drop')
    ```

- Generate WebAssembly code `catch_all`:
    ```py
    def genCatchAll():
        asm.append('catch_all')
        asm.append('end')
    ```

### Implicit Exception Handling:
Most of the errors can be detected by P0 and exceptions will be raised by function `mark()` in the process of compiling input strings to WebAssembly code. In this case, no valid wat file will be generated. 

However, some run-time errors still exist even though a valid wat file can be generated and compiled to wasm. To handle this scenario, `implicit exception` needs to be thrown for the specious code block. 

In our project, we handle three common errors `Index out of bound`, `Division by 0` and `Mod by 0`. We pre-define three exception keywords for these exceptions respectively. In the implementation level, the three exception keywords match to three arbitrary integer exception tags:

|  Integer Exception Tag |    Exception    | Pre-defined Exception Keyword in P0|
|------------------------|-----------------|---------------------|
| 110  | Index out of bound | `indexoutofbound` |
| 111  | Division by 0 | `zerodiv` |
| 112  | Mod by 0 | `zeromod` |


**More details are available [here](https://gitlab.cas.mcmaster.ca/cs4tb3-winter22/group-12/-/wikis/Usage#implicit-exceptions).**



The implementation of Implicit Exception Handling is inside `CGwat`:

- Index out of bound:

  For an array expression `arr[i]`, compare the index value with the array's lower and upper bounds to see if the index is within the range. If it's within the range, execute normally; otherwise, throw exception tag `110`. 

  The following code is changed inside function `genIndex(x, y)`:
  ```py
  def genIndex(x, y):
    global implicitExcpHandling
    # x[y], assuming x.tp is Array and x is global Var, local Ref, stack Ref
    # and y is Const, local Var, global Var, stack Var
    if type(x) == Var: # at x.adr
        if type(y) == Const: 
            x.adr += (y.val - x.tp.lower) * x.tp.base.size
            x.tp = x.tp.base
        else: # y is global Var, local Var, stack Var
            # Implicit Exception Handling for x[y]:
            implicitExcpHandling = True
            # Compare y's value with lower bound(x.tp.lower) and upper bound(x.tp.lower+x.tp.length)
            loadItem(y)
            asm.append('i32.const ' + str(x.tp.lower)) # lower bound
            asm.append('i32.lt_s'); asm.append('if (result i32)'); 
            asm.append('i32.const 1'); asm.append('else');
            loadItem(y)
            asm.append('i32.const ' + str(x.tp.lower + x.tp.length)) # upper bound
            asm.append('i32.ge_s'); asm.append('end')
            # If y < lower bound or y > upper bound
            asm.append('if')
            genThrow(110) # throw exception tag 110
            # Else:
            asm.append('else')
            loadItem(y) # y on stack
            if x.tp.lower != 0:
                asm.append('i32.const ' + str(x.tp.lower))
                asm.append('i32.sub')
            asm.append('i32.const ' + str(x.tp.base.size))
            asm.append('i32.mul')
            asm.append('i32.const ' + str(x.adr))
            asm.append('i32.add')
            x = Ref(x.tp.base); x.lev = -1
    else:
        ...
  ```
    
- Division/Mod by 0:

  For an expression `x div y`, compare y's value with 0. If it's 0, throw exception tag `111`; otherwise, execute the division normally.

  Same for expression `x mod y`, compare y's value with 0. If it's 0, throw exception tag `112`; otherwise, execute the modular normally.

  Following code is changed inside function `genBinaryOp(op, x, y):`:
  ```py
  def genBinaryOp(op, x, y):
    global implicitExcpHandling
    if op in {PLUS, MINUS, TIMES}:
        ...
    # Implcit Exception Handling for div or mod by 0
    elif op in {DIV, MOD}:
        implicitExcpHandling = True
        # compare y's value with 0
        loadItem(y); asm.append('i32.const 0'); asm.append('i32.eq')
        # if (y's value == 0):
        asm.append('if')
        # throw 111 for div
        if op == DIV: genThrow(111)
        # throw 112 for mod
        elif op == MOD: genThrow(112)
        # else: execute div or mod
        asm.append('else');
        loadItem(x); loadItem(y)
        if op == DIV: asm.append('i32.div_s')
        elif op == MOD: asm.append('i32.rem_s')
        x = Var(Int); x.lev = -1
    elif ...
  ```


Note: Since the code `if-else` is added to wrap up the specious operations to handle implicit exceptions as above, based on the WebAssembly syntax, we need to add code `end` at the end. The position to put `end` is the end of the `try` block, i.e. before the first `catch` block.

To implement this, we create two global variables `implicitExcpHandling` and `endOfTry`.

And at the start of the function `genCatch(n)`, we decide if the `end` should be added in asm.
```py
def genCatch(n):
    global implicitExcpHandling, endOfTry
    if (implicitExcpHandling == True) and (endOfTry == False):
        endOfTry = True; asm.append('end')
    __checkTag__(n)
    asm.append('catch $e%s' % n) # 'n' is the index of the tag
    asm.append('drop')
```

