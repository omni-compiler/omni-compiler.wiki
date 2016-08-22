The runtime executes following processes.
* Initialization of each coarray (e.g. create descriptor, allocate memory)
* Execution of put/get
* Synchronization (sync_memory, sync_image, sync_all)

Important data type is following.
- Number of Bytes of coarray : size_t
- image set : int
- Offset and number of transfer elements : long

## Initialization of each coarray
### Function
Allocate memory and create descriptor for Coarray
* _XMP_coarray_malloc_info_X() : Input array information of coarray (_X is number of dims.)
* _XMP_coarray_malloc_image_info_X() : Input image information of coarray (_X is number of dims.)
* _XMP_coarray_malloc_do() : Execute allocation of memory and creatation of descriptor

### Syntax
- XMP/C
```
 void _XMP_coarray_malloc_info_1(long coarray_elmts1, size_t elmt_size)
 void _XMP_coarray_malloc_info_2(long coarray_elmts1, long coarray_elmts2, size_t elmt_size)
 ..
 void _XMP_coarray_malloc_info_7(long coarray_elmts1, long coarray_elmts2, long coarray_elmts3, long coarray_elmts4,
                        long coarray_elmts5, long coarray_elmts6, long coarray_elmts7, size_t elmt_size)
 
 void _XMP_coarray_malloc_image_info_1()
 void _XMP_coarray_malloc_image_info_2(int image_elmts1)
 void _XMP_coarray_malloc_image_info_3(int image_elmts1, int image_elmts2)
 ..
 void _XMP_coarray_malloc_image_info_7(int image_elmts1, int image_elmts2, int image_elmts3, int image_elmts4, 
                         int image_elmts5, int image_elmts6)
 
 void _XMP_coarray_malloc_do(void **coarray_disc, void *src)
```
- XMP/Fortran
```
 void _XMP_coarray_malloc_info_1_f(long *coarray_elmts1, size_t *elmt_size)
 void _XMP_coarray_malloc_info_2_f(long *coarray_elmts1, long *coarray_elmts2, size_t *elmt_size)
 ..
 void _XMP_coarray_malloc_info_7_f(long *coarray_elmts1, long *coarray_elmts2, long *coarray_elmts3, long *coarray_elmts4, 
                      long *coarray_elmts5, long *coarray_elmts6, long *coarray_elmts7, size_t *elmt_size)
 
 void _XMP_coarray_malloc_image_info_1_f()
 void _XMP_coarray_malloc_image_info_2_f(int *image_elmts1)
 void _XMP_coarray_malloc_image_info_3_f(int *image_elmts1, int *image_elmts2)
 ..
 void _XMP_coarray_malloc_image_info_7_f(int *image_elmts1, int *image_elmts2, int *image_elmts3, int *image_elmts4, 
                         int *image_elmts5, int *image_elmts6)
 
 void _XMP_coarray_malloc_do_f(void **coarray_disc, void *src)
```
### Arguments
- long coarray_elmts : Number of elements of Coarray
- size_t elmt_size : Number of Bytes of one element of Coarray
- int image_elmts : Number of dimensions of image set
- void **coarray_desc : Address of address of descriptor of Coarray
- void **src : Address of address of Coarray

### Example of translation
* Before translation
```
 int a:[*], b[5]:[3][*], c[100][10][4]:[5][3][*];
```
* After translation
```
 void * _XMP_COARRAY_DESC_a;
 void * _XMP_COARRAY_DESC_b;
 void * _XMP_COARRAY_DESC_c;
 int * _XMP_COARRAY_ADDR_a;
 int * _XMP_COARRAY_ADDR_b;
 int * _XMP_COARRAY_ADDR_c;
 
 _XMP_coarray_malloc_info_1(1, sizeof(int));
 _XMP_coarray_malloc_image_info_1();
 _XMP_coarray_malloc_do(&(_XMP_COARRAY_DESC_a), &(_XMP_COARRAY_ADDR_a));
 
 _XMP_coarray_malloc_info_1(5, sizeof(int));
 _XMP_coarray_malloc_image_info_2(3);
 _XMP_coarray_malloc_do(&(_XMP_COARRAY_DESC_b), &(_XMP_COARRAY_ADDR_b));
 
 _XMP_coarray_malloc_info_3(100, 10, 4, sizeof(int));
 _XMP_coarray_malloc_image_info_3(5, 3);
 _XMP_coarray_malloc_do(&(_XMP_COARRAY_DESC_c), &(_XMP_COARRAY_ADDR_c));
```
* Onesided communication (shortcut version)
### Function
Static program analysis, which runs translator, creates put/get functions when both sides are coarrays and continuous.
* void _XMP_coarray_shortcut_put() : execute put
* void _XMP_coarray_shortcut_get() : execute get

