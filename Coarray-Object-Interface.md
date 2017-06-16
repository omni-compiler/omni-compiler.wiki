## Contents
Chapter 1. Object Interface Specifications（オブジェクト・インタフェース仕様）
1. Allocation and Registration of Static Coarray
2. Setting and Inquiry of Coarray Attributes
3. (De)allocation and (De)registration of Allocatable Coarray
4. PUT and GET Communications
5. Argument Passing
6. Image Control Statements
7. Atomic and Collective Functions
8. Inquire Functions
9. Error Trap and Handling
10. Runtime Environment Variables
11. Notes

Chapter 2. Conversion Specifications（変換仕様）

***
# Chapter 1. Object Interface Specifications

***

## 1.1 Allocation and Registration of Static Coarray

Three methods of the memory management are used selectively.
Over GASNet, only RS method is adopted because `gasnet_malloc` cannot be used more than once.
Over FJ-RDMA, RA and CA methods are adopted; RA method is the default and CA method can be chosen by a hidden compile-time option. 
Over MPI-3, RS method is currently adopted and other methods are also candidates.

* **The Runtime Sharing Method (RS method)** allocates and registers the heap memory for one-sided communication (called One-sided Heap) at the initialization phase before the program execution in order to be shared with all static and allocatable coarrays.
* **The Runtime Allocation Method (RA method)** allocates and registers static coarrays before the program execution and allocatable coarrays at runtime.
* **The Compiler Allocation Method (CA method)** allocates all coarray objects by the Fortran system (at compile time or at runtime) and the address is passed to the XMP library to be registered.

NOTE
* [RS method] The size of One-sided Heap can be changed with the environment variable (`XMP_ONESIDED_HEAP_SIZE`). For example:
> % XMP_ONESIDED_HEAP_SIZE=70M

Subroutines/functions should be called before execution of the program in this order:

* [RS method] [RA method]
1. `coarray_count_size` for all static coarrays (1.1.1)
2. `coarray_malloc_pool` (1.1.2)
3. `coarray_alloc_static` for all static coarrays (1.1.3)
4. `coarray_set_corank` and `coarray_set_codim` for all static coarrays (1.2)

* [CA method]
1. `coarray_malloc_pool` (1.1.2)
2. `coarray_regmem_static` for all static coarrays (1.1.4)
3. `coarray_set_corank` and `coarray_set_codim` for all static coarrays (1.2)


### 1.1.1 Summing up sizes of static coarrays [RS method] [RA method]
```
[F] subroutine xmpf_coarray_count_size(count, element)
    integer, intent(in) :: count, element
[C] void xmpf_coarray_count_size(size_t count, size_t element)
```
* Adds the value of `count * element` to the size of the memory pool unless the value exceeds `POOL_THRESHOLD`.

NOTE
* This subroutine/function is called for all static coarrays in the entire program to evaluate the size of the memory pool before allocation of the memory pool.
* The coarray which size is larger than the threshold will not be contained in the memory pool but be allocated individually.

RESTRICTION
* The size of the memory pool must be the same in the all images.


### 1.1.2 Reservation of the memory pool
```
[F] subroutine xmpf_coarray_malloc_pool()
[C] void xmp_coarray_malloc_pool()
```
* [RS method] Shares the memory pool from One-sided Heap.
* [RA method] [CA method] Allocates the memory pool and registers it to the communication library.

DESCRIPTION
* This subroutine/function should be called once in the program before execution of the program.
* The size of the memory pool is the total of the following data sizes:
 1. [RS method] [RA method] the total size of the static coarrays, that was added up by calling `xmpf_coarray_count_size`, 
 2. the size of the static local buffer for one-side communication, and
 3. the size of the system work area.

### 1.1.3 Allocation and registration of static coarrays [RS method] [RA method]
```
[F] subroutine xmpf_coarray_alloc_static(descptr, addr, count, element, namelen, name)
    integer(kind=8), intent(out) :: descptr
    integer(kind=8), intent(out) :: addr
    integer, intent(in) :: count, e<lement
    integer, intent(in) :: namelen
    character(len=*), intent(in) :: name
[C] void xmp_coarray_alloc_static(void *descptr, char *addr, size_t count, size_t element, size_t namelen, char *name)
```
* [RS method] If the size `count * element` is not larger than the threshold, shares the size of storage from the memory pool for the coarray. Else, shares the size of storage from One-sided Heap for the coarray. And returns `addr` (the allocated local address) and `descptr` (the address of the chunk information corresponding to the coarray).
* [RA method] If the size `count * element` is not larger than the threshold, shares the size of storage from the memory pool for the coarray. Else, allocates the size for the coarray and registers it to the communication library. And returns `addr` (the local address) and `descptr` (the address of the chunk information corresponding to the coarray).
* `name` (the name of the coarray variable) and `namelen` (the string length of `name`) are recorded in the internal information and used only for diagnostic message output.

