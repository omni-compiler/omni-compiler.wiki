## Contents
Chapter 1. Conversion Specifications（変換仕様）
1. Overview
2. Memory Management
3. PUT/GET Communication
4. Image Control Statements
5. Intrinsic Procedures
6. Error Handling and Termination

Chapter 2. Object Interface Specifications（インタフェース仕様） --> [[Coarray Object Interface]]

Chapter 3. Technical Summary（技術概要） --> [[Coarray Technical Summary]]

***
# Chapter 1. Conversion Specifications
***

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




### Example of translation
![Example of Coarray Conversions](./images/CoarrayConversion.png)

This may not be used....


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

