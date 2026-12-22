Here are important Java 8 coding questions for written tests and technical interviews, especially for 2–5 years of experience.

Java 8 coding questions with solutions

1. Find duplicate elements in a list

java

List<Integer> list = Arrays.asList(1, 2, 3, 4, 2, 5, 3, 6);

Set<Integer> duplicates = list.stream()
    .filter(i -> Collections.frequency(list, i) > 1)
    .collect(Collectors.toSet());

System.out.println(duplicates);

Output:

text

[2, 3]

2. Find the second-highest number

java

List<Integer> list = Arrays.asList(10, 20, 30, 40, 50, 50);

Integer secondHighest = list.stream()
    .distinct()
    .sorted(Comparator.reverseOrder())
    .skip(1)
    .findFirst()
    .orElse(null);

System.out.println(secondHighest);

Output:

text

40

3. Count the occurrence of each character

java

String str = "programming";

Map<Character, Long> result = str.chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ));

System.out.println(result);

4. Find the first non-repeated character

java

String str = "swiss";

Character result = str.chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        LinkedHashMap::new,
        Collectors.counting()
    ))
    .entrySet()
    .stream()
    .filter(e -> e.getValue() == 1)
    .map(Map.Entry::getKey)
    .findFirst()
    .orElse(null);

System.out.println(result);

Output:

text

w

5. Sort a list in descending order

java

List<Integer> list = Arrays.asList(5, 2, 8, 1, 9);

List<Integer> sorted = list.stream()
    .sorted(Comparator.reverseOrder())
    .collect(Collectors.toList());

System.out.println(sorted);

6. Find even and odd numbers

java

List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6);

Map<Boolean, List<Integer>> result = list.stream()
    .collect(Collectors.partitioningBy(n -> n % 2 == 0));

System.out.println(result);

7. Find the longest string

java

List<String> list = Arrays.asList(
    "Java", "SpringBoot", "Microservices", "SQL"
);

String longest = list.stream()
    .max(Comparator.comparingInt(String::length))
    .orElse(null);

System.out.println(longest);

8. Convert a list of strings to uppercase

java

List<String> list = Arrays.asList("java", "spring", "hibernate");

List<String> result = list.stream()
    .map(String::toUpperCase)
    .collect(Collectors.toList());

System.out.println(result);

9. Find numbers starting with 1

java

List<Integer> list = Arrays.asList(10, 15, 20, 11, 25, 30);

List<Integer> result = list.stream()
    .map(String::valueOf)
    .filter(s -> s.startsWith("1"))
    .map(Integer::valueOf)
    .collect(Collectors.toList());

System.out.println(result);

10. Find the sum of all numbers

java

List<Integer> list = Arrays.asList(10, 20, 30, 40);

int sum = list.stream()
    .mapToInt(Integer::intValue)
    .sum();

System.out.println(sum);

More important Java 8 written-test coding topics

- Find the third-highest number using Stream API.
- Find duplicate words in a sentence.
- Reverse each word in a string using Java 8.
- Find the frequency of each word.
- Find the maximum and minimum numbers.
- Merge two lists and remove duplicates.
- Sort employees by salary.
- Find the highest-paid employee in each department.
- Group employees by department.
- Find employees whose salary is greater than 50,000.
- Find the average salary of employees.
- Convert a list into a Map.
- Find the first repeated character.
- Find common elements between two lists.

Would you like me to provide 50 Java 8 coding questions with solutions and expected outputs, from basic to advanced level?

---

Below are 50 important Java 8 coding questions with answers and outputs for written tests and technical interviews.

1. String-based coding questions

1. Reverse a string

java

String str = "Java";

String result = new StringBuilder(str).reverse().toString();

System.out.println(result);

Output: avaJ

2. Check whether a string is palindrome

java

String str = "madam";

boolean result = str.equals(
    new StringBuilder(str).reverse().toString()
);

System.out.println(result);

Output: true

3. Count character occurrences

java

String str = "programming";

Map<Character, Long> map = str.chars()
    .mapToObj(c -> (char)c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ));

System.out.println(map);

4. Find the first non-repeated character

java

String str = "swiss";

Character result = str.chars()
    .mapToObj(c -> (char)c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        LinkedHashMap::new,
        Collectors.counting()
    ))
    .entrySet().stream()
    .filter(e -> e.getValue() == 1)
    .map(Map.Entry::getKey)
    .findFirst().orElse(null);

System.out.println(result);

Output: w

5. Find duplicate characters

java

String str = "programming";

str.chars()
    .mapToObj(c -> (char)c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ))
    .forEach((k,v) -> {
        if(v > 1)
            System.out.println(k + " : " + v);
    });

6. Count vowels

java

String str = "Hello Java";

long count = str.toLowerCase().chars()
    .filter(c -> "aeiou".indexOf(c) >= 0)
    .count();

System.out.println(count);

Output: 4

7. Reverse each word

java

String str = "Java is easy";

String result = Arrays.stream(str.split(" "))
    .map(s -> new StringBuilder(s).reverse().toString())
    .collect(Collectors.joining(" "));

System.out.println(result);

Output: avaJ si ysae

8. Find duplicate words

java

String str = "java spring java sql spring";

Map<String, Long> map = Arrays.stream(str.split(" "))
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ));

map.entrySet().stream()
    .filter(e -> e.getValue() > 1)
    .forEach(System.out::println);

9. Find the longest word

java

String str = "Java Spring Hibernate Microservices";

String result = Arrays.stream(str.split(" "))
    .max(Comparator.comparingInt(String::length))
    .orElse("");

System.out.println(result);

Output: Microservices

10. Remove duplicate characters

java

String str = "programming";

String result = str.chars()
    .distinct()
    .mapToObj(c -> String.valueOf((char)c))
    .collect(Collectors.joining());

System.out.println(result);

Output: progamin

2. Number and array coding questions

11. Find the second-highest number

java

List<Integer> list =
    Arrays.asList(10, 20, 30, 40, 50, 50);

Integer result = list.stream()
    .distinct()
    .sorted(Comparator.reverseOrder())
    .skip(1)
    .findFirst().orElse(null);

System.out.println(result);

Output: 40

12. Find the highest number

java

List<Integer> list = Arrays.asList(10, 50, 20, 80, 30);

int max = list.stream()
    .max(Integer::compareTo)
    .orElseThrow(NoSuchElementException::new);

System.out.println(max);

Output: 80

13. Find even numbers

java

List<Integer> list = Arrays.asList(1,2,3,4,5,6);

List<Integer> result = list.stream()
    .filter(n -> n % 2 == 0)
    .collect(Collectors.toList());

System.out.println(result);

Output: [2, 4, 6]

14. Find odd numbers

java

List<Integer> list = Arrays.asList(1,2,3,4,5,6);

List<Integer> result = list.stream()
    .filter(n -> n % 2 != 0)
    .collect(Collectors.toList());

System.out.println(result);

Output: [1, 3, 5]

15. Find sum of numbers

java

List<Integer> list = Arrays.asList(10,20,30,40);

int sum = list.stream()
    .mapToInt(Integer::intValue)
    .sum();

System.out.println(sum);

Output: 100

16. Find average

java

List<Integer> list = Arrays.asList(10,20,30,40);

double avg = list.stream()
    .mapToInt(Integer::intValue)
    .average().orElse(0);

System.out.println(avg);

Output: 25.0

17. Find duplicate numbers

java

List<Integer> list =
    Arrays.asList(1,2,3,2,4,5,3,6);

Set<Integer> result = list.stream()
    .filter(n -> Collections.frequency(list,n) > 1)
    .collect(Collectors.toSet());

System.out.println(result);

Output: [2, 3]

18. Remove duplicate numbers

java

List<Integer> list =
    Arrays.asList(1,2,2,3,3,4,5);

List<Integer> result = list.stream()
    .distinct()
    .collect(Collectors.toList());

System.out.println(result);

Output: [1, 2, 3, 4, 5]

19. Sort numbers ascending

java

List<Integer> list = Arrays.asList(5,2,8,1,9);

List<Integer> result = list.stream()
    .sorted()
    .collect(Collectors.toList());

System.out.println(result);

Output: [1, 2, 5, 8, 9]

20. Sort numbers descending

java

List<Integer> list = Arrays.asList(5,2,8,1,9);

List<Integer> result = list.stream()
    .sorted(Comparator.reverseOrder())
    .collect(Collectors.toList());

System.out.println(result);

Output: [9, 8, 5, 2, 1]

3. More Java 8 Stream API questions

21. Find numbers starting with 1

java

List<Integer> list =
    Arrays.asList(10,15,20,11,25,30);

List<Integer> result = list.stream()
    .filter(n -> String.valueOf(n).startsWith("1"))
    .collect(Collectors.toList());

System.out.println(result);

Output: [10, 15, 11]

22. Find maximum and minimum

java

List<Integer> list = Arrays.asList(10,50,20,5,80);

int max = list.stream().max(Integer::compareTo).get();
int min = list.stream().min(Integer::compareTo).get();

System.out.println("Max: " + max);
System.out.println("Min: " + min);

Output: Max: 80, Min: 5

23. Merge two lists

java

List<Integer> a = Arrays.asList(1,2,3);
List<Integer> b = Arrays.asList(3,4,5);

List<Integer> result = Stream.concat(
    a.stream(), b.stream()
).distinct().collect(Collectors.toList());

System.out.println(result);

Output: [1, 2, 3, 4, 5]

24. Find common elements

java

List<Integer> a = Arrays.asList(1,2,3,4);
List<Integer> b = Arrays.asList(3,4,5,6);

List<Integer> result = a.stream()
    .filter(b::contains)
    .distinct()
    .collect(Collectors.toList());

System.out.println(result);

Output: [3, 4]

25. Convert list into map

java

List<String> list =
    Arrays.asList("Java","Spring","SQL");

Map<Integer,String> map = IntStream.range(0,list.size())
    .boxed()
    .collect(Collectors.toMap(
        i -> i,
        list::get
    ));

System.out.println(map);

Output: {0=Java, 1=Spring, 2=SQL}

4. Employee-based coding questions

Assume an Employee class:

java

class Employee {
    private int id;
    private String name;
    private String department;
    private double salary;

    public Employee(int id, String name,
                    String department, double salary) {
        this.id = id;
        this.name = name;
        this.department = department;
        this.salary = salary;
    }

    public int getId() { return id; }
    public String getName() { return name; }
    public String getDepartment() { return department; }
    public double getSalary() { return salary; }
}

