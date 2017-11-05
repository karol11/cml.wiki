## Create and Write DOM

Our project should contain 
```C++
cml_dom_writer.c
cml_stax_writer.c
dom.c
utf8.c
```

We'll need two headers
```C++
#include "src/dom.h"
#include "src/cml_dom_writer.h"
```

1. Create DOM and fill it with data:
```C++
d_dom *dom = d_alloc_dom();
d_set_str(d_root(dom), dom, "apples");
```
2. Write it to file:
```C++
FILE *f = fopen("t.cml", "w");
cml_write(d, putc_proc, f);
fclose(f);
d_dispose_dom(dom);
```
3. Since `clib::fputc` doesn't match streaming function we needed, let's create a new one:
```C++
int putc_proc(void* file, char c) {
   return fputc(c, (FILE*)file);
}
```

## More complex example:
Let's create CML containing the array of different types:
```C++
d_dom *d = d_alloc_dom();
d_var *arr = d_set_array(d_root(d), d, 6); // make root array node
d_set_str   (d_at(arr, 0), d, "apples"); // access to i-th array item and set it to string
d_set_bool  (d_at(arr, 1), 1); // root[1] = true
d_set_double(d_at(arr, 2), 3.14); // double
d_set_int   (d_at(arr, 3), 42); // int
unsigned char blob[5] = {0xff, 0, 0xaa, 0x30, 0x0f};
d_set_binary(d_at(arr, 4), d, (char*) blob, sizeof(blob)); // sets root[4] = binary data
d_set_ref   (d_at(arr, 5), 0); // null pointer
```
This will produce this CML:
```
:6
	"apples"
	+
	3.14
	42
	#5
		/wCqMA8=
	=_
```

## Create CML Having Structures
1. Create DOM and fill it with names of containing data structures and its fields:
```C++
d_dom *d = d_alloc_dom();
d_type *point_t = d_add_type(d, "Point");
d_field *px = d_add_field(point_t, "x");
d_field *py = d_add_field(point_t, "y");
```
Where:
- `add_type` creates a new structure type havind the given name. If DOM already have such structure, returns pointer to existing one. Rule of thumb is:
   - on reading dom, use `lookup_type` / `lookup_field`,
   - on modifying - use `add_type` / `add_field`.
- `add_field` adds field (if no one) to given type and returns field_t pointer to it.

Now it's time to create the structure instances and fill it with data:
```C++
d_var *p = d_set_struct(d_root(d), point_t);
d_set_int(d_get_field(p, px), 42);
d_set_int(d_get_field(p, py), 21);
```

This will produce this CML:
```
Point
y 21
x 42
```
## TBD
- Define cross-references.
- Nested structures example.
- Null and Undefined.
- Named.
- Read - modify write example.
- Change topology and move node.
- Traverse, mark with tags.
- Garbage Collector.
