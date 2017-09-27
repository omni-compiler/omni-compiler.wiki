# 1. Introduction

Coarray Common Runtime (CCR)（仮称） is a runtime library to implement Coarray Fortran and C features in the Omni XMP compiler.

![CCR Software Stack](./images/CoarrayCommonRuntime.png)

CCR has the **object interface** (upper-level interface) to be called from the the object directly or indirectly via the thin wrapper. 
The interface functions have names starting with `XMPCC_` and auxiliary internal functions have names with `_XMPCC_`.
They are defined in the files `libxmp/src/xmpco_*.c` and `libxmp/include/xmpco_internal.h`.

# 2. Object Interface

## 2.1 Memory Allocation (in xmpco_alloc.c)
### `CoarrayInfo_t *XMPCO_malloc_coarray(char **addr, int count, size_t element, ResourceSet_t *rset);`
Arguments
* Input `count, element, rset`
* Output `addr` 
Description
* [RA] Allocate `count` * `element`-byte for a coarray data object and registered it in the communication library. 
* [RS] Occupy `count` * `element`-byte for a coarray data object from the memory pool, which is registered previously.
* Make `rset` have the coarray if `rset` is not NULL.

### `CoarrayInfo_t *XMPCO_regmem_coarray(void *var, int count, size_t element, ResourceSet_t *rset);`
Arguments
* Input `var, count, element, rset`
Description
* [CA] Register the address of `var` with length `count` * `element`-byte in the communication library. 
* Make `rset` have the coarray if `rset` is not NULL.

### `CoarrayInfo_t *XMPCO_malloc_staticCoarray(char **addr, int count, size_t element, int namelen, char *name);`

 
### `CoarrayInfo_t *XMPCO_regmem_staticCoarray(void *var, int count, size_t element, int namelen, char *name);`

### `void XMPCO_free_coarray(CoarrayInfo_t *cinfo);`

### `void XMPCO_deregmem_coarray(CoarrayInfo_t *cinfo);`

### `void XMPCO_malloc_pool(void);`

### `void XMPCO_count_size(int count, size_t element);`

### `void XMPCO_prolog(ResourceSet_t **rset, int namelen, char *name);`

### `void XMPCO_epilog(ResourceSet_t **rset);`


## 2.x Built-in Service Functions (in xmpco_alloc.c)

**`size_t xmp_coarray_malloc_bytes(void);`**

**`size_t xmp_coarray_allocated_bytes(void);`**

**`size_t xmp_coarray_garbage_bytes(void);`**

## 2.y 