26. Find highest-paid employee

java

Employee result = employees.stream()
    .max(Comparator.comparingDouble(Employee::getSalary))
    .orElse(null);

System.out.println(result.getName());

27. Sort employees by salary

java

List<Employee> result = employees.stream()
    .sorted(Comparator.comparingDouble(Employee::getSalary))
    .collect(Collectors.toList());

28. Find employees earning more than 50,000

java

List<Employee> result = employees.stream()
    .filter(e -> e.getSalary() > 50000)
    .collect(Collectors.toList());

29. Group employees by department

java

Map<String,List<Employee>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment
    ));

System.out.println(result);

30. Find average salary

java

double avg = employees.stream()
    .mapToDouble(Employee::getSalary)
    .average()
    .orElse(0);

System.out.println(avg);

31. Count employees in each department

java

Map<String,Long> result = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.counting()
    ));

System.out.println(result);

32. Find highest salary in each department

java

Map<String,Optional<Employee>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.maxBy(
            Comparator.comparingDouble(Employee::getSalary)
        )
    ));

System.out.println(result);

33. Sort employees by name

java

List<Employee> result = employees.stream()
    .sorted(Comparator.comparing(Employee::getName))
    .collect(Collectors.toList());

34. Get employee names only

java

List<String> result = employees.stream()
    .map(Employee::getName)
    .collect(Collectors.toList());

35. Find second-highest salary

java

Double result = employees.stream()
    .map(Employee::getSalary)
    .distinct()
    .sorted(Comparator.reverseOrder())
    .skip(1)
    .findFirst()
    .orElse(null);

System.out.println(result);

5. Advanced Java 8 coding questions

36. Find factorial using Java 8

java

int n = 5;

int result = IntStream.rangeClosed(1,n)
    .reduce(1,(a,b) -> a*b);

System.out.println(result);

Output: 120

37. Generate Fibonacci series

java

int n = 10;

int[] fib = IntStream.range(0,n)
    .map(i -> {
        return fibonacci(i);
    }).toArray();

System.out.println(Arrays.toString(fib));

Helper method:

java

static int fibonacci(int n) {
    if(n <= 1) return n;
    return fibonacci(n-1) + fibonacci(n-2);
}

Output: [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]

38. Check prime number

java

int n = 17;

boolean result = n > 1 &&
    IntStream.rangeClosed(2,(int)Math.sqrt(n))
        .noneMatch(i -> n % i == 0);

System.out.println(result);

Output: true

39. Find the third-highest number

java

List<Integer> list =
    Arrays.asList(10,50,30,20,40,50);

Integer result = list.stream()
    .distinct()
    .sorted(Comparator.reverseOrder())
    .skip(2)
    .findFirst()
    .orElse(null);

System.out.println(result);

Output: 30

40. Partition even and odd numbers

java

List<Integer> list =
    Arrays.asList(1,2,3,4,5,6);

Map<Boolean,List<Integer>> result =
    list.stream()
    .collect(Collectors.partitioningBy(
        n -> n % 2 == 0
    ));

System.out.println(result);

41. Find the first repeated character

java

String str = "programming";

Set<Character> set = new HashSet<>();

Character result = str.chars()
    .mapToObj(c -> (char)c)
    .filter(c -> !set.add(c))
    .findFirst()
    .orElse(null);

System.out.println(result);

Output: r

42. Convert a string into a character list

java

String str = "JAVA";

List<Character> result = str.chars()
    .mapToObj(c -> (char)c)
    .collect(Collectors.toList());

System.out.println(result);

Output: [J, A, V, A]

43. Find the frequency of each word

java

String str = "java spring java sql";

Map<String,Long> result = Arrays.stream(str.split(" "))
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ));

System.out.println(result);

44. Join strings with comma

java

List<String> list =
    Arrays.asList("Java","Spring","SQL");

String result = list.stream()
    .collect(Collectors.joining(","));

System.out.println(result);

Output: Java,Spring,SQL

45. Flatten nested lists

java

List<List<Integer>> list = Arrays.asList(
    Arrays.asList(1,2),
    Arrays.asList(3,4),
    Arrays.asList(5,6)
);

List<Integer> result = list.stream()
    .flatMap(Collection::stream)
    .collect(Collectors.toList());

System.out.println(result);

Output: [1, 2, 3, 4, 5, 6]

46. Find the sum of squares

java

List<Integer> list = Arrays.asList(1,2,3,4);

int result = list.stream()
    .map(n -> n*n)
    .mapToInt(Integer::intValue)
    .sum();

System.out.println(result);

Output: 30

47. Remove null values

java

List<String> list =
    Arrays.asList("Java",null,"Spring",null,"SQL");

List<String> result = list.stream()
    .filter(Objects::nonNull)
    .collect(Collectors.toList());

System.out.println(result);

Output: [Java, Spring, SQL]

48. Find the second-smallest number

java

List<Integer> list =
    Arrays.asList(10,5,20,5,30,15);

Integer result = list.stream()
    .distinct()
    .sorted()
    .skip(1)
    .findFirst()
    .orElse(null);

System.out.println(result);

Output: 10

49. Convert list of strings to uppercase

java

List<String> list =
    Arrays.asList("java","spring","sql");

List<String> result = list.stream()
    .map(String::toUpperCase)
    .collect(Collectors.toList());

System.out.println(result);

Output: [JAVA, SPRING, SQL]

50. Find the total number of characters in a list

java

List<String> list =
    Arrays.asList("Java","Spring","SQL");

int result = list.stream()
    .mapToInt(String::length)
    .sum();

System.out.println(result);

Output: 13

Important Java 8 concepts to revise

Concept | Important methods
Stream API | filter, map, flatMap
Sorting | sorted, Comparator
Collectors | groupingBy, counting, joining
Reduction | reduce, sum
Matching | anyMatch, allMatch, noneMatch
Optional | ofNullable, orElse, isPresent
Functional interfaces | Predicate, Function, Consumer, Supplier
Method references | ClassName::methodName

Interview tip: Practise questions 1–20 first, then focus on employee-based questions 26–35. These are particularly useful for Java 8 written coding rounds.

---

Let's continue with Java 8 Coding Questions – Set 2 (Questions 51–75). These are slightly more advanced and useful for experienced Java developer written tests.

6. String-based coding questions

51. Find the first repeated word in a sentence

java

String str = "java spring java hibernate spring";

Set<String> set = new HashSet<>();

String result = Arrays.stream(str.split(" "))
    .filter(s -> !set.add(s))
    .findFirst()
    .orElse(null);

System.out.println(result);

Output: java

52. Find the first unique word

java

String str = "java spring java sql hibernate";

String result = Arrays.stream(str.split(" "))
    .collect(Collectors.groupingBy(
        Function.identity(),
        LinkedHashMap::new,
        Collectors.counting()
    ))
    .entrySet()
    .stream()
    .filter(e -> e.getValue() == 1)
    .map(Map.Entry::getKey)
    .findFirst()
    .orElse(null);

System.out.println(result);

Output: spring

53. Check whether two strings are anagrams

java

String s1 = "listen";
String s2 = "silent";

boolean result = s1.chars().sorted().boxed()
    .collect(Collectors.toList())
    .equals(
        s2.chars().sorted().boxed()
            .collect(Collectors.toList())
    );

System.out.println(result);

Output: true

54. Find the most repeated character

java

String str = "programming";

Character result = str.chars()
    .mapToObj(c -> (char)c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ))
    .entrySet()
    .stream()
    .max(Map.Entry.comparingByValue())
    .map(Map.Entry::getKey)
    .orElse(null);

System.out.println(result);

55. Remove spaces from a string

java

String str = "Java 8 Programming";

String result = str.chars()
    .filter(c -> !Character.isWhitespace(c))
    .mapToObj(c -> String.valueOf((char)c))
    .collect(Collectors.joining());

System.out.println(result);

Output: Java8Programming

56. Find the longest word in a sentence

java

String str = "Java is a powerful programming language";

String result = Arrays.stream(str.split("\\s+"))
    .max(Comparator.comparingInt(String::length))
    .orElse(null);

System.out.println(result);

Output: programming

57. Count uppercase and lowercase characters

java

String str = "JavaProgramming";

long upper = str.chars()
    .filter(Character::isUpperCase)
    .count();

long lower = str.chars()
    .filter(Character::isLowerCase)
    .count();

System.out.println("Upper: " + upper);
System.out.println("Lower: " + lower);

Output:

text

Upper: 2
Lower: 14

58. Find all characters that occur only once

java

String str = "programming";

List<Character> result = str.chars()
    .mapToObj(c -> (char)c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        LinkedHashMap::new,
        Collectors.counting()
    ))
    .entrySet()
    .stream()
    .filter(e -> e.getValue() == 1)
    .map(Map.Entry::getKey)
    .collect(Collectors.toList());

System.out.println(result);

Output: [p, o, a, i, n]

7. Array and collection coding questions

59. Find the missing number from an array

java

int[] arr = {1, 2, 3, 5, 6};

int n = 6;

int expected = n * (n + 1) / 2;

int actual = Arrays.stream(arr).sum();

System.out.println(expected - actual);

Output: 4

60. Find the third-largest number without sorting

java

int[] arr = {10, 40, 20, 50, 30};

int first = Integer.MIN_VALUE;
int second = Integer.MIN_VALUE;
int third = Integer.MIN_VALUE;

for (int n : arr) {
    if (n > first) {
        third = second;
        second = first;
        first = n;
    } else if (n > second && n != first) {
        third = second;
        second = n;
    } else if (n > third && n != second && n != first) {
        third = n;
    }
}

System.out.println(third);

Output: 30

61. Find the intersection of two arrays

java

List<Integer> a = Arrays.asList(1, 2, 3, 4);
List<Integer> b = Arrays.asList(3, 4, 5, 6);

List<Integer> result = a.stream()
    .filter(b::contains)
    .distinct()
    .collect(Collectors.toList());

System.out.println(result);

Output: [3, 4]

62. Find elements present in first list but not second

java

List<Integer> a = Arrays.asList(1, 2, 3, 4, 5);
List<Integer> b = Arrays.asList(3, 4, 5);

List<Integer> result = a.stream()
    .filter(n -> !b.contains(n))
    .collect(Collectors.toList());

System.out.println(result);

Output: [1, 2]

63. Find the product of all numbers

java

List<Integer> list = Arrays.asList(2, 3, 4, 5);

