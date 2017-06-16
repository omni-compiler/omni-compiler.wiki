## Contents
Chapter 1. Object Interface Specifications（オブジェクト・インタフェース仕様）  --> [[Coarray-Object-Interface]]

Chapter 2. Conversion Specifications（変換仕様）
1. Memory Management

***
# Chapter 2. Conversion Specifications
***

## 1. Memory Management

### 1.1 Overview

#### Threee methods of the memory management
* **The Runtime Sharing Method (RS method)** allocates and registers the heap memory for one-sided communication (called One-sided Comm. Heap) at the initialization phase before the program execution in order to be shared with all static and allocatable coarrays.
* **The Runtime Allocation Method (RA method)** allocates and registers static coarrays before the program execution and allocatable coarrays at runtime.
* **The Compiler Allocation Method (CA method)** allocates all coarray objects by the Fortran system (at compile time or at runtime) and the address is passed to the XMP library to be registered.

Over GASNet, only RS method is adopted because `gasnet_malloc` cannot be used more than once.
Over FJ-RDMA, RA and CA methods are adopted; RA method is the default and CA method can be chosen by a hidden compile-time option. 
Over MPI-3, RS method is currently adopted and other methods are also candidates.

#### Example
![Example of Coarray Allocation](https://raw.githubusercontent.com/wiki/omni-compiler/omni-compiler/images/CoarrayAllocation.png)

![Example of Coarray Conversion](https://raw.githubusercontent.com/wiki/omni-compiler/omni-compiler/images/CoarrayConversion.png)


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
