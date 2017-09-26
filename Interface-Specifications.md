# Introduction

Coarray Common Runtime (CCR)（仮称） is a runtime library to implement Coarray Fortran and C features in the Omni XMP compiler.

![CCR Software Stack](./images/CoarrayCommonRuntime.png)

CCR has the **object interface** (upper-level interface) to be called from the the object directly or indirectly via the thin wrapper. 
The interface functions have names starting with `XMPCC_` and auxiliary internal functions have names with `_XMPCC_`.
They are defined in the files `libxmp/src/xmpco_*.c` and `libxmp/include/xmpco_internal.h`.

# Object Interface

## Memory Allocation (in xmpco_alloc.c)
**`CoarrayInfo_t *XMPCO_malloc_coarray(char **addr, int count, size_t element, ResourceSet_t *rset);`**
* Input `count, element, rset`
* Output `addr` 
* [RA] Allocate `count` * `element`-byte for a coarray data object and registered it in the communication library. 
* [RS] Occupy `count` * `element`-byte for a coarray data object from the memory pool, which is registered previously.
* Record the coarray in `rset` if `rset` is not NULL.

**`CoarrayInfo_t *XMPCO_regmem_coarray(void *var, int count, size_t element, ResourceSet_t *rset);`**
* [CA] Register the address of `var` with length `count` * `element`-byte in the communication library. 
* Record the coarray in `rset` if `rset` is not NULL.

**`CoarrayInfo_t *XMPCO_malloc_staticCoarray(char **addr, int count, size_t element, int namelen, char *name);`**
 
**`CoarrayInfo_t *XMPCO_regmem_staticCoarray(void *var, int count, size_t element, int namelen, char *name);`**

**`void XMPCO_free_coarray(CoarrayInfo_t *cinfo);`**

**`void XMPCO_deregmem_coarray(CoarrayInfo_t *cinfo);`**

**`void XMPCO_malloc_pool(void);`**

**`void XMPCO_count_size(int count, size_t element);`**

**`void XMPCO_prolog(ResourceSet_t **rset, int namelen, char *name);`**

**`void XMPCO_epilog(ResourceSet_t **rset);`**


## Built-in Functions for Users (in xmpco_alloc.c)

**`size_t xmp_coarray_malloc_bytes(void);`**

**`size_t xmp_coarray_allocated_bytes(void);`**

**`size_t xmp_coarray_garbage_bytes(void);`**