int result = list.stream()
    .reduce(1, (a, b) -> a * b);

System.out.println(result);

Output: 120

64. Find numbers greater than average

java

List<Integer> list = Arrays.asList(10, 20, 30, 40, 50);

double avg = list.stream()
    .mapToInt(Integer::intValue)
    .average()
    .orElse(0);

List<Integer> result = list.stream()
    .filter(n -> n > avg)
    .collect(Collectors.toList());

System.out.println(result);

Output: [40, 50]

65. Rotate an array by one position to the right

java

int[] arr = {1, 2, 3, 4, 5};

int last = arr[arr.length - 1];

for (int i = arr.length - 1; i > 0; i--) {
    arr[i] = arr[i - 1];
}

arr[0] = last;

System.out.println(Arrays.toString(arr));

Output: [5, 1, 2, 3, 4]

8. Advanced Stream API questions

66. Find the top three highest numbers

java

List<Integer> list =
    Arrays.asList(10, 50, 30, 80, 60, 70);

List<Integer> result = list.stream()
    .sorted(Comparator.reverseOrder())
    .limit(3)
    .collect(Collectors.toList());

System.out.println(result);

Output: [80, 70, 60]

67. Find the second-highest salary from employees

java

Double salary = employees.stream()
    .map(Employee::getSalary)
    .distinct()
    .sorted(Comparator.reverseOrder())
    .skip(1)
    .findFirst()
    .orElse(null);

System.out.println(salary);

68. Group employees by salary range

java

Map<String, List<Employee>> result = employees.stream()
    .collect(Collectors.groupingBy(e ->
        e.getSalary() >= 50000 ? "High Salary" : "Low Salary"
    ));

69. Find department-wise average salary

java

Map<String, Double> result = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.averagingDouble(Employee::getSalary)
    ));

System.out.println(result);

70. Find department-wise highest salary

java

Map<String, Double> result = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.collectingAndThen(
            Collectors.maxBy(
                Comparator.comparingDouble(Employee::getSalary)
            ),
            e -> e.get().getSalary()
        )
    ));

System.out.println(result);

71. Convert employee list into Map using employee ID

java

Map<Integer, Employee> result = employees.stream()
    .collect(Collectors.toMap(
        Employee::getId,
        Function.identity()
    ));

If IDs can repeat, use a merge function:

java

Map<Integer, Employee> result = employees.stream()
    .collect(Collectors.toMap(
        Employee::getId,
        Function.identity(),
        (e1, e2) -> e1
    ));

72. Find the youngest employee

java

Employee result = employees.stream()
    .min(Comparator.comparingInt(Employee::getAge))
    .orElse(null);

System.out.println(result.getName());

Assumes the Employee class has an age field and getAge() method.

73. Find employees whose names start with A

java

List<Employee> result = employees.stream()
    .filter(e -> e.getName().startsWith("A"))
    .collect(Collectors.toList());

74. Find total salary of each department

java

Map<String, Double> result = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.summingDouble(Employee::getSalary)
    ));

System.out.println(result);

75. Find the employee with the longest name

java

Employee result = employees.stream()
    .max(Comparator.comparingInt(
        e -> e.getName().length()
    ))
    .orElse(null);

System.out.println(result.getName());

Important practice challenge

Try these five questions without looking at the solutions.

Java 8 mini test

0/5 answers viewed

Q1. Find the fourth-highest distinct number from a list.

 Show answer

Q2. Find duplicate elements without using Collections.frequency().

 Show answer

Q3. Find the employee with the second-highest salary in each department.

 Show answer

Q4. Find the sum of even numbers using reduce().

 Show answer

Q5. Convert a list of strings into a comma-separated string.

 Show answer

Next set: Java 8 coding questions 76–100, including real-world employee problems, tricky Stream API questions, and interview-level coding challenges.

---

Let's continue with Java 8 Coding Questions – Set 3 (Questions 76–100). These are useful for 3–7 years experienced Java developers and technical written tests.

9. String coding programs

76. Find the second non-repeated character

java

String str = "swiss";

Character result = str.chars()
    .mapToObj(c -> (char)c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        LinkedHashMap::new,
        Collectors.counting()
    ))
    .entrySet()
    .stream()
    .filter(e -> e.getValue() == 1)
    .skip(1)
    .map(Map.Entry::getKey)
    .findFirst()
    .orElse(null);

System.out.println(result);

Output: i

77. Find the character with minimum frequency

java

String str = "programming";

Map<Character, Long> map = str.chars()
    .mapToObj(c -> (char)c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ));

Character result = map.entrySet()
    .stream()
    .min(Map.Entry.comparingByValue())
    .get()
    .getKey();

System.out.println(result);

78. Check whether a string contains only digits

java

String str = "123456";

boolean result = !str.isEmpty() &&
    str.chars().allMatch(Character::isDigit);

System.out.println(result);

Output: true

79. Find the number of words in a sentence

java

String str = "Java 8 is very powerful";

long count = Arrays.stream(str.trim().split("\\s+"))
    .count();

System.out.println(count);

Output: 5

80. Find the longest substring without repeating characters

java

String str = "abcabcbb";

int max = 0;
int start = 0;

Map<Character, Integer> map = new HashMap<>();

for (int i = 0; i < str.length(); i++) {
    char c = str.charAt(i);

    if (map.containsKey(c) && map.get(c) >= start) {
        start = map.get(c) + 1;
    }

    map.put(c, i);
    max = Math.max(max, i - start + 1);
}

System.out.println(max);

Output: 3

10. Number-based coding programs

81. Check Armstrong number

java

int num = 153;

int sum = String.valueOf(num)
    .chars()
    .map(c -> c - '0')
    .map(d -> d * d * d)
    .sum();

System.out.println(sum == num);

Output: true

82. Reverse a number

java

int num = 12345;

int result = Stream.of(String.valueOf(num).split(""))
    .reduce("", (a, b) -> b + a);

System.out.println(result);

Output: 54321

83. Find factorial using reduce

java

int n = 5;

int result = IntStream.rangeClosed(1, n)
    .reduce(1, (a, b) -> a * b);

System.out.println(result);

Output: 120

84. Find numbers divisible by 3 and 5

java

List<Integer> list = Arrays.asList(
    15, 30, 10, 45, 60, 20
);

List<Integer> result = list.stream()
    .filter(n -> n % 3 == 0 && n % 5 == 0)
    .collect(Collectors.toList());

System.out.println(result);

Output: [15, 30, 45, 60]

85. Find the sum of digits

java

int num = 12345;

int result = String.valueOf(num)
    .chars()
    .map(c -> c - '0')
    .sum();

System.out.println(result);

Output: 15

11. Collection-based coding programs

86. Find the union of two lists

java

List<Integer> a = Arrays.asList(1, 2, 3);
List<Integer> b = Arrays.asList(3, 4, 5);

List<Integer> result = Stream.concat(
    a.stream(), b.stream()
).distinct()
 .collect(Collectors.toList());

System.out.println(result);

Output: [1, 2, 3, 4, 5]

87. Find the difference between two lists

java

List<Integer> a = Arrays.asList(1, 2, 3, 4);
List<Integer> b = Arrays.asList(3, 4, 5, 6);

List<Integer> result = a.stream()
    .filter(n -> !b.contains(n))
    .collect(Collectors.toList());

System.out.println(result);

Output: [1, 2]

88. Find the top two maximum numbers

java

List<Integer> list = Arrays.asList(10, 50, 30, 80, 60);

List<Integer> result = list.stream()
    .sorted(Comparator.reverseOrder())
    .limit(2)
    .collect(Collectors.toList());

System.out.println(result);

Output: [80, 60]

89. Convert a list into a comma-separated string

java

List<String> list = Arrays.asList(
    "Java", "Spring", "Hibernate"
);

String result = list.stream()
    .collect(Collectors.joining(", "));

System.out.println(result);

Output: Java, Spring, Hibernate

90. Find the frequency of each number

java

List<Integer> list =
    Arrays.asList(1, 2, 2, 3, 3, 3, 4);

Map<Integer, Long> result = list.stream()
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ));

System.out.println(result);

Output: {1=1, 2=2, 3=3, 4=1}

12. Employee-based interview questions

Use the Employee class from the previous set, with id, name, department, salary, and age fields.

91. Find the second-highest salary employee

java

Employee result = employees.stream()
    .sorted(Comparator.comparingDouble(
        Employee::getSalary
    ).reversed())
    .skip(1)
    .findFirst()
    .orElse(null);

System.out.println(result.getName());

Note: This finds the second employee by salary, not the second distinct salary.

92. Find the highest-paid employee in each department

java

Map<String, Optional<Employee>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.maxBy(
            Comparator.comparingDouble(Employee::getSalary)
        )
    ));

System.out.println(result);

93. Find employees older than 30

java

List<Employee> result = employees.stream()
    .filter(e -> e.getAge() > 30)
    .collect(Collectors.toList());

System.out.println(result);

94. Find the total number of employees

java

long count = employees.stream().count();

System.out.println(count);

95. Find the names of employees earning more than 60,000

java

List<String> result = employees.stream()
    .filter(e -> e.getSalary() > 60000)
    .map(Employee::getName)
    .collect(Collectors.toList());

System.out.println(result);

96. Sort employees by department and salary

java

List<Employee> result = employees.stream()
    .sorted(
        Comparator.comparing(Employee::getDepartment)
        .thenComparing(Employee::getSalary)
    )
    .collect(Collectors.toList());

System.out.println(result);

97. Find department-wise employee names

java

Map<String, List<String>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.mapping(
            Employee::getName,
            Collectors.toList()
        )
    ));

System.out.println(result);

98. Find the youngest employee in each department

java

Map<String, Optional<Employee>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.minBy(
            Comparator.comparingInt(Employee::getAge)
        )
    ));

System.out.println(result);

99. Find the total salary of all employees

java

double totalSalary = employees.stream()
    .mapToDouble(Employee::getSalary)
    .sum();

System.out.println(totalSalary);

100. Find the department having the maximum employees

java

String result = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.counting()
    ))
    .entrySet()
    .stream()
    .max(Map.Entry.comparingByValue())
    .map(Map.Entry::getKey)
    .orElse(null);

System.out.println(result);

Important Java 8 interview concepts

Concept | Explanation
map() | Transform elements
flatMap() | Flatten nested collections
filter() | Filter elements
reduce() | Combine elements
peek() | Inspect elements during stream processing
distinct() | Remove duplicates
limit() | Limit elements
skip() | Skip elements
groupingBy() | Group elements
partitioningBy() | Divide into true/false groups
Optional | Handle potentially missing values

