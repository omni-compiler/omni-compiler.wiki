## 1. External Design
**omni_traverse.sh** is a bash script which is called from the driver just before calling the linker.

### 1.1 Usage
```
 ${INSTALL_DIR}/libexec/omni_traverse.sh {--F|--C} --prefix PREFIX --nm NM [ -o OUT_FILE ] IN_FILE...
```
* --F _or_ --C           : selects whether the base language is Fortran or C.
* --prefix PREFIX        : specifies the prefix character string that the names of target procedures commonly start with.
* --nm NM                : specifies the name of nm(1) command to be used in the environment.
* -o OUT_FILE (optional) : specifies the name of the output file or stdout if not specified.
* IN_FILE (one or more)  : specifies the name of the input file that is an object (.o) or an archive (.a) to be linked.  

#### Examples of usage
```
 omni_traverse.sh --F --prefix xmpf --nm nmpx -o /tmp/omni_traverse_1234.f90 a.o b.o c.a
 omni_traverse.sh --C --prefix xmp --nm nm -o /tmp/omni_traverse_5678.c a.o b.o c.a
```

### 1.2 Description
Omni_traverse searches IN_FILEs for definitions of **target procedures** and generates a function/subroutine written
in the base language, in which all target procedures are called.
Omni_traverse regards the function/subroutine whose name starts with the following string as the target procedure:
```
PREFIX_traverse_KEYWORD_
```
Where PREFIX is specified by the --prefix option and KEYWORD is a reserved word for each purpose of using omni_traverse.

As shown bellow, OUT_FILE contains some procedures, each of which corresponds to a KEYWORD and 
contains calls of all target procedures corresponding to the KEYWORD (as default).

* If options **--F --prefix xmpf** are specified and detected target procedures are:
```
xmpf_traverse_keyword1_foo
xmpf_traverse_keyword2_foo
xmpf_traverse_keyword1_bar
```
the output code will be:
```
subroutine xmpf_traverse_keyword1
  call xmpf_traverse_keyword1_foo
  call xmpf_traverse_keyword1_bar
end surboutine

subroutine xmpf_traverse_keyword2
  call xmpf_traverse_keyword2_foo
end surboutine
```

* If options **--C --prefix xmp** are specified and detected target procedures are the same as above, 
the output code will be:
```
extern void xmp_traverse_keyword1(void);
extern void xmp_traverse_keyword2(void);

void xmp_traverse_keyword1() {
  xmp_traverse_keyword1_foo();
  xmp_traverse_keyword1_bar();
}

void xmp_traverse_keyword2() {
  xmp_traverse_keyword2_foo();
}
```

### 1.3 How to Use
Omni_traverse is expected to be executed in the Omni XMP compiler between the compilation by the native compiler and execution of the linker. All **.o** and **.a** files that may contain any target procedures should be listed 
as IN_FILEs for omni_traverse. OUT_FILE should be added to the list of linkage.

Each procedure defined in OUT_FILE should be called somewhere in the execution program.
As a real example, the figure shown bellow illustrates the initialization of coarray variables in Fortran.
The KEYWORD is "coarrayinit" and 

![Example of translation with initialization codes](https://github.com/omni-compiler/omni-compiler/wiki/images/omnitraverse_trans.pptx)

The output code of omni_traverse 

A KEYWORD should be reserved for each purpose of using omni_traverse. 

Translators can generate any target procedures whose KEYWORD is named according to the purpose.

Translators can generate any target procedures that should be executed before the execution of user program and 
then 

# 2. Function

Omni_traverse searches names of all *target routines* appearing in the input files (2.1), then
generates the *caller* that calls all init-routines as an output file (2.2).
Target routines are not called from anywhere in the user-defined program. 
The caller is executed before the execution of user program and calls all target routines.

Typically, a target routine can be an initialization function/subroutine which should be called before the
execution of the user program.

![Example of translation with initialization codes](https://github.com/omni-compiler/omni-compiler/wiki/images/omnitraverse_trans.png)

# 3. Naming Convention
## 3.1 Name of init routine
The name of init routine should be 
```
    PREFIX_traverse_KEYWORD_PROCNAME
```
where:
* PREFIX should be xmpf (for Fortran) or xmp (for C),
* KEYWORD is a reserved word among the users of omni_traverse. It should be an alphabet character followed by a sequence of alphanumeric characters (e.g., initcoarray)  **[a-zA-Z][a-zA-Z0-9]+**
* PROCNAME should be a sequence of alphanumeric and underscore characters.  **[a-zA-Z0-9_]+**

### An example of PROCNAME
An init routine for coarray variables (KEYWORD: initcoarray) is generated for each external and internal 
procedure and module in which any coarray variables are declared.
Fortran90 allows at most three-layered nested name space, module, external procedure, and internal procedure, and 
each of which may contain underscore characters. Therefore, the name of PROCNAME is defined as follows:
```
     xmpf_traverse_initcoarray_[[m1]<module_name>]_[[m2]<external_proc_name>]_[m3]<internal_proc_name>
```
Where, m1, m2 and m3 are the number of underscores that each name contains if any.


