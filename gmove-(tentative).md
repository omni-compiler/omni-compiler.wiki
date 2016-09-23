# 1. Functions of the translator

The translator translates gmove constructs as shown in the following table.

                                          RHS
                         global             local           scalar
        LHS         section  element   section   element
    global section     g        g       A/e2/g    A/e2/g    A/e2/g
           element     e1       g         e1      g/e2/g    g/e2/g

    local  section   g/g/e2   g/g/e2      i         i         i
           element     e1     g/g/e2      e1        i         i

    scalar             e1     g/g/e2      e1        i         i

Each cell in this table represents the specific behavior of the
tranlslator for a gmove construct of normal/in/out type.

- g: generate **xmp_gmv_do**
- A: convert to an equivalent array construct
- i: ignore the gmove directive
- e1: incompatible rank error
- e2: invalid combination of lhs and rhs error


# 2. Functions of the runtime

## 2.1. Top-level functions

The following five functions initiate and perform gmove communication
at runtime.

- **xmpc_gmv_g_alloc**

   allocates a gmove descriptor for a global array

- **xmpc_gmv_g_dim_info**

   sets a dimensional information in a gmove descriptor for a global
   array

- **xmpc_gmv_l_alloc**

   allocates a gmove descriptor for a local array

- **xmpc_gmv_l_dim_info**

   sets a dimensional information in a gmove descriptor for a local
   array

- **xmpc_gmv_dealloc**

   deallocates a gmove descriptor

- **xmpc_gmv_do**

   performs the gmove communication

## 2.2. Middle-level functions

### synchronous (w/o the async clause)

**xmp_gmv_do** invokes one of the following five functions depending on
whether the lhs and the rhs is a global array (i.e. garrray), a local
array (i.e. larray), or a scalar.

1. **garray_garray**
1. **garray_larray**
1. **garray_scalar**
1. **larray_garray**
1. **scalar_garray**


#### garray_garray

 - normal
    - element-element → **SENDRECV_GSCALAR**
    - section-element → **BCAST_GSCALAR** + **gsection_scalar**
    - section-section → **array_array_common**
 - in/out            → **array_array_common**

#### garray_larray

 - normal → memory copy
 - in     → N/A
 - out    → **array_array_common**

#### larray_garray

 - normal
    - element-element → **BCAST_GSCALAR**
    - section-element → **BCAST_GSCALAR** + **lsection_scalar**
    - element-element → **array_array_common**
 - in               → **array_array_common**
 - out              → N/A

#### garray_scalar

 - normal → memory copy
 - in     → N/A
 - out    → **inout_scalar**

#### scalar_garray

 - normal → **BCAST_GSCALAR**
 - in     → **inout_scalar**
 - out    → N/A

### asynchronous (w/ the async clause)

 - If reaching **array_array_common**, **1to1** handles the asynchronous
   communication regardless of any other conditions;

 - otherwise the async clause is ignored.


## 2.3. Bottom-level functions

#### **array_array_common**

 handles any types (normal/in/out, synchronous/asynchronous) of the
 gmove communication as far as both-hand sides of the assignment are
 global/local arrays or their subojects.

→ **garray_garray_opt**

 - same shape & whole array
     - same template & same alignment & allocatable

       → **localcopy_ARRAY**
     - block-distributed in one dimension & non-distributed in others & no replication

       → transpose
 - template is distributed in block or cyclic in all dimensions and array has:
     - no replicatiaon or collapse & align offset is zero & whole array;
     - some replication & align offset is zero & two-dimensional; or
     - some collapse & C

       → **garray_garray_block_cyclic**

→ **1to1**

 - normal → **MPI_Alltoallv**
 - inout  → **gmove_inout**


#### **SENDRECV_GSCALAR**

 copies an element of a global array to an element of another global array

#### **BCAST_GSCALAR**

 broadcasts an element of a global array

#### **gsection_scalar**

 copies a scalar to a section of a global array

#### **lsection_scalar**

 copies a scalar to a section of a local array

#### **inout_scalar**

 performs a gmove-in/out communication if either side of the
 assignment is a scalar