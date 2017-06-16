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

[[https://github.com/omni-compiler/omni-compiler/wiki/images/lock-unlock.png]]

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

### post directive

* GASNet
    * By using Active Messages, the post request is registered to the table in target node
* Fujitsu RDMA
    * Create a token for the post request
    * A process puts the token with the tag to the target node
    * The target node registers the post request to the table when the node issues a wait directive

### wait directive
* A flow of the wait directive using Fujitsu RDMA is as follows
* A flow using GASNet is almost the same as the flow using Fujitsu RDMA

[[https://github.com/omni-compiler/omni-compiler/wiki/images/flow.png]]

1. Check existence of the post request in the table specified by the wait directive
2. Do spin-wait until a post request comes 
3. If the table is full of post requests, 
4. bigger table is rebuilt
5. Register an arrived post request to the table
6. Delete the post request specified by the wait directive from the table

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