### 1.1.4 Registration of static coarrays [CA method]
```
[F] subroutine xmpf_coarray_regmem_static(descptr, addr, count, element, namelen, name)
    integer(kind=8), intent(out) :: descptr
    integer(kind=8), intent(in) :: addr
    integer, intent(in) :: count, element
    integer, intent(in) :: namelen
    character(len=*), intent(in) :: name
[C] void xmp_coarray_regmem_static(void *descptr, char *addr, size_t count, size_t element, size_t namelen, char *name)
```
* Registers `addr` (the local address) and the size `count * element` of the coarray to the communication library. And returns `descptr` (the address of the chunk information corresponding to the coarray).
* `name` (the name of the coarray variable) and `namelen` (the string length of `name`) are recorded in the internal information and used only for diagnostic message output.

NOTE
* While argument `addr` of `coarray_alloc_static` is intent(out) and the value is defined in the XMP runtime library, that of `coarray_regmem_static` is intent(in) and the value is defined in the Fortran/C system.

## 1.2 Setting and Inquiry of Coarray Attributes

### 1.2.1 Setting corank
```
[F] subroutine xmpf_coarray_set_corank(descptr, corank)
    integer(kind=8), intent(in) :: descptr
    integer, intent(in) :: corank
[C] void xmp_coarray_set_corank(void *descptr, int corank)
```
* sets `corank` (number of codimensions) of the coarray that is corresponding to the descriptor `descptr`.

### 1.2.2 Setting codimension
```
[F] subroutine xmpf_coarray_set_codim(descptr, dim, lbound, ubound)
    integer(kind=8), intent(in) :: descptr
    integer, intent(in) :: dim, lbound, ubound
[C] void xmpf_coarray_set_codim(void *descptr, int dim, int lbound, int ubound)
```
* sets `lbound` (lower bound) and `ubound` (upper bound) of the `dim`-th codimension for the coarray that corresponding to the descriptor `descptr`. The number of codimensions starts from 0 (0 <= `dim` < corank).

DESCRICTION
* For the last codimension, i.e., if `dim` is corank - 1, the value of `ubound` is egnored.

RESTRICTION
* This subroutine/function must be called after calling `coaray_set_corank` (shown above).

### 1.2.3 Setting variable name
```
[F] subroutine xmpf_coarray_set_varname(descptr, namelen, name)
    integer(kind=8), intent(in) :: descptr
    integer, intent(in) :: namelen
    character(len=*), intent(in) :: name
[C] void subroutine xmpf_coarray_set_varname(descptr, namelen, name)
```
* sets the name of the coarray variable (`name`) and the string length of the name (`namelen`) for the coarray corresponding to the descriptor (`descptr`).

NOTE
* Call of the subroutine/function is optional. The name is used only for the message output and debugging.

RESTRICTION
* This subroutine/function must be called after calling `coaray_set_corank` (shown above).


***

## 1.2 (De)allocation and (De)registration of Coarray
TBA

## 1.3 PUT and GET Communications
TBA

## 1.4 Argument Passing
TBA

## 1.5 Image Control Statements
TBA

## 1.6 Atomic and Collective Subroutines/Functions
TBA

## 1.7 Inquire Functions
TBA

## 1.8 Error Trap and Handling
not supported yet.

## 1.9 Runtime Environment Variables
TBA

***

# Chapter 2. Conversion Specifications

## 2.1 Overview

![Example of Coarray Allocation](https://raw.githubusercontent.com/wiki/omni-compiler/omni-compiler/images/CoarrayAllocation.png)

![Example of Coarray Conversion](https://raw.githubusercontent.com/wiki/omni-compiler/omni-compiler/images/CoarrayConversion.png)


## 2.2 Initialization before Program Execution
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
