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
```Java
static public void main(String[] args) throws IOException {
	try(FileReader fi = new FileReader("t.cml")) {
		Dom d = CmlDomReader.read(fi);
		for (DomQuery i: query(d.root).checkType("Polygon").field("points"))
			i.checkType("Point").set("x", i.field("x").asInt(0) + 10);
		try(FileWriter fo = new FileWriter("out.cml")) {
			CmlDomWriter.write(d, fo);			
		}			
	}
}
```

## Traverse CML Graph With Data Modification

This CML [06-page-styles.cml](https://github.com/karol11/cml/blob/master/cml_samples/06-page-styles.cml)
defines a document having styled texts.
Let's scale all text weight parameter by 2.

The parameter of interest is scattered across all document thus we can't just iterate some array as in previous example. Instead we need to traverse all document graph and check each node for being TextStyle and having integer weight field.
Let's do it:
```Java
public class Test {
	static public void main(String[] args) throws IOException {
		try(FileReader fi = new FileReader("06-page-styles.cml")) {
			Dom d = CmlDomReader.read(fi);
			new Test().traverse(query(d.root));
			try(FileWriter fo = new FileWriter("out.cml")) {
				CmlDomWriter.write(d, fo);			
			}			
		}
	}

	Set<DomQuery> visited = new HashSet<>();

	private void traverse(DomQuery v) {
		DomQuery weight = v.checkType("TextStyle").field("weight");
		if (weight.isInt())
			v.set("weight", weight.asInt(0) * 2);
		if (!visited.add(v))
			return;
		for (DomQuery i: v)
			traverse(i);
		for (DomQuery.Field f: v.fields())
			traverse(f.getValue());
	}
}
```
