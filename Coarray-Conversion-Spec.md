## Contents
Chapter 1. Conversion Specifications（変換仕様）

1. Overview
2. Conversion of Procedures, Modules and Files
3. Conversion of Coarray Declarations
4. Conversion of Execution Statements and Expressions
5. Generation of Initialization Procedures
6. Conversion of Directives
7. Built-in Declarations and Procedures
8. Options and Modes

Chapter 2. Object Interface Specifications（インタフェース仕様） --> [[Coarray Object Interface]]

Chapter 3. Technical Summary（技術概要） --> [[Coarray Technical Summary]]

***
# Chapter 1. Conversion Specifications
***

## 1. Overview

![Example of translation with initialization codes](images/omnitraverse_trans.png)



## 2. Conversion of Procedures, Modules and Files

### 2.1 [F] Module/[C] File

[F] A module can contain declarations of coarrays and definitions of module procedures.
[C] A file can contain declarations of coarrays and definitions of functions.

Conversion pass#1:
- static coarrays --> see 2.1 Static Local Coarray
- [F] allocatable coarrays --> see 2.2 Allocatable Local Coarray
- [C] TBD

Conversion pass#2:
- [F] All declarations corresponding to the static coarrays --> delete

NOTE
- Even if the coarray is specified [F] in the module without SAVE attribute/[C] in the file without static attribute, it is regarded as a static coarray because of the Fortran/C language specification.
- Static coarrays declared in the module are moved into the all module procedures and all procedures using the module and common-associated each other. It is necessary in RS and RA methods because the Cray POINTER statement cannot be used in the module in the Fujitsu compiler. 


### 2.2 [F] Procedure/[C] Function

Conversion pass#1:
- local coarrays to the procedure
  - static --> see 3.1
  - [F] allocatable --> see 3.2
  - [C] TBD
- coarray dummy arguments
  - static --> see 3.3
  - [F] allocatable --> see 3.4 
  - [C] TBD
- [F] use-associated coarrays
  - static --> see 3.5
  - allocatable --> see 3.6 
- execution statements and expressions
  - GET communication --> see 4.1
  - PUT communication --> see 4.2
  - ALLOCATE/DEALLOCATE statements and automatic deallocation --> see 4.3
  - intrinsic subroutine/function calls --> see 4.4
  - prologue/epilogue code generation --> see 4.5
  - extra arguments of coarrays --> see 4.6

NOTE
- [F] In Conversion pass#1, it is assumed that all modules that is use-associated in the procedure is already converted by the Conversion pass#1.

## 3. Conversion of Coarray Declarations
### 3.1 Static Local Coarray
### 3.2 Allocatable Local Coarray
### 3.3 Static Dummy Coarray
### 3.4 Allocatable Dummy Coarray 
### 3.5 [F] Static Use-associated Coarray
### 3.6 [F] Allocatable Use-associated Coarray + removeDeclOfCoarray


## 4. Conversion of Execution Statements and Expressions
## 5. Generation of Initialization Procedures
## 6. Conversion of Directives
## 7. Built-in Declarations and Procedures

### 7.1 Built-in Main Program

[F] The built-in main routine is written in `xmpf_main.F90` as shown bellow.
```
      call xmpf_init_all_                !! contains allocation of the memory pool [RS] [RA]

      call xmpf_traverse_countcoarray    !! calls [RS][RA] coarray_count_size() to get the size of the pool/[CA] nothing 
      call xmpf_coarray_malloc_pool      !! allocates the memory pool
      call xmpf_traverse_initcoarray     !! calls [RS][RA] coarray_alloc_static()/[CA] coarray_regmem_static()
      call xmpf_sync_all_auto

      call xmpf_main                     !! translated and renamed user's main routine
```

## 8. Options and modes

### 8.1 Only-CAF Mode

- renaming the name of the procedure (only main program and onlyCafMode)
  - STOP statements (if onlyCafMode)


