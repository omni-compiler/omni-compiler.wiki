## post Directive
### Function
Called function depends on number of dimensions of "node-ref".

### Syntax
* XMP/C
```
 void _XMP_post_1(_XMP_nodes_t *node_desc, int num1, int tag)
 void _XMP_post_2(_XMP_nodes_t *node_desc, int num1, int num2, int tag)
 void _XMP_post_3(_XMP_nodes_t *node_desc, int num1, int num2, int num3, int tag)
 void _XMP_post_4(_XMP_nodes_t *node_desc, int num1, int num2, int num3, int num4, int tag)
 void _XMP_post_5(_XMP_nodes_t *node_desc, int num1, int num2, int num3, int num4, int num5, int tag)
 void _XMP_post_6(_XMP_nodes_t *node_desc, int num1, int num2, int num3, int num4, int num5, int num6, int tag)
 void _XMP_post_7(_XMP_nodes_t *node_desc, int num1, int num2, int num3, int num4, int num5, int num6, int num7, int tag)
```

* XMP/F
```
 void _XMP_post_1_f(_XMP_nodes_t *node_desc, int *num1, int *tag)
 void _XMP_post_2_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *tag)
 void _XMP_post_3_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *num3, int *tag)
 void _XMP_post_4_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *num3, int *num4, int *tag)
 void _XMP_post_5_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *num3, int *num4, int *num5, int *tag)
 void _XMP_post_6_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *num3, int *num4, int *num5, int *num6, int *tag)
 void _XMP_post_7_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *num3, int *num4, int *num5, int *num6, int *num7, int *tag)
```

### Arguments
* node_desc : descriptor of "node_ref"
* num[1-7] : number of "node_ref"
* tag
 e.g.) #pragma xmp post (p(1,2,3), tag) -> void _XMP_post_3(_XMP_DESC_p, 1, 2, 3, tag)

## wait directive
### Function
Called function depends on number of dimensions of "node-ref".

### Syntax
* XMP/C
```
 // None of arguments
 void _XMP_wait_noargs()
 
 // Arguments are only "node-ref"
 void _XMP_wait_node_1(_XMP_nodes_t *node_desc, int num1)
 void _XMP_wait_node_2(_XMP_nodes_t *node_desc, int num1, int num2)
 void _XMP_wait_node_3(_XMP_nodes_t *node_desc, int num1, int num2, int num3)
 void _XMP_wait_node_4(_XMP_nodes_t *node_desc, int num1, int num2, int num3, int num4)
 void _XMP_wait_node_5(_XMP_nodes_t *node_desc, int num1, int num2, int num3, int num4, int num5)
 void _XMP_wait_node_6(_XMP_nodes_t *node_desc, int num1, int num2, int num3, int num4, int num5, int num6)
 void _XMP_wait_node_7(_XMP_nodes_t *node_desc, int num1, int num2, int num3, int num4, int num5, int num6, int num7)
 
 // Arguments are "node-ref" and "tag"
 void _XMP_wait_1(_XMP_nodes_t *node_desc, int num1, int tag)
 void _XMP_wait_2(_XMP_nodes_t *node_desc, int num1, int num2, int tag)
 void _XMP_wait_3(_XMP_nodes_t *node_desc, int num1, int num2, int num3, int tag)
 void _XMP_wait_4(_XMP_nodes_t *node_desc, int num1, int num2, int num3, int num4, int tag)
 void _XMP_wait_5(_XMP_nodes_t *node_desc, int num1, int num2, int num3, int num4, int num5, int tag)
 void _XMP_wait_6(_XMP_nodes_t *node_desc, int num1, int num2, int num3, int num4, int num5, int num6, int tag)
 void _XMP_wait_7(_XMP_nodes_t *node_desc, int num1, int num2, int num3, int num4, int num5, int num6, int num7, int tag)
```

* XMP/F
```
 // None of arguments
 void _XMP_wait_noargs_f()
 
 // Arguments are only "node-ref"
 void _XMP_wait_node_1_f(_XMP_nodes_t *node_desc, int *num1)
 void _XMP_wait_node_2_f(_XMP_nodes_t *node_desc, int *num1, int *num2)
 void _XMP_wait_node_3_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *num3)
 void _XMP_wait_node_4_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *num3, int *num4)
 void _XMP_wait_node_5_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *num3, int *num4, int *num5)
 void _XMP_wait_node_6_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *num3, int *num4, int *num5, int *num6)
 void _XMP_wait_node_7_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *num3, int *num4, int *num5, int *num6, int *num7)
 
 // Arguments are "node-ref" and "tag"
 void _XMP_wait_1_f(_XMP_nodes_t *node_desc, int *num1, int *tag)
 void _XMP_wait_2_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *tag)
 void _XMP_wait_3_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *num3, int *tag)
 void _XMP_wait_4_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *num3, int *num4, int *tag)
 void _XMP_wait_5_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *num3, int *num4, int *num5, int *tag)
 void _XMP_wait_6_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *num3, int *num4, int *num5, int *num6, int *tag)
 void _XMP_wait_7_f(_XMP_nodes_t *node_desc, int *num1, int *num2, int *num3, int *num4, int *num5, int *num6, int *num7, int *tag)
```

### Arguments
* node_desc : Descriptor of "node_ref"
* num[1-7] : number of "node_ref"
* tag
 e.g.) #pragma xmp wait (p(1,2,3), tag) -> _XMP_wait_3(_XMP_DESC_p, 1, 2, 3, tag)
