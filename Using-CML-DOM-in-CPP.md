```C++
#include <fstream>
#include "../../src/cml_cpp.h"
using namespace cml;

int main () {
	{ // sample of how to create and write CML using DOM on C++
		dom d;
		type point = d("Point");         // Create type Point
		field px = point("x");           // Create field Point.x
		field py = point("y");
		struc p1 = point(px, 10)(py, 0); // Create Point instance having fields
		d = d("Polygon")                 // Create Polygon type and its instance
			("focused", p1)              // Create field and set its content
			("points", arr(d)            // Set array field
				+ point(px, 10)(py, 20)  // Append array content
				+ p1);
		d.write(std::ofstream("t.cml", std::ios::out|std::ios::binary)); // Write to cml
	}
	{ // sample of how to read and access CML using DOM on C++
		dom d(std::ifstream("config.cml", std::ios::in|std::ios::binary)); // Read dom
		type conf = d >> "TestConfig";      // Extract existing type
		var list = d[conf >> "cmlList"];    // Extract field info, and take field value from root node
		for (var i: list)                   // Iterate
			printf(" %s\n", i(""));     // Take string with default value
		printf("timeout = %d\n", d[conf >> "timeout"](1800)); // Access int field
	}
	return 0;
}
```
Where:
- `dom >> "name"` - returns the named type if any.
- `dom(name)` - creates the named type 
- `type >> "name"` - returns the named field from this type.
- `type(name)` - creates the named field in type.
- `var[field]` returns the field value from dom node
- `var(default_value)` returns the primitive value - bool, int double, string. Type are defined by the type of the `default_value` parameter.
- `var` is iterable and indexable if it is an array.
- any `var` method if applied to `dom`, acts on root var.
- `var` can be dereferenced with `operator *`, it extracts `struct`
- struct is iterable by fields and have `type` and `name` getter.
- `var(field or field_name, new_val)` - adds or sets the struct value.
- `type()` or `type(field, value)` - creates the new struct instance with optional field.
- `arr(dom)` - creates the array instance, that can be populated with the series of `+` operators.
- `dom(stream)` and `dom.write(stream)` - handle encoding/decoding.