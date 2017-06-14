## Contents
Part 1. Object Interface Specifications（オブジェクト・インタフェース仕様）
1. Initialization and Finalization
2. Declaration and Inquily of Coarray
3. (De)allocation and (De)registration of Coarray
4. PUT and GET Communications
5. Argument Passing
6. Image Control Statements
7. Atomic and Collective Functions
8. Inquire Functions
9. Error Trap and Handling
10. Runtime Environment Variables
11. Notes

Part 2. Conversion Specifications（変換仕様）

***
# Part 1. Object Interface Specifications

## 1.1 Initialization and Finalization
```
[C] void _XMP_coarray_init()
[C] void _XMP_coarray_finalize()
```
NOTE: These are not called from the object but from the built-in procedure that are called just before and after the user program.

**[RS method]** A large size of memory is allocated and registered. The size can be changed with an environment variable as follows:
> % XMP_ONESIDED_HEAP_SIZE=70M

## 1.2 Declaration and Inquily of Coarray

### Getting the total size of static coarrays [RS method]
```
[F] subroutine xmpf_coarray_count_size(count, element)
    integer, intent(in) :: count, element
[C] void xmpf_coarray_count_size(size_t count, size_t element)
```
Adds the input size `count * element` to the size of the memory pool.
This subroutine/function should be called before the program execution for every static coarray in the program.

### Allocation of the memory pool [RS method]
`libxmpf/src/xmpf_coarray_alloc.c`
```
[F] subroutine xmpf_coarray_malloc_pool()
[C] void xmp_coarray_malloc_pool()
```
Allocates the memory pool and registers it to the communication library.
This subroutine/function should be called once in the program before the program execution.
The size of the memory pool is using `XMPF_get_localBufSize()`,

Allocate and reg

## 1.3 (De)allocation and (De)registration of Coarray

## 1.4 PUT and GET Communications

## 1.5 Argument Passing

## 1.6 Image Control Statements

## 1.7 Atomic and Collective Subroutines/Functions

## 1.8 Inquire Functions

## 1.9 Error Trap and Handling
pending

## 1.10 Runtime Environment Variables

## 1.11 Notes

***

# Part 2. Conversion Specifications（変換仕様）

## 2.1 Initialization before Program Execution
Omni translator converts user's main program into a subroutine called `xmpf_main`.
The built-in main routine written in `xmpf_main.F90` executes initialization codes as shown bellow before the execution of `xmpf_main`.
```
      call xmpf_init_all_                !! contains execution of _XMP_coarray_init()

      call xmpf_traverse_countcoarray
      call xmpf_coarray_malloc_pool
      call xmpf_traverse_initcoarray
      call xmpf_sync_all_auto
```

