Our test application has these classes
```Java
class Phone {
	String number;
	int type;
}

class Person {
	String name;
	String email;
	int id;
	List<Phone> phones = new ArrayList<>();
}

class AddressBook {
	List<Person> people = new ArrayList<>();
}
```
Our CML is like this:
```
AddressBook
people :
	Person
	name "John Doe"
	phones :
		Phone
		number "555-4321"
		type 1
	id 1234
	email "jdoe@example.com"
```
## Reading data structures:
```Java
AddressBook b = (AddressBook) new CmlReflectReader(new FileReader("file.cml")).read(AddressBook.class);
```
Where
- CmlReflectReader - class intended for reading CML files (using STAX reader) into native Java data structures.
- read(Class desiredClass) - reads data. It can perform simple convenient conversions, such as string->int, float->double.
- factory - a CmlReflectReader strategy method to be overridden by caller to control over object creation, such as^
    - specific type-name conversion of CML-type-names -> Java type names
    - package name resolving,
    - limiting of set of classes allowed in CML files,
    - creating surrogates,
    - creating instances using specific constructors or static factories or binding to singletons.
- getComponentType - another strategy method, that can allow caller to customize the types of collection elements if the real types are erased.
- arrayFactory - the last strategy method that allows to customize the collection classes.

## Writing data structures
```Java
new CmlReflectWriter(new FileWriter("out.cml")).write(b);
```
CmlReflectWriter also has two strategy methods:
- getTypeName - allows to map Java class names to CML struct names (by default it just stores Class.getSimpleName result)
- getObjName - allows to give objects global names.

## The Complete Example
Replace all dashes in phone numbers with spaces:
```Java
import java.io.FileNotFoundException;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

import com.gmail.andrewkoder82.CmlReflectReader;
import com.gmail.andrewkoder82.CmlReflectWriter;

class Phone {
	String number;
	int type;
}
class Person {
	String name;
	String email;
	int id;
	List<Phone> phones = new ArrayList<>();
}
class AddressBook {
	List<Person> people = new ArrayList<>();
}

public class Conv {
	public static void main(String[] args) throws FileNotFoundException, IOException, IllegalArgumentException, IllegalAccessException {
		AddressBook b = (AddressBook) new CmlReflectReader(new FileReader("pb.cml")).read(AddressBook.class);
		for (Person p: b.people)
			for (Phone i: p.phones)
				i.number = i.number.replace('-', ' ');
		new CmlReflectWriter(new FileWriter("pb-out.cml")).write(b);
	}
}
```