## CML - a text-based object encoding data format

```
FileFormat.CML
features:
  "Stores structures and fields, not just key-value maps."
  "Stores arbitrary cross-references, not only tree-like structures."
  "Simple, compact, clear, unambiguous syntax."
  "Can store binary data."
  "Ideally suitable both for human reader and computer parsing."
  "Already supported in C/C++, Java, JavaScript."
; this text is a CML file
```

- [CML Samples](https://github.com/karol11/cml/tree/master/cml_samples)
- [CML Syntax](https://github.com/karol11/cml/blob/master/docs/01-CML%20syntax.md)
- C/C++:
  - [Introduction and How to use CML as config file (Read using DOM)](https://github.com/karol11/cml/blob/master/c/README.md)
  - [How to create DOM and write it to CML](https://github.com/karol11/cml/wiki/How-to-create-DOM-and-write-it-to-CMLs-in-C-and-CPP)
  - [How to Load-Modify-Write CML using DOM](https://github.com/karol11/cml/wiki/How-to-Load-Modify-Write-CML-using-DOM-in-C-and-CPP)
  - [How to write application data directly to CML in STAX mode bypassing DOM creation](https://github.com/karol11/cml/wiki/STAX-Writer-in-C-and-CPP).
- C++
  - You can use all C interfaces
  - [Or a more handy C++ API](https://github.com/karol11/cml/wiki/Using-CML-DOM-in-CPP)
- Java
  - [Introduction and How to use CML as config file (Read using DOM)](https://github.com/karol11/cml/blob/master/java/README.md).
  - [How to create DOM and write it to CML](https://github.com/karol11/cml/wiki/How-to-create-DOM-and-write-it-to-CMLs-in-Java).
  - [How to Load-Modify-Write CML using DOM in Java](https://github.com/karol11/cml/wiki/How-to-Load-Modify-Write-CML-using-DOM-in-Java).
  - [How to serialize/deserialize application data using reflection](https://github.com/karol11/cml/wiki/How-to-Read-Write-Java-Objects-to-CML-File-Using-Reflection)
  - [How to read/write application data to CML manually in STAX mode](https://github.com/karol11/cml/wiki/STAX-Writer-in-Java).
- JavaScript
  - [parse / stringify](https://github.com/karol11/cml/blob/master/javascript/README.md)