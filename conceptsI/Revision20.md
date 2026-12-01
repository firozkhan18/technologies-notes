Here are some commonly asked Java Assessment and Interview Questions, covering basic to advanced Java concepts, coding problems, and practical scenarios.

## 1. Core Java Interview Questions

1. What are the main features of Java?
2. What is the difference between JDK, JRE, and JVM?
3. Explain the four pillars of OOP.
4. What is the difference between an abstract class and an interface?
5. What is the difference between method overloading and method overriding?
6. What is the difference between `==` and `.equals()`?
7. Why is String immutable in Java?
8. What is the difference between String, StringBuilder, and StringBuffer?
9. What are constructors in Java?
10. What is the difference between `final`, `finally`, and `finalize()`?

## 2. Collections Framework

1. Difference between ArrayList and LinkedList?
2. Difference between HashMap and Hashtable?
3. How does HashMap work internally?
4. Difference between HashSet and TreeSet?
5. What is the difference between List, Set, and Map?
6. Can HashMap contain null keys and values?
7. What is ConcurrentHashMap?
8. Difference between Comparable and Comparator?

## 3. Multithreading

1. What is multithreading?
2. Difference between Thread and Runnable?
3. What is synchronization?
4. What is deadlock?
5. Difference between `wait()` and `sleep()`?
6. What is the volatile keyword?
7. What is ExecutorService?
8. What is the difference between Callable and Runnable?

## 4. Java 8 Features

1. What are lambda expressions?
2. What is a functional interface?
3. What is the Stream API?
4. Difference between `map()` and `flatMap()`?
5. Difference between `filter()` and `map()`?
6. What is Optional in Java?
7. What are default and static methods in interfaces?
8. What is the difference between `findFirst()` and `findAny()`?

## 5. Java Coding Assessment Questions

These are particularly important for online coding assessments.

| No. | Coding question | Difficulty |
| --- | --- | --- |
| 1 | Reverse a string | Easy |
| 2 | Check whether a string is palindrome | Easy |
| 3 | Find duplicate elements in an array | Easy |
| 4 | Find the second-largest number | Easy |
| 5 | Check whether a number is prime | Easy |
| 6 | Print Fibonacci series | Easy |
| 7 | Find character frequency in a string | Medium |
| 8 | Find the first non-repeating character | Medium |
| 9 | Sort a HashMap by values | Medium |
| 10 | Find missing number in an array | Medium |
| 11 | Find common elements between two arrays | Medium |
| 12 | Remove duplicates using Java 8 Streams | Medium |
| 13 | Find the highest salary using Streams | Medium |
| 14 | Group employees by department | Medium |
| 15 | Find the third-highest salary | Medium |

## 6. Practical Java Coding Questions

Question 1: Reverse a String

java

```java
public class Main {
    public static void main(String[] args) {
        String str = "Java";
        String rev = "";

        for (int i = str.length() - 1; i >= 0; i--) {
            rev += str.charAt(i);
        }

        System.out.println(rev);
    }
}
```

Output:

text

```text
avaJ
```

Question 2: Find the second-largest number

java

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        int[] arr = {10, 20, 40, 30, 40};

        int first = Integer.MIN_VALUE;
        int second = Integer.MIN_VALUE;

        for (int n : arr) {
            if (n > first) {
                second = first;
                first = n;
            } else if (n > second && n != first) {
                second = n;
            }
        }

        System.out.println(second);
    }
}
```

Output:

text

```text
30
```

## 7. Scenario-Based Interview Questions

1. How would you handle a NullPointerException?
2. How would you make a Java class immutable?
3. How would you handle millions of records efficiently?
4. How would you improve application performance?
5. How would you prevent duplicate objects in a collection?
6. How would you handle exceptions in a REST API?
7. How would you troubleshoot memory leaks?
8. How would you design a thread-safe Singleton class?

## Let's customize your Java assessment preparation

1\. Your Java level

Beginner

Intermediate Intermediate

Advanced

2\. Experience level

Fresher

0–2 years

2–4 years 2–4 years

4–6 years

6+ years

3\. Assessment type

MCQ questions

Coding questions

Coding + MCQ Coding + MCQ

Real-time interview questions

4\. Answer format

With answers and explanations Answers with explanations

Questions only (mock test)

Questions, answers and Java code

 Start Java Assessment
