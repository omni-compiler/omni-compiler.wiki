## Syntax (Only C)
```
 #include <xmp.h>
 xmp_lock_t lock-object [, lock-object]...
 ...
 #pragma xmp lock ( lock-object ) [acquired_lock (success)][stat ( status )]
 #pragma xmp unlock ( lock-object ) [stat( status )]
```

## External design
A simple example of a lock/unlock action is as follows:

1. The lock construct makes "lock-object" locked.
2. A node waits at the lock construct until the "lock-object" is unlocked by a different node. 

[[https://github.com/omni-compiler/omni-compiler/wiki/images/lock-unlock-flow.png]]

## Internal design
### Important structures
In order to implement the lock-unlock directives, the following two structures are used.
Note that the lock-unlock directives are implemented by only GASNet.
```
 typedef struct xmp_lock{
   _Bool  islocked;
   void   *hsl;           /* the data type is gasnet_hsl_t defined in gasnet.h */
   int    wait_size;      /* How many elements in wait_list */
   int    wait_head;      /* Index for next dequeue */
   int    wait_tail;      /* Index for next enqueue */
   int    *wait_list;     /* Circular queue of waiting threads */
 } xmp_lock_t;
 typedef xmp_lock_t xmp_gasnet_lock_t;
```
* The structure "xmp_lock_t" has a list of nodes that issue lock requests.
* The list is a circular queue, when the list is full, the process creates a bigger list, and copies the existing lock requests in the old list to the bigger one.

### lock directive
1. Whether the lock-object is already locked or not ?
2. The request node is registered to the list.
3. Do spin-wait until an unlock request comes.
4. Make the lock-object locked.

## Related files
* xmp_post_wait.c : This file defines wrapper functions. These functions call post/wait functions by using GASNet or Fujitsu RDMA
    * xmp_gasnet_post_wait.c : Implementation of GASNet
    * xmp_fjrdma_post_wait.c : Implementation of Fujitsu RDMA

## Runtime Interface
[[Runtime of post/wait]]

## Limitation
* In the implementation by using Fujitsu RDMA, integer value of "tag" must be 0 <= "tag" <= 14

## Memo
* These implementations are referred to the lock/unlock algorithm of the Berkeley UPC
* Fujitsu RDMA allows users to select four NICs
    * Two of them are used in the implementation of coarray, the others are used in the implementation of post/wait

# #Not implemented
* Implementation by using MPI
* Collaboration with task/tasks directives