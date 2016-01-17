Categories: Suggested / UserInitiated

First set (9):
 - **Rename**: `rename :: Selector Name -> String -> Refactoring Name`. Returns the new name. *Selected*: Name. *Precheck*: the given name is not the same as the original. *Operation*: All module ASTs are traversed and the Name elements corresponding to the selected name are replaced by Names of the new expression. A new name should be generated for the definition. *Postcheck*: the new name does not cause a problem in any of the rewritten context. *Used semantic queries*: get unique name of occurrence, get all occurrences of unique name, get all names in scope. 
 - **Move**: `move :: Selector Declaration -> ModuleName -> Refactoring ()`. *Selected*: Top-level declaration. *Precheck*: The module is not the same as the original module. *Operation*: The declaration is moved into a different module. The declaration will be imported from the new containing module where it is used. This may cause creation or emptying of imports. *Postcheck*: No circular dependency is caused by the added imports. No name clash is caused by moving the given declaration. *Used semantic queries*: get unique name of a declaration, get all occurrences of unique name, get imported definitions, get all names in top level scope. 
 - **Move argument forward/backward**: `moveArgument :: Direction -> Selector Pattern -> Refactoring ()`. *Selected*: A pattern that is an argument of a binding. The direction cannot be Forward in case of the first argument, and Backward in the case of the last argument. *Operation*: The corresponding type signature is transformed. The arguments in all matches are swapped. In each use of the binding, the arguments are swapped. If not all arguments are explicitely present, eta-conversion may be necessary and it may be possible that lambda expressions must be generated. *Further enchancements*: The transformation can be performed by selecting a part of the type signature. Extend the transformation to lambda expressions. *Used semantic queries*: get unique name of a declaration, get all occurrences of unique name

```
f a b = (a,b)
g = map (f 3) [1,2,3]
```
```
f b a = (a,b)
g = map (\x -> f x 3) [1,2,3]
```

 - **Float local bindings**: `floatBinding :: Selector Binding -> Refactoring ()`. *Selection*: A local binding in a where case. *Operation*: If the binding that is the container of the selected binding is a local binding than the selected binding will be moved into its container as a local binding. Otherwise it will become a top-level binding. *Postcheck*: No name collosion arise in the scope where the binding is moved to. *Used semantic queries*: get all names in scope. 
 - **Extract binding**: `extractBinding :: Selector Expression -> String -> Refactoring Binding`. *Selection*: An expression that is not a simple identifier. *Operation*: Creates a local function thats body is the selected expression. All local definitions used in the expression will become parameters of the function. Replaces the selected expression with an invocation of the created function, giving all the required arguments. *Postcheck*: The introduced binding does not cause a top-level name collosion. *Further enchancements*: Replace all subexpressions that is identical except the parameters. *Used semantic queries*: get all names in scope. *Note*: extract top level binding is extract binding followed by floating to top level.

```
f a = let b = a + 1 in a * a + b * b
```
Extract `a * a + b * b` as `sqrPlus`
```
f a = let b = a + 1 
          sqrPlus b = a * a + b * b in sqrPlus b
```

 - **Introduce parameter**:
 - **Organize imports**: `organizeImports :: Refactoring ()`. *Operation*: Orders imports in import blocks (imports in subsequent lines) alphabetically. Empties all import that is not used, removes all unused names from import specifiers. Removes identical or otherwise redundant imports. *Further enchancements*: Use heuristics to proove that removing imports does not change the set of available and exported type class instances. *Used semantic queries*: get unique name of occurrence, get all occurrences of unique name.
 - **Organize extensions**: `organizeImports :: Refactoring ()`. *Operation*: Removes all unused language extensions and orders them alphabetically. *Used semantic queries*: none. *Note*: need to write a check for usage of each language extension.
 - **Generate type signature**: `generateTypeSignature :: Selector (AnnList Declaration :> Declaration) -> Refactoring (TypeSignature)`. *Operation*: Generates the (most general) type signature for a given binding. The type signature is generated above the binding. *Used semantic queries*: get type of binding.
 - **Generate exports**: `generateExports :: Refactoring (AnnList ExportDecl)`. Generates an export section with an export for each declaration in the module in order. If the export section is present it is removed and re-generated. All constructors of the types are exported. *Used semantic queries*: none.