### Syntax
* XMP/C
```
 void _XMP_coarray_shortcut_put(int node, void *dst, void *src, long dst_offset, long src_offset, long dst_transfer_elmts, long src_transfer_elmts)
 void _XMP_coarray_shortcut_get(int node, void *dst, void *src, long dst_offset, long src_offset, long dst_transfer_elmts, long src_transfer_elmts)
```
* XMP/Fortran
```
 void _XMP_coarray_shortcut_put_f(int *node, void *dst, void *src, long *dst_offset, long *src_offset, long *dst_transfer_elmts, long *src_transfer_elmts)
 void _XMP_coarray_shortcut_get_f(int *node, void *dst, void *src, long *dst_offset, long *src_offset, long *dst_transfer_elmts, long *src_transfer_elmts)
```
### Arguments
* int node : node number
* void *dst, *src : pointers of dst and src
* long dst_offset, src_offset : offsets of dst and src
* long dst_transfer_elmts, src_transfer_elmts: number of elements of dst and src

### Example of translation
* Before translation
```
 int a[100]:[*], b[10][20]:[*];
 ..
  a[50]:[4] = b[1][2];      // put
  b[9][1:8] = a[2:8]:[5];  // get
  b[9][1:8] = a[2]:[5];    // get
```
* After translation (Only part of put/get)
```
 _XMP_coarray_shortcut_put(4, _XMP_COARRAY_DESC_a, _XMP_COARRAY_DESC_b, 50*size(int), 22*size(int), 1, 1);
 _XMP_coarray_shortcut_get(5, _XMP_COARRAY_DESC_b, _XMP_COARRAY_DESC_a, ((9) * (20)) + (1)*size(int), 2*size(int), 8, 8);
 _XMP_coarray_shortcut_get(5, _XMP_COARRAY_DESC_b, _XMP_COARRAY_DESC_a, ((9) * (20)) + (1)*size(int), 2*size(int), 8, 1);
```
* One sided communication
### Function
Execute put/get.

- _XMP_coarray_rdma_coarray_set_X()  :  Input array information of coarray (_X is number of dimension)
- _XMP_coarray_rdma_array_set_X()  :  Input array information of not coarray (_X is number of dimension)
- _XMP_coarray_rdma_image_set_X()  :  Input image information of coarray (_X is number of dimension)
- _XMP_coarray_rdma_do()  :  execute onesided communication

### Syntax
- XMP/C 
```
 void _XMP_coarray_rdma_coarray_set_1(long start1, long length1, long stride1)
 void _XMP_coarray_rdma_coarray_set_2(long start1, long length1, long stride1, long start2, long length2, long stride2)
 ..
 void _XMP_coarray_rdma_coarray_set_7(long start1, long length1, long stride1, long start2, long length2, long stride2, 
                               long start3, long length3, long stride3, long start4, long length4, long stride4, long start5, long length5, long stride5, 
                               long start6, long length6, long stride6, long start7, long length7, long stride7)
 
 void _XMP_coarray_rdma_array_set_1(long start1, long length1, long stride1, long elmts1, long distance1)
 void _XMP_coarray_rdma_array_set_2(long start1, long length1, long stride1, long elmts1, long distance1, 
                               long start2, long length2, long stride2, long elmts2, long distance2)
 ..
 void _XMP_coarray_rdma_array_set_7(long start1, long length1, long stride1, long elmts1, long distance1, 
                               long start2, long length2, long stride2, long elmts2, long distance2, 
                               long start3, long length3, long stride3, long elmts3, long distance3, 
                               long start4, long length4, long stride4, long elmts4, long distance4, 
                               long start5, long length5, long stride5, long elmts5, long distance5, 
                               long start6, long length6, long stride6, long elmts6, long distance6, 
                               long start7, long length7, long stride7, long elmts7, long distance7)
 
 void _XMP_coarray_rdma_image_set_1(int image_num1)
 void _XMP_coarray_rdma_image_set_2(int image_num1, int image_num2)
 ..
 void _XMP_coarray_rdma_image_set_7(int image_num1, int image_num2, int image_num3, int image_num4,
                                int image_num5, int image_num6, int image_num7)
 
 void _XMP_coarray_rdma_do(int rdma_code, void *remote_coarray_desc, void *local_array, void *local_coarray_desc)
```
- XMP/Fortran
```
 void _XMP_coarray_rdma_coarray_set_1_f(long *start1, long *length1, long *stride1)
 void _XMP_coarray_rdma_coarray_set_2_f(long *start1, long *length1, long *stride1, long *start2, long *length2, long *stride2)
 ..
 void _XMP_coarray_rdma_coarray_set_7_f(long *start1, long *length1, long *stride1, long *start2, long *length2, long *stride2, 
                               long *start3, long *length3, long *stride3, long *start4, long *length4, long *stride4, long *start5, long *length5, long *stride5, 
                               long *start6, long *length6, long *stride6, long *start7, long *length7, long *stride7)
 
 void _XMP_coarray_rdma_array_set_1_f(long *start1, long *length1, long *stride1, long *elmts1, long *distance1)
 void _XMP_coarray_rdma_array_set_2_f(long *start1, long *length1, long *stride1, long *elmts1, long *distance1, 
                               long *start2, long *length2, long *stride2, long *elmts2, long *distance2)
 ..
 void _XMP_coarray_rdma_array_set_7_f(long *start1, long *length1, long *stride1, long *elmts1, long *distance1, 
                               long *start2, long *length2, long *stride2, long *elmts2, long *distance2, 
                               long *start3, long *length3, long *stride3, long *elmts3, long *distance3, 
                               long *start4, long *length4, long *stride4, long *elmts4, long *distance4, 
                               long *start5, long *length5, long *stride5, long *elmts5, long *distance5, 
                               long *start6, long *length6, long *stride6, long *elmts6, long *distance6, 
                               long *start7, long *length7, long *stride7, long *elmts7, long *distance7)
 
 void _XMP_coarray_rdma_image_set_1_f(int image_num1)
 void _XMP_coarray_rdma_image_set_2_f(int image_num1, int image_num2)
 ..
 void _XMP_coarray_rdma_image_set_7_f(int *image_num1, int *image_num2, int *image_num3, int *image_num4,
                                int *image_num5, int *image_num6, int *image_num7)
 
 void _XMP_coarray_rdma_do_f(int *rdma_code, void *remote_coarray_desc, void *local_array, void *local_coarray_desc)
```
### Arguments
- long start, length, stride  :  When coarray is scalar, (start, length, stride) = (0, 1, 1)
- long elmts  :  Number of elements. 各次元の要素数．When coarray is scalar, the value is 1
- long distance  :  Distance between each dimension. e.g. the first (most left) dimension of "int a[10][20][30]",
20x30*(sizeof(int)) = 2400. When coarray is scalar, the value is 1
- int image_num  :  image number
- int rdma_code  :  "get" is 700，"put" is 701
- void *remote_coarray_desc  :  Address of descriptor of Coarray
- void *local_array  :  Address of local array
- void *local_coarray_desc  :  If local array is also coarray, address if descriptor of coarray. When local array is not coarray, the value is NULL（(void *)0)