Mini written test – Try yourself

5 interview challenges

0/5 solved

1. Find the fourth-highest distinct salary from employees.

 View answer

2. Find all duplicate elements from an integer list without Collections.frequency().

 View answer

3. Find the department with the highest average salary.

 View answer

4. Find the first non-repeated character in 'success'.

 View answer

5. Convert a list of employee names into uppercase and sort alphabetically.

 View answer

Next: Set 4 – Java 8 tricky coding questions (101–125), including output-based programs, Stream API tricky questions, and real interview problems.

---

Let's move to Java 8 Coding Questions – Set 4 (101–125). This set focuses on tricky Stream API programs, real interview coding problems, and output-based questions.

13. Tricky String coding questions

101. Find all duplicate characters in a string

java

String str = "success";

Map<Character, Long> result = str.chars()
    .mapToObj(c -> (char)c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        LinkedHashMap::new,
        Collectors.counting()
    ));

result.entrySet().stream()
    .filter(e -> e.getValue() > 1)
    .forEach(System.out::println);

Output:

text

s=3
c=2

102. Find the first non-repeated character

java

String str = "success";

Character result = str.chars()
    .mapToObj(c -> (char)c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        LinkedHashMap::new,
        Collectors.counting()
    ))
    .entrySet().stream()
    .filter(e -> e.getValue() == 1)
    .map(Map.Entry::getKey)
    .findFirst()
    .orElse(null);

System.out.println(result);

Output: u

103. Find the last non-repeated character

java

String str = "swiss";

Character result = str.chars()
    .mapToObj(c -> (char)c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        LinkedHashMap::new,
        Collectors.counting()
    ))
    .entrySet().stream()
    .filter(e -> e.getValue() == 1)
    .map(Map.Entry::getKey)
    .reduce((first, second) -> second)
    .orElse(null);

System.out.println(result);

Output: i

104. Check whether a string is a palindrome using Java 8

java

String str = "madam";

boolean result = IntStream.range(0, str.length() / 2)
    .allMatch(i ->
        str.charAt(i) == str.charAt(str.length() - 1 - i)
    );

System.out.println(result);

Output: true

105. Find the most frequently occurring word

java

String str = "java spring java sql spring java";

String result = Arrays.stream(str.split("\\s+"))
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ))
    .entrySet().stream()
    .max(Map.Entry.comparingByValue())
    .map(Map.Entry::getKey)
    .orElse(null);

System.out.println(result);

Output: java

14. Tricky number coding questions

106. Find all prime numbers from a list

java

List<Integer> list =
    Arrays.asList(2, 3, 4, 5, 6, 7, 8, 11);

List<Integer> result = list.stream()
    .filter(n -> n > 1)
    .filter(n -> IntStream.rangeClosed(
        2, (int)Math.sqrt(n)
    ).noneMatch(i -> n % i == 0))
    .collect(Collectors.toList());

System.out.println(result);

Output: [2, 3, 5, 7, 11]

107. Find the sum of even and odd numbers separately

java

List<Integer> list =
    Arrays.asList(1, 2, 3, 4, 5, 6);

Map<Boolean, Integer> result = list.stream()
    .collect(Collectors.partitioningBy(
        n -> n % 2 == 0,
        Collectors.summingInt(Integer::intValue)
    ));

System.out.println(result);

Output: {false=9, true=12}

108. Find the second-largest even number

java

List<Integer> list =
    Arrays.asList(10, 15, 20, 30, 40, 50);

Integer result = list.stream()
    .filter(n -> n % 2 == 0)
    .distinct()
    .sorted(Comparator.reverseOrder())
    .skip(1)
    .findFirst()
    .orElse(null);

System.out.println(result);

Output: 40

109. Find numbers whose squares are greater than 100

java

List<Integer> list =
    Arrays.asList(2, 5, 8, 10, 12);

List<Integer> result = list.stream()
    .filter(n -> n * n > 100)
    .collect(Collectors.toList());

System.out.println(result);

Output: [12]

110. Find the sum of squares of even numbers

java

List<Integer> list =
    Arrays.asList(1, 2, 3, 4, 5, 6);

int result = list.stream()
    .filter(n -> n % 2 == 0)
    .mapToInt(n -> n * n)
    .sum();

System.out.println(result);

Output: 56

15. Advanced Stream API questions

111. Find the top three highest distinct numbers

java

List<Integer> list =
    Arrays.asList(10, 50, 30, 80, 60, 80, 70);

List<Integer> result = list.stream()
    .distinct()
    .sorted(Comparator.reverseOrder())
    .limit(3)
    .collect(Collectors.toList());

System.out.println(result);

Output: [80, 70, 60]

112. Find the average of only even numbers

java

List<Integer> list =
    Arrays.asList(10, 15, 20, 25, 30);

double result = list.stream()
    .filter(n -> n % 2 == 0)
    .mapToInt(Integer::intValue)
    .average()
    .orElse(0);

System.out.println(result);

Output: 20.0

113. Find the maximum number using reduce()

java

List<Integer> list =
    Arrays.asList(10, 50, 20, 80, 30);

int result = list.stream()
    .reduce(Integer.MIN_VALUE, Integer::max);

System.out.println(result);

Output: 80

114. Find the minimum number using reduce()

java

List<Integer> list =
    Arrays.asList(10, 50, 20, 80, 30);

int result = list.stream()
    .reduce(Integer.MAX_VALUE, Integer::min);

System.out.println(result);

Output: 10

115. Flatten a list of strings into individual characters

java

List<String> list =
    Arrays.asList("Java", "SQL");

List<Character> result = list.stream()
    .flatMapToInt(String::chars)
    .mapToObj(c -> (char)c)
    .collect(Collectors.toList());

System.out.println(result);

Output: [J, a, v, a, S, Q, L]

16. Employee-based real interview questions

Assume the Employee class has id, name, department, salary, and age fields.

116. Find the second-highest salary in each department

java

Map<String, Optional<Double>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.mapping(
            Employee::getSalary,
            Collectors.collectingAndThen(
                Collectors.toList(),
                salaries -> salaries.stream()
                    .distinct()
                    .sorted(Comparator.reverseOrder())
                    .skip(1)
                    .findFirst()
            )
        )
    ));

System.out.println(result);

117. Find employees with duplicate names

java

Map<String, Long> result = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getName,
        Collectors.counting()
    ));

result.entrySet().stream()
    .filter(e -> e.getValue() > 1)
    .forEach(System.out::println);

118. Find the department with the highest average salary

java

String result = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.averagingDouble(Employee::getSalary)
    ))
    .entrySet().stream()
    .max(Map.Entry.comparingByValue())
    .map(Map.Entry::getKey)
    .orElse(null);

System.out.println(result);

119. Find employees whose salary is between 30,000 and 70,000

java

List<Employee> result = employees.stream()
    .filter(e -> e.getSalary() >= 30000 &&
                 e.getSalary() <= 70000)
    .collect(Collectors.toList());

System.out.println(result);

120. Find the highest-paid employee's name in each department

java

Map<String, String> result = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.collectingAndThen(
            Collectors.maxBy(
                Comparator.comparingDouble(Employee::getSalary)
            ),
            e -> e.map(Employee::getName).orElse(null)
        )
    ));

System.out.println(result);

121. Find department-wise total employee count

java

Map<String, Long> result = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.counting()
    ));

System.out.println(result);

122. Find employees sorted by salary in descending order

java

List<Employee> result = employees.stream()
    .sorted(
        Comparator.comparingDouble(Employee::getSalary)
            .reversed()
    )
    .collect(Collectors.toList());

System.out.println(result);

123. Find the sum of salaries of employees older than 30

java

double result = employees.stream()
    .filter(e -> e.getAge() > 30)
    .mapToDouble(Employee::getSalary)
    .sum();

System.out.println(result);

124. Find the department with the lowest average salary

java

String result = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.averagingDouble(Employee::getSalary)
    ))
    .entrySet().stream()
    .min(Map.Entry.comparingByValue())
    .map(Map.Entry::getKey)
    .orElse(null);

System.out.println(result);

125. Find the second-youngest employee

java

Employee result = employees.stream()
    .sorted(Comparator.comparingInt(Employee::getAge))
    .skip(1)
    .findFirst()
    .orElse(null);

System.out.println(result.getName());

Note: This finds the second employee by age. To find the second distinct age, apply map(Employee::getAge).distinct() before sorting.

Java 8 written test – Quick revision

Question | Important concept
101–105 | String and groupingBy
106–110 | Number operations
111–115 | Stream API
116–120 | Employee grouping
121–125 | Advanced collectors

Mini test: Can you solve these?

Practice test

0/5 viewed

1. Find the third non-repeated character in 'programming'.

 Show answer

2. Find the second-highest salary in each department.

 Show answer

3. Find all numbers that appear more than twice.

 Show answer

4. Find the employee with the maximum salary without using max().

 Show answer

5. Convert a list of lists into a single list.

 Show answer

Next set (126–150): Java 8 output-based tricky programs, Lambda expressions, Functional Interfaces, Optional, and Stream API interview questions with answers.

---
Here is Java 8 Coding Questions – Set 5 (126–150). This set covers output-based questions, Lambda expressions, Functional Interfaces, Optional, and advanced Stream API programs.

17. Java 8 output-based coding questions

126. What is the output?

java

List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);

list.stream()
    .filter(n -> n % 2 == 0)
    .forEach(System.out::println);

Output:

text

2
4

127. What is the output of map()?

java

List<String> list = Arrays.asList("java", "spring", "sql");

list.stream()
    .map(String::toUpperCase)
    .forEach(System.out::println);

Output:

text

JAVA
SPRING
SQL

128. What happens when distinct() is used?

java

List<Integer> list =
    Arrays.asList(1, 2, 2, 3, 3, 4);

list.stream()
    .distinct()
    .forEach(System.out::println);

Output:

text

1
2
3
4

129. Difference between findFirst() and findAny()

java

List<Integer> list = Arrays.asList(10, 20, 30, 40);

System.out.println(
    list.stream().findFirst().get()
);

System.out.println(
    list.stream().findAny().get()
);

Output for this sequential stream:

text

10
10

Note: findAny() does not guarantee which element is returned, especially with parallel streams.

130. What is the output of reduce()?

java

