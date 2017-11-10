In this example we will write to CML some application data structures.
```C++
#include <stdio.h>
#include <vector>
using std::vector;
#include "../../src/cml_stax_writer.h"

struct Point {
	int x, y;
	Point(int x, int y) : x(x), y(y) {}
};
struct Polygon {
	vector<Point> points;
};

int putc_proc(void* file, char c) {
	return fputc(c, (FILE*)file);
}

int main() {
	Polygon p;
	p.points.push_back(Point(10, 0));
	p.points.push_back(Point(0, 20));
	p.points.push_back(Point(-10, 0));

	if (FILE *f = fopen("1.cml", "w")) {
		cml_stax_writer *w = cmlw_create(putc_proc, f);
		int poly_context = cmlw_struct(w, 0, "Polygon", 0);
		int points_context = cmlw_array(w, "points", p.points.size());
		for (vector<Point>::iterator i = p.points.begin(); i != p.points.end(); ++i) {
			int point_context = cmlw_struct(w, 0, "Point", 0);
			cmlw_int(w, "x", i->x);
			cmlw_int(w, "y", i->y);
			cmlw_end_struct(w, point_context);		
		}
		cmlw_end_array(w, points_context);
		int result = cmlw_end_struct(w, poly_context);
		printf(result < 0 ? "error %d" : "ok", result);
		cmlw_dispose(w);
		fclose(f);
	}
}
```
Where:
- `cmlw_create` and `cmlw_dispose` - creates and disposes writer.
- `cmlw_struct` and `cmlw_end_struct` - marks the begin and end of the structure definition.
   - Caller should preserve the result of `cmlw_struct` and pass it to `cmlw_end_struct`.
   - `cmlw_struct` receives type name and instance id, (id can be null for unnamed structures).
- `cmlw_array` and `cmlw_end_array` - marks the begin and end of array definition.
   - Caller should preserve the result of `cmlw_array` and pass it to `cmlw_end_array`.
   - `cmlw_array` receives array size. It is optional, pass -1 it you don't know.
- `cmlw_int`, `cmlw_str`, `cmlw_bool`, `cmlw_bin` - write primitive type value
- `cmlw_ref` - writes '=' reference

All writing functions receive `field_name` parameter.
- It should be NULL for root node and array item.
- It should define field name for structure field.

All functions return a result code:
- `result < 0` - error - one of the `cmlw_error_codes` enum.
- `result >= 0` - ok (`cmlw_struct` and `cmlw_struct` returns context for `cmlw_end_*` functions).

As the writer hits any error condition, it stops writing.
Thus it is sufficient to check the result code of the last call.
Also the incomplete stream can show the error position.

This code produces CML of this form:
```
Polygon
points :3
	Point
	x 10
	y 0

	Point
	x 0
	y 20

	Point
	x -10
	y 0
```