### Example of translation
* Before translation
```
 int a[100]:[*], b[10][7]:[5][*];
 int d[90][30], tmp;
 
 a[50]:[4] = tmp;    // put
 b[2:4:2][3:3:1]:[2][1] = d[3:4:1][0:3:2];  // put
 a[3:2:2] = b[2][3:2:2]:[5][1];    // get

* After translation (Only part of put/get)
 _XMP_coarray_rdma_coarray_set_1(50, 1, 1);
 _XMP_coarray_rdma_array_set_1(0, 1, 1, 1, sizeof(int) );
 _XMP_coarray_rdma_image_set_1(4);
 _XMP_coarray_rdma_do(701, _XMP_COARRAY_DESC_a, &(tmp), ((void *)0));
 
 _XMP_coarray_rdma_coarray_set_2(2, 4, 2, 3, 3, 1);
 _XMP_coarray_rdma_array_set_2(3, 4, 1, 90, (30) * (sizeof(int)), 0, 3, 2, 30, sizeof(int) );
 _XMP_coarray_rdma_image_set_2(2, 1);
 _XMP_coarray_rdma_do(701, _XMP_COARRAY_DESC_b, d, ((void *)0));
 
 _XMP_coarray_rdma_coarray_set_2(2, 1, 1, 3, 2, 2);
 _XMP_coarray_rdma_array_set_1(3, 2, 2, 100, sizeof(int));
 _XMP_coarray_rdma_image_set_2(5, 1);
 _XMP_coarray_rdma_do(700, _XMP_COARRAY_DESC_b, _XMP_COARRAY_ADDR_a, _XMP_COARRAY_DESC_a);
```
## Synchromization
### Function
Synchronization of Coarray (sync_memory, sync_all, sync_image).

* xmp_sync_memory()  :  Execute sync_memory
* xmp_sync_all()  :  Execute sync_all
* xmp_sync_image()  :  Execute sync_image for one image
* xmp_sync_images()  :  Execute sync_image for multi images
* xmp_sync_images_all()  :  Execute sync_image for all images

### Syntax
- XMP/C
```
 void xmp_sync_memory(int* status)
 void xmp_sync_all(int* status)
 void xmp_sync_image(int image, int* status)
 void xmp_sync_images(int num, int* image set, int* status)
 void xmp_sync_images_all(int* status)
```
- XMP/Fortran
```
 void xmp_sync_memory(int* status)
 void xmp_sync_all(int* status)
 void xmp_sync_image_f(int *image, int* status)
 void xmp_sync_images_f(int *num, int* image_set, int* status)
 void xmp_sync_images_all(int* status)
```
### Arguments
* int status  :  status of communication
* int image  :  target image
* int num  :  number of sync_images
* int* image_set  :  Array of images