List<Integer> list = Arrays.asList(1, 2, 3, 4);

int result = list.stream()
    .reduce(0, Integer::sum);

System.out.println(result);

Output: 10

18. Lambda expression coding questions

131. Sort a list using Lambda

java

List<Integer> list =
    Arrays.asList(50, 10, 40, 20, 30);

list.sort((a, b) -> a.compareTo(b));

System.out.println(list);

Output: [10, 20, 30, 40, 50]

132. Sort strings by length

java

List<String> list =
    Arrays.asList("Java", "Spring", "SQL", "Hibernate");

list.sort((a, b) ->
    Integer.compare(a.length(), b.length())
);

System.out.println(list);

Output:

text

[SQL, Java, Spring, Hibernate]

133. Use Lambda with Runnable

java

Runnable runnable = () ->
    System.out.println("Hello Java 8");

runnable.run();

Output:

text

Hello Java 8

134. Use Lambda with Comparator

java

List<Integer> list =
    Arrays.asList(5, 2, 8, 1, 9);

Collections.sort(list, (a, b) -> b - a);

System.out.println(list);

Output: [9, 8, 5, 2, 1]

135. Filter strings starting with A

java

List<String> list =
    Arrays.asList("Apple", "Banana", "Avocado", "Mango");

List<String> result = list.stream()
    .filter(s -> s.startsWith("A"))
    .collect(Collectors.toList());

System.out.println(result);

Output: [Apple, Avocado]

19. Functional Interface questions

136. Create a custom Functional Interface

java

@FunctionalInterface
interface Calculator {
    int add(int a, int b);
}

public class Main {
    public static void main(String[] args) {

        Calculator calculator = (a, b) -> a + b;

        System.out.println(calculator.add(10, 20));
    }
}

Output: 30

137. Use Predicate

java

Predicate<Integer> predicate = n -> n > 10;

System.out.println(predicate.test(20));
System.out.println(predicate.test(5));

Output:

text

true
false

138. Use Function

java

Function<String, Integer> function = String::length;

System.out.println(function.apply("Java"));

Output: 4

139. Use Consumer

java

Consumer<String> consumer =
    s -> System.out.println(s.toUpperCase());

consumer.accept("java");

Output: JAVA

140. Use Supplier

java

Supplier<String> supplier = () -> "Hello Java 8";

System.out.println(supplier.get());

Output: Hello Java 8

20. Optional coding questions

141. Create Optional object

java

Optional<String> optional =
    Optional.of("Java");

System.out.println(optional.get());

Output: Java

142. Handle null using Optional

java

String str = null;

String result = Optional.ofNullable(str)
    .orElse("Default Value");

System.out.println(result);

Output: Default Value

143. Use orElseGet()

java

String str = null;

String result = Optional.ofNullable(str)
    .orElseGet(() -> "Java 8");

System.out.println(result);

Output: Java 8

144. Use Optional filter()

java

Optional<Integer> optional = Optional.of(20);

optional.filter(n -> n > 10)
    .ifPresent(System.out::println);

Output: 20

145. Use Optional map()

java

Optional<String> optional =
    Optional.of("java");

String result = optional
    .map(String::toUpperCase)
    .orElse("EMPTY");

System.out.println(result);

Output: JAVA

21. Advanced Stream API questions

146. Find the sum of unique numbers

java

List<Integer> list =
    Arrays.asList(1, 2, 2, 3, 3, 4);

int result = list.stream()
    .distinct()
    .mapToInt(Integer::intValue)
    .sum();

System.out.println(result);

Output: 10

147. Find the second-longest string

java

List<String> list =
    Arrays.asList("Java", "Spring", "Hibernate", "SQL");

String result = list.stream()
    .sorted(Comparator.comparingInt(String::length).reversed())
    .skip(1)
    .findFirst()
    .orElse(null);

System.out.println(result);

Output: Spring

148. Find the sum of numbers greater than 10

java

List<Integer> list =
    Arrays.asList(5, 10, 15, 20, 25);

int result = list.stream()
    .filter(n -> n > 10)
    .mapToInt(Integer::intValue)
    .sum();

System.out.println(result);

Output: 60

149. Find common characters between two strings

java

String s1 = "programming";
String s2 = "gaming";

List<Character> result = s1.chars()
    .mapToObj(c -> (char)c)
    .distinct()
    .filter(c -> s2.indexOf(c) >= 0)
    .collect(Collectors.toList());

System.out.println(result);

Output: [r, a, m, g, i, n]

150. Find the sum of employee salaries department-wise

java

Map<String, Double> result = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.summingDouble(Employee::getSalary)
    ));

System.out.println(result);

Output depends on employee data.

Important Java 8 interview revision

Topic | Must-know methods
Predicate | test(), and(), or(), negate()
Function | apply(), compose(), andThen()
Consumer | accept(), andThen()
Supplier | get()
Optional | of(), ofNullable(), orElse(), map()
Stream | filter(), map(), flatMap(), reduce()
Collectors | groupingBy(), partitioningBy(), counting()
Lambda | (a, b) -> a + b
Method reference | System.out::println

Java 8 mini written test

Try these five questions before checking the answers.

Written test – 5 questions

0/5 answers viewed

Q1. What is the output of Arrays.asList(1,2,3,4).stream().filter(n -> n > 2).count()?

 Show answer

Q2. What is the difference between map() and flatMap()?

 Show answer

Q3. What happens when Optional.of(null) is executed?

 Show answer

Q4. What is the output of Stream.of(1,2,3).reduce(1,(a,b)->a*b)?

 Show answer

Q5. Can an interface have multiple abstract methods and still be a Functional Interface?

 Show answer

Next set (151–175): Real-time Java 8 interview coding problems, including employee sorting, duplicate handling, nested collections, complex groupingBy, and scenario-based questions.


---

Let's continue with Java 8 Coding Questions – Set 6 (151–175). This set focuses on real-time interview scenarios, complex Stream API operations, employee problems, and collections.

22. Real-time String coding questions

151. Find duplicate characters and their counts

java

String str = "mississippi";

Map<Character, Long> result = str.chars()
    .mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        LinkedHashMap::new,
        Collectors.counting()
    ));

result.entrySet().stream()
    .filter(e -> e.getValue() > 1)
    .forEach(e ->
        System.out.println(e.getKey() + " = " + e.getValue())
    );

Output:

text

m = 2
i = 4
s = 4
p = 2

Correction: The output for mississippi is:

text

i = 4
s = 4
p = 2

m occurs only once.

152. Find the first character that occurs twice

java

String str = "java programming";

Set<Character> set = new HashSet<>();

Character result = str.chars()
    .mapToObj(c -> (char)c)
    .filter(c -> !set.add(c))
    .findFirst()
    .orElse(null);

System.out.println(result);

Output: a

153. Find the longest word in a sentence

java

String str = "Java Spring Boot Microservices Hibernate";

String result = Arrays.stream(str.split("\\s+"))
    .max(Comparator.comparingInt(String::length))
    .orElse(null);

System.out.println(result);

Output: Microservices

154. Count the occurrence of each word ignoring case

java

String str = "Java java SPRING spring SQL";

Map<String, Long> result = Arrays.stream(str.split("\\s+"))
    .map(String::toLowerCase)
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ));

System.out.println(result);

Output:

text

{java=2, spring=2, sql=1}

155. Remove special characters from a string

java

String str = "Java@123#Spring!";

String result = str.replaceAll("[^a-zA-Z0-9]", "");

System.out.println(result);

Output: Java123Spring

23. Real-time Array and Collection questions

156. Find the pair of numbers whose sum is 10

java

List<Integer> list =
    Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9);

int target = 10;

Set<String> result = new HashSet<>();

for (int i = 0; i < list.size(); i++) {
    for (int j = i + 1; j < list.size(); j++) {
        if (list.get(i) + list.get(j) == target) {
            result.add(list.get(i) + "," + list.get(j));
        }
    }
}

System.out.println(result);

Output (order may vary):

text

[1,9, 2,8, 3,7, 4,6]

157. Find the elements that occur exactly twice

java

List<Integer> list =
    Arrays.asList(1, 2, 2, 3, 3, 3, 4, 4, 5);

List<Integer> result = list.stream()
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ))
    .entrySet()
    .stream()
    .filter(e -> e.getValue() == 2)
    .map(Map.Entry::getKey)
    .collect(Collectors.toList());

System.out.println(result);

Output: [2, 4]

158. Find the maximum difference between two numbers

java

List<Integer> list =
    Arrays.asList(10, 5, 20, 8, 30);

int max = list.stream()
    .mapToInt(Integer::intValue)
    .max().orElse(0);

int min = list.stream()
    .mapToInt(Integer::intValue)
    .min().orElse(0);

System.out.println(max - min);

Output: 25

159. Find the elements common to three lists

java

List<Integer> a = Arrays.asList(1, 2, 3, 4, 5);
List<Integer> b = Arrays.asList(2, 3, 4, 6);
List<Integer> c = Arrays.asList(3, 4, 5, 7);

List<Integer> result = a.stream()
    .filter(b::contains)
    .filter(c::contains)
    .distinct()
    .collect(Collectors.toList());

System.out.println(result);

Output: [3, 4]

160. Find the first three elements of a list

java

List<Integer> list =
    Arrays.asList(10, 20, 30, 40, 50);

List<Integer> result = list.stream()
    .limit(3)
    .collect(Collectors.toList());

System.out.println(result);

Output: [10, 20, 30]

24. Advanced Employee coding questions

Assume the Employee class contains:

- id
- name
- department
- salary
- age

161. Find the top three highest-paid employees

java

List<Employee> result = employees.stream()
    .sorted(Comparator.comparingDouble(
        Employee::getSalary
    ).reversed())
    .limit(3)
    .collect(Collectors.toList());

result.forEach(e ->
    System.out.println(e.getName() + " " + e.getSalary())
);

162. Find the second-highest salary in each department

java

Map<String, Optional<Double>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.mapping(
            Employee::getSalary,
            Collectors.collectingAndThen(
                Collectors.toList(),
                salaries -> salaries.stream()
                    .distinct()
                    .sorted(Comparator.reverseOrder())
                    .skip(1)
                    .findFirst()
            )
        )
    ));

System.out.println(result);

163. Find employees having the same salary

java

Map<Double, List<Employee>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getSalary
    ));

result.entrySet().stream()
    .filter(e -> e.getValue().size() > 1)
    .forEach(e ->
        System.out.println(e.getKey() + " " +
            e.getValue().stream()
                .map(Employee::getName)
                .collect(Collectors.toList())
        )
    );

