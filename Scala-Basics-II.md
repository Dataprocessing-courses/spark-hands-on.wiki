# Functions

To define a simple function:
```
def myFunc() = "hello"
```

In scala 2.12, parenthesis are optional and used to emphasis the function have side effect:
```
var counter = 0
def showCounter() = {
   println(s"counter = $counter")
}
showCounter
counter = counter + 1
showCounter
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