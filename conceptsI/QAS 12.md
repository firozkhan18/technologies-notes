1. What is the use of default methods in interfaces in Java?

Default methods were introduced in Java 8 to allow interfaces to have methods with a body (implementation).

They are mainly used to add new functionality to existing interfaces without breaking the classes that already implement them.

Example

java

interface Vehicle {

    void start();

    default void stop() {
        System.out.println("Vehicle stopped");
    }
}

class Car implements Vehicle {

    public void start() {
        System.out.println("Car started");
    }
}

public class Main {
    public static void main(String[] args) {
        Car car = new Car();

        car.start();
        car.stop();
    }
}

Output:

text

Car started
Vehicle stopped

Why do we use default methods?

1. Backward compatibility: We can add new methods to an existing interface without forcing all implementing classes to implement them.
2. Code reusability: Common method implementations can be written once in the interface.
3. Avoid code duplication: Multiple implementing classes can reuse the same default implementation.

Interview point: A class can override a default method if it wants to provide its own implementation.

2. What is the difference between Intermediate and Terminal Operations in Java 8 Streams?

In Java 8 Streams, operations are divided into two types:

A. Intermediate Operations

Intermediate operations transform a stream into another stream.

- They are lazy (they don't execute until a terminal operation is called).
- They can be chained together.
- They return another Stream.

Examples:

- filter()
- map()
- sorted()
- distinct()
- limit()
- skip()

Example:

java

List<Integer> numbers = Arrays.asList(10, 20, 30, 40, 50);

numbers.stream()
       .filter(n -> n > 20)
       .map(n -> n * 2);

Here, filter() and map() are intermediate operations. They don't execute the stream pipeline until a terminal operation is added.

B. Terminal Operations

Terminal operations produce the final result or a side effect and end the stream pipeline.

- They trigger the execution of intermediate operations.
- They do not return another Stream.
- A stream cannot be reused after a terminal operation.

Examples:

- collect()
- forEach()
- count()
- reduce()
- min()
- max()
- findFirst()
- anyMatch()

Example:

java

List<Integer> numbers = Arrays.asList(10, 20, 30, 40, 50);

List<Integer> result = numbers.stream()
        .filter(n -> n > 20)
        .map(n -> n * 2)
        .collect(Collectors.toList());

System.out.println(result);

Output:

text

[60, 80, 100]

Here:

- filter() → Intermediate operation
- map() → Intermediate operation
- collect() → Terminal operation

Key Differences

Intermediate Operations | Terminal Operations
Return another Stream | Return a result or void
Lazy execution | Trigger execution
Can be chained | End the stream pipeline
Transform or filter data | Produce final output
Example: filter(), map() | Example: collect(), forEach()

Easy way to remember for interviews

- Intermediate = Processing the data.
- Terminal = Getting the final result.

Interview tip: If an interviewer asks why intermediate operations are called lazy, answer:

"Intermediate operations are lazy because they are not executed immediately when called. They execute only when a terminal operation is invoked on the stream."
