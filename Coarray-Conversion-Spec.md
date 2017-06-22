## Contents
Chapter 1. Conversion Specifications（変換仕様）
1. Procedure, Module and File
1.1 [F] Module/[C] File
1.2 [F] Procedure/[C] Function
3. 

Chapter 2. Object Interface Specifications（インタフェース仕様） --> [[Coarray Object Interface]]

Chapter 3. Technical Summary（技術概要） --> [[Coarray Technical Summary]]

***
# Chapter 1. Conversion Specifications
***

## 1. Procedure, Module and File

### 1.1 [F] Module/[C] File

[F] A module can contain declarations of coarrays and definitions of module procedures.
[C] A file can contain declarations of coarrays and definitions of functions.

[F] Coarrays declared in the module is either a

Conversion pass#1:
- static coarrays --> see Static Local Coarray
- [F] allocatable coarrays --> see Allocatable Local Coarray
- [C] TBD

Conversion pass#2:
- [F] All declarations corresponding to the static coarrays --> delete

NOTE
- Even if the coarray is specified [F] in the module without SAVE attribute/[C] in the file without static attribute, it is regarded as a static coarray because of the Fortran/C language specification.
- Static coarrays declared in the module are moved into the all module procedures and all procedures using the module and common-associated each other. It is necessary in RS and RA methods because the Cray POINTER statement cannot be used in the module in the Fujitsu compiler. 


### 1.2 [F] Procedure/[C] Function

Conversion pass#1:
- local coarrays to the procedure
  - static --> see Static Local Coarray
  - [F] allocatable --> see Static Allocatable Coarray
  - [C] TBD
- coarray dummy arguments
  - static --> see Static Dummy Coarray
  - [F] allocatable --> see Allocatable Dummy Coarray 
  - [C] TBD
- [F] use-associated coarrays
  - static --> see Static Use-associated Coarray
  - allocatable --> see Allocatable Use-associated Coarray 
- execution statements
  - part --> see Execution Part

NOTE
- [F] In Conversion pass#1, it is assumed that all modules that is use-associated in the procedure is already converted by the Conversion pass#1.


## 2. Memory Management

### 2.1 Conversion of the Entire Program
The translator accepts the input code (written in Coarray) and then outputs the output code and also the initialization code (both of which are written in the base language).

#### Example
```
 [F]                                 [C]
```
Input Code:
```
  module mo                          File "abc.h"
    ...
  end module

  
```

Output Code:
```
```

Initialization Code:
```
```

### 2.1 Memory Management by Runtime Sharing (RS) Method




### 1.2 Memory Management by Runtime Sharing (RS) Method

### 1.3 Memory Management by Runtime Allocation (RA) Method

### 1.4 Memory Management by Compiler Allocation (CA) Method

### 1.5 Summary of Memory Management Methods

## 2. Initialization before Program Execution
Omni translator converts user's main program into a subroutine called `xmpf_main`.
The built-in main routine written in `xmpf_main.F90` executes initialization codes as shown bellow before the execution of `xmpf_main`.
```
      call xmpf_init_all_                !! contains allocation of the memory pool [RS] [RA]

      call xmpf_traverse_countcoarray    !! calls coarray_count_size() for all static coarrays to get the size of the pool
      call xmpf_coarray_malloc_pool      !! allocates the memory pool
      call xmpf_traverse_initcoarray     !! calls coarray_alloc_static() [RS][RA] or coarray_regmem_static() [CA]
      call xmpf_sync_all_auto
```

