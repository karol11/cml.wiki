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
		type conf = d >> "TestConfig";                      // Extract existing type
		var list = d[conf >> "cmlList"];                    // Extract type field, and take field value from root node
		for (int i = 0; i < list.size(); i++)               // Iterate
			printf("[%d] = %s\n", i, list[i](""));          // Access item by index and take string
		printf("timeout = %d\n", d[conf >> "timeout"](1800)); // Access int field
	}
	return 0;
}
```
