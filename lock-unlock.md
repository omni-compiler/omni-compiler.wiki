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

1. In the "#pragma lock" directive, all processes except for process X issue a lock request to process X.
2. In the "#pragma lock" directive, process X waits until a status is "unlocked" if the status of the lock object is "locked".
3. In the "#pragma unlock" directive, all processes except for process X issue a unlock request to process X.
4. Process X passes through the "#pragma lock" and "#pragma unlock" directives.


[[https://github.com/omni-compiler/omni-compiler/wiki/images/post-wait.png]]

## Internal design
### Important structures
In order to implement the post-wait directives, the following two structures are used.
```
 /* postreq = post request */
 typedef struct _XMP_postreq_info{
   int node;
   int tag;
 } _XMP_postreq_info_t;
 
 typedef struct _XMP_postreq{
   _XMP_postreq_info_t *table;   /**< Table for post requests */
   int                 num;      /**< How many post requests are in table */
   int                 max_size; /**< Max size of table */
 } _XMP_postreq_t;
```
* The "table" in the structure "_XMP_postreq_t" saves post requests issued by other nodes
* When the "table" is full of post requests, the process creates a bigger table, and copies the existing post requests in the "table" to the bigger one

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