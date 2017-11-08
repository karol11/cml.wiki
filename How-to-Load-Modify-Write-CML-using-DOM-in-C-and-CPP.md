# Read - Modify Data - Write

Let's read this cml and add +10 to each `Point.x` in its `Polygon.points`
```
Polygon
points :3
  Point
  x 0
  y 0

  Point.P1
  x 10
  y 20

  Point
  x -10
  y 0
focused =P1
```

This is the complete program code:
```C++
#include <stdio.h>
#include "src/dom.h"
#include "src/cml_dom_writer.h"
#include "src/cml_dom_reader.h"

// proc needed to write characters to stdio file
int putc_proc(void* f, char c) {
	return fputc(c, (FILE*)f);
}
d_dom *read(const char *filename) {
	if (FILE *f = fopen(filename, "r")) {
		d_dom *d = cml_read((int(*)(void*))getc, f, 0, 0);
		fclose(f);
		return d;
	}
	return 0;
}
void write(d_dom *d, const char *filename) {
	if (FILE *f = fopen(filename, "w")) {
		cml_write(d, putc_proc, f);
		fclose(f);
	}
}

int main() {
	d_dom *d = read("06-page-styles.cml");

	// get handle to the Point.x field
	d_field *px = d_lookup_field(d_lookup_type(d, "Point"), "x");

	// check if root is a Polygon and get its 'points' field
	d_var *points = d_peek_field(d_root(d), d_lookup_field(d_lookup_type(d, "Polygon"), "points"));

	// iterate points
	int i = -1, n = d_get_count(points);
	while (++i < n)
	{
		// get i-th element and if it is Point, increase its x field
		d_var *x = d_peek_field(d_at(points, i), px);
		d_set_int(x, d_as_int(x, 0) + 10);
	}

	write(d, "out.cml");

	// and don't forget to clean up
	d_dispose_dom(d);
	return 0;
}
```

## Traverse CML Graph With Data Modification

This CML [06-page-styles.cml](https://github.com/karol11/cml/blob/master/cml_samples/06-page-styles.cml)
defines a document having styled texts.
Let's scale all text weight parameter by 2.

The parameter of interest is scattered across all document thus we can't just iterate some array as in previous example. Instead we need to traverse all document graph and check each node for being TextStyle and having integer weight field.
Let's do it:
```C++
d_field *weight;

int main() {
	d_dom *d = read("06-page-styles.cml");
	weight = d_lookup_field(d_lookup_type(d, "TextStyle"), "weight");
	traverse(d_root(d));
	d_untag(d_root(d));
	write(d, "out.cml");
	d_dispose_dom(d);
	return 0;
}

void traverse(d_var *v) {
	// Check node for having TextStyle.weight field
	d_var *w = d_peek_field(v, weight);
	if (d_kind(w) == CMLD_INT)
		d_set_int(w, d_as_int(w, 0) * 2);

	// If node is an array, traverse its elements
	for (int i = d_get_count(v); --i >= 0;)
		traverse(d_at(v, i));

	// Protection against reference loops
	if (d_get_tag(v) == 1) return;
	d_set_tag(v, 1);

	// If it is a structure, traverse its fields
	for (d_field *f = d_enumerate_fields(d_get_type(v)); f; f = d_next_field(f))
		traverse(d_peek_field(v, f));
}
```
Where:
- `read`, `write` - functions from previous example.
- `traverse` - our user defined function that processes each DOM node.
- `d_untag`, `d_get_tag`, `d_set_tag` - tagging functions used to prevent infinite looping.

Each DOM structure has single size_t tag attribute, that can be accessed with `d_get_tag` and `d_set_tag` calls.
Initially all tags == 0.
While traversing graph any algorithms can use this field as marker. In the current example we mark all visited nodes with 1 to prevent double node visiting.

After traverse completed, all struct tags becomes in undefined state. The `d_untag` call traverses the graph and tags with 0 all nodes having non-null tag attribute.

In this example we don't check `d_kind(v)` for `CMLD_ARRAY` or `CMLD_STRUCT` because `d_get_count` and `d_enumerate_fields` already do this checks for us.

## Structure Modification
TBD d_move, d_insert, d_delete, d_make_struct, d_gc, d_gc_mark