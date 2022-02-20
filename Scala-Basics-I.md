# Expression

When you type an expression, the shell computes and displays the results:
```
1
1 + 1
3 * 2
3 * (2 + 1)
```

# Values / variables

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

## String

String interpolation

[String interpolation](https://docs.scala-lang.org/overviews/core/string-interpolation.html) is very useful:
```
val name = "John"
val hello1 = "hello " + name
val hello2 = s"hello ${name}"  // this is called string interpolation 
```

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

## Types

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

## Functions

To define a simple function:
```
def myFunc() = "hello"
```

In scala 2.12, parenthesis are optional and used to emphasis the function have side effect:
```
var counter = 0
def inc() = {
   counter = counter + 1
}
println(counter)
inc()
println(counter)
``` 

Define parameters and return type: 
```
def compute(a: Int, b: Int): Int = {
   a + b
}
```

If the block, formed by the statements inside the bracket contains a single expression, then the brackets are optional:
```
def add(a: Int, b: Int) = a + b
```

An unapplied function can be converted to a function with the "_" (underscore) and stored in a value:
```
val addF1 = add(_, _)
addF1(1, 2)
val addF2 = add _
addF2(1, 2)
```

It is possible to define a lambda function directly:
```
val addF3 = (a: Int, b: Int) => a + b
addF3(1, 2)
```

When the function type is known, the special character ’_’ (underscore) can replace the parameter values:
```
val addF4: (Int, Int) => Int = _ + _
```

# Control Structures

## If / Then / Else

Note that *if* keyword is an expression, not a statement:
```
val number = 42

if (42 % 2 == 0) {
  "is odd"
} else {
  "is even"
}
```

## While

```
var count = 2

while (count > 0) {
  println(count)
  count = count -1
}
```

## For Loop

```
for( i <- 1 to 10) println(i)
```

## Try / Catch / Finally

```
try {
  val mean = 10 / 0
} catch {
  case e: java.lang.ArithmeticException => println("Divide by 0 Error")
} finally {
  println("I am always called")
}
```

Use of java.util.Try/Failure:
```
import java.util.Try
val attempt = Try(10/0)
```

## Matching

```
import java.util.{Try, Success, Failure, Random}
val attempt = Try(10/Random.nextInt(2))

attempt match {
   case Success(number) => s"result is $number"
   case Failure(ex)    => "divide failed"
}
```