164. Find the department with the highest total salary

java

String result = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.summingDouble(Employee::getSalary)
    ))
    .entrySet()
    .stream()
    .max(Map.Entry.comparingByValue())
    .map(Map.Entry::getKey)
    .orElse(null);

System.out.println(result);

165. Find employees whose names contain 'a'

java

List<Employee> result = employees.stream()
    .filter(e -> e.getName()
        .toLowerCase()
        .contains("a"))
    .collect(Collectors.toList());

System.out.println(result);

166. Find department-wise maximum and minimum salary

java

Map<String, DoubleSummaryStatistics> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.summarizingDouble(Employee::getSalary)
    ));

result.forEach((department, stats) -> {
    System.out.println(department);
    System.out.println("Max: " + stats.getMax());
    System.out.println("Min: " + stats.getMin());
});

167. Find the employee count by age

java

Map<Integer, Long> result = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getAge,
        Collectors.counting()
    ));

System.out.println(result);

168. Find employees whose salary is above department average

java

Map<String, Double> avgSalary =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.averagingDouble(Employee::getSalary)
    ));

List<Employee> result = employees.stream()
    .filter(e ->
        e.getSalary() > avgSalary.get(e.getDepartment())
    )
    .collect(Collectors.toList());

System.out.println(result);

169. Find the oldest employee in each department

java

Map<String, Optional<Employee>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.maxBy(
            Comparator.comparingInt(Employee::getAge)
        )
    ));

System.out.println(result);

170. Convert employee list into department-wise employee names

java

Map<String, List<String>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.mapping(
            Employee::getName,
            Collectors.toList()
        )
    ));

System.out.println(result);

25. Advanced Java 8 interview coding questions

171. Find the sum of the first 10 natural numbers

java

int result = IntStream.rangeClosed(1, 10)
    .sum();

System.out.println(result);

Output: 55

172. Generate the first 10 even numbers

java

List<Integer> result = IntStream.iterate(0, n -> n + 2)
    .limit(10)
    .boxed()
    .collect(Collectors.toList());

System.out.println(result);

Output:

text

[0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

173. Generate random numbers using Java 8

java

List<Integer> result = new Random()
    .ints(5, 1, 100)
    .boxed()
    .collect(Collectors.toList());

System.out.println(result);

Output: Five random integers between 1 and 99.

174. Find whether all numbers are positive

java

List<Integer> list =
    Arrays.asList(10, 20, 30, 40);

boolean result = list.stream()
    .allMatch(n -> n > 0);

System.out.println(result);

Output: true

175. Check whether any number is divisible by 5

java

List<Integer> list =
    Arrays.asList(2, 3, 7, 10, 12);

boolean result = list.stream()
    .anyMatch(n -> n % 5 == 0);

System.out.println(result);

Output: true

Important interview concepts to remember

Java 8 feature | Usage
groupingBy() | Group data
mapping() | Transform collected values
collectingAndThen() | Apply finishing operation
summarizingDouble() | Min, max, sum, average, count
partitioningBy() | Split into two groups
flatMap() | Flatten nested data
reduce() | Aggregate values
iterate() | Generate sequences
allMatch() | Check all elements
anyMatch() | Check at least one element

Java 8 written test – Practice

Try answering these before revealing the solutions.

Written test – 5 questions

0/5 viewed

Q1. Find the third-highest distinct salary in each department.

 Show answer

Q2. Find duplicate employees based on employee ID.

 Show answer

Q3. Find the sum of salaries of the top three employees.

 Show answer

Q4. Find all strings having length greater than 5.

 Show answer

Q5. Find the employee whose salary is closest to 50,000.

 Show answer

Next Set (176–200): Advanced Java 8 interview questions with complete coding solutions, tricky output questions, Optional, Date and Time API, parallel streams, and real-world scenarios.


---

Here is Java 8 Coding Questions – Set 7 (176–200). This set covers advanced interview questions, Date and Time API, Parallel Streams, Optional, and real-world coding scenarios.

26. Advanced Stream API coding

176. Find the fourth-highest distinct number

java

List<Integer> list =
    Arrays.asList(10, 50, 30, 80, 60, 70, 80);

Integer result = list.stream()
    .distinct()
    .sorted(Comparator.reverseOrder())
    .skip(3)
    .findFirst()
    .orElse(null);

System.out.println(result);

Output: 30

177. Find the sum of the top three numbers

java

List<Integer> list =
    Arrays.asList(10, 50, 30, 80, 60, 70);

int result = list.stream()
    .sorted(Comparator.reverseOrder())
    .limit(3)
    .mapToInt(Integer::intValue)
    .sum();

System.out.println(result);

Output: 210

178. Find numbers appearing more than twice

java

List<Integer> list =
    Arrays.asList(1, 2, 2, 3, 3, 3, 4, 4, 4, 4);

List<Integer> result = list.stream()
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ))
    .entrySet()
    .stream()
    .filter(e -> e.getValue() > 2)
    .map(Map.Entry::getKey)
    .collect(Collectors.toList());

System.out.println(result);

Output: [3, 4]

179. Find the sum of unique elements

java

List<Integer> list =
    Arrays.asList(1, 2, 2, 3, 3, 4, 5);

int result = list.stream()
    .distinct()
    .mapToInt(Integer::intValue)
    .sum();

System.out.println(result);

Output: 15

180. Find the product of even numbers

java

List<Integer> list =
    Arrays.asList(1, 2, 3, 4, 5, 6);

int result = list.stream()
    .filter(n -> n % 2 == 0)
    .reduce(1, (a, b) -> a * b);

System.out.println(result);

Output: 48

27. Java 8 Date and Time API

Java 8 introduced the java.time package.

181. Get the current date

java

LocalDate date = LocalDate.now();

System.out.println(date);

Output: Depends on the current date.

182. Get the current time

java

LocalTime time = LocalTime.now();

System.out.println(time);

183. Get the current date and time

java

LocalDateTime dateTime = LocalDateTime.now();

System.out.println(dateTime);

184. Add 10 days to the current date

java

LocalDate date = LocalDate.now();

LocalDate result = date.plusDays(10);

System.out.println(result);

185. Find the difference between two dates

java

LocalDate start = LocalDate.of(2026, 1, 1);
LocalDate end = LocalDate.of(2026, 12, 31);

long days = ChronoUnit.DAYS.between(start, end);

System.out.println(days);

Output: 364

186. Convert String into LocalDate

java

String date = "22-12-2026";

DateTimeFormatter formatter =
    DateTimeFormatter.ofPattern("dd-MM-yyyy");

LocalDate result = LocalDate.parse(date, formatter);

System.out.println(result);

Output: 2026-12-22

187. Check whether a year is leap year

java

int year = 2024;

boolean result = Year.of(year).isLeap();

System.out.println(result);

Output: true

28. Optional coding questions

188. Use Optional to avoid NullPointerException

java

String name = null;

Optional<String> optional =
    Optional.ofNullable(name);

System.out.println(optional.orElse("Unknown"));

Output: Unknown

189. Use Optional ifPresent()

java

Optional<String> name = Optional.of("Java");

name.ifPresent(System.out::println);

Output: Java

190. Use Optional orElseThrow()

java

String name = null;

String result = Optional.ofNullable(name)
    .orElseThrow(() ->
        new RuntimeException("Name not found")
    );

Result: Throws RuntimeException with message Name not found.

29. Parallel Stream coding questions

191. Find the sum using parallelStream()

java

List<Integer> list =
    Arrays.asList(1, 2, 3, 4, 5);

int result = list.parallelStream()
    .mapToInt(Integer::intValue)
    .sum();

System.out.println(result);

Output: 15

192. Convert list to uppercase using parallelStream()

java

List<String> list =
    Arrays.asList("java", "spring", "sql");

List<String> result = list.parallelStream()
    .map(String::toUpperCase)
    .collect(Collectors.toList());

System.out.println(result);

Output: [JAVA, SPRING, SQL]

193. Find even numbers using parallelStream()

java

List<Integer> list =
    Arrays.asList(1, 2, 3, 4, 5, 6);

List<Integer> result = list.parallelStream()
    .filter(n -> n % 2 == 0)
    .collect(Collectors.toList());

System.out.println(result);

Output: [2, 4, 6]

194. Find maximum using parallelStream()

java

List<Integer> list =
    Arrays.asList(10, 50, 20, 80, 30);

int result = list.parallelStream()
    .max(Integer::compareTo)
    .orElse(0);

System.out.println(result);

Output: 80

30. Real-world interview coding questions

Assume the Employee class has id, name, department, salary, and age.

195. Find the employee with the salary closest to 50,000

java

Employee result = employees.stream()
    .min(Comparator.comparingDouble(
        e -> Math.abs(e.getSalary() - 50000)
    ))
    .orElse(null);

System.out.println(result.getName());

196. Find employees whose names have more than five characters

java

List<Employee> result = employees.stream()
    .filter(e -> e.getName().length() > 5)
    .collect(Collectors.toList());

System.out.println(result);

197. Find the department with the maximum average salary

java

Map.Entry<String, Double> result = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.averagingDouble(Employee::getSalary)
    ))
    .entrySet()
    .stream()
    .max(Map.Entry.comparingByValue())
    .orElse(null);

System.out.println(result);

198. Find the top three highest salaries in each department

java

Map<String, List<Double>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.collectingAndThen(
            Collectors.mapping(
                Employee::getSalary,
                Collectors.toList()
            ),
            salaries -> salaries.stream()
                .distinct()
                .sorted(Comparator.reverseOrder())
                .limit(3)
                .collect(Collectors.toList())
        )
    ));

System.out.println(result);

199. Find employees who have the same age

java

Map<Integer, List<Employee>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getAge
    ));

result.entrySet()
    .stream()
    .filter(e -> e.getValue().size() > 1)
    .forEach(e ->
        System.out.println("Age: " + e.getKey()
            + ", Employees: " +
            e.getValue().stream()
                .map(Employee::getName)
                .collect(Collectors.toList())
        )
    );

200. Find the second-highest-paid employee in each department

java

Map<String, Optional<Employee>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.collectingAndThen(
            Collectors.toList(),
            list -> list.stream()
                .sorted(
                    Comparator.comparingDouble(
                        Employee::getSalary
                    ).reversed()
                )
                .skip(1)
                .findFirst()
        )
    ));

System.out.println(result);

Note: This finds the second employee by salary. For the second distinct salary, add map(Employee::getSalary).distinct() and then find the matching employee.

Important Java 8 interview questions – Theory

Question | Answer
What is Java 8? | A major Java release introducing Lambda and Stream API.
What is a Lambda? | An anonymous function.
What is Stream API? | A way to process collections declaratively.
What is Optional? | A container that may or may not hold a value.
What is Predicate? | Takes an input and returns boolean.
What is Function? | Takes an input and returns an output.
What is Consumer? | Takes an input and returns no result.
What is Supplier? | Supplies a result without taking input.
What is flatMap? | Transforms and flattens nested streams.
What is parallelStream? | Processes stream elements in parallel.

Java 8 written test – Final practice

Java 8 final quiz

0/5 answers viewed

Q1. What is the output of Stream.of(1,2,3,4,5).filter(n -> n > 3).count()?

 Show answer

Q2. What is the output of Stream.of(1,2,3).map(n -> n * 2).collect(Collectors.toList())?

 Show answer

Q3. What is the difference between findFirst() and findAny()?

 Show answer

Q4. What happens if a stream is reused after a terminal operation?

 Show answer

Q5. Can we modify the original collection while processing its stream?

 Show answer

You have now completed 200 Java 8 coding questions!

The next useful preparation step is a complete Java 8 mock written test with 50 questions, including coding problems, MCQs, output prediction, and answers.

---

Let's start Java 8 Coding Questions – Set 8 (201–225). This set focuses on advanced coding problems commonly asked in experienced Java developer interviews.

31. Advanced String programs

201. Find the second most repeated character

java

String str = "programming";

Character result = str.chars()
    .mapToObj(c -> (char)c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ))
    .entrySet()
    .stream()
    .sorted(Map.Entry.<Character, Long>
        comparingByValue().reversed())
    .skip(1)
    .map(Map.Entry::getKey)
    .findFirst()
    .orElse(null);

System.out.println(result);

Output: r (ties may produce another character).

202. Find all permutations of a string

java

static void permutation(String str, String result) {
    if (str.length() == 0) {
        System.out.println(result);
        return;
    }

    for (int i = 0; i < str.length(); i++) {
        char ch = str.charAt(i);

        String remaining =
            str.substring(0, i) + str.substring(i + 1);

        permutation(remaining, result + ch);
    }
}

public static void main(String[] args) {
    permutation("ABC", "");
}

Output:

text

ABC
ACB
BAC
BCA
CAB
CBA

203. Find the longest palindrome substring

java

static String longestPalindrome(String s) {
    String result = "";

    for (int i = 0; i < s.length(); i++) {
        for (int j = i + 1; j <= s.length(); j++) {
            String sub = s.substring(i, j);

            if (sub.equals(
                new StringBuilder(sub).reverse().toString()
            ) && sub.length() > result.length()) {
                result = sub;
            }
        }
    }

    return result;
}

public static void main(String[] args) {
    System.out.println(longestPalindrome("babad"));
}

Output: bab (or aba).

204. Find the count of each word ignoring special characters

java

String str = "Java@Java#Spring!Spring";

Map<String, Long> result =
    Arrays.stream(str.toLowerCase()
        .split("[^a-z]+"))
    .filter(s -> !s.isEmpty())
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ));

System.out.println(result);

Output:

text

{java=2, spring=2}

205. Find the longest word starting with S

java

String str = "Spring Java SQL SpringBoot Security";

String result = Arrays.stream(str.split("\\s+"))
    .filter(s -> s.startsWith("S"))
    .max(Comparator.comparingInt(String::length))
    .orElse(null);

System.out.println(result);

Output: SpringBoot

32. Advanced Array programs

206. Move all zeros to the end

java

int[] arr = {0, 1, 0, 3, 12};

int[] result = IntStream.concat(
    Arrays.stream(arr).filter(n -> n != 0),
    Arrays.stream(arr).filter(n -> n == 0)
).toArray();

System.out.println(Arrays.toString(result));

Output: [1, 3, 12, 0, 0]

207. Find the second-smallest distinct number

java

List<Integer> list =
    Arrays.asList(10, 5, 20, 5, 30, 15);

Integer result = list.stream()
    .distinct()
    .sorted()
    .skip(1)
    .findFirst()
    .orElse(null);

System.out.println(result);

Output: 10

208. Find the missing numbers from 1 to 10

java

List<Integer> list =
    Arrays.asList(1, 2, 4, 6, 8, 10);

List<Integer> result = IntStream.rangeClosed(1, 10)
    .filter(n -> !list.contains(n))
    .boxed()
    .collect(Collectors.toList());

System.out.println(result);

Output: [3, 5, 7, 9]

209. Find pairs whose sum equals a target

java

int[] arr = {2, 4, 3, 5, 7, 8, 1};
int target = 9;

Set<String> result = new LinkedHashSet<>();

for (int i = 0; i < arr.length; i++) {
    for (int j = i + 1; j < arr.length; j++) {
        if (arr[i] + arr[j] == target) {
            result.add(arr[i] + "," + arr[j]);
        }
    }
}

System.out.println(result);

Output:

text

[2,7, 4,5, 8,1]

210. Find the maximum consecutive sum of three elements

java

int[] arr = {2, 1, 5, 1, 3, 2};

int k = 3;

int result = IntStream.rangeClosed(0, arr.length - k)
    .map(i -> arr[i] + arr[i+1] + arr[i+2])
    .max()
    .orElse(0);

System.out.println(result);

Output: 9

33. Advanced Stream API

211. Find the median of a list

java

List<Integer> list =
    Arrays.asList(10, 20, 30, 40, 50);

List<Integer> sorted = list.stream()
    .sorted()
    .collect(Collectors.toList());

int n = sorted.size();

double median = n % 2 == 0
    ? (sorted.get(n/2 - 1) + sorted.get(n/2)) / 2.0
    : sorted.get(n/2);

System.out.println(median);

Output: 30.0

212. Find the most frequent number

java

List<Integer> list =
    Arrays.asList(1, 2, 2, 3, 3, 3, 4);

Integer result = list.stream()
    .collect(Collectors.groupingBy(
        Function.identity(),
        Collectors.counting()
    ))
    .entrySet()
    .stream()
    .max(Map.Entry.comparingByValue())
    .map(Map.Entry::getKey)
    .orElse(null);

System.out.println(result);

Output: 3

213. Find the cumulative sum of numbers

java

List<Integer> list =
    Arrays.asList(1, 2, 3, 4, 5);

int[] sum = {0};

List<Integer> result = list.stream()
    .map(n -> sum[0] += n)
    .collect(Collectors.toList());

System.out.println(result);

Output: [1, 3, 6, 10, 15]

Note: This uses mutable state and is suitable only for sequential processing, not parallel streams.

214. Find the difference between maximum and minimum numbers

java

List<Integer> list =
    Arrays.asList(10, 30, 5, 80, 20);

IntSummaryStatistics stats = list.stream()
    .mapToInt(Integer::intValue)
    .summaryStatistics();

System.out.println(stats.getMax() - stats.getMin());

Output: 75

215. Convert a list of strings into a Map of string and length

java

List<String> list =
    Arrays.asList("Java", "Spring", "SQL");

Map<String, Integer> result = list.stream()
    .collect(Collectors.toMap(
        Function.identity(),
        String::length
    ));

System.out.println(result);

Output:

text

{Java=4, Spring=6, SQL=3}

34. Advanced Employee coding problems

Assume Employee contains id, name, department, salary, and age.

216. Find the third-highest-paid employee in each department

java

Map<String, List<Employee>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.collectingAndThen(
            Collectors.toList(),
            list -> list.stream()
                .sorted(
                    Comparator.comparingDouble(
                        Employee::getSalary
                    ).reversed()
                )
                .limit(3)
                .collect(Collectors.toList())
        )
    ));

result.forEach((department, list) -> {
    System.out.println(department);

    if (list.size() >= 3) {
        System.out.println(list.get(2).getName());
    }
});

Note: This finds the third employee by salary, not the third distinct salary.

217. Find the department having the youngest employee

java

String result = employees.stream()
    .min(Comparator.comparingInt(Employee::getAge))
    .map(Employee::getDepartment)
    .orElse(null);

System.out.println(result);

218. Find employees whose salary is greater than the overall average salary

java

double avg = employees.stream()
    .mapToDouble(Employee::getSalary)
    .average()
    .orElse(0);

List<Employee> result = employees.stream()
    .filter(e -> e.getSalary() > avg)
    .collect(Collectors.toList());

System.out.println(result);

219. Find department-wise employee names in alphabetical order

java

Map<String, List<String>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.mapping(
            Employee::getName,
            Collectors.collectingAndThen(
                Collectors.toList(),
                names -> names.stream()
                    .sorted()
                    .collect(Collectors.toList())
            )
        )
    ));

System.out.println(result);

220. Find the department with the highest-paid employee

java

String result = employees.stream()
    .max(Comparator.comparingDouble(Employee::getSalary))
    .map(Employee::getDepartment)
    .orElse(null);

System.out.println(result);

35. Java 8 tricky coding questions

221. What happens when filter() is used without a terminal operation?

java

Stream.of(1, 2, 3, 4)
    .filter(n -> {
        System.out.println(n);
        return n > 2;
    });

Output: No output.

Reason: Streams are lazy. Intermediate operations execute only when a terminal operation is invoked.

222. Find the output

java

List<Integer> list =
    Arrays.asList(1, 2, 3, 4, 5);

long count = list.stream()
    .peek(System.out::println)
    .filter(n -> n > 3)
    .count();

System.out.println(count);

Output:

text

1
2
3
4
5
2

223. Find the output of Optional

java

Optional<String> optional =
    Optional.of("Java");

System.out.println(
    optional.map(String::length).get()
);

Output: 4

224. Find the output of flatMap()

java

List<List<Integer>> list = Arrays.asList(
    Arrays.asList(1, 2),
    Arrays.asList(3, 4)
);

List<Integer> result = list.stream()
    .flatMap(Collection::stream)
    .collect(Collectors.toList());

System.out.println(result);

Output: [1, 2, 3, 4]

225. Find the output of limit() and skip()

java

List<Integer> list =
    Arrays.asList(10, 20, 30, 40, 50, 60);

List<Integer> result = list.stream()
    .skip(2)
    .limit(3)
    .collect(Collectors.toList());

System.out.println(result);

Output: [30, 40, 50]

