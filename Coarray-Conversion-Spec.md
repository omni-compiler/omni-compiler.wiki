## Contents
Chapter 1. Object Interface Specifications（オブジェクト・インタフェース仕様）  --> [[Coarray-Object-Interface]]

Chapter 2. Conversion Specifications（変換仕様）
1. Overview
2. Memory Management
3. PUT/GET Communication
4. Image Control Statements
5. Intrinsic Procedures
6. Error Handling and Termination

***
# Chapter 2. Conversion Specifications
***

## 1. Overview

### 1.1 Three Memory Management Methods

* **The Runtime Sharing Method (RS method)** allocates and registers the heap memory for one-sided communication (called One-sided Heap) at the initialization phase before the program execution in order to be shared with all static and allocatable coarrays.
* **The Runtime Allocation Method (RA method)** allocates and registers static coarrays before the program execution and allocatable coarrays at runtime.
* **The Compiler Allocation Method (CA method)** allocates all coarray objects by the Fortran system (at compile time or at runtime) and the address is passed to the XMP library to be registered.

Over **GASNet**, only RS method is adopted because `gasnet_malloc` cannot be used more than once.
Over **FJ-RDMA**, RA method (as default) and CA method (with a hidden option) are adopted. 
Over **MPI-3**, RS method is currently adopted and other methods are also candidates.

#### Pros and cons of three methods
![Pros and cons of three methods](./images/ProsConsOfMethods.png)

#### Difference of three methods (example)
![Example of coarray allocations](./images/CoarrayAllocation.png)

Currently in June 2017, RS method has been implemented over GASNet and MPI3 and RA and CA methods have been implemented over FJ-RDMA.

### 1.2 Algorithm of PUT/GET Communication
TBA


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

***
## Appendix 1. Features of Three Methods
![Features of three methods](./images/MethodFeatures.png)


