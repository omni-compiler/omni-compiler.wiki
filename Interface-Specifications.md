# 1. Introduction

Coarray Common Runtime (CCR)（仮称） is a runtime library to implement Coarray Fortran and C features in the Omni XMP compiler.

![CCR Software Stack](./images/CoarrayCommonRuntime.png)

CCR has the **object interface** (upper-level interface) to be called from the the object directly or via any thin wrapper. 
Each library function has a name starting with `XMPCC_` and 
auxiliary internal functions have names with `_XMPCC_`.
They are defined in the files `libxmp/src/xmpco_*.c` and `libxmp/include/xmpco_internal.h`.

# 2. Object Interface

## 2.1 Memory Allocation (in xmpco_alloc.c)

### 2.1.1 Allocatable Coarrays

#### [RS,RA] `CoarrayInfo_t *XMPCO_malloc_coarray(char **addr, int count, size_t element, ResourceSet_t *rset);`
* [RS] Occupy `count` * `element`-byte for a coarray data object from the memory pool.
* [RA] Allocate `count` * `element`-byte for a coarray data object and register it in the communication library. 
* Make `rset` have the coarray if `rset` is not NULL.
* Set the local address to the coarray object in 'addr'.
* Return the descriptor of the coarray.

#### [CA] `CoarrayInfo_t *XMPCO_regmem_coarray(void *var, int count, size_t element, ResourceSet_t *rset);`
* Register the address `var` and the length `count` * `element` as a new coarray object in the communication library. 
* Make `rset` have the coarray if `rset` is not NULL.
* Return the descriptor of the coarray.

#### [RS,RA] `void XMPCO_free_coarray(CoarrayInfo_t *cinfo);`
* [RS] Release the coarray data object corresponding to descriptor `cinfo` into the memory pool.
* [RA] Deregister and free the coarray data object corresponding to descriptor `cinfo`.

#### [CA] `void XMPCO_deregmem_coarray(CoarrayInfo_t *cinfo);`
* Deregister the coarray data object corresponding to descriptor `cinfo`.

### 2.1.2 Static Coarrays

#### [RS,RA] `CoarrayInfo_t *XMPCO_malloc_staticCoarray(char **addr, int count, size_t element, int namelen, char *name);`
* [RS] If the size `count * element` is not larger than the threshold, share the size from the memory pool for the coarray. Else, share the size from the One-sided Heap for the coarray.
* [RA] If the size `count * element` is not larger than the threshold, share the size from the memory pool for the coarray. Else, allocate and register the size for the coarray.
* If `name` is not NULL, set the variable name `name' whose length is 'namelen' to the library for debugging.
* Return `addr` that is the local address to the coarray object.

#### [CA] `CoarrayInfo_t *XMPCO_regmem_staticCoarray(void *var, int count, size_t element, int namelen, char *name);`**
* Register address `var` and length `count` * `element` as a new coarray object in the communication library. 
* Make `rset` have the coarray if `rset` is not NULL.
* If `name` is not NULL, set the variable name `name' whose length is 'namelen' to the library for debugging.

### 2.1.3 Initialization and Finalization

#### `void XMPCO_malloc_pool(void);`

#### `void XMPCO_count_size(int count, size_t element);`

#### `void XMPCO_prolog(ResourceSet_t **rset, int namelen, char *name);`

#### `void XMPCO_epilog(ResourceSet_t **rset);`


## 2.x Built-in Service Functions (in xmpco_alloc.c)

**`size_t xmp_coarray_malloc_bytes(void);`**

**`size_t xmp_coarray_allocated_bytes(void);`**

**`size_t xmp_coarray_garbage_bytes(void);`**

## 2.y 