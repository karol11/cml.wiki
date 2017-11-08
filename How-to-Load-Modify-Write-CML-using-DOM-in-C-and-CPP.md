# Read - modify data - write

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

int main() {
	// read CML
	FILE *f = fopen("t.cml", "r");
	d_dom *d = cml_read((int(*)(void*))getc, f, 0, 0);
	fclose(f);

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

	// write modified DOM to a new CML file
	f = fopen("out.cml", "w");
	cml_write(d, putc_proc, f);
	fclose(f);

	// and don't forget to clean up
	d_dispose_dom(d);
	return 0;
}
```