Java 8 interview preparation checklist

Your preparation tracker

0%

[ ]String coding programs

[ ]Array and collection problems

[ ]Stream API map, filter and flatMap

[ ]Collectors groupingBy and partitioningBy

[ ]Employee-based coding questions

[ ]Lambda expressions

[ ]Functional interfaces

[ ]Optional class

[ ]Date and Time API

[ ]Parallel streams

[ ]Output-based questions

[ ]Complex sorting and grouping

0 of 12 topics completed

What should you practise next?

I recommend moving from individual coding questions to a full interview-style written test.

Next Set (226–250):

- Java 8 complex Stream API problems.
- Sorting and grouping employee data.
- Real-world scenario-based coding.
- Tricky output questions.
- Coding problems with complete solutions and outputs.

---

Let's continue with Java 8 Coding Questions – Set 9 (226–250). These questions cover advanced Stream API, real-time employee scenarios, tricky coding problems, and frequently asked interview programs.

36. Advanced Java 8 String coding

226. Find the first repeated character in a string

java

String str = "programming";

Set<Character> set = new HashSet<>();

Character result = str.chars()
    .mapToObj(c -> (char) c)
    .filter(c -> !set.add(c))
    .findFirst()
    .orElse(null);

System.out.println(result);

Output: r

227. Find the first non-repeated character

java

String str = "swiss";

Character result = str.chars()
    .mapToObj(c -> (char)c)
    .collect(Collectors.groupingBy(
        Function.identity(),
        LinkedHashMap::new,
        Collectors.counting()
    ))
    .entrySet().stream()
    .filter(e -> e.getValue() == 1)
    .map(Map.Entry::getKey)
    .findFirst()
    .orElse(null);

System.out.println(result);

Output: w

228. Reverse each word in a sentence

java

String str = "Java Spring Boot";

String result = Arrays.stream(str.split(" "))
    .map(s -> new StringBuilder(s).reverse().toString())
    .collect(Collectors.joining(" "));

System.out.println(result);

Output:

text

avaJ gnirpS tooB

229. Find the longest word in a sentence

java

String str = "Java is a powerful programming language";

String result = Arrays.stream(str.split("\\s+"))
    .max(Comparator.comparingInt(String::length))
    .orElse(null);

System.out.println(result);

Output: programming

230. Check whether two strings are anagrams

java

String s1 = "listen";
String s2 = "silent";

boolean result = s1.chars().sorted().boxed()
    .collect(Collectors.toList())
    .equals(
        s2.chars().sorted().boxed()
            .collect(Collectors.toList())
    );

System.out.println(result);

Output: true

37. Advanced Number coding questions

231. Find Armstrong numbers from a list

java

List<Integer> list =
    Arrays.asList(153, 370, 123, 371, 407);

List<Integer> result = list.stream()
    .filter(n -> {
        int digits = String.valueOf(n).length();

        int sum = String.valueOf(n).chars()
            .map(c -> c - '0')
            .map(d -> (int)Math.pow(d, digits))
            .sum();

        return sum == n;
    })
    .collect(Collectors.toList());

System.out.println(result);

Output: [153, 370, 371, 407]

232. Find factorial using IntStream

java

int n = 5;

int result = IntStream.rangeClosed(1, n)
    .reduce(1, (a, b) -> a * b);

System.out.println(result);

Output: 120

233. Generate Fibonacci series using Java 8

java

List<Integer> result = Stream.iterate(
        new int[]{0, 1},
        a -> new int[]{a[1], a[0] + a[1]}
    )
    .limit(10)
    .map(a -> a[0])
    .collect(Collectors.toList());

System.out.println(result);

Output:

text

[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]

234. Find prime numbers between 1 and 100

java

List<Integer> result = IntStream.rangeClosed(2, 100)
    .filter(n -> IntStream.rangeClosed(
        2, (int)Math.sqrt(n))
        .noneMatch(i -> n % i == 0))
    .boxed()
    .collect(Collectors.toList());

System.out.println(result);

Output:

text

[2, 3, 5, 7, 11, 13, 17, 19, 23, 29,
 31, 37, 41, 43, 47, 53, 59, 61, 67,
 71, 73, 79, 83, 89, 97]

235. Find the sum of digits of a number

java

int number = 12345;

int result = String.valueOf(number)
    .chars()
    .map(c -> c - '0')
    .sum();

System.out.println(result);

Output: 15

38. Collection and Stream API coding

236. Convert a list into a map

java

List<String> list =
    Arrays.asList("Java", "Spring", "SQL");

Map<String, Integer> result = list.stream()
    .collect(Collectors.toMap(
        Function.identity(),
        String::length
    ));

System.out.println(result);

Output:

text

{Java=4, Spring=6, SQL=3}

237. Merge two lists and remove duplicates

java

List<Integer> list1 =
    Arrays.asList(1, 2, 3, 4);

List<Integer> list2 =
    Arrays.asList(3, 4, 5, 6);

List<Integer> result = Stream.concat(
        list1.stream(),
        list2.stream()
    )
    .distinct()
    .collect(Collectors.toList());

System.out.println(result);

Output: [1, 2, 3, 4, 5, 6]

238. Sort a map by values

java

Map<String, Integer> map = new HashMap<>();

map.put("Java", 10);
map.put("Spring", 30);
map.put("SQL", 20);

Map<String, Integer> result = map.entrySet()
    .stream()
    .sorted(Map.Entry.comparingByValue())
    .collect(Collectors.toMap(
        Map.Entry::getKey,
        Map.Entry::getValue,
        (a, b) -> a,
        LinkedHashMap::new
    ));

System.out.println(result);

Output:

text

{Java=10, SQL=20, Spring=30}

239. Partition numbers into even and odd

java

List<Integer> list =
    Arrays.asList(1, 2, 3, 4, 5, 6);

Map<Boolean, List<Integer>> result =
    list.stream()
    .collect(Collectors.partitioningBy(
        n -> n % 2 == 0
    ));

System.out.println(result);

Output:

text

{false=[1, 3, 5], true=[2, 4, 6]}

240. Find the common elements between two lists

java

List<Integer> list1 =
    Arrays.asList(1, 2, 3, 4, 5);

List<Integer> list2 =
    Arrays.asList(3, 4, 5, 6, 7);

List<Integer> result = list1.stream()
    .filter(list2::contains)
    .distinct()
    .collect(Collectors.toList());

System.out.println(result);

Output: [3, 4, 5]

39. Real-time Employee coding questions

Assume Employee has id, name, department, salary, and age.

241. Find the highest-paid employee in each department

java

Map<String, Optional<Employee>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.maxBy(
            Comparator.comparingDouble(
                Employee::getSalary
            )
        )
    ));

System.out.println(result);

242. Find the average salary of each department

java

Map<String, Double> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.averagingDouble(
            Employee::getSalary
        )
    ));

System.out.println(result);

243. Find the department-wise employee count

java

Map<String, Long> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.counting()
    ));

System.out.println(result);

244. Find the second-highest distinct salary overall

java

Double result = employees.stream()
    .map(Employee::getSalary)
    .distinct()
    .sorted(Comparator.reverseOrder())
    .skip(1)
    .findFirst()
    .orElse(null);

System.out.println(result);

245. Find employees whose salary is greater than 1 lakh

java

List<Employee> result = employees.stream()
    .filter(e -> e.getSalary() > 100000)
    .collect(Collectors.toList());

System.out.println(result);

246. Find the youngest employee in each department

java

Map<String, Optional<Employee>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.minBy(
            Comparator.comparingInt(
                Employee::getAge
            )
        )
    ));

System.out.println(result);

247. Find the total salary of employees older than 30

java

double result = employees.stream()
    .filter(e -> e.getAge() > 30)
    .mapToDouble(Employee::getSalary)
    .sum();

System.out.println(result);

248. Sort employees by department and then salary descending

java

List<Employee> result = employees.stream()
    .sorted(
        Comparator.comparing(Employee::getDepartment)
            .thenComparing(
                Comparator.comparingDouble(
                    Employee::getSalary
                ).reversed()
            )
    )
    .collect(Collectors.toList());

System.out.println(result);

249. Find employees whose names are duplicated

java

Map<String, Long> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getName,
        Collectors.counting()
    ));

List<String> duplicates = result.entrySet()
    .stream()
    .filter(e -> e.getValue() > 1)
    .map(Map.Entry::getKey)
    .collect(Collectors.toList());

System.out.println(duplicates);

250. Find the top three distinct salaries in each department

java

Map<String, List<Double>> result =
    employees.stream()
    .collect(Collectors.groupingBy(
        Employee::getDepartment,
        Collectors.collectingAndThen(
            Collectors.mapping(
                Employee::getSalary,
                Collectors.toList()
            ),
            salaries -> salaries.stream()
                .distinct()
                .sorted(Comparator.reverseOrder())
                .limit(3)
                .collect(Collectors.toList())
        )
    ));

System.out.println(result);

Java 8 written test – 10 important questions

Java 8 interview quiz

0/10 viewed

Q1. What is the output of Stream.of(1,2,3,4).filter(n -> n % 2 == 0).map(n -> n * n).collect(Collectors.toList())?

 Show answer

Q2. Which Java 8 interface is used for a function that accepts two arguments and returns a result?

 Show answer

Q3. Can we use a local variable inside a Lambda expression?

 Show answer

Q4. What is the difference between Collection and Stream?

 Show answer

Q5. Which collector is used to calculate average salary?

 Show answer

Q6. What does peek() do?

 Show answer

Q7. What is the output of Optional.empty().orElse("Java")?

 Show answer

Q8. Can we have a default method in an interface in Java 8?

 Show answer

Q9. What is the purpose of flatMapToInt()?

 Show answer

Q10. What is the difference between sorted() and distinct()?

 Show answer

Next set (251–275)

- Java 8 advanced scenario-based coding.
- Complex employee Stream API questions.
- HashMap and ArrayList coding programs.
- Java 8 MCQs with explanations.
- Tricky output-based interview questions.


---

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

---

Can we override a static method?
Answer:

No. Static methods cannot be overridden because they belong to the class rather than being dynamically dispatched through an object.

However, a subclass can declare a static method with the same signature. This is called method hiding.

---
What is bytecode in Java?
Answer:

Bytecode is an intermediate representation generated by the Java compiler.

Java source code has .java extension.

Compiled bytecode has .class extension.

JVM executes the bytecode.

Example:

java
javac Demo.java
java Demo

---
