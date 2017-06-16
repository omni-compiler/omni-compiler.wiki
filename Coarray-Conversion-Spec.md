## Contents
Chapter 1. Object Interface Specifications（オブジェクト・インタフェース仕様）  --> [[Coarray-Object-Interface]]

Chapter 2. Conversion Specifications（変換仕様）

***
# Chapter 2. Conversion Specifications
***

## 1. Overview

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
