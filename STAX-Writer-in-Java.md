```Java
package com.gmail.andrewkoder82;

import java.io.FileWriter;
import java.io.IOException;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

class Point {
	int x, y;
	Point(int x, int y) {
		this.x = x;
		this.y = y;
	}
}
class Polygon {
	final List<Point> points = new ArrayList<>();
	Polygon(Point...points) {
		Collections.addAll(this.points, points);
	}
}

public class Test {
	static public void main(String[] args) throws IOException {
		Polygon p = new Polygon(
			new Point(10, 0),
			new Point(0, 20),
			new Point(-10, 0));
		try(FileWriter f = new FileWriter("out.cml")) {
			CmlStaxWriter w = new CmlStaxWriter(f);
			w.startObject(null, "Polygon", null);
			w.startArray("points", p.points.size());
			for (Point i: p.points) {
				w.startObject(null, "Point", null);
				w.writeInt("x", i.x);
				w.writeInt("y", i.y);
				w.endObject();
			}
			w.endArray();
			w.endObject();
			f.flush();
		}
	}
}
```
This outputs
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