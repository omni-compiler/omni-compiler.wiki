## Contents
Part 1. Object Interface Specifications（オブジェクト・インタフェース仕様）
1. Initialization and Finalization
2. Declaration and Inquily of Coarray
3. (De)allocation and (De)registration of Coarray
4. PUT and GET Communications
5. Argument Passing
6. Image Control Statements
7. Atomic and Collective Functions
8. Inquire Functions
9. Error Trap and Handling
10. Runtime Environment Variables
11. Notes

Part 2. Conversion Specifications（変換仕様）

***
# Part 1. Object Interface Specifications

## 1.1 Initialization and Finalization
```
[C] void _XMP_coarray_init()
[C] void _XMP_coarray_finalize()
```
* [RS method] A large size of memory is allocated and registered. The size can be changed with the environment variable (`XMP_ONESIDED_HEAP_SIZE`). For example:
> % XMP_ONESIDED_HEAP_SIZE=70M

NOTE
* These are not called from the object but from the built-in procedure that are called just before and after the user program.


## 1.2 Allocation and Registration of Static Coarrays

Three methods of the memory management are used selectively.
* **The Runtime Sharing Method (RS method)** allocates and registers the large amount of memory (called Heap) at the initialization phase before the program execution in order to be shared with all static and allocatable coarrays.
* **The Runtime Allocation Method (RA method)** allocates and registers static coarrays before the program execution and allocatable coarrays at runtime.
* **The Compiler Allocation Method (CA method)** allocates all coarray objects by the Fortran system (at compile time or at runtime) and the address is passed to the XMP library to be registered.

Subroutines/functions should be called before execution of the program in this order:

[RS method] [RA method]
1. `coarray_count_size` for all static coarrays
2. `coarray_malloc_pool`
3. `coarray_alloc_static` for all static coarrays

[CA method]
1. `coarray_malloc_pool`
2. `coarray_regmem_static` for all static coarrays


### 1.2.1 Summing up sizes of static coarrays [RS method] [RA method]
```
[F] subroutine xmpf_coarray_count_size(count, element)
    integer, intent(in) :: count, element
[C] void xmpf_coarray_count_size(size_t count, size_t element)
```
* Adds the value of `count * element` to the size of the memory pool unless the value exceeds `MEMORYCHUNK_THRESHOLD`.

NOTE
* This subroutine/function is called for all static coarrays in the entire program to evaluate the size of the memory pool before allocation of the memory pool.
* The coarray whose size is larger than the threshold is not shared from the memory chunk but allocated individually.

RESTRICTION
* The size of the memory pool must be the same in the all images.


### 1.2.2 Reservation of the memory pool
```
[F] subroutine xmpf_coarray_malloc_pool()
[C] void xmp_coarray_malloc_pool()
```
[RS method] Shares the memory pool from Heap.

[RA method] [CA method] Allocates the memory pool in the runtime library and registers it to the communication library.

* This subroutine/function should be called once in the program before execution of the program.
* The size of the memory pool is the total of the following data sizes:
** [RS method] [RA method] the total size of the static coarrays, that was added up by calling `xmpf_coarray_count_size`, 
** the size of the static local buffer for one-side communication, and
** the size of the control data.


### 1.2.3 Allocation and registration of static coarrays [RS method] [RA method]
```
[F] subroutine xmpf_coarray_alloc_static(descptr, addr, count, element, namelen, name)
    integer(kind=8), intent(out) :: descptr
    integer(kind=8), intent(out) :: addr
    integer, intent(in) :: count, e<lement
    integer, intent(in) :: namelen
    character(len=*), intent(in) :: name
[C] void xmp_coarray_alloc_static(void *descptr, char *addr, size_t count, size_t element, size_t namelen, char *name)
```
* [RS method] Shares the size `count * element` from the memory pool for the coarray, and returns `addr` (the local address) and `descptr` (the address of the internal information).
* [RA method] Allocates the coarray object with the size `count * element`, registers it to the communication library, and returns `addr` (the local address) and `descptr` (the address of the internal information).
* `name` (the name of the coarray variable) and `namelen` (the string length of `name`) are recorded in the internal information and used only for diagnostic message output.


## 1.3 (De)allocation and (De)registration of Coarray

## 1.4 PUT and GET Communications

## 1.5 Argument Passing

## 1.6 Image Control Statements

## 1.7 Atomic and Collective Subroutines/Functions

## 1.8 Inquire Functions

## 1.9 Error Trap and Handling
pending

## 1.10 Runtime Environment Variables

## 1.11 Notes

***

# Part 2. Conversion Specifications（変換仕様）

## 2.1 Initialization before Program Execution
Omni translator converts user's main program into a subroutine called `xmpf_main`.
The built-in main routine written in `xmpf_main.F90` executes initialization codes as shown bellow before the execution of `xmpf_main`.
```
      call xmpf_init_all_                !! contains execution of _XMP_coarray_init()

      call xmpf_traverse_countcoarray
      call xmpf_coarray_malloc_pool
      call xmpf_traverse_initcoarray
      call xmpf_sync_all_auto
```

