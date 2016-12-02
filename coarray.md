## External design
* Execute one-sided communication and its synchronization
* On the K computer and FX10, coarray operations are implemented by Fujitsu RDMA
* On systems except for the K computer and FX10, coarray operations are implemented by GASNet or MPI3

## Internal design
### Outline
* To define information of coarray (e.g. int a[100]:[*])
    * Create coarray descriptor and set it to information
* To execute one-sided operation (e.g. a[0:50]:[2] = b[0:50];)
    * If target image in co-dimension is my image, execute local copy
    * If target image in co-dimension is not my image, execute PUT or GET
* To execute synchronization (e.g. xmp_sync_memory())

### Details of execution of Local copy
1. Check continuousness of array in both left and right sides 
2. If both sides are continuous, memcpy() is executed once
3. If one or two sides are NOT continuous,

    1. Calculate source chunk which is a continuous region to reduce calling memcpy().
    2. Each source chunk is copied to destination region

## Interface between translator and runtime
[[Runtime Interface of coarray]]

# Related files
* xmp_onesided.c
* xmp_onesided_fjrdma.c
* xmp_onesided_gasnet.c
* xmp_coarray.c
* xmp_coarray_utils.c
* xmp_coarray_local.c
* xmp_coarray_local_utils.c
* xmp_coarray_fjrdma.c
* xmp_coarray_fjrdma_utils.c
* xmp_coarray_gasnet.c
* xmp_coarray_gasnet_utils.c

## Limitation
None

## Not implemented
* Please read omni-compiler/docs/STATUS_COARRAY.md
* Both sides are coarrays with image set
 a:[1] = b:[2];