
=============================================
 New Function Type Implementation in F_Front
=============================================

`TYPE_DESC` can be used as a function type from the commit https://github.com/omni-compiler/omni-compiler/commit/b808493f679f76f83e27f871ac361f9e664259b5.

This page shows this modification and how to use `TYPE_DESC` as a function type.

# Modification for `TYPE_DESC`

## Before the modification

```
+-------------+                  +-------------+      as arguments    +-----------+
|             | as a procedure   |             |       without a type |           |+
|     ID      |----------------->|   EXT_ID    |--------------------->|   expv    ||+
|             |                  |             |   |                  |           |||
+-------------+                  +-------------+   |                  +-----------+||
       |                                |          |                   +-----------+|
       +--------------------------------+          |                    +-----------+
       | as a return type                          |                  +-----------+
      \/                                           | as local symbols |           |+
+-------------+                                    +----------------->|    ID     ||+
|             |                                                       |           |||
|  TYPE_DESC  |                                                       +-----------+||
|             |                                                        +-----------+|
+-------------+                                                         +-----------+
```

Before this modification, there was no object which specify a function type.
So when a function type was required, `EXT_ID` was used.

`EXT_ID` specifies a definition of a function and has a reference to `TYPE_DESC`.
But this `TYPE_DESC` does not specifies a function type but a return type of the function
(If the function is a subroutine, `TYPE_DESC` specifies `TYPE_SUBR`).

## Motivation

The specifications `F2003` and `F2008` introduce
`Separate Module Procedure` and `Procedure Pointer`.
So the following features become required:

- call a function from a expression (like a member reference)
- comparison the two function type
- declaration and assignment the pointer which has a function type

To implements these features,
it is useful to implement the object and APIs to handle a function type.

## What Is Modified

```
+-------------+                          +-------------+      as arguments    +-----------+
|             |      as a procedure      |             |       without a type |           |+
|     ID      |------------------------->|   EXT_ID    |--------------------->|   expv    ||+
|             |                          |             |   |                  |           |||
+-------------+                          +------+------+   |                  +-----------+||
       |                                        |          |                   +-----------+|
       +----------------------------------------+          |                    +-----------+
       | as a function type                                |                  +-----------+
      \/                                                   | as local symbols |           |+
+-------------+                          +-------------+   +----------------->|    ID     ||+
|             |    as a return type      |             |                      |           |||
|  TYPE_DESC  |------------------------->|  TYPE_DESC  |                      +-----------+||
|             |                          |             |                       +-----------+|
+-------------+                          +-------------+                        +-----------+
       |                                 +-------------+
       |               as arguments      |             |+
       +-------------------------------->|     ID      ||+
                                         |             |||
                                         +-------------+||
                                          +-------------+|
                                           +-------------+
```

The following features are implemented In this modification:
- `TYPE_DESC` has a `TYPE_DESC` as a function's return type
- `TYPE_DESC` has `ID` as function's arguments
- `TYPE_VOID` is added as a subroutine's return type
- A subroutine is regarded as a function which has a return type as `TYPE_VOID`

## What is Not Modified

### `EXT_ID`

This modification doesn't add or remove members of `EXT_ID`.
So `EXT_ID` still has `expv` as arguments.

But this `expv` just represents the arguments in the function/subroutine definition.
So don't use `EXT_ID` as a function/subroutine type.

### Typing of the Function Call

The `F_Front` is one-pass compiler,
so the expression of a function call with a post-declaration sometimes fail to type.
Unfortunately, The modification cannot resolve this problem.

# How to Use A Function Type

You can refer a function's return type and function's arguments from `TYPE_DESC`.
And the type can be referred from an identifier (`ID`) and an expression (`expv`).

```c
TYPE_DESC ftp = ID_TYPE(id);
```
or
```c
TYPE_DESC ftp = EXPV_TYPE(x);
```

The function type is determined at the end of declaration part (`end_declaration()`).
So after the function/subroutine declaration part,
the function/subroutine is compiled as a procedure with an explicit interface.

If a type is for the type-bound procedure or the procedure pointer,
you can get a function type by using the `TYPE_REF` macro
(the procedure pointer is not implemented yet).

```
if (FUNCTION_TYPE_IS_TYPE_BOUND(tp) {
    TYPE_DESC ftp = TYPE_REF(tp);
    [...]
}
```

## Macros

There are some macros to control `TYPE_DESC` as a function type.

- `FUNCTION_TYPE_ARGS(tp)`
  - Specifies the function's arguments as `ID`
  - The type of each arguments can be referred with `ID_TYPE` macro

- `FUNCTION_TYPE_RETURN_TYPE(tp)`
  - Specifies the function's return type as `TYPE_DESC`

- `IS_FUNCTION_TYPE(tp)`
  - Returns `TRUE` if `tp` is a function type

- `IS_SUBR(tp)`
  - Returns `TRUE` if `tp` is a function type and a type for a subroutine
  - This macro already exists before the modification. you can use this macro as before.

## Functions

There are some functions to control `TYPE_DESC` as a function type.

- `TYPE_DESC function_type(TYPE_DESC tp)`
  - Returns a function type which has `tp` as a return type

- `TYPE_DESC subroutine_type()`
  - Returns a subroutine type

- `int function_type_is_appliable(TYPE_DESC ftp, expv actual_args)`
  - Returns `TRUE` if the function type `ftp` can be applied
    to `actual_args` as actual arguments.
  - `function_type_is_appliable()` accepts the type of type-bound procedure

- `int function_type_is_compatible(TYPE_DESC ftp1, TYPE_DESC ftp2)`
  - Returns `TRUE` if the two function has the same return type and the same arguments

## Not To Do

After this modification, some implementations in the old code are not recommended:

- Use `EXT_ID` a function type
- Translate `EXT_ID` to a "FfunctionType" tag in XcodeML
