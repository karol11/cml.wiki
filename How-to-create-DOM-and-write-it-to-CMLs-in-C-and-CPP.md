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
d_set_str   (d_at(arr, 0), d, "apples"); // access to 0-th array item and set it to string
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
1. Create DOM and fill it with information about structure types and their fields:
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

## Tree-like structure with nested objects

Let's encode polygon having three points:
```C++
d_dom *d = d_alloc_dom();
// Define a Polygon type
d_type *polygon_t = d_add_type(d, "Polygon");
d_field *p_points = d_add_field(polygon_t, "points");

// Create the polygon instance and the array of points
d_var *pl = d_set_struct(d_root(d), polygon_t);
d_var *points = d_set_array(d_get_field(pl, p_points), d, 3);

// Define a point type. (point_t, px and py will be global variables.)
point_t = d_add_type(d, "Point");
px = d_add_field(point_t, "x");
py = d_add_field(point_t, "y");

// Fill array with three points
mk_point(d_at(points, 0), 0, 0);
mk_point(d_at(points, 1), 10, 20);
mk_point(d_at(points, 2), -10, 0);

// Somethere in global scope
d_type *point_t;
d_field *px, *py;

void mk_point(d_var *dst, int x, int y) {
	d_var *p = d_set_struct(dst, point_t);
	d_set_int(d_get_field(p, px), x);
	d_set_int(d_get_field(p, py), y);
}
```

This code will create CML:
```
Polygon
points :3
	Point
	y 0
	x 0

	Point
	y 20
	x 10

	Point
	y 0
	x -10
```

## Cross-references

Let's add `focused` field to our polygon in our previous example.\
And make this field point to one of points of this polygon.
```C++
// after all code creating the polygon from previous example:
d_field *p_focused = d_add_field(polygon_t, "focused"); // add a new field to existing type
d_set_ref(
	d_get_field(pl, p_focused),
	d_get_ref(d_at(points, 1)));
```
This produces CML like this:
```
Polygon
focused Point._localName1
	y 20
	x 10
points :3
	Point
	y 0
	x 0

	=_localName1
	Point
	y 0
	x -10
```
It has to be said explicitly, that after this CML will be loaded in DOM again, both pointers `root.focused` and `root.points[1]` will share the same `Point` instance.

## Named objects

Let's give a user-defined name to some points in above example:
```C++
// after all code of the previous example
d_set_name(d_at(points, 1), "P1");
d_set_name(d_at(points, 2), "P2");
```

The result CML will look like this:
```
Polygon
focused Point.P1
	y 20
	x 10
points :3
	Point
	y 0
	x 0

	=P1
	Point.P2
	y 0
	x -10
```

[Next page: Load-Modify-Write examples](How-to-Load-Modify-Write-CML-using-DOM-in-C-and-CPP)
