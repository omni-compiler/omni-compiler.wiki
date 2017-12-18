## Contents
Object Interface Specifications（インタフェース仕様）
0. Terms and Common Rules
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

***
## 0. Terms and Common Rules
***

### Terms
#### registration
Recording the address and the size of the data to the communication library.  
The registration is collective and may contain memory pin-down, acquirement of the global address, 
multicasting information among images.
After the registration, the data is allowed to be accessed from the other images via the global address.

### Common Rules
#### Arguments **`namelen`** and **`name`**
Additional arguments to the object interface, which represent the name of the variable 
or the procedure corresponding to the library call. 
E.g., if `namelen` is 3 and `name` is "abcdef...", then the name corresponding 
to the library call is "abc".
Since they are used only for diagnostic message output and debugging purpose, 
they can be omitted by setting `namelen` to zero.


***
## 1. Allocation and Registration of Static Coarray
***

Subroutines/functions should be called before execution of the program in this order:

[RS] [RA]
1. `XMPCO_count_size` for all static coarrays (1.1)
2. `XMPCO_malloc_pool` (1.2)
3. `XMPCO_alloc_static` for all static coarrays (1.3)
4. `XMPCO_set_corank` and `XMPCO_set_codim` for all static coarrays (2.1, 2.2)

[CA]
1. `XMPCO_malloc_pool` (1.2)
2. `XMPCO_regmem_static` for all static coarrays (1.4)
3. `XMPCO_set_corank` and `XMPCO_set_codim` for all static coarrays (2.1, 2.2)


### 1.1 XMPCO_count_size [RS][RA]
```
void XMPCO_count_size(int count, size_t element);
```
* The size is calclated as `count * element`.
If the size does not exceed `POOL_THRESHOLD`, the size is added to the size of 
the memory pool. 
Else, the size is not added.

RESTRICTION
* Collective. All arguments must be identical between all images.

NOTE
* This function is called for every static coarray in the program to evaluate 
the total size of the memory pool before the allocation.
* Huge sizes are not be added because the huge-size static coarrays will be 
allocated out of the memory pool after the allocation of the memory pool.


### 1.2 XMPCO_malloc_pool
```
void xmp_XMPCO_malloc_pool(void);
```
* [RS] Share the memory pool from the heap area that is previously allocated and registered.
* [RA] [CA] Allocate and register the memory pool.
* The size of the memory pool is the total size of the following data:
** `localBuf` -- the static local buffer for one-sided communication. 
The size is defined in `xmpco_params.h`
** The size of the system work area. The size is less than 100B.
** The chunk of the static coarrays (excluding huge-size ones). 
The size is the sum of the sizes added by calling `XMPCO_count_size`

RESTRICTION
* This function should be called once and before the program execution.
* [RS] The size of the memory pool cannot exceed the size of the heap area.

NOTE
* [RS] The size of the heap area can be set with environment variable `XMP_ONESIDED_HEAP_SIZE`. 
For example:
> % XMP_ONESIDED_HEAP_SIZE=70M


### 1.3 Allocation and registration of static coarrays [RS] [RA]
```
[F] subroutine XMPCO_alloc_static(descptr, addr, count, element, namelen, name)
    integer(kind=8), intent(out) :: descptr
    integer(kind=8), intent(out) :: addr
    integer, intent(in) :: count, element
    integer, intent(in) :: namelen
    character(len=*), intent(in) :: name
[C] void xmp_XMPCO_alloc_static(void **descptr, char **addr, size_t count, size_t element,
                                  size_t namelen, char *name);
```
* [RS] If the size `count * element` is not larger than the threshold, share the size from the memory pool for the coarray. Else, share the size from the One-sided Heap for the coarray.
* [RA] If the size `count * element` is not larger than the threshold, share the size from the memory pool for the coarray. Else, allocate and register the size for the coarray.
* Return `addr` (the local address allocated for the coarray) and `descptr` (the address of the chunk information corresponding to the coarray).

### 1.4 Registration of static coarrays [CA]
```
[F] subroutine XMPCO_regmem_static(descptr, addr, count, element, namelen, name)
    integer(kind=8), intent(out) :: descptr
    integer(kind=8), intent(in) :: addr
    integer, intent(in) :: count, element
    integer, intent(in) :: namelen
    character(len=*), intent(in) :: name
[C] void xmp_XMPCO_regmem_static(void **descptr, char *addr, size_t count, size_t element,
                                   size_t namelen, char *name);
```
* Register `addr` (the local address of the coarray) and the size `count * element` of the coarray. 
* Return `descptr` (the address of the chunk information corresponding to the coarray).

NOTE
* While argument `addr` of `XMPCO_alloc_static` is intent(out) and the value is defined in the XMP runtime library, that of `XMPCO_regmem_static` is intent(in) and the value is defined in the Fortran/C system.


## 2. Set and Get of Coarray Attributes

### 2.1 Setting corank
```
[F] subroutine XMPCO_set_corank(descptr, corank)
    integer(kind=8), intent(in) :: descptr
    integer, intent(in) :: corank
[C] void xmp_XMPCO_set_corank(void *descptr, int corank);
```
* set `corank` (number of codimensions) of the coarray that is corresponding to the descriptor `descptr`.

### 2.2 Setting codimension
```
[F] subroutine XMPCO_set_codim(descptr, dim, lbound, ubound)
    integer(kind=8), intent(in) :: descptr
    integer, intent(in) :: dim, lbound, ubound
[C] void XMPCO_set_codim(void *descptr, int dim, int lbound, int ubound);
```
* set `lbound` (lower bound) and `ubound` (upper bound) of the `dim`-th codimension for the coarray that corresponding to the descriptor `descptr`. The number of codimensions starts from 0 (0 <= `dim` < corank).

DESCRIPTION
* For the last codimension, i.e., if `dim` is corank - 1, the value of `ubound` is ignored.

RESTRICTION
* This subroutine/function must be called after setting corank corresponding to the same `descptr`.

### 2.3 Setting variable name
```
[F] subroutine XMPCO_set_varname(descptr, namelen, name)
    integer(kind=8), intent(in) :: descptr
    integer, intent(in) :: namelen
    character(len=*), intent(in) :: name
[C] void XMPCO_set_varname(void *descptr, int namelen, char *name);
```
* set the name of the coarray variable (`name`) and the string length of the name (`namelen`) for the coarray corresponding to the descriptor (`descptr`).

NOTE
* Calling this subroutine/function is optional. The name is used only for the message output and debugging.

### 2.4 Inquiry of descriptor
```
[F] subroutine XMPCO_find_descptr(descptr, addr, namelen, name)
    integer(kind=8), intent(out) :: descptr
    integer(kind=8), intent(in) :: addr
    integer, intent(in) :: namelen
    character(len=*), intent(in) :: name
[C] void xmp_XMPCO_find_descptr(void **descPtr, char *addr, int *namelen, char *name);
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

