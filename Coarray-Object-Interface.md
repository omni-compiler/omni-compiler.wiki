## Contents
Object Interface Specifications（インタフェース仕様）

1. Introduction
2. Initialization of Static Coarrays
3. Allocation/deallocation of Allocatable Coarrays
4. Set Functions to CoarrayInfo


4. PUT and GET Communications
5. Argument Passing
6. Image Control Statements
7. Atomic and Collective Functions
8. Inquire Functions
9. Error Trap and Handling
10. Runtime Environment Variables
11. Notes

------

## 1. Introduction

### 1.1 Terms
#### registration
Recording the address and size of a data object to the communication library.
The registration is collective and may contain pin-down memory, acquirement of the global address, sharing information among all images, etc.
After the registration, the data is allowed to be accessed from the other images.

#### Chunk
Memory area that contains one or more coarray data objects. To keep 8-byte (or another) memory alignment, the Chunk may contain extra data at the tail of each data object. A Chunk is shared from the Memory Pool or is allocated and registered by the libraries, depending on the memory manager.

#### Static Chunk
The Chunk that contains small static coarrays and is shared from the Memory Pool.

#### Memory Pool
The memory area that is allocated and registered before the program execution.
It contains the communication buffer `localBuf`, a small system area, and an optional Static Chunk.

### 1.2 Memory Allocation Methods
The RA and CA methods cannot be implemented over GASNet because GASNet does not support multiple registration or de-registration.

The RS method has not been implemented over FJ-RDMA because no merit was found comparing to the RA method/FJ-RDMA.

#### The Runtime Sharing (RS) method
* Memory Pool is allocated and registered with the size specified by the user,
* Static coarrays are shared from the Memory Pool, and
* Allocatable coarrays are pulled from and pushed to the Memory Pool.

![RS method](images/CoarrayCommonRuntime/fig2-1.png "RS method")

#### The Runtime Allocation (RA) method
* Memory Pool is allocated and registered with the size added the total size of static coarrays,
which is calculated before the program execution.
* Static coarrays are shared from the Memory Pool, and
* Allocatable coarrays are allocated at runtime and registered with the communication library.

![RA method](images/CoarrayCommonRuntime/fig2-2.png "RA method")

#### The Compiler Allocation (CA) method
* Memory Pool is allocated and registered not including the sizes of coarrays,
* Static coarrays are declared as static variables of the base language and
registered with the communication library, and
* Allocatable coarrays are allocated at runtime and registered with the communication library.

![CA method](images/CoarrayCommonRuntime/fig2-3.png "CA method")

*****

## 2. Initialization of Static Coarrays
Static coarrays are allocated and regisgered before the program execution.

[RS] [RA]
1. `XMPCO_count_size` for all static coarrays (2.1)
2. `XMPCO_malloc_pool` (2.2)
3. `XMPCO_malloc_staticCoarray` for all static coarrays (2.3)
4. `XMPCO_set_corank` and `XMPCO_set_codim` for all static coarrays (2.5, 2.6)

[CA]
1. `XMPCO_malloc_pool` (2.2)
2. `XMPCO_regmem_staticCoarray` for all static coarrays (2.4)
3. `XMPCO_set_corank` and `XMPCO_set_codim` for all static coarrays (2.5, 2.6)


### 2.1 XMPCO_count_size [RS][RA]
`void XMPCO_count_size(int count, size_t element);`

* If the size does not exceed `POOL_THRESHOLD`, the size `count * element` is added to the size of
the Static Chunk. The initial size of the Static Chunk is zero.

RESTRICTION
* All images must call the same instances with the same values of arguments.

NOTE
* This function should be called for every static coarray in the program.
* The Static Chunk does not contain huge-size static coarrays that are to be allocated separately from the Static Chunk.

### 2.2 XMPCO_malloc_pool
`void xmp_XMPCO_malloc_pool(void);`

* Get the descriptor of the Memory Pool from the lower-level runtime library.
  * [RS] The memory pool is already allocated and registered by the low-level library.
  * [RA] [CA] The memory pool is allocated and registered via the low-level library.
* The Memory Pool initially contains the following data:
  * `localBuf` -- the static local buffer for one-sided communication. The size is defined in `xmpco_params.h`.
  * small work area for the system. The size is less than 100 bytes.
  * [RS][RA] Static Chunk -- a Chunk shared by the static coarrays. The size is determined by iterative calls of `XMPCO_count_size`.

RESTRICTION
* This function should be called once and before the program execution.
* [RS] The size of the Memory Pool cannot exceed the size of the heap area.

