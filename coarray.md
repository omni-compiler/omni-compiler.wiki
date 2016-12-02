## External design
* Execute one-sided communication and its synchronization
* On the K computer and FX10, coarray operations are implemented by Fujitsu RDMA
* On systems except for the K computer and FX10, coarray operations are implemented by GASNet or MPI3

## Internal design
### Outline
* To declare coarray (e.g. int a[100]:[*])
    * Create coarray descriptor and set it to information
* To define or refer coarray (e.g. a[0:50]:[2] = b[0:50];)
    * If target image in co-dimension is my image, execute local copy
    * If target image in co-dimension is not my image, execute PUT or GET
* To synchronize coarray
    * SYNC ALL, SYNC IMAGES, SYNC MEMORY

### Details of execution of Local copy
1. Check continuousness of array in both left and right sides 
2. If both sides are continuous, memcpy() is executed once
3. If one or two sides are NOT continuous,

    1. Calculate source chunk which is a continuous region to reduce calling memcpy().
    2. Each source chunk is copied to destination region

## Interface between translator and runtime
[[Runtime Interface of coarray]]

# Related files
### Onesided communication functions for initialization and finalization (include functions for post/wait, lock/unlock)
* xmp_onesided.c: Wrapper functions for following files.
    * xmp_onesided_mpi.c
    * xmp_onesided_fjrdma.c
    * xmp_onesided_gasnet.c

### Memory allocation of Coarray, execute PUT/GET, and synchronization
* xmp_coarray.c
    * xmp_coarray_mpi.c
    * xmp_coarray_fjrdma.c
    * xmp_coarray_gasnet.c

### Other files
* xmp_coarray_utils.c
* xmp_coarray_local.c
* xmp_coarray_local_utils.c
* xmp_coarray_fjrdma_utils.c
* xmp_coarray_gasnet_utils.c

## Limitation
None

## Not implemented
* Please read omni-compiler/docs/STATUS_COARRAY.md
* Both sides are coarrays with image set
 a:[1] = b:[2];