## Contents
Chapter 1. Conversion Specifications（変換仕様） --> [[Coarray Conversion Spec]]

Chapter 2. Object Interface Specifications（インタフェース仕様）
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

Chapter 3. Technical Summary（技術概要） --> [[Coarray Technical Summary]]

***
# Chapter 2. Object Interface Specifications
***

## Terms

#### registration
Recording the address and the size of the data to the communication library.  
The registration is collective and may contain memory pin-down, acquirement of the global address, multicasting information among images.
After the registration, the data is allowed to be accessed from the other images via the global address.

## Common Rules
* Arguments **`namelen`** and **`name`** are added to many object interfaces. It to represent the name of the corresponding variable by the first `namelen` characters of `name`. The two arguments are referred only for diagnostic message output and debugging and are not used for the usual execution. 

## 1. Allocation and Registration of Static Coarray

Subroutines/functions should be called before execution of the program in this order:

[RS] [RA]
  1. `coarray_count_size` for all static coarrays (1.1)
  2. `coarray_malloc_pool` (1.2)
  3. `coarray_alloc_static` for all static coarrays (1.3)
  4. `coarray_set_corank` and `coarray_set_codim` for all static coarrays (2.1, 2.2)

[CA]
  1. `coarray_malloc_pool` (1.2)
  2. `coarray_regmem_static` for all static coarrays (1.4)
  3. `coarray_set_corank` and `coarray_set_codim` for all static coarrays (2.1, 2.2)


### 1.1 Summing up sizes of static coarrays [RS method] [RA method]
```
[F] subroutine xmpf_coarray_count_size(count, element)
    integer, intent(in) :: count, element
[C] void xmpf_coarray_count_size(size_t count, size_t element);
```
* Add the value of `count * element` to the size of the memory pool unless the value exceeds `POOL_THRESHOLD`.

NOTE
* This subroutine/function is called for all static coarrays in the entire program to evaluate the size of the memory pool before allocation of the memory pool.
* The coarray which size is larger than the threshold will not be contained in the memory pool but be allocated individually.

RESTRICTION
* The size of the memory pool must be the same in the all images.


### 1.2 Reservation of the memory pool
```
[F] subroutine xmpf_coarray_malloc_pool()
[C] void xmp_coarray_malloc_pool();
```
* [RS method] Share the memory pool from the One-sided Heap.
* [RA method] [CA method] Allocate and register the memory pool.
* The size of the memory pool is the total of the following data sizes:
 1. [RS method] [RA method] the total size of the static coarrays, 
 2. the size of the static local buffer for one-side communication, and
 3. the size of the system work area.

RESTRICTION
* This subroutine/function should be called once in the program before execution of the program.
* [RS method] The size of the memory pool cannot exceed the size of the One-sided Heap.

NOTE
* [RS method] The size of the One-sided Heap can be set with environment variable `XMP_ONESIDED_HEAP_SIZE`. For example:
> % XMP_ONESIDED_HEAP_SIZE=70M

### 1.3 Allocation and registration of static coarrays [RS method] [RA method]
```
[F] subroutine xmpf_coarray_alloc_static(descptr, addr, count, element, namelen, name)
    integer(kind=8), intent(out) :: descptr
    integer(kind=8), intent(out) :: addr
    integer, intent(in) :: count, element
    integer, intent(in) :: namelen
    character(len=*), intent(in) :: name
[C] void xmp_coarray_alloc_static(void **descptr, char **addr, size_t count, size_t element,
                                  size_t namelen, char *name);
```
* [RS method] If the size `count * element` is not larger than the threshold, share the size from the memory pool for the coarray. Else, share the size from the One-sided Heap for the coarray.
* [RA method] If the size `count * element` is not larger than the threshold, share the size from the memory pool for the coarray. Else, allocate and register the size for the coarray.
* Return `addr` (the local address allocated for the coarray) and `descptr` (the address of the chunk information corresponding to the coarray).

### 1.4 Registration of static coarrays [CA method]
```
[F] subroutine xmpf_coarray_regmem_static(descptr, addr, count, element, namelen, name)
    integer(kind=8), intent(out) :: descptr
    integer(kind=8), intent(in) :: addr
    integer, intent(in) :: count, element
    integer, intent(in) :: namelen
    character(len=*), intent(in) :: name
[C] void xmp_coarray_regmem_static(void **descptr, char *addr, size_t count, size_t element,
                                   size_t namelen, char *name);
```
* Register `addr` (the local address of the coarray) and the size `count * element` of the coarray. 
* Return `descptr` (the address of the chunk information corresponding to the coarray).

NOTE
* While argument `addr` of `coarray_alloc_static` is intent(out) and the value is defined in the XMP runtime library, that of `coarray_regmem_static` is intent(in) and the value is defined in the Fortran/C system.


## 2. Set and Get of Coarray Attributes

### 2.1 Setting corank
```
[F] subroutine xmpf_coarray_set_corank(descptr, corank)
    integer(kind=8), intent(in) :: descptr
    integer, intent(in) :: corank
[C] void xmp_coarray_set_corank(void *descptr, int corank);
```
* set `corank` (number of codimensions) of the coarray that is corresponding to the descriptor `descptr`.

### 2.2 Setting codimension
```
[F] subroutine xmpf_coarray_set_codim(descptr, dim, lbound, ubound)
    integer(kind=8), intent(in) :: descptr
    integer, intent(in) :: dim, lbound, ubound
[C] void xmpf_coarray_set_codim(void *descptr, int dim, int lbound, int ubound);
```
* set `lbound` (lower bound) and `ubound` (upper bound) of the `dim`-th codimension for the coarray that corresponding to the descriptor `descptr`. The number of codimensions starts from 0 (0 <= `dim` < corank).

DESCRICTION
* For the last codimension, i.e., if `dim` is corank - 1, the value of `ubound` is egnored.

RESTRICTION
* This subroutine/function must be called after setting corank corresponding to the same `descptr`.

### 2.3 Setting variable name
```
[F] subroutine xmpf_coarray_set_varname(descptr, namelen, name)
    integer(kind=8), intent(in) :: descptr
    integer, intent(in) :: namelen
    character(len=*), intent(in) :: name
[C] void xmpf_coarray_set_varname(void *descptr, int namelen, char *name);
```
* set the name of the coarray variable (`name`) and the string length of the name (`namelen`) for the coarray corresponding to the descriptor (`descptr`).

NOTE
* Calling this subroutine/function is optional. The name is used only for the message output and debugging.

### 2.4 Inquiry of descriptor
```
[F] subroutine xmpf_coarray_find_descptr(descptr, addr, namelen, name)
    integer(kind=8), intent(out) :: descptr
    integer(kind=8), intent(in) :: addr
    integer, intent(in) :: namelen
    character(len=*), intent(in) :: name
[C] void xmp_coarray_find_descptr(void **descPtr, char *addr, int *namelen, char *name);
```
* Search the list of descriptors for the coarray in which local address `addr` is included. 
* Return the descriptor `descPtr` that is corresponding to the coarray.
* If the descriptor is not found, `descPtr` becomes NULL that means the coarray is not currently allocated.

NOTE
* This subroutine/function is used to find the descriptor of the dummy coarray.

## 3. (De)allocation and (De)registration of Allocatable Coarray
TBA

## 4. PUT and GET Communications
TBA

## 5. Argument Passing
TBA

## 6. Image Control Statements
TBA

## 7. Atomic and Collective Subroutines/Functions
TBA

## 8. Inquire Functions
TBA

## 9. Error Trap and Handling
not supported yet.

## 10. Runtime Environment Variables
TBA

***

