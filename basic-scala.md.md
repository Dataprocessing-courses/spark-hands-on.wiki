# Expression

When you type an expression, the shell computes and displays the results:
```
1
1 + 1
3 * 2
3 * (2 + 1)
```

# Value vs variable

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

# String

String interpolation

[String interpolation](https://docs.scala-lang.org/overviews/core/string-interpolation.html) is very useful:
```
val name = "John"
val hello1 = "hello " + name
val hello2 = s"hello ${name}"  // this is called string interpolation 
```

# Primitive Types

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

# Type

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

# Function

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

A function is a thing and can be stored inside a value:
```
val h = () => "hello"
```

When a function is defined without parenthesis, it’s a call by value, the () are optional 
Parenthesis are used to call a function, it’s different to call a function and reference a function:
```
val h = () => "hello"
h
h()
```

By default scala compiler assumes value/variable assignement stores the result of the function call:
```



The special character ’_’ can replace the (i: Int) variable:
```
def f1(i: Int) = i * 2
val f2 = _ * 2
```

Anonymous function


Scala manages automatically conversion of type: 
```
Seq(1, 2, 3).map(_ + "A") // will return Seq("1A", "2A", "3A") which is a Seq[String]
```

Scala support the [generics](https://docs.scala-lang.org/tour/generic-classes.html), like Java:
```
val seq: Seq[Int] = Seq(1, 2, 3) // the seq value contains Int values
val seq: Seq[String] = Seq("A", "B", "C") // the seq value contains String values
``` 

It’s very useful to use map function with a meaningful method:
```
def addA(i: Int) = i + "A" // String return type is inferred automatically
Seq(1, 2, 3).map(addA) // returns a Seq[String]
```

Note that the method + have the same name for Int and String, but do not do the same thing:
```
1 + 1 // + is the addition of Ints
"A" + "B" // + is the concatenation of Strings
```


# Regular expression

[Regular Expressions](https://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html) are a powerful tool for the Data Engineer :
```
val T = "t".r  // creates a regular expression to find all the "t" in the target string
T.findAllIn("test") // will find all "t" in the string
T.findAllIn("t12abc").toList // convert the Seq into a List
```

More complex regular expressions can be used:
```
"t|T\\d{2,4}".r.findAllIn("T1234abc").toList
```

Using a capture group with "()" and greedy quantifiers "{}" is very useful:
```
val REGEX = "(t|T)\\d{2,4}".r
"t1234abc" match {
  case REGEX(variable) => println(variable)
  case _ => println("notfound")
}
```

Don’t forget to explore others regular expressions constructs:
```
"\\d".r // to find digits
"\\D".r // to find non digits
"[a-z]".r // to find characters between ’a’ and ’z’
"a+b*".r // to find at least one ’a’ and zero or more ’b’
```

Multiple capture groups in the regular expression enables extraction of multiple values:
```
val Number = "(\\d+)\\D+(\\d+)".r
Number.unapplySeq("1 1")
```

# Pattern matching

Pattern matching can be simple construct:
```
1 match {
  case 1 => println("good")
  case 2 => println("bad")
}
```

Extractor 

It can also be used directly with Regular Expressions:
```
"t" match {
  case T(variable) => println(variable)
  case _ => println("not found")
}
```

Pattern matching is using internally the unapplySeq function:
```
T.unapplySeq("t")
```

Assignement to val or var:
```
val seq = Seq("a", "b")
val Seq(a, b) = seq
```


# Tuple

A tuples contains multiple values: 
```
val tuple = (1, 2, 3)
```

The tuples can contains multiple types:
```
val tuple = (1, "A", 2.3)
```

To extract the values from the tuple:
```
val tuple = (1,1)
tuple._1
tuple._2
val tuple2 = (1,2,3,4)
tuple2._4
```


# Case class

To create a [case class](https://docs.scala-lang.org/tour/case-classes.html):
```
case class Person(firstname: String)
val mike = Person("Mike")
println(mike.firstname)

case class Person(firstname: String, age: Int)
val mike = Person("Mike", 27)
```

Case classes are used in conjonctions with methods and collections:
```
def personToFirstName(p: Person) = p.firstname
val persons = Seq(mike)
persons.map(personToFirstName)
```

# Collections

A usefull Scala collection is sequence of values: 
```
val seq = Seq("A", "B", "C")
```

A sequence can be transformed using the **map** function
```
Seq(1, 2, 3).map((i: Int) => i *2) // will return Seq(2, 4, 6)
```

map

Collections also have filter:
```
Seq(1, 2).filter( _ == 1) // keep all elements with value 1
Seq(1, 2).filter( _ % 2 == 0) // keep all odd values
Seq(1, 2).filter( _ % 2 == 1) // keep all even values
Seq(1, 2).filter( _ >  1) // keep all values strictly greater than 1
```

Anonymous function can also be used:
```
Seq(1, 2).filter( (x : Int) => x >  1)
Seq(1, 2).filter( (x : Int) => !(x >  1))
```

flatMap

# Option[A]

# For loop

# Data Conversion

To parse a number between non numbers: 
```
val Number = "\\D*(\\d+)\\D*".r
def convert(s : String) : Int = s match { case Number(v) => v.toInt ; case _ => -1 }

val myvalues = Seq("1", "2", "A1", "1A", "A1B", "AAAA12222AAAA")
myvalues.map(convert)
```

Note that using value '-1' to mean 'not a valid value' can done using either Null or Option patterns. The '+' is important in the regular expression, it prevents the error case when an empty string is parsed and toInt function is called with empty string which causes an error.

Tuples can be used in conjonction with regular expressions to extract multiple values:
```
def convert(s : String) : (Int,Int) = s match { 
  case Number(a, b) => (a.toInt, b.toInt)
  case _ => (-1, -1)
}
convert("1 1")
```

# Exercice

* given we have a seq of persons
* define a function, which takes a sequence of person, returns a sequence of persons whose age is greater than 18.
```
case class Person(firstname: String, age: Int)
def isAdult(age: Int) = age > 18
def keepAdults(seq: Seq[Person]) : Seq[Person] = seq.filter(isAdult)

val person1 = Person("Mike", 27)
val person2 = Person("Shutima", 28)
val person3 = Person(firstname="Segun", age = 16)
val persons : Seq[Person] = Seq(person1, person2, person3)
keepAdults(persons)
```

Example of data:
```
case class Customer(customerId : String, customerUniqueId : String, customerZipCodePrefix : String, customerCity : String, customerState : String)

val customers = Seq(Customer("06b8999e2fba1a1fbc88172c00ba8bc7","861eff4711a542e4b93843c6dd7febb0","14409","franca","SP"), Customer("18955e83d337fd6b2def6b18a428ac77","290c77bc529b7ac935b93aa66c333dc3","09790","sao bernardo do campo","SP"))

def extractCustomers(seq: Seq[Customer]): Seq[Customer] = seq.filter((p) => p.customerZipCode.startsWith("14"))
```

Example with assignation of values:
```
val a = 1
val a, b = 1
case class Person(firstName: String, age: Int)

val mike= Person("Mike", 27)
val Person(a, b)  = mike

val (a, b)  = Seq(1, 2)
val Seq(a, b)  = Seq(1, 2)
val List(a, b)  = List(1, 2)
val a :: b   = List(1, 2)
```

Note that colon  "::" extraction operator can extract head and tail of the List



