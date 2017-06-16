## lock Directive
### Function
Called function depends on number of dimensions of coarray object.

### Syntax
* XMP/C
```
 void _XMP_lock_1(_XMP_coarray_t* c, const unsigned int offset, const unsigned int e0)
 void _XMP_lock_2(_XMP_coarray_t* c, const unsigned int offset, const unsigned int e0, const unsigned int e1)
    ...
 void _XMP_lock_7(_XMP_coarray_t* c, const unsigned int offset, const unsigned int e0, const unsigned int e1,
                 const unsigned int e2, const unsigned int e3, const unsigned int e4, const unsigned int e5,
                 const unsigned int e6)
```

### Arguments
* c : descriptor of "lock-object"
* offset : offset of coarray
* e[0-6] : Number of each dimension
 e.g.) #pragma xmp lock(lockobj[3]:[2]) -> _XMP_lock_1(_XMP_COARRAY_DESC_lockobj, 3, 2);

## unlock directive
### Function
Called function depends on number of dimensions of "lock-object".

### Syntax
* XMP/C
```
 void _XMP_unlock_1(_XMP_coarray_t* c, const unsigned int offset, const unsigned int e0)
 void _XMP_unlock_2(_XMP_coarray_t* c, const unsigned int offset, const unsigned int e0, const unsigned int e1)
   ...
 void _XMP_unlock_7(_XMP_coarray_t* c, const unsigned int offset, const unsigned int e0, const unsigned int e1,
                   const unsigned int e2, const unsigned int e3, const unsigned int e4, const unsigned int e5,
                   const unsigned int e6)
```

### Arguments
* The same as the arguments of the lock directive