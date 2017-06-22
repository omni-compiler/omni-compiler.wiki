## Contents
Chapter 1. Conversion Specifications（変換仕様）

0. Overview
1. Conversion of Procedures, Modules and Files
2. Conversion of Coarray Declarations
3. Conversion of Execution Statements and Expressions
4. Generation of Initialization Procedures
5. Conversion of Directives
6. Built-in Declarations and Procedures
7. Options and Modes


Chapter 2. Object Interface Specifications（インタフェース仕様） --> [[Coarray Object Interface]]

Chapter 3. Technical Summary（技術概要） --> [[Coarray Technical Summary]]

***
# Chapter 1. Conversion Specifications
***

## 1. Conversion of Procedures, Modules and Files

### 1.1 [F] Module/[C] File

[F] A module can contain declarations of coarrays and definitions of module procedures.
[C] A file can contain declarations of coarrays and definitions of functions.

[F] Coarrays declared in the module is either a

Conversion pass#1:
- static coarrays --> see 2.1 Static Local Coarray
- [F] allocatable coarrays --> see 2.2 Allocatable Local Coarray
- [C] TBD

Conversion pass#2:
- [F] All declarations corresponding to the static coarrays --> delete

NOTE
- Even if the coarray is specified [F] in the module without SAVE attribute/[C] in the file without static attribute, it is regarded as a static coarray because of the Fortran/C language specification.
- Static coarrays declared in the module are moved into the all module procedures and all procedures using the module and common-associated each other. It is necessary in RS and RA methods because the Cray POINTER statement cannot be used in the module in the Fujitsu compiler. 


### 1.2 [F] Procedure/[C] Function

Conversion pass#1:
- local coarrays to the procedure
  - static --> see 2.1 Static Local Coarray
  - [F] allocatable --> see 2.2 Allocatable Static Coarray
  - [C] TBD
- coarray dummy arguments
  - static --> see 2.3 Static Dummy Coarray
  - [F] allocatable --> see 2.4 Allocatable Dummy Coarray 
  - [C] TBD
- [F] use-associated coarrays
  - static --> see 2.5 Static Use-associated Coarray
  - allocatable --> see 2.6 Allocatable Use-associated Coarray 
- execution statements and expressions --> see 3.
  - references of coindexed objects (GET)
  - assignment statements to coindexed objects (PUT)
  - [C] assignment operations to coindexed objects (PUT) 
  - optimization of GET (if optLevel>=1)
  - ALLOCATE/DEALLOCATE statements
  - intrinsic procedure calls
  - prologue/epilogue code generation
  - addition of extra arguments

NOTE
- [F] In Conversion pass#1, it is assumed that all modules that is use-associated in the procedure is already converted by the Conversion pass#1.

## 2. Conversion of Coarray Declarations
### 2.1 Static Local Coarray
### 2.2 Allocatable Local Coarray
### 2.3 Static Dummy Coarray
### 2.4 Allocatable Dummy Coarray 
### 2.5 [F] Static Use-associated Coarray
### 2.6 [F] Allocatable Use-associated Coarray + removeDeclOfCoarray

## 3. Conversions of Execution Statements and Expressions


## 6. Built-in Declarations and Procedures

### 6.1 Built-in Main Program

[F] The built-in main routine is written in `xmpf_main.F90` as shown bellow.
```
      call xmpf_init_all_                !! contains allocation of the memory pool [RS] [RA]

      call xmpf_traverse_countcoarray    !! calls [RS][RA] coarray_count_size() to get the size of the pool/[CA] nothing 
      call xmpf_coarray_malloc_pool      !! allocates the memory pool
      call xmpf_traverse_initcoarray     !! calls [RS][RA] coarray_alloc_static()/[CA] coarray_regmem_static()
      call xmpf_sync_all_auto

      call xmpf_main                     !! translated and renamed user's main routine
```

## 7. Options and modes

### 7.1 Only-CAF Mode

- renaming the name of the procedure (only main program and onlyCafMode)
  - STOP statements (if onlyCafMode)


