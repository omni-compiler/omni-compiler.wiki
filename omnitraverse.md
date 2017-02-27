# 1. Interface
omni_traverse.sh is a bash script.

## 1.1 Synopsis
```
 ${INSTALL_DIR}/libexec/omni_traverse.sh {--F|--C} --prefix PREFIX --nm NM [ -o OUTFILE ] INFILE
```
## 1.2 Examples 
```
 omni_traverse.sh --F --prefix xmpf --nm nmpx -o /tmp/omni_traverse_1234.f90 a.o b.o c.a
 omni_traverse.sh --C --prefix xmp --nm nm -o /tmp/omni_traverse_5678.c a.o b.o c.a
```
## 1.3 Arguments
* --F *or* --C : select output code written in Fortran or in C.
* PREFIX : prefix characters of the target function/subroutine names.
* NM : name of nm(1) command to be used for the input files.
* OUTFILE : name of the output file or stdout if it is absent.
* INFILE : name of the input file that is an object (.o) or archive (.a) file compiled by the native compiler.  

# 2. Function

Omni_traverse searches names of all *target routines* appearing in the input files (2.1), then
generates the *caller* that calls all init-routines as an output file (2.2).
Target routines are not called from anywhere in the user-defined program. 
The caller is executed before the execution of user program and calls all target routines.

Typically, a target routine can be an initialization function/subroutine which should be called before the
execution of the user program.

![Example of translation with initialization codes](https://github.com/omni-compiler/omni-compiler.wiki.git/images/omnitraverse_trans.png)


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


