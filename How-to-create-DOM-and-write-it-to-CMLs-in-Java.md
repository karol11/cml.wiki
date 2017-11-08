## Create and Write DOM

Our project should contain 
```Java
CmlDomWriter.java
CmlStaxWriter.java
Dom.java
DomQuery.java // to make all smooth an sound
```

1. Create DOM and fill it with data:
```Java
Dom d = new Dom();
d.root = "oranges";
```
2. Write it to file:
```Java
FileWriter f = new FileWriter("out.cml");
CmlDomWriter.write(d, f);
f.close();
```

## More complex example:
Let's create CML containing the array of different types.
Only `d.root` initialization changed:
```Java
d.root = Arrays.asList(
   "apples", true, 3.14, 42,
   new byte[]{(byte)0xff, 0, (byte)0xaa, 0x30, 0x0f},
   null);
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
Also, just `d.root` initialization changed:
```Java
d.root = new Dom.Struct(d.getOrCreateStruct("Point", "x", "y"))
   .set("x", 42)
   .set("y", 21);
```
Where:
- `getOrCreateStruct` creates a new structure type having the given name and field list. If DOM already have such structure, returns pointer to existing one. List of fields extends existing structure field set (if any).
- `Dom.Struct` holds CML DOM structure instance.
- `set` - sets value of given field.

This will produce this CML (field order is unspecified):
```
Point
x 42
y 21
```

## Tree-like structure with nested objects

Let's encode polygon having three points:
```Java
d.root = new Dom.Struct(d.getOrCreateStruct("Polygon", "points"))
   .set("points", Arrays.asList(
      new Dom.Struct(point).set("x", 0).set("y", 0),
      new Dom.Struct(point).set("x", 10).set("y", 20),
      new Dom.Struct(point).set("x", -10).set("y", 0)));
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
And make this field point to one of points of this polygon.\
```Java
Dom d = new Dom();
Dom.StructType point = d.getOrCreateStruct("Point", "x", "y");
Dom.Struct p1, poly;
d.root = poly = new Dom.Struct(d.getOrCreateStruct("Polygon", "points", "focused"))
   .set("points", Arrays.asList(
      new Dom.Struct(point).set("x", 0).set("y", 0),
      p1 = new Dom.Struct(point).set("x", 10).set("y", 20),
      new Dom.Struct(point).set("x", -10).set("y", 0)));
poly.set("focused", p1);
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
```Java
// after all code of the previous example
d.setName("p1", p1);
```

Resulting CML:
```
Polygon
focused Point.p1
	x 10
	y 20
points :3
	Point
	x 0
	y 0

	=p1
	Point
	x -10
	y 0
```
[Next page: Load-Modify-Write examples](How-to-Load-Modify-Write-CML-using-DOM-in-Java)