NOTE
* [RS] The size of the heap area can be set with environment variable `XMP_ONESIDED_HEAP_SIZE`.
For example:
> % XMP_ONESIDED_HEAP_SIZE=70M


### 2.3 XMPCO_malloc_staticCoarray [RS] [RA]
`CoarrayInfo_t *XMPCO_malloc_staticCoarray(char **addr, int count, size_t element, int namelen, char *name);`

* If the size `count * element` is not larger than `POOL_THRESHOLD`, then:
  * Share the size of memory from the Static Chunk.
* If the size `count * element` is larger than `POOL_THRESHOLD`, then:
  * [RS] Share the size of memory from the Memory Pool outside of the Static Chunk.
  * [RA] Allocate the size of memory by using the libraries and register the address and the size.
* Set the local address of the coarray to `*addr`
* Return the descriptor of the coarray, that is a pointer to the CoarrayInfo corresponding to the coarray.


### 2.4 XMPCO_regmem_staticCoarray [CA]
`CoarrayInfo_t *XMPCO_regmem_staticCoarray(void *var, int count, size_t element, int namelen, char *name);`

* Register `var` as the local address of the coarray and the size `count * element` of the coarray.
* Return the descriptor of the coarray, that is a pointer to the CoarrayInfo corresponding to the coarray.


*****

## 3. Allocation/deallocation of Allocatable Coarrays

### 3.1 XMPCO_malloc_coarray [RS][RA]
`extern CoarrayInfo_t *XMPCO_malloc_coarray(char **addr, int count, size_t element, ResourceSet_t *rset);`

* [RS] Share the size of memory `count * element` from the Memory Pool. The memory manager determines the address at the top of the vacant area.
* [RA] Allocate and register the size of memory  `count * element` by the standard C and the communication libraries.
+ Create a new CoarrayInfo corresponding to the coarray and link to the ResourceSet `rset` corresponding to the program context (e.g., a function).
* Set the local address of the coarray to `*addr`
* Return the descriptor of the coarray, that is the pointer to the created CoarrayInfo.


### 3.2 XMPCO_free_coarray [RS][RA]
`extern void XMPCO_free_coarray(CoarrayInfo_t *cinfo);`

* Unlink the coarray of `cinfo` from the parent Chunk.
* If the parent Chunk has already no coarrays, invoke the garbage collector.

TBA: about the garbage collector


### 3.3 XMPCO_regmem_coarray [CA]
`extern CoarrayInfo_t *XMPCO_regmem_coarray(void *var, int count, size_t element, ResourceSet_t *rset);`



### 3.4 XMPCO_deregmem_coarray [CA]
`extern void XMPCO_deregmem_coarray(CoarrayInfo_t *cinfo);`


*****

## 4. Set Functions to CoarrayInfo

### 4.1 Setting corank

`void _XMPCO_set_corank(CoarrayInfo_t *cp, int corank);`

* set `corank` of the coarray to CoarrayInfo `cp`.


### 4.2 Setting codimension

[F]`void _XMPCO_set_codim_withBounds(CoarrayInfo_t *cp, int dim, int lb, int ub);`
[C]`void _XMPCO_set_codim_withSize(CoarrayInfo_t *cp, int dim, int lb, int size);`

* set the lower bound `lb`, upper bound `ub`, and the extent `size` of the `dim`-th codimension
for the coarray to CoarrayInfo `cp`.
  * In the former form, `size` is evaluated as `ub - lb + 1`.
  * In the latter form, `lb` is evaluated as `lb + size - 1`.
* The number of codimensions starts from 0, i.e., 0 <= `dim` < corank.
* The values of `ubound` and `size` are ignored for the last codimension (`dim` = corank - 1).

RESTRICTION
* This function must be called after calling `_XMPCO_set_corank` for the same CoarrayInfo `cp`.


### 4.3 Setting variable name

`void _XMPCO_set_varname(CoarrayInfo_t *cp, int namelen, char *name);`

* set the name of the coarray to CoarrayInfo `cp`.
The character strings starting from `name` with the length `namelen` is copied
as the name of the coarray.
E.g., if `namelen` is 3 and `name` is `"abcdef..."`, then the name is copied strings `"abc"`.

NOTE
* Since the name of coarray is used only for diagnostic message output and debugging purpose in the
runtime, the call of this function is optional.


### 4.4 Setting the corresponding node

`CoarrayInfo_t* _XMPCO_set_nodes(CoarrayInfo_t *cinfo, _XMP_nodes_t *nodes);`

* Set the lower-level runtime descriptor `nodes` to CoarrayInfo `cinfo`. If `cinfo` is NULL, create a CoarrayInfo previously.
* Return the input `cinfo` or the created CoarrayInfo.

------------------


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
