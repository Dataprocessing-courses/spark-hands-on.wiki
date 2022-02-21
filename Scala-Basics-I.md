# Expressions

When you type an expression, the shell computes and displays the results:
```
1
1 + 1
3 * 2
3 * (2 + 1)
```

# Values, variables

To define a value whose value cannot be changed:
```
val a = 1
a = 2 // will not work as value cannot be changed
```

To define a variable whose value can be changed:
```
var b = 1
b = 2
```

# Types

Types can be either Primitive Types or Reference Types.

## Primitive Types

https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html

```
val byte: Byte = 8 // Byte
val short: Short = 32000 // Short
val int = 1000000 // Int
val long = 10000000000L // Long
val float = 1f // Float
val double = 2d // Double
val t = true // Boolean
```

## String

String interpolation

[String interpolation](https://docs.scala-lang.org/overviews/core/string-interpolation.html) is very useful:
```
val name = "John"
val hello1 = "hello " + name
val hello2 = s"hello ${name}"  // this is called string interpolation 
```

## Tuples

```
val tuple2: (Int, String) = (1, "a")
val i: Int = tuple2._1
val s: String = tuple2._2
```
## More about Types

Scala is a typed languages, to see the various types, you can consult the documentation https://docs.scala-lang.org/tour/unified-types.html

The colon ":" enables defining a variable with the associated type: 
```
val aInt: Int = 1 
val anotherInt: Int = "q" // will fail, a string cannot be associated to an Int
```

Type can be primitive types (Anyval) or reference types (AnyRefs). Type String is a reference type. 

As described in the type hierarchy diagram:
* *Null* type contains the Null values of all the reference types. 
* *Nothing* type which is the subtype of all the other types. 

![All scala types](https://docs.scala-lang.org/resources/images/tour/unified-types-diagram.svg)
source: [https://docs.scala-lang.org/resources/images/tour/unified-types-diagram.svg](https://docs.scala-lang.org/resources/images/tour/unified-types-diagram.svg)