Name | Description | Object | D | F | M
--- | --- | --- | --- | --- | ---
Rename | Renames a function, datatype, module, ... | Name | 4 | 10 | 3
Move | Puts declaration into another module
Swap arguments | Reorders arguments
Float local binding | Moves the binding to an outer level
Extract local binding | Creates a local binding for all occurrence of an expression | Expression | 3 | 6 | 2
Extract top-level binding | Creates a top-level binding for all occurrence of an expression | Expression
Introduce parameter | Adds a parameter to the method, replaces the expression with the parameter, adds the expression as a parameter to all invocation of the method | Expression | 4 | 5 | 5
Introduce parameter object | Creates a datatype to represent all occurrence of the given parameters | Parameter patterns | 4 | 5 | 5
Introduce type parameter | 
Generate exports |
Generate type signature |
Organize imports |
Organize extensions |
Organize definitions |
Qualify import |
Extract datatype |
Eta-reduce | In functions and lambdas
Inline | Performs beta-reduction
data to newtype |
Normal constructor to record |
ADT to GADT |
Lambdacase | Creates a lambda-case expression from a lambda and a case. Inserts the LambdaCase language pragma if needed. 
Convert to do notation |
Convert to monad operators |
Match on | Generates each function match from a parameter
Switch on | Creats a case expression around an expression
Export definition |
Propagate variable through function calls |
Introduce monad to function calls |
Prefix to infix |
Introduce Reader | Introduces a reader monad to access a given parameter
Generate Functor, Applicative instances | 

From hlint:

Name | Description | Object | D | F | M
--- | --- | --- | --- | --- | ---
Name suggestion | suggest the use of camel case
If to guard | `yes x y = if a then b else if c then d else e` => `yes x y ; | a = b ; | c = d ; | otherwise = e`
To list expression | `1:2:[]` => `[1,2]` | an expression
To string literal | `['a','b','c']` => `"abc"` | a list expression of char literals
To list pattern | `f (1:2:[]) = 1` => `f [1,2]) = 1`
To string pattern | `f ['a','b','c'] = 1` =>`f "abc" = 1`
To cons | `[a] ++ xs` => `a : xs`, but not `ys ++ [a] ++ xs` => `ys ++ a : xs`
To string type | `[Char]` => `String`
Lambda to function parameter | `fun a = \x -> y`  => `fun a x = y`
Rotate operators | `((#) x)` => `(x #)`, `(flip op x)` => ``(`op` x)``
Lambda to operator | `\x y -> x + y` => `(+)`, `\x y -> op y x` => `flip op`, `\x -> x + y` => `(+ y)`, `\x -> op x y` => ``(`op` y)``, `\x -> y + x` => `(y +)`, `\x -> (x +)` => `(+)`
Compress lambda | `\x -> \y -> e` => `\x y -> e`
Remove parens | `(f x) y` => `f x y`, `(Maybe Int) -> a` => `Maybe Int -> a` in expressions and types
Remove dollar | `e $ x` => `e x`
Rotate parens | `(b $ c d) ++ e` => `b (c d) ++ e`
Use fold | `f (x:xs) = negate x + f xs ; f [] = 0` => `f xs = foldr ((+) . negate) 0 xs`, `f [] y = y; f (x:xs) y = f xs $ g x y` => `f xs y = foldl (flip g) y xs`
Use map | `f (x:xs) = x + 1 : f xs ; f [] = []` => `f xs = map (+ 1) xs
Use foldM | `f [] a = return a ; f (x:xs) a = a + x >>= \fax -> f xs fax` => `f xs a = foldM (+) a xs`
Remove return | `do mapM print a; return b` => `mapM_ print a`, `yes = do x <- return y; foo x` => `do let x = y; foo x`