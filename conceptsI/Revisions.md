Absolutely. Here are some **tricky Java 8 string-based programming problems** commonly useful for interviews, with solutions.

 ## 1\. First non-repeated character

 **Input:** `"swiss"`\
 **Output:** `w`

```
import java.util.*;
import java.util.function.Function;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        String str = "swiss";

        Character result = str.chars()
                .mapToObj(c -> (char) c)
                .collect(Collectors.groupingBy(
                        Function.identity(),
                        LinkedHashMap::new,
                        Collectors.counting()))
                .entrySet()
                .stream()
                .filter(e -> e.getValue() == 1)
                .map(Map.Entry::getKey)
                .findFirst()
                .orElse(null);

        System.out.println(result);
    }
}
```

---

 ## 2\. Find duplicate characters

 **Input:** `"programming"`\
 **Output:** `r, g, m`

```
String str = "programming";

str.chars()
   .mapToObj(c -> (char) c)
   .collect(Collectors.groupingBy(
       Function.identity(),
       LinkedHashMap::new,
       Collectors.counting()))
   .entrySet()
   .stream()
   .filter(e -> e.getValue() > 1)
   .forEach(e -> System.out.println(e.getKey() + " = " + e.getValue()));
```

---

 ## 3\. Check whether two strings are anagrams

 **Input:** `"listen"`, `"silent"`\
 **Output:** `true`

```
String s1 = "listen";
String s2 = "silent";

boolean result = s1.chars().sorted().boxed().collect(Collectors.toList())
        .equals(s2.chars().sorted().boxed().collect(Collectors.toList()));

System.out.println(result);
```

 ### Tricky point

 `"Listen"` and `"silent"` should usually be considered anagrams too, so use:

```
boolean result = s1.toLowerCase()
        .chars()
        .sorted()
        .boxed()
        .collect(Collectors.toList())
        .equals(
            s2.toLowerCase()
              .chars()
              .sorted()
              .boxed()
              .collect(Collectors.toList())
        );
```

---

 ## 4\. Reverse each word without changing word order

 **Input:**

```
Java is tricky
```

 **Output:**

```
avaJ si ykcirT
```

```
String str = "Java is tricky";

String result = Arrays.stream(str.split(" "))
        .map(word -> new StringBuilder(word).reverse().toString())
        .collect(Collectors.joining(" "));

System.out.println(result);
```

---

 ## 5\. Find the longest word

 **Input:**

```
"Java programming is interesting"
```

 **Output:**

```
programming
```

```
String str = "Java programming is interesting";

String result = Arrays.stream(str.split("\\s+"))
        .max(Comparator.comparingInt(String::length))
        .orElse("");

System.out.println(result);
```

---

 ## 6\. Count occurrence of each character

 **Input:**

```
"hello"
```

 **Output:**

```
h = 1
e = 1
l = 2
o = 1
```

```
String str = "hello";

Map<Character, Long> result = str.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                LinkedHashMap::new,
                Collectors.counting()));

System.out.println(result);
```

---

 ## 7\. Remove duplicate characters

 **Input:**

```
"programming"
```

 **Output:**

```
progamin
```

```
String str = "programming";

String result = str.chars()
        .mapToObj(c -> String.valueOf((char) c))
        .distinct()
        .collect(Collectors.joining());

System.out.println(result);
```

---

 ## 8\. Check palindrome

 **Input:** `"madam"`\
 **Output:** `true`

```
String str = "madam";

boolean result = str.equals(
        new StringBuilder(str).reverse().toString()
);

System.out.println(result);
```

 ### Tricky version

 Ignore spaces, punctuation and case:

```
String str = "A man, a plan, a canal: Panama";

String cleaned = str.replaceAll("[^a-zA-Z0-9]", "")
                   .toLowerCase();

boolean result = cleaned.equals(
        new StringBuilder(cleaned).reverse().toString()
);

System.out.println(result);
```

---

 ## 9\. Find the second most frequent character

 **Input:**

```
"mississippi"
```

```
String str = "mississippi";

Character result = str.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                Collectors.counting()))
        .entrySet()
        .stream()
        .sorted(Map.Entry.<Character, Long>comparingByValue().reversed())
        .skip(1)
        .map(Map.Entry::getKey)
        .findFirst()
        .orElse(null);

System.out.println(result);
```

---

 ## 10\. Find the first repeated character

 **Input:**

```
"swiss"
```

 **Output:**

```
s
```

```
String str = "swiss";

Set<Character> set = new HashSet<>();

Character result = str.chars()
        .mapToObj(c -> (char) c)
        .filter(c -> !set.add(c))
        .findFirst()
        .orElse(null);

System.out.println(result);
```

---

 ## 11\. Remove all duplicate words

 **Input:**

```
"Java is Java and Java is powerful"
```

 **Output:**

```
Java is and powerful
```

```
String str = "Java is Java and Java is powerful";

String result = Arrays.stream(str.split("\\s+"))
        .distinct()
        .collect(Collectors.joining(" "));

System.out.println(result);
```

---

 ## 12\. Find duplicate words

```
String str = "Java is Java and Java is powerful";

Set<String> duplicates = Arrays.stream(str.split("\\s+"))
        .collect(Collectors.groupingBy(
                Function.identity(),
                LinkedHashMap::new,
                Collectors.counting()))
        .entrySet()
        .stream()
        .filter(e -> e.getValue() > 1)
        .map(Map.Entry::getKey)
        .collect(Collectors.toCollection(LinkedHashSet::new));

System.out.println(duplicates);
```

 Output:

```
[Java, is]
```

---

 ### 🔥 Particularly tricky interview questions

 If you're preparing for a **Java 8 interview**, I'd focus especially on these:

 1. **First non-repeated character**
2. **First repeated character**
3. **Second most frequent character**
4. **Anagram without sorting**
5. **Longest substring without repeating characters**
6. **Longest palindromic substring**
7. **Remove duplicate characters while preserving order**
8. **Find duplicate words in a sentence**
9. **Character frequency using Java 8 Streams**
10. **Reverse words while preserving spaces**
11. **Find the character with maximum frequency**
12. **Group strings that are anagrams**
13. **Count vowels/consonants using Streams**
14. **Check if one string is a rotation of another**
15. **Find all substrings of a string**

 If you want, I can also give you **20 very tricky Java 8 String coding interview questions with input/output and solutions**, ranging from **easy → medium → hard**, including questions frequently asked in service/product-company interviews.

Yes. If you want **string problems using `Map` with time/space complexity**, these are especially good for Java 8 interviews.

 ## 1\. First non-repeated character — `O(n)`

```
String str = "swiss";

Map<Character, Integer> map = new LinkedHashMap<>();

for (char c : str.toCharArray()) {
    map.put(c, map.getOrDefault(c, 0) + 1);
}

for (char c : str.toCharArray()) {
    if (map.get(c) == 1) {
        System.out.println(c);
        break;
    }
}
```

 **Output:** `w`

 **Complexity:**

 - Time: **O(n)**
- Space: **O(k)**, where `k` = number of distinct characters

---

 ## 2\. First repeated character — `O(n)`

```
String str = "swiss";

Map<Character, Integer> map = new HashMap<>();

for (char c : str.toCharArray()) {
    if (map.containsKey(c)) {
        System.out.println(c);
        break;
    }
    map.put(c, 1);
}
```

 **Output:** `s`

 **Complexity:**

 - Time: **O(n)** average
- Space: **O(k)**

 ### Why is this tricky?

 You don't need to count every character. The moment you see a character already present in the map, you have your answer.

---

 ## 3\. Character with maximum frequency — `O(n)`

```
String str = "programming";

Map<Character, Integer> map = new HashMap<>();

for (char c : str.toCharArray()) {
    map.put(c, map.getOrDefault(c, 0) + 1);
}

char maxChar = 0;
int maxCount = 0;

for (Map.Entry<Character, Integer> entry : map.entrySet()) {
    if (entry.getValue() > maxCount) {
        maxCount = entry.getValue();
        maxChar = entry.getKey();
    }
}

System.out.println(maxChar + " = " + maxCount);
```

 **Output:**

```
r = 2
```

 **Complexity:**

 - Time: **O(n)**
- Space: **O(k)**

---

 ## 4\. Check if two strings are anagrams using Map — `O(n)`

 Instead of sorting the strings, use a frequency map.

```
String s1 = "listen";
String s2 = "silent";

if (s1.length() != s2.length()) {
    System.out.println(false);
    return;
}

Map<Character, Integer> map = new HashMap<>();

for (char c : s1.toCharArray()) {
    map.put(c, map.getOrDefault(c, 0) + 1);
}

for (char c : s2.toCharArray()) {
    if (!map.containsKey(c)) {
        System.out.println(false);
        return;
    }

    map.put(c, map.get(c) - 1);

    if (map.get(c) == 0) {
        map.remove(c);
    }
}

System.out.println(map.isEmpty());
```

 **Output:** `true`

 **Complexity:**

 - Time: **O(n)** average
- Space: **O(k)**

 This is better than a sorting approach of **O(n log n)**.

---

 ## 5\. Find duplicate characters — `O(n)`

```
String str = "programming";

Map<Character, Integer> map = new HashMap<>();

for (char c : str.toCharArray()) {
    map.put(c, map.getOrDefault(c, 0) + 1);
}

for (Map.Entry<Character, Integer> entry : map.entrySet()) {
    if (entry.getValue() > 1) {
        System.out.println(entry.getKey());
    }
}
```

 **Output:**

```
r
g
m
```

 **Complexity:**

 - Time: **O(n)**
- Space: **O(k)**

---

 ## 6\. Find duplicate words — `O(n)`

```
String str = "java is easy java is powerful";

Map<String, Integer> map = new HashMap<>();

for (String word : str.split(" ")) {
    map.put(word, map.getOrDefault(word, 0) + 1);
}

for (Map.Entry<String, Integer> entry : map.entrySet()) {
    if (entry.getValue() > 1) {
        System.out.println(entry.getKey());
    }
}
```

 **Output:**

```
java
is
```

---

 ## 🔥 Important Map complexity

 For `HashMap`:

 | Operation | Average | Worst case |
| --- | --- | --- |
| `put()` | O(1) | O(log n) |
| `get()` | O(1) | O(log n) |
| `containsKey()` | O(1) | O(log n) |
| `remove()` | O(1) | O(log n) |

In **Java 8**, heavily-colliding hash buckets can be treeified, giving the `O(log n)` worst-case behavior under the relevant conditions.

 ### Interview tip

 When explaining a Map solution, say:

 > **"We traverse the string once and maintain character frequencies in a HashMap. HashMap operations are O(1) average, so overall time complexity is O(n), with O(k) auxiliary space for distinct characters."**

 If you're specifically looking for **tricky Map-based String problems where nested loops can be reduced from O(n²) to O(n)**, I can give you a set of those—the most interview-useful type.

Yes — if you mean **using Java 8 `IntStream` \+ `Map`**, here are some tricky String programs.

 ## 1\. Character frequency using `IntStream`

```
String str = "programming";

Map<Character, Long> map = str.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                LinkedHashMap::new,
                Collectors.counting()));

System.out.println(map);
```

 Output:

```
{p=1, r=2, o=1, g=2, a=1, m=2, i=1, n=1}
```

 **Complexity:**

 - Time: **O(n)** average
- Space: **O(k)**

---

 ## 2\. First non-repeated character using `IntStream`

```
String str = "swiss";

Character result = str.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                LinkedHashMap::new,
                Collectors.counting()))
        .entrySet()
        .stream()
        .filter(e -> e.getValue() == 1)
        .map(Map.Entry::getKey)
        .findFirst()
        .orElse(null);

System.out.println(result);
```

 Output:

```
w
```

 ### Why `LinkedHashMap`?

 Because we need to preserve the **original character order**.

 With a normal `HashMap`, you shouldn't rely on iteration order.

---

 ## 3\. First repeated character using `IntStream`

```
String str = "swiss";

Set<Character> set = new HashSet<>();

Character result = str.chars()
        .mapToObj(c -> (char) c)
        .filter(c -> !set.add(c))
        .findFirst()
        .orElse(null);

System.out.println(result);
```

 Output:

```
s
```

 **Complexity:**

 - Time: **O(n)** average
- Space: **O(k)**

 This is a nice interview question because you don't need a frequency map.

---

 ## 4\. Duplicate characters using `IntStream + Map`

```
String str = "programming";

str.chars()
   .mapToObj(c -> (char) c)
   .collect(Collectors.groupingBy(
       Function.identity(),
       LinkedHashMap::new,
       Collectors.counting()))
   .entrySet()
   .stream()
   .filter(e -> e.getValue() > 1)
   .forEach(e -> System.out.println(e.getKey()));
```

 Output:

```
r
g
m
```

---

 ## 5\. Maximum occurring character

```
String str = "programming";

Character result = str.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                Collectors.counting()))
        .entrySet()
        .stream()
        .max(Map.Entry.comparingByValue())
        .map(Map.Entry::getKey)
        .orElse(null);

System.out.println(result);
```

 Output could be:

```
r
```

 Here `r`, `g`, and `m` all occur twice, so **if there is a tie, the exact result should not be relied upon with `HashMap`**. Use `LinkedHashMap` if you want the first occurring maximum.

---

 ### 🔥 Most important `IntStream` pattern

 Remember this:

```
str.chars()
   .mapToObj(c -> (char) c)
   .collect(Collectors.groupingBy(
       Function.identity(),
       LinkedHashMap::new,
       Collectors.counting()));
```

 It converts:

 **String → IntStream → Character Stream → Map\<Character, Long\>**

 And the typical complexity is:

 **Time = O(n)**\
 **Space = O(k)**

 where `n` = string length and `k` = distinct characters.


Yes — this is a good **String + `IntStream` \+ index-based** interview problem.

 ### Problem

 Given:

```
Input: a,b$c
```

 Reverse/permutate only the **letters**, while special characters stay at their original indexes.

 Expected:

```
Output: c,b$a
```

 For example:

```
Input: a1b@c#d
Output: d1c@b#a
```

 The special characters (`1`, `@`, `#`) remain at exactly the same indexes.

 ## Java 8 — Using `IntStream`

```
String str = "a1b@c#d";

char[] result = str.toCharArray();

String letters = str.chars()
        .filter(Character::isLetter)
        .mapToObj(c -> String.valueOf((char) c))
        .collect(Collectors.joining());

String reversed = new StringBuilder(letters)
        .reverse()
        .toString();

IntStream.range(0, str.length())
        .filter(i -> Character.isLetter(str.charAt(i)))
        .forEach(i -> result[i] = reversed.charAt(
                IntStream.range(0, str.length())
                        .filter(j -> Character.isLetter(str.charAt(j)))
                        .toArray()[IntStream.range(0, str.length())
                                .filter(k -> Character.isLetter(str.charAt(k)))
                                .toArray().length - 1]
        ));
```

 However, **don't use the above nested-stream approach in an interview** because it unnecessarily increases complexity.

 ### Better solution

```
String str = "a1b@c#d";

char[] result = str.toCharArray();

char[] letters = str.chars()
        .filter(Character::isLetter)
        .mapToObj(c -> (char) c)
        .collect(Collectors.collectingAndThen(
                Collectors.toList(),
                list -> {
                    char[] arr = new char[list.size()];
                    for (int i = 0; i < list.size(); i++) {
                        arr[i] = list.get(i);
                    }
                    return arr;
                }));

int index = letters.length - 1;

for (int i = 0; i < result.length; i++) {
    if (Character.isLetter(result[i])) {
        result[i] = letters[index--];
    }
}

System.out.println(new String(result));
```

 Output:

```
d1c@b#a
```

 ## Cleaner interview solution

 Actually, the **best solution is two pointers**, because you don't need a `Map` or `Stream`:

```
String str = "a1b@c#d";

char[] arr = str.toCharArray();

int left = 0;
int right = arr.length - 1;

while (left < right) {

    if (!Character.isLetter(arr[left])) {
        left++;
    } else if (!Character.isLetter(arr[right])) {
        right--;
    } else {
        char temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;

        left++;
        right--;
    }
}

System.out.println(new String(arr));
```

 Output:

```
d1c@b#a
```

 **Complexity:**

 - Time: **O(n)**
- Space: **O(n)** because of the character array
- No nested loops
- Special characters remain at their original positions.

 This is the version I'd recommend giving in an interview.

Absolutely. If your goal is to **master Java 8 Stream + `map()` \+ `Map` logic**, I’d recommend practicing problems in increasing difficulty rather than memorizing syntax.

 Below is a **30-problem progression**, with the key logic and expected complexity.

 ## Level 1 — Basic `map()` / `IntStream`

 | # | Problem | Main concept | Complexity |
| --- | --- | --- | --- |
| 1 | Convert String to uppercase | `map()` | O(n) |
| 2 | Square numbers | `map()` | O(n) |
| 3 | Extract character ASCII values | `chars().map()` | O(n) |
| 4 | Count vowels | `filter()` \+ `count()` | O(n) |
| 5 | Reverse a String | `mapToObj()` | O(n) |
| 6 | Remove spaces | `filter()` | O(n) |
| 7 | Count digits | `filter()` | O(n) |
| 8 | Find maximum character | `max()` | O(n) |

### Example

```
String str = "Java8";

int sum = str.chars()
        .map(c -> c)
        .sum();

System.out.println(sum);
```

---

 # Level 2 — `Stream + Map`

 These are the most important for interviews.

 ### 9\. Character frequency

```
String str = "programming";

Map<Character, Long> result =
        str.chars()
           .mapToObj(c -> (char)c)
           .collect(Collectors.groupingBy(
                   Function.identity(),
                   Collectors.counting()));
```

 **Complexity:** O(n)

---

 ### 10\. Character frequency preserving order

```
Map<Character, Long> result =
        str.chars()
           .mapToObj(c -> (char)c)
           .collect(Collectors.groupingBy(
                   Function.identity(),
                   LinkedHashMap::new,
                   Collectors.counting()));
```

 **Complexity:** O(n)

 **Trick:** Why `LinkedHashMap` instead of `HashMap`?

 Because we need insertion order.

---

 ### 11\. First non-repeated character

```
Character result =
        str.chars()
           .mapToObj(c -> (char)c)
           .collect(Collectors.groupingBy(
                   Function.identity(),
                   LinkedHashMap::new,
                   Collectors.counting()))
           .entrySet()
           .stream()
           .filter(e -> e.getValue() == 1)
           .map(Map.Entry::getKey)
           .findFirst()
           .orElse(null);
```

 **Complexity:** O(n)

---

 ### 12\. First repeated character

```
Set<Character> set = new HashSet<>();

Character result =
        str.chars()
           .mapToObj(c -> (char)c)
           .filter(c -> !set.add(c))
           .findFirst()
           .orElse(null);
```

 **Complexity:** O(n) average.

---

 ### 13\. Maximum occurring character

```
Character result =
        str.chars()
           .mapToObj(c -> (char)c)
           .collect(Collectors.groupingBy(
                   Function.identity(),
                   Collectors.counting()))
           .entrySet()
           .stream()
           .max(Map.Entry.comparingByValue())
           .map(Map.Entry::getKey)
           .orElse(null);
```

 **Complexity:** O(n + k)

 where `k` = distinct characters.

---

 # Level 3 — Tricky String problems

 ### 14\. Remove duplicate characters while preserving order

```
String result = str.chars()
        .mapToObj(c -> String.valueOf((char)c))
        .distinct()
        .collect(Collectors.joining());
```

 **Complexity:** O(n) average\
 **Space:** O(k)

---

 ### 15\. Find duplicate characters

```
str.chars()
   .mapToObj(c -> (char)c)
   .collect(Collectors.groupingBy(
       Function.identity(),
       LinkedHashMap::new,
       Collectors.counting()))
   .entrySet()
   .stream()
   .filter(e -> e.getValue() > 1)
   .forEach(System.out::println);
```

 **Complexity:** O(n)

---

 ### 16\. Find second highest frequency character

 Example:

```
programming
```

 Frequency:

```
r = 2
g = 2
m = 2
```

 The tricky part is deciding what **second highest** means when there are ties.

 **Complexity:** O(n + k log k)

 Can be improved to **O(n + k)** using a single-pass maximum/second-maximum strategy.

---

 ### 17\. Find longest word

```
String result = Arrays.stream(str.split("\\s+"))
        .max(Comparator.comparingInt(String::length))
        .orElse("");
```

 **Complexity:** O(n)

---

 ### 18\. Find duplicate words

```
Map<String, Long> result =
        Arrays.stream(str.split("\\s+"))
              .collect(Collectors.groupingBy(
                      Function.identity(),
                      Collectors.counting()));
```

 Then:

```
result.entrySet()
      .stream()
      .filter(e -> e.getValue() > 1)
      .forEach(System.out::println);
```

 **Complexity:** O(n)

---

 # Level 4 — `Map` \+ `Stream` interview problems

 ### 19\. Anagram using Map

```
listen
silent
```

 Expected:

```
true
```

 Use:

```
Map<Character, Integer>
```

 instead of sorting.

 **Complexity:** O(n)

 This is better than sorting:

```
O(n log n)
```

---

 ### 20\. Group anagrams

 Input:

```
["eat", "tea", "tan", "ate", "nat", "bat"]
```

 Output:

```
[
 [eat, tea, ate],
 [tan, nat],
 [bat]
]
```

 Use:

```
Map<String, List<String>>
```

 The key can be the sorted version of each word.

 Typical complexity:

 **O(n × m log m)**

 where:

 - `n` = number of words
- `m` = average word length

---

 ### 21\. Find common characters between two strings

```
"programming"
"gaming"
```

 Output:

```
g
a
m
i
n
```

 Use frequency `Map`.

 **Complexity:** O(n + m)

---

 ### 22\. Find characters present exactly twice

```
Map<Character, Long>
```

 Then:

```
.filter(e -> e.getValue() == 2)
```

 **Complexity:** O(n)

---

 ### 23\. Find the character with minimum frequency

 Same frequency-map pattern.

 **Complexity:** O(n + k)

---

 # Level 5 — Index-based tricky problems

 These are especially useful because they combine **Stream + index + String logic**.

 ### 24\. Reverse only alphabets

 Input:

```
a1b@c#d
```

 Output:

```
d1c@b#a
```

 Special characters stay at their indexes.

 **Best algorithm:** Two pointers\
 **Complexity:** O(n)

---

 ### 25\. Reverse only vowels

 Input:

```
hello
```

 Output:

```
holle
```

 Use:

```
Set<Character> vowels
```

 and two pointers.

 **Complexity:** O(n)

---

 ### 26\. Replace characters based on index

 Example:

```
abcdef
```

 Replace characters at even indexes:

```
AbCdEf
```

 Using:

```
IntStream.range(0, str.length())
```

 **Complexity:** O(n)

---

 ### 27\. Find character at every prime index

 For:

```
abcdefghij
```

 Prime indexes:

```
2, 3, 5, 7
```

 Output:

```
c d f h
```

 **Complexity:** approximately O(n√n) with a naïve prime check.

 Can be improved with a sieve.

---

 # Level 6 — Hard

 ### 28\. Longest substring without repeating characters

 Input:

```
abcabcbb
```

 Output:

```
abc
```

 The important concept is:

```
Sliding Window + Map
```

 **Complexity:**

```
Time = O(n)
Space = O(k)
```

 This is much better than a brute-force O(n²) solution.

---

 ### 29\. First character whose frequency is greater than 1

 Input:

```
abcdabc
```

 Output:

```
a
```

 You need to preserve the original ordering.

 **Complexity:** O(n)

---

 ### 30\. Find the longest substring containing exactly K distinct characters

 Example:

```
String = "aabacbebebe"
K = 3
```

 Output:

```
"cbebebe"
```

 Concept:

```
Sliding Window + HashMap
```

 **Complexity:**

```
Time = O(n)
Space = O(k)
```

---

 # 🔥 Complexity Cheat Sheet

 When practicing, try to identify the complexity **before writing the code**.

 | Approach | Typical complexity |
| --- | --- |
| One `stream()` traversal | O(n) |
| `IntStream.range()` | O(n) |
| `HashMap` lookup | O(1) average |
| `HashMap` insertion | O(1) average |
| `TreeMap` lookup | O(log n) |
| Sorting | O(n log n) |
| Nested streams | Usually O(n²) |
| `distinct()` | O(n) average |
| `groupingBy()` | O(n) average |
| Sliding window \+ Map | O(n) |
| Two pointers | O(n) |
| Brute-force substring | O(n²) or O(n³), depending on implementation |

## 🎯 Best practice sequence

 If your target is **Java 8 interview preparation**, solve these in this order:

 1. Character frequency
2. First non-repeated character
3. First repeated character
4. Duplicate characters
5. Maximum frequency character
6. Second maximum frequency
7. Remove duplicates preserving order
8. Duplicate words
9. Anagram
10. Group anagrams
11. Common characters
12. Reverse characters while preserving special-character indexes
13. Reverse vowels
14. Index-based character manipulation
15. Longest substring without repeating characters
16. Longest substring with K distinct characters

 The important skill isn't just writing `map()`. For each problem, ask yourself:

 **"Can I solve this in O(n), or am I accidentally creating O(n²) with another stream inside my stream?"**

 That distinction is what makes these problems genuinely useful for Java 8 interviews.

Yes. For **Java 8 Stream \+ `IntStream` \+ `Map`**, array-based problems are excellent for understanding both **logic and complexity**.

 Here is a structured practice set from easy → tricky → hard.

 ## Level 1 — Basic Array + IntStream

 ### 1\. Find sum of array

```
int[] arr = {10, 20, 30, 40, 50};

int sum = IntStream.of(arr).sum();

System.out.println(sum);
```

 **Complexity:** O(n)

---

 ### 2\. Find maximum

```
int max = IntStream.of(arr).max().orElse(0);
```

 **Complexity:** O(n)

---

 ### 3\. Find minimum

```
int min = IntStream.of(arr).min().orElse(0);
```

 **Complexity:** O(n)

---

 ### 4\. Count even numbers

```
long count = IntStream.of(arr)
        .filter(n -> n % 2 == 0)
        .count();
```

 **Complexity:** O(n)

---

 ### 5\. Square every element

```
int[] result = IntStream.of(arr)
        .map(n -> n * n)
        .toArray();
```

 **Complexity:** O(n)

---

 # Level 2 — Array + Map

 ### 6\. Find frequency of each number

 Input:

```
{1, 2, 2, 3, 3, 3, 4}
```

 Output:

```
1=1
2=2
3=3
4=1
```

```
Map<Integer, Long> map =
        IntStream.of(arr)
                .boxed()
                .collect(Collectors.groupingBy(
                        Function.identity(),
                        LinkedHashMap::new,
                        Collectors.counting()));

System.out.println(map);
```

 **Complexity:** O(n) average.

---

 ### 7\. Find duplicate numbers

```
Map<Integer, Long> map =
        IntStream.of(arr)
                .boxed()
                .collect(Collectors.groupingBy(
                        Function.identity(),
                        Collectors.counting()));

map.entrySet()
   .stream()
   .filter(e -> e.getValue() > 1)
   .forEach(e -> System.out.println(e.getKey()));
```

 **Complexity:** O(n)

---

 ### 8\. Find first non-repeated number

 Input:

```
{4, 5, 1, 2, 1, 4, 5}
```

 Output:

```
2
```

```
Map<Integer, Long> map =
        IntStream.of(arr)
                .boxed()
                .collect(Collectors.groupingBy(
                        Function.identity(),
                        LinkedHashMap::new,
                        Collectors.counting()));

Integer result = IntStream.of(arr)
        .boxed()
        .filter(n -> map.get(n) == 1)
        .findFirst()
        .orElse(null);
```

 **Complexity:** O(n)

---

 # Level 3 — Tricky Array Problems

 ### 9\. Find second largest number

```
int secondLargest = IntStream.of(arr)
        .distinct()
        .boxed()
        .sorted(Comparator.reverseOrder())
        .skip(1)
        .findFirst()
        .orElseThrow();

System.out.println(secondLargest);
```

 **Complexity:** O(n log n)

 ### Interview challenge

 Can you do it in **O(n)** without sorting?

 Yes — maintain:

```
largest
secondLargest
```

---

 ### 10\. Find second smallest

```
int secondSmallest = IntStream.of(arr)
        .distinct()
        .boxed()
        .sorted()
        .skip(1)
        .findFirst()
        .orElseThrow();
```

 **Complexity:** O(n log n)

---

 ### 11\. Find maximum occurring number

```
Integer result =
        IntStream.of(arr)
                .boxed()
                .collect(Collectors.groupingBy(
                        Function.identity(),
                        Collectors.counting()))
                .entrySet()
                .stream()
                .max(Map.Entry.comparingByValue())
                .map(Map.Entry::getKey)
                .orElse(null);
```

 **Complexity:** O(n)

---

 ### 12\. Find number occurring exactly twice

```
IntStream.of(arr)
        .boxed()
        .collect(Collectors.groupingBy(
                Function.identity(),
                Collectors.counting()))
        .entrySet()
        .stream()
        .filter(e -> e.getValue() == 2)
        .map(Map.Entry::getKey)
        .forEach(System.out::println);
```

 **Complexity:** O(n)

---

 # Level 4 — Index-based Array Problems

 These are very good for interviews.

 ### 13\. Print elements at even indexes

```
IntStream.range(0, arr.length)
        .filter(i -> i % 2 == 0)
        .map(i -> arr[i])
        .forEach(System.out::println);
```

 **Complexity:** O(n)

---

 ### 14\. Print elements at odd indexes

```
IntStream.range(0, arr.length)
        .filter(i -> i % 2 != 0)
        .map(i -> arr[i])
        .forEach(System.out::println);
```

---

 ### 15\. Reverse array using indexes

```
int[] result = IntStream.range(0, arr.length)
        .map(i -> arr[arr.length - 1 - i])
        .toArray();
```

 Example:

```
Input : {1,2,3,4,5}
Output : {5,4,3,2,1}
```

 **Complexity:** O(n)

---

 # Level 5 — Very Tricky

 ### 16\. Find missing number

 Input:

```
{1, 2, 3, 5, 6}
```

 Expected:

```
4
```

 If numbers are from `1` to `n`:

```
int n = 6;

int expected = IntStream.rangeClosed(1, n).sum();

int actual = IntStream.of(arr).sum();

System.out.println(expected - actual);
```

 **Complexity:** O(n)

 **Space:** O(1)

---

 ### 17\. Find two numbers whose sum equals target

 Input:

```
{2, 7, 11, 15}
target = 9
```

 Expected:

```
2 + 7
```

 The best approach is:

```
HashMap + one pass
```

 **Complexity:** O(n) average.

 This is much better than nested loops:

```
O(n²)
```

---

 ### 18\. Find common elements between two arrays

```
A = {1,2,3,4,5}
B = {3,4,5,6,7}
```

 Output:

```
3,4,5
```

 Using a `Set`:

```
Set<Integer> set = IntStream.of(a)
        .boxed()
        .collect(Collectors.toSet());

IntStream.of(b)
        .distinct()
        .filter(set::contains)
        .forEach(System.out::println);
```

 **Complexity:** O(n + m) average.

---

 # Level 6 — Hard Array + Map

 ### 19\. Find longest consecutive sequence

 Input:

```
{100, 4, 200, 1, 3, 2}
```

 Output:

```
4
```

 Because:

```
1, 2, 3, 4
```

 Best approach:

```
HashSet
```

 **Complexity:** O(n) average.

---

 ### 20\. Find subarray with given sum

 Input:

```
{1, 2, 3, 7, 5}
target = 12
```

 Output:

```
{2,3,7}
```

 Best approach:

```
Prefix Sum + HashMap
```

 **Complexity:** O(n)

 This is a **very important interview problem**.

---

 ### 21\. Find maximum subarray sum

 Input:

```
{-2,1,-3,4,-1,2,1,-5,4}
```

 Output:

```
6
```

 Because:

```
4 + (-1) + 2 + 1 = 6
```

 Use **Kadane's Algorithm**.

 **Complexity:** O(n)\
 **Space:** O(1)

---

 ### 22\. Find all pairs with given sum

 Input:

```
{2,4,3,5,7,8,9}
target = 7
```

 Output:

```
2,5
4,3
```

 Use:

```
HashMap / HashSet
```

 **Complexity:** O(n) average.

---

 # 🔥 10 problems I'd prioritize

 If you're preparing for interviews, practice these first:

 1. **Frequency of elements using `groupingBy()`**
2. **Duplicate elements**
3. **First non-repeated element**
4. **Second largest without sorting**
5. **Missing number**
6. **Two Sum using HashMap**
7. **Common elements in two arrays**
8. **Longest consecutive sequence**
9. **Subarray with given sum**
10. **Maximum subarray sum**

 And for each one, force yourself to answer these three questions:

 > **1\. Can I solve it with `IntStream`?**\
> **2\. Am I accidentally creating O(n²)?**\
> **3\. Can `Map`/`Set` reduce it to O(n)?**

 That's the best way to build actual Java 8 problem-solving skill rather than just learning Stream syntax.

Yes. If you're preparing for **LeetCode-style Java 8 interviews**, I recommend combining **arrays + strings + HashMap/HashSet + two pointers \+ sliding window + `IntStream`**.

 Here is a good progression of **30 problems**, from easy to hard.

 ## 🟢 Level 1 — Easy

 | # | LeetCode problem | Main concept | Target complexity |
| --- | --- | --- | --- |
| 1 | **Two Sum** | HashMap | O(n) |
| 2 | **Contains Duplicate** | HashSet | O(n) |
| 3 | **Valid Anagram** | HashMap / frequency | O(n) |
| 4 | **Valid Palindrome** | Two pointers | O(n) |
| 5 | **Best Time to Buy and Sell Stock** | One pass | O(n) |
| 6 | **Maximum Subarray** | Kadane | O(n) |
| 7 | **Merge Sorted Array** | Two pointers | O(n+m) |
| 8 | **Remove Duplicates from Sorted Array** | Two pointers | O(n) |
| 9 | **Move Zeroes** | Two pointers | O(n) |
| 10 | **Majority Element** | Map / Boyer-Moore | O(n) |

### Start with these 5

 **Two Sum → Contains Duplicate → Valid Anagram → Valid Palindrome → Maximum Subarray**

 They teach most of the basic patterns.

---

 # 🟡 Level 2 — Medium

 | # | Problem | Pattern | Complexity |
| --- | --- | --- | --- |
| 11 | **Group Anagrams** | HashMap | O(n·k log k) |
| 12 | **Product of Array Except Self** | Prefix/Suffix | O(n) |
| 13 | **3Sum** | Sorting + Two pointers | O(n²) |
| 14 | **Longest Substring Without Repeating Characters** | Sliding window + Map | O(n) |
| 15 | **Longest Repeating Character Replacement** | Sliding window | O(n) |
| 16 | **Permutation in String** | Sliding window + frequency | O(n) |
| 17 | **Find All Anagrams in a String** | Sliding window | O(n) |
| 18 | **Subarray Sum Equals K** | Prefix Sum + Map | O(n) |
| 19 | **Longest Consecutive Sequence** | HashSet | O(n) |
| 20 | **Container With Most Water** | Two pointers | O(n) |

---

 # 🔴 Level 3 — Harder

 | # | Problem | Pattern | Complexity |
| --- | --- | --- | --- |
| 21 | **Minimum Window Substring** | Sliding window + Map | O(n) |
| 22 | **Trapping Rain Water** | Two pointers | O(n) |
| 23 | **Longest Palindromic Substring** | Two pointers / DP | O(n²) |
| 24 | **Word Break** | DP + String | O(n²) |
| 25 | **First Missing Positive** | Array indexing | O(n) |
| 26 | **Sliding Window Maximum** | Deque | O(n) |
| 27 | **Subarray Sum Equals K** | Prefix Sum + Map | O(n) |
| 28 | **Find Minimum in Rotated Sorted Array** | Binary Search | O(log n) |
| 29 | **Search in Rotated Sorted Array** | Binary Search | O(log n) |
| 30 | **Largest Rectangle in Histogram** | Monotonic Stack | O(n) |

---

 # ⭐ Especially important for your Java 8 \+ Map focus

 I'd put these at the top of your list:

 ### 1\. Two Sum

```
Array + HashMap
O(n)
```

 ### 2\. Valid Anagram

```
String + HashMap
O(n)
```

 ### 3\. Group Anagrams

```
String + Map<String, List<String>>
O(n · k log k)
```

 ### 4\. Longest Substring Without Repeating Characters

```
String + Map + Sliding Window
O(n)
```

 ### 5\. Subarray Sum Equals K

```
Array + Prefix Sum + HashMap
O(n)
```

 ### 6\. Product of Array Except Self

```
Array + Prefix/Suffix
O(n)
```

 ### 7\. 3Sum

```
Array + Sorting + Two Pointer
O(n²)
```

 ### 8\. Minimum Window Substring

```
String + HashMap + Sliding Window
O(n)
```

---

 # 💡 How to practice each problem

 Don't immediately look at the solution. Use this process:

```
Step 1 → Brute force
       ↓
Step 2 → Calculate complexity
       ↓
Step 3 → Identify bottleneck
       ↓
Step 4 → Can HashMap/HashSet help?
       ↓
Step 5 → Can two pointers help?
       ↓
Step 6 → Can sliding window help?
       ↓
Step 7 → Implement Java 8
       ↓
Step 8 → Calculate final complexity
```

 For example, **Two Sum**:

 ### Brute force

```
for (int i = 0; i < nums.length; i++) {
    for (int j = i + 1; j < nums.length; j++) {
        if (nums[i] + nums[j] == target) {
            // found
        }
    }
}
```

 Complexity:

```
Time = O(n²)
Space = O(1)
```

 Then ask:

 > "Can I remember numbers I've already seen?"

 That's where `HashMap` comes in.

```
Map<Integer, Integer> map = new HashMap<>();

for (int i = 0; i < nums.length; i++) {

    int required = target - nums[i];

    if (map.containsKey(required)) {
        return new int[] { map.get(required), i };
    }

    map.put(nums[i], i);
}
```

 Now:

```
Time = O(n) average
Space = O(n)
```

 That's the **kind of thinking** you want to develop.

 ## 🚀 Recommended 15-problem roadmap

 If you don't want to solve all 30 initially, do these **15 in order**:

 1. Two Sum
2. Contains Duplicate
3. Valid Anagram
4. Valid Palindrome
5. Best Time to Buy and Sell Stock
6. Maximum Subarray
7. Group Anagrams
8. Product of Array Except Self
9. 3Sum
10. Longest Substring Without Repeating Characters
11. Permutation in String
12. Subarray Sum Equals K
13. Longest Consecutive Sequence
14. Container With Most Water
15. Minimum Window Substring

 This sequence will give you a strong foundation in **Array + String + HashMap + HashSet + Stream/`IntStream` \+ Two Pointer + Sliding Window + Prefix Sum**.

Yes. For problems involving two pointers, sliding windows, or in-place modification, normal loops are usually clearer and faster. But these examples are excellent If your goal is specifically to solve **LeetCode-style Array \+ String problems using Java 8 Streams / `IntStream`**, here is a practical set with code and complexity.

 > One interview note: **Streams are not always the best choice for LeetCode**. For problems involving two pointers, sliding windows, or in-place modification, normal loops are usually clearer and faster. But these examples are excellent for mastering Java 8.

 ## 1\. Two Sum — `IntStream` \+ Map

```
int[] nums = {2, 7, 11, 15};
int target = 9;

Map<Integer, Integer> map = new HashMap<>();

int[] result = IntStream.range(0, nums.length)
        .filter(i -> {
            int required = target - nums[i];

            if (map.containsKey(required)) {
                return true;
            }

            map.put(nums[i], i);
            return false;
        })
        .mapToObj(i -> new int[]{map.get(target - nums[i]), i})
        .findFirst()
        .orElse(new int[0]);

System.out.println(Arrays.toString(result));
```

 Output:

```
[0, 1]
```

 **Time:** O(n) average\
 **Space:** O(n)

---

 # 2\. Contains Duplicate

```
int[] nums = {1, 2, 3, 1};

boolean result = IntStream.of(nums)
        .boxed()
        .collect(Collectors.toSet())
        .size() != nums.length;

System.out.println(result);
```

 Output:

```
true
```

 **Time:** O(n) average\
 **Space:** O(n)

---

 # 3\. Valid Anagram

```
String s = "anagram";
String t = "nagaram";

Map<Character, Long> map1 = s.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                Collectors.counting()));

Map<Character, Long> map2 = t.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                Collectors.counting()));

boolean result = map1.equals(map2);

System.out.println(result);
```

 Output:

```
true
```

 **Time:** O(n)\
 **Space:** O(k)

---

 # 4\. First Non-Repeating Character

```
String str = "leetcode";

Character result = str.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                LinkedHashMap::new,
                Collectors.counting()))
        .entrySet()
        .stream()
        .filter(e -> e.getValue() == 1)
        .map(Map.Entry::getKey)
        .findFirst()
        .orElse(null);

System.out.println(result);
```

 Output:

```
l
```

 **Time:** O(n)\
 **Space:** O(k)

---

 # 5\. Group Anagrams

 Input:

```
["eat", "tea", "tan", "ate", "nat", "bat"]
```

```
String[] words = {
        "eat", "tea", "tan", "ate", "nat", "bat"
};

Map<String, List<String>> result = Arrays.stream(words)
        .collect(Collectors.groupingBy(word ->
                word.chars()
                    .sorted()
                    .mapToObj(c -> String.valueOf((char) c))
                    .collect(Collectors.joining())
        ));

System.out.println(result);
```

 Output:

```
{
 aet=[eat, tea, ate],
 ant=[tan, nat],
 abt=[bat]
}
```

 **Time:** O(n × k log k)\
 **Space:** O(n × k)

 where `k` is the average word length.

---

 # 6\. Maximum Occurring Number

```
int[] nums = {1, 3, 3, 2, 3, 1, 4};

Integer result = IntStream.of(nums)
        .boxed()
        .collect(Collectors.groupingBy(
                Function.identity(),
                Collectors.counting()))
        .entrySet()
        .stream()
        .max(Map.Entry.comparingByValue())
        .map(Map.Entry::getKey)
        .orElse(null);

System.out.println(result);
```

 Output:

```
3
```

 **Time:** O(n) average\
 **Space:** O(k)

---

 # 7\. Find Duplicate Numbers

```
int[] nums = {1, 2, 3, 2, 4, 1, 5};

List<Integer> duplicates = IntStream.of(nums)
        .boxed()
        .collect(Collectors.groupingBy(
                Function.identity(),
                LinkedHashMap::new,
                Collectors.counting()))
        .entrySet()
        .stream()
        .filter(e -> e.getValue() > 1)
        .map(Map.Entry::getKey)
        .collect(Collectors.toList());

System.out.println(duplicates);
```

 Output:

```
[1, 2]
```

 **Time:** O(n)\
 **Space:** O(n)

---

 # 8\. Second Largest Number

```
int[] nums = {10, 5, 20, 8, 20, 15};

int result = IntStream.of(nums)
        .distinct()
        .boxed()
        .sorted(Comparator.reverseOrder())
        .skip(1)
        .findFirst()
        .orElseThrow();

System.out.println(result);
```

 Output:

```
15
```

 **Time:** O(n log n)

 ### Interview challenge

 Try to solve this in **O(n)** without `sorted()`.

---

 # 9\. Reverse String Using `IntStream`

```
String str = "hello";

String result = IntStream.range(0, str.length())
        .mapToObj(i -> String.valueOf(
                str.charAt(str.length() - 1 - i)))
        .collect(Collectors.joining());

System.out.println(result);
```

 Output:

```
olleh
```

 **Time:** O(n)\
 **Space:** O(n)

---

 # 10\. Count Vowels

```
String str = "programming";

long count = str.chars()
        .mapToObj(c -> (char) c)
        .filter(c -> "aeiou".indexOf(
                Character.toLowerCase(c)) >= 0)
        .count();

System.out.println(count);
```

 Output:

```
3
```

 **Time:** O(n)\
 **Space:** O(1)

---

 # 11\. Move Zeroes

 Input:

```
{0, 1, 0, 3, 12}
```

 Using Stream:

```
int[] nums = {0, 1, 0, 3, 12};

int zeroCount = (int) IntStream.of(nums)
        .filter(n -> n == 0)
        .count();

int[] result = IntStream.concat(
        IntStream.of(nums).filter(n -> n != 0),
        IntStream.generate(() -> 0).limit(zeroCount)
).toArray();

System.out.println(Arrays.toString(result));
```

 Output:

```
[1, 3, 12, 0, 0]
```

 **Time:** O(n)\
 **Space:** O(n)

---

 # 12\. Find Missing Number

 Input:

```
{3, 0, 1}
```

```
int[] nums = {3, 0, 1};

int n = nums.length;

int expected = IntStream.rangeClosed(0, n)
        .sum();

int actual = IntStream.of(nums)
        .sum();

System.out.println(expected - actual);
```

 Output:

```
2
```

 **Time:** O(n)\
 **Space:** O(1)

---

 # 13\. Common Elements in Two Arrays

```
int[] a = {1, 2, 3, 4, 5};
int[] b = {3, 4, 5, 6, 7};

Set<Integer> set = IntStream.of(a)
        .boxed()
        .collect(Collectors.toSet());

List<Integer> result = IntStream.of(b)
        .boxed()
        .filter(set::contains)
        .distinct()
        .collect(Collectors.toList());

System.out.println(result);
```

 Output:

```
[3, 4, 5]
```

 **Time:** O(n + m) average\
 **Space:** O(n)

---

 # 14\. Longest Word

```
String str = "Java Stream programming is powerful";

String result = Arrays.stream(str.split("\\s+"))
        .max(Comparator.comparingInt(String::length))
        .orElse("");

System.out.println(result);
```

 Output:

```
programming
```

 **Time:** O(n)

---

 # 15\. Character Frequency

 This is one of the **most important Stream + Map patterns**.

```
String str = "mississippi";

Map<Character, Long> result = str.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                LinkedHashMap::new,
                Collectors.counting()));

System.out.println(result);
```

 Output:

```
{m=1, i=4, s=4, p=2}
```

---

 ## 🔥 Patterns you should master

 If you want to become strong at these problems, learn these Stream patterns:

 ### Pattern 1 — Array → Stream

```
IntStream.of(arr)
```

 ### Pattern 2 — String → IntStream

```
str.chars()
```

 ### Pattern 3 — `IntStream` → Object Stream

```
.mapToObj(c -> (char)c)
```

 ### Pattern 4 — Frequency Map

```
.collect(Collectors.groupingBy(
    Function.identity(),
    Collectors.counting()
))
```

 ### Pattern 5 — Preserve order

```
LinkedHashMap::new
```

 ### Pattern 6 — Map → Stream

```
map.entrySet().stream()
```

 ### Pattern 7 — Index-based processing

```
IntStream.range(0, arr.length)
```

 ### Pattern 8 — Remove duplicates

```
.distinct()
```

 ### Pattern 9 — Transform

```
.map(x -> ...)
```

 ### Pattern 10 — Filter

```
.filter(x -> ...)
```

 ### Pattern 11 — Reduce

```
.reduce(0, Integer::sum)
```

 ### Pattern 12 — Collect

```
.collect(Collectors.toList())
```

---

 ## 🎯 Your best practice order

 For **LeetCode + Java 8 Streams**, I'd practice:

```
Two Sum
   ↓
Contains Duplicate
   ↓
Valid Anagram
   ↓
Character Frequency
   ↓
First Non-Repeating Character
   ↓
Duplicate Elements
   ↓
Second Largest
   ↓
Group Anagrams
   ↓
Common Elements
   ↓
Missing Number
   ↓
Move Zeroes
   ↓
3Sum
   ↓
Longest Substring Without Repeating
   ↓
Subarray Sum Equals K
   ↓
Minimum Window Substring
```

 For each problem, first write the **normal O(n) solution**, then try converting it to **Java 8 Stream/`IntStream`**. That will teach you much more than trying to force every LeetCode problem into streams.

 ---
 Yes. For problems involving two pointers, sliding windows, or in-place modification, normal loops are usually clearer and faster. But these examples are excellent If your goal is specifically to solve **LeetCode-style Array \+ String problems using Java 8 Streams / `IntStream`**, here is a practical set with code and complexity.

 > One interview note: **Streams are not always the best choice for LeetCode**. For problems involving two pointers, sliding windows, or in-place modification, normal loops are usually clearer and faster. But these examples are excellent for mastering Java 8.

 ## 1\. Two Sum — `IntStream` \+ Map

```
int[] nums = {2, 7, 11, 15};
int target = 9;

Map<Integer, Integer> map = new HashMap<>();

int[] result = IntStream.range(0, nums.length)
        .filter(i -> {
            int required = target - nums[i];

            if (map.containsKey(required)) {
                return true;
            }

            map.put(nums[i], i);
            return false;
        })
        .mapToObj(i -> new int[]{map.get(target - nums[i]), i})
        .findFirst()
        .orElse(new int[0]);

System.out.println(Arrays.toString(result));
```

 Output:

```
[0, 1]
```

 **Time:** O(n) average\
 **Space:** O(n)

---

 # 2\. Contains Duplicate

```
int[] nums = {1, 2, 3, 1};

boolean result = IntStream.of(nums)
        .boxed()
        .collect(Collectors.toSet())
        .size() != nums.length;

System.out.println(result);
```

 Output:

```
true
```

 **Time:** O(n) average\
 **Space:** O(n)

---

 # 3\. Valid Anagram

```
String s = "anagram";
String t = "nagaram";

Map<Character, Long> map1 = s.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                Collectors.counting()));

Map<Character, Long> map2 = t.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                Collectors.counting()));

boolean result = map1.equals(map2);

System.out.println(result);
```

 Output:

```
true
```

 **Time:** O(n)\
 **Space:** O(k)

---

 # 4\. First Non-Repeating Character

```
String str = "leetcode";

Character result = str.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                LinkedHashMap::new,
                Collectors.counting()))
        .entrySet()
        .stream()
        .filter(e -> e.getValue() == 1)
        .map(Map.Entry::getKey)
        .findFirst()
        .orElse(null);

System.out.println(result);
```

 Output:

```
l
```

 **Time:** O(n)\
 **Space:** O(k)

---

 # 5\. Group Anagrams

 Input:

```
["eat", "tea", "tan", "ate", "nat", "bat"]
```

```
String[] words = {
        "eat", "tea", "tan", "ate", "nat", "bat"
};

Map<String, List<String>> result = Arrays.stream(words)
        .collect(Collectors.groupingBy(word ->
                word.chars()
                    .sorted()
                    .mapToObj(c -> String.valueOf((char) c))
                    .collect(Collectors.joining())
        ));

System.out.println(result);
```

 Output:

```
{
 aet=[eat, tea, ate],
 ant=[tan, nat],
 abt=[bat]
}
```

 **Time:** O(n × k log k)\
 **Space:** O(n × k)

 where `k` is the average word length.

---

 # 6\. Maximum Occurring Number

```
int[] nums = {1, 3, 3, 2, 3, 1, 4};

Integer result = IntStream.of(nums)
        .boxed()
        .collect(Collectors.groupingBy(
                Function.identity(),
                Collectors.counting()))
        .entrySet()
        .stream()
        .max(Map.Entry.comparingByValue())
        .map(Map.Entry::getKey)
        .orElse(null);

System.out.println(result);
```

 Output:

```
3
```

 **Time:** O(n) average\
 **Space:** O(k)

---

 # 7\. Find Duplicate Numbers

```
int[] nums = {1, 2, 3, 2, 4, 1, 5};

List<Integer> duplicates = IntStream.of(nums)
        .boxed()
        .collect(Collectors.groupingBy(
                Function.identity(),
                LinkedHashMap::new,
                Collectors.counting()))
        .entrySet()
        .stream()
        .filter(e -> e.getValue() > 1)
        .map(Map.Entry::getKey)
        .collect(Collectors.toList());

System.out.println(duplicates);
```

 Output:

```
[1, 2]
```

 **Time:** O(n)\
 **Space:** O(n)

---

 # 8\. Second Largest Number

```
int[] nums = {10, 5, 20, 8, 20, 15};

int result = IntStream.of(nums)
        .distinct()
        .boxed()
        .sorted(Comparator.reverseOrder())
        .skip(1)
        .findFirst()
        .orElseThrow();

System.out.println(result);
```

 Output:

```
15
```

 **Time:** O(n log n)

 ### Interview challenge

 Try to solve this in **O(n)** without `sorted()`.

---

 # 9\. Reverse String Using `IntStream`

```
String str = "hello";

String result = IntStream.range(0, str.length())
        .mapToObj(i -> String.valueOf(
                str.charAt(str.length() - 1 - i)))
        .collect(Collectors.joining());

System.out.println(result);
```

 Output:

```
olleh
```

 **Time:** O(n)\
 **Space:** O(n)

---

 # 10\. Count Vowels

```
String str = "programming";

long count = str.chars()
        .mapToObj(c -> (char) c)
        .filter(c -> "aeiou".indexOf(
                Character.toLowerCase(c)) >= 0)
        .count();

System.out.println(count);
```

 Output:

```
3
```

 **Time:** O(n)\
 **Space:** O(1)

---

 # 11\. Move Zeroes

 Input:

```
{0, 1, 0, 3, 12}
```

 Using Stream:

```
int[] nums = {0, 1, 0, 3, 12};

int zeroCount = (int) IntStream.of(nums)
        .filter(n -> n == 0)
        .count();

int[] result = IntStream.concat(
        IntStream.of(nums).filter(n -> n != 0),
        IntStream.generate(() -> 0).limit(zeroCount)
).toArray();

System.out.println(Arrays.toString(result));
```

 Output:

```
[1, 3, 12, 0, 0]
```

 **Time:** O(n)\
 **Space:** O(n)

---

 # 12\. Find Missing Number

 Input:

```
{3, 0, 1}
```

```
int[] nums = {3, 0, 1};

int n = nums.length;

int expected = IntStream.rangeClosed(0, n)
        .sum();

int actual = IntStream.of(nums)
        .sum();

System.out.println(expected - actual);
```

 Output:

```
2
```

 **Time:** O(n)\
 **Space:** O(1)

---

 # 13\. Common Elements in Two Arrays

```
int[] a = {1, 2, 3, 4, 5};
int[] b = {3, 4, 5, 6, 7};

Set<Integer> set = IntStream.of(a)
        .boxed()
        .collect(Collectors.toSet());

List<Integer> result = IntStream.of(b)
        .boxed()
        .filter(set::contains)
        .distinct()
        .collect(Collectors.toList());

System.out.println(result);
```

 Output:

```
[3, 4, 5]
```

 **Time:** O(n + m) average\
 **Space:** O(n)

---

 # 14\. Longest Word

```
String str = "Java Stream programming is powerful";

String result = Arrays.stream(str.split("\\s+"))
        .max(Comparator.comparingInt(String::length))
        .orElse("");

System.out.println(result);
```

 Output:

```
programming
```

 **Time:** O(n)

---

 # 15\. Character Frequency

 This is one of the **most important Stream + Map patterns**.

```
String str = "mississippi";

Map<Character, Long> result = str.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                LinkedHashMap::new,
                Collectors.counting()));

System.out.println(result);
```

 Output:

```
{m=1, i=4, s=4, p=2}
```

---

 ## 🔥 Patterns you should master

 If you want to become strong at these problems, learn these Stream patterns:

 ### Pattern 1 — Array → Stream

```
IntStream.of(arr)
```

 ### Pattern 2 — String → IntStream

```
str.chars()
```

 ### Pattern 3 — `IntStream` → Object Stream

```
.mapToObj(c -> (char)c)
```

 ### Pattern 4 — Frequency Map

```
.collect(Collectors.groupingBy(
    Function.identity(),
    Collectors.counting()
))
```

 ### Pattern 5 — Preserve order

```
LinkedHashMap::new
```

 ### Pattern 6 — Map → Stream

```
map.entrySet().stream()
```

 ### Pattern 7 — Index-based processing

```
IntStream.range(0, arr.length)
```

 ### Pattern 8 — Remove duplicates

```
.distinct()
```

 ### Pattern 9 — Transform

```
.map(x -> ...)
```

 ### Pattern 10 — Filter

```
.filter(x -> ...)
```

 ### Pattern 11 — Reduce

```
.reduce(0, Integer::sum)
```

 ### Pattern 12 — Collect

```
.collect(Collectors.toList())
```

---

 ## 🎯 Your best practice order

 For **LeetCode + Java 8 Streams**, I'd practice:

```
Two Sum
   ↓
Contains Duplicate
   ↓
Valid Anagram
   ↓
Character Frequency
   ↓
First Non-Repeating Character
   ↓
Duplicate Elements
   ↓
Second Largest
   ↓
Group Anagrams
   ↓
Common Elements
   ↓
Missing Number
   ↓
Move Zeroes
   ↓
3Sum
   ↓
Longest Substring Without Repeating
   ↓
Subarray Sum Equals K
   ↓
Minimum Window Substring
```

 For each problem, first write the **normal O(n) solution**, then try converting it to **Java 8 Stream/`IntStream`**. That will teach you much more than trying to force every LeetCode problem into streams.

If you mean **permutation-related programming using Java 8 Stream / `IntStream`**, there are several levels of tricky problems.

 ## 1\. Check whether two strings are permutations

 Example:

```
s1 = "abc"
s2 = "bca"

Output: true
```

 ### Using `IntStream + Map`

```
String s1 = "abc";
String s2 = "bca";

Map<Character, Long> map1 = s1.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                Collectors.counting()));

Map<Character, Long> map2 = s2.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                Collectors.counting()));

boolean result = map1.equals(map2);

System.out.println(result);
```

 **Complexity:**

 - Time: **O(n)**
- Space: **O(k)**

 This is essentially the **Valid Anagram** problem.

---

 # 2\. Generate all permutations of a String

 For:

```
"ABC"
```

 Expected:

```
ABC
ACB
BAC
BCA
CAB
CBA
```

 For this, a pure Stream solution is possible, but recursion is much cleaner.

```
public static List<String> permutations(String str) {

    if (str.length() <= 1) {
        return Collections.singletonList(str);
    }

    return IntStream.range(0, str.length())
            .boxed()
            .flatMap(i -> {

                char current = str.charAt(i);

                String remaining =
                        str.substring(0, i) +
                        str.substring(i + 1);

                return permutations(remaining)
                        .stream()
                        .map(p -> current + p);
            })
            .collect(Collectors.toList());
}
```

 Usage:

```
System.out.println(permutations("ABC"));
```

 Output:

```
[ABC, ACB, BAC, BCA, CAB, CBA]
```

 ### Complexity

 There are:

```
n!
```

 permutations.

 So the output itself is already **O(n!)**.

 Including the cost of constructing each permutation, approximately:

 **Time:** O(n × n!)\
 **Space:** O(n × n!)

---

 # 3\. Permutation with duplicate characters

 This is trickier.

 Input:

```
"AAB"
```

 Don't produce:

```
AAB
AAB
ABA
AAB
AAB
ABA
```

 Expected unique permutations:

```
AAB
ABA
BAA
```

 One simple Java 8 approach:

```
List<String> result = permutations("AAB")
        .stream()
        .distinct()
        .collect(Collectors.toList());

System.out.println(result);
```

 **Complexity:** Still approximately **O(n × n!)**, because duplicates are generated before `distinct()` removes them.

 A better algorithm avoids generating duplicates in the first place using a frequency map.

---

 # 4\. Check whether a permutation of String A exists in String B

 This is a **very important LeetCode-style problem**.

 Example:

```
s1 = "ab"
s2 = "eidbaooo"
```

 Output:

```
true
```

 Because:

```
"ba"
```

 is a substring of `s2`.

 ### Sliding Window + Map

```
String s1 = "ab";
String s2 = "eidbaooo";

if (s1.length() > s2.length()) {
    System.out.println(false);
    return;
}

Map<Character, Long> required = s1.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                Collectors.counting()));

boolean result = IntStream.rangeClosed(0, s2.length() - s1.length())
        .anyMatch(start -> {

            String window = s2.substring(
                    start,
                    start + s1.length());

            Map<Character, Long> current = window.chars()
                    .mapToObj(c -> (char) c)
                    .collect(Collectors.groupingBy(
                            Function.identity(),
                            Collectors.counting()));

            return current.equals(required);
        });

System.out.println(result);
```

 This works, but there is an important issue:

 ### Complexity

 The above approach is approximately:

 **O(n × k)** or worse depending on the map/string operations.

 For a real interview, use a **sliding window with a frequency array/map** to achieve:

 **O(n)**.

---

 # 5\. Find all permutation/anagram starting indexes

 Example:

```
s = "cbaebabacd"
p = "abc"
```

 Output:

```
[0, 6]
```

 Because:

```
cba → abc
bac → abc
```

 This is the famous **Find All Anagrams in a String** problem.

 The optimal pattern is:

```
Sliding Window
      +
Frequency Map
      +
Two Pointers
```

 **Complexity:**

```
Time = O(n)
Space = O(k)
```

---

 # 🔥 Permutation problems to practice

 I'd recommend this order:

 | Level | Problem | Pattern | Complexity |
| --- | --- | --- | --- |
| Easy | Check permutation/anagram | Map | O(n) |
| Easy | Character frequency | Map | O(n) |
| Medium | Generate permutations | Recursion | O(n × n!) |
| Medium | Unique permutations | Map/Backtracking | O(n × n!) |
| Medium | Permutation in String | Sliding Window | O(n) |
| Medium | Find All Anagrams | Sliding Window + Map | O(n) |
| Hard | Unique permutation with duplicates | Backtracking + Map | O(n × n!) |
| Hard | Permutation with constraints | Backtracking | Depends |

### Most important distinction

 If the question is:

 > **"Are these two strings permutations?"**

 Think:

```
Frequency Map → O(n)
```

 If it is:

 > **"Does a permutation occur inside another string?"**

 Think:

```
Sliding Window + Frequency Map → O(n)
```

 If it is:

 > **"Generate all permutations"**

 Think:

```
Backtracking → O(n × n!)
```

 If it is:

 > **"Generate unique permutations when duplicates exist"**

 Think:

```
Frequency Map + Backtracking
```

 These four patterns cover a large portion of permutation/anagram interview questions.

Yes — if you mean **Java 8 Stream problems involving `map()`, `Map`, comparing values, `comparing()`, `comparingInt()`, and sorting**, these are very useful interview patterns.

 ## 1\. Find employee with maximum salary

```
List<Employee> employees = Arrays.asList(
    new Employee("A", 50000),
    new Employee("B", 80000),
    new Employee("C", 60000)
);

Employee result = employees.stream()
        .max(Comparator.comparingInt(Employee::getSalary))
        .orElse(null);

System.out.println(result.getName());
```

 **Output:**

```
B
```

 **Complexity:** O(n)

---

 ## 2\. Sort employees by salary

```
employees.stream()
        .sorted(Comparator.comparingInt(Employee::getSalary))
        .forEach(System.out::println);
```

 **Complexity:** O(n log n)

 For descending:

```
employees.stream()
        .sorted(Comparator.comparingInt(Employee::getSalary).reversed())
        .forEach(System.out::println);
```

---

 ## 3\. Compare strings by length

```
List<String> words = Arrays.asList(
    "Java",
    "Spring",
    "AI",
    "Programming"
);

String result = words.stream()
        .max(Comparator.comparingInt(String::length))
        .orElse("");

System.out.println(result);
```

 Output:

```
Programming
```

---

 # 4\. Group employees by department and compare salary

 This is a **very good Java 8 interview problem**.

```
Map<String, Optional<Employee>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.maxBy(
                                Comparator.comparingInt(
                                        Employee::getSalary)
                        )
                ));
```

 Concept:

```
Employee
   ↓
groupingBy(department)
   ↓
maxBy(salary)
   ↓
Map<Department, Employee>
```

 **Complexity:** O(n)

---

 # 5\. Highest salary employee in each department

 Cleaner version:

```
Map<String, Employee> result =
        employees.stream()
                .collect(Collectors.toMap(
                        Employee::getDepartment,
                        Function.identity(),
                        BinaryOperator.maxBy(
                                Comparator.comparingInt(
                                        Employee::getSalary)
                        )
                ));
```

 This is a **very important pattern**:

```
Collectors.toMap(
    keyMapper,
    valueMapper,
    mergeFunction
)
```

 The `mergeFunction` handles duplicate department keys.

---

 # 6\. Compare two Maps

 Suppose:

```
Map<String, Integer> map1 =
        Map.of("A", 10, "B", 20);

Map<String, Integer> map2 =
        Map.of("A", 10, "B", 20);
```

 Simply:

```
boolean result = map1.equals(map2);
```

 Output:

```
true
```

 `Map.equals()` compares **keys and corresponding values**.

---

 # 7\. Find common entries between two Maps

```
Map<String, Integer> map1 =
        new HashMap<>();

map1.put("A", 10);
map1.put("B", 20);
map1.put("C", 30);

Map<String, Integer> map2 =
        new HashMap<>();

map2.put("A", 10);
map2.put("B", 50);
map2.put("D", 40);

List<String> result = map1.entrySet()
        .stream()
        .filter(e -> map2.containsKey(e.getKey()))
        .filter(e -> e.getValue().equals(map2.get(e.getKey())))
        .map(Map.Entry::getKey)
        .collect(Collectors.toList());

System.out.println(result);
```

 Output:

```
[A]
```

 **Complexity:** O(n) average.

---

 # 8\. Find Map entry with maximum value

```
Map<String, Integer> map = new HashMap<>();

map.put("A", 10);
map.put("B", 50);
map.put("C", 30);

Map.Entry<String, Integer> result =
        map.entrySet()
           .stream()
           .max(Map.Entry.comparingByValue())
           .orElse(null);

System.out.println(result);
```

 Output:

```
B=50
```

---

 # 9\. Find Map entry with minimum value

```
Map.Entry<String, Integer> result =
        map.entrySet()
           .stream()
           .min(Map.Entry.comparingByValue())
           .orElse(null);
```

---

 # 10\. Sort Map by value

 Ascending:

```
map.entrySet()
   .stream()
   .sorted(Map.Entry.comparingByValue())
   .forEach(System.out::println);
```

 Descending:

```
map.entrySet()
   .stream()
   .sorted(Map.Entry.<String, Integer>
           comparingByValue()
           .reversed())
   .forEach(System.out::println);
```

 **Complexity:** O(n log n)

---

 # 11\. Compare two objects using multiple fields

 Suppose Employee has:

```
department
salary
name
```

 Sort by:

 1. Department
2. Salary descending
3. Name

```
employees.stream()
        .sorted(
            Comparator.comparing(Employee::getDepartment)
                      .thenComparing(
                          Employee::getSalary,
                          Comparator.reverseOrder())
                      .thenComparing(Employee::getName)
        )
        .forEach(System.out::println);
```

 This is the pattern you were asking about:

```
Comparator.comparing(...)
           .thenComparing(...)
           .thenComparing(...)
```

---

 # 🔥 12. `mapping()` inside `groupingBy()`

 This is different from `.map()` and is **very important**.

 Suppose:

```
Employee
A → IT
B → IT
C → HR
```

 Get employee names by department:

```
Map<String, List<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.toList()
                        )
                ));
```

 Result:

```
IT → [A, B]
HR → [C]
```

 Think of it as:

```
groupingBy
    ↓
department
    ↓
mapping
    ↓
employee name
    ↓
List
```

---

 # 🔥 13. Group + mapping \+ comparing

 This is a **strong interview-level problem**.

 > Find the highest-paid employee's name in every department.

```
Map<String, String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.maxBy(
                                    Comparator.comparingInt(
                                        Employee::getSalary)
                                ),
                                optional -> optional
                                        .map(Employee::getName)
                                        .orElse("")
                        )
                ));
```

 Concept:

```
groupingBy()
     ↓
department
     ↓
maxBy()
     ↓
comparingInt()
     ↓
Employee
     ↓
map()
     ↓
name
```

---

 ## ⭐ Learn these 7 patterns

 For the type of Java 8 questions you're asking, memorize the **concept**, not the exact code:

```
// 1. Transform
.map(...)

// 2. Group
.collect(groupingBy(...))

// 3. Transform while collecting
.mapping(...)

// 4. Compare
Comparator.comparing(...)

// 5. Compare primitive
Comparator.comparingInt(...)

// 6. Compare another field
.thenComparing(...)

// 7. Select max/min
.max(...)
.min(...)
```

 The most useful combination is:

```
groupingBy()
    + mapping()
    + maxBy()/minBy()
    + comparing()/comparingInt()
```

 Once you're comfortable with that combination, **employee/department/salary, product/category/price, student/subject/marks, and transaction/account** Stream problems become much easier.

Absolutely. For Java 8 interviews, `collect()`, `Collectors`, and `Comparator` are a major area. The best way to learn them is by understanding **what each collector solves and how they combine**.

 Below is a practical cheat sheet covering the major scenarios.

 # 1\. `collect()` vs `Collectors`

 `collect()` is the **terminal Stream operation**.

```
stream.collect(...)
```

 `Collectors` provides the ready-made collector implementations.

```
Collectors.toList()
Collectors.toSet()
Collectors.groupingBy()
Collectors.partitioningBy()
Collectors.toMap()
```

 Think:

```
Stream
  |
  | collect()
  v
Collector
  |
  +-- toList()
  +-- toSet()
  +-- groupingBy()
  +-- partitioningBy()
  +-- toMap()
  +-- joining()
  +-- counting()
  +-- summingInt()
  +-- averagingInt()
  +-- summarizingInt()
  +-- mapping()
  +-- filtering()
  +-- reducing()
  +-- collectingAndThen()
```

---

 # 2\. `Collectors.toList()`

 ### Scenario: Convert Stream to List

```
List<String> result = names.stream()
        .collect(Collectors.toList());
```

 Java 8.

 **Complexity:** O(n)

---

 # 3\. `Collectors.toSet()`

 ### Scenario: Remove duplicates

```
Set<Integer> result = numbers.stream()
        .collect(Collectors.toSet());
```

 Example:

```
Input : 1,2,2,3,3,4
Output : 1,2,3,4
```

---

 # 4\. `Collectors.toCollection()`

 When you specifically want `ArrayList`, `LinkedHashSet`, etc.

```
List<String> result = names.stream()
        .collect(Collectors.toCollection(ArrayList::new));
```

 Or:

```
Set<String> result = names.stream()
        .collect(Collectors.toCollection(LinkedHashSet::new));
```

 ### Important

 Use `LinkedHashSet` when you want:

 **unique + insertion order**

---

 # 5\. `Collectors.joining()`

 ### Scenario: Join strings

```
String result = names.stream()
        .collect(Collectors.joining());
```

 With delimiter:

```
String result = names.stream()
        .collect(Collectors.joining(","));
```

 With prefix/suffix:

```
String result = names.stream()
        .collect(Collectors.joining(
                ", ",
                "[",
                "]"
        ));
```

 Output:

```
[A, B, C]
```

---

 # 6\. `Collectors.counting()`

 ### Scenario: Count elements

```
long count = names.stream()
        .collect(Collectors.counting());
```

 Usually this is simpler:

```
long count = names.stream().count();
```

 But `counting()` becomes powerful inside `groupingBy()`.

---

 # 7\. `groupingBy()`

 One of the **most important Java 8 interview concepts**.

 ### Scenario: Group employees by department

```
Map<String, List<Employee>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment
                ));
```

 Result:

```
IT → [A, B, C]
HR → [D, E]
```

---

 # 8\. `groupingBy()` \+ `counting()`

 ### Scenario: Count employees per department

```
Map<String, Long> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.counting()
                ));
```

 Output:

```
IT = 3
HR = 2
```

---

 # 9\. `groupingBy()` \+ `mapping()`

 ### Scenario: Get employee names by department

```
Map<String, List<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.toList()
                        )
                ));
```

 Output:

```
IT → [John, Mike, Sam]
HR → [David, Alex]
```

 This is extremely useful.

---

 # 10\. `groupingBy()` \+ `summingInt()`

 ### Scenario: Total salary per department

```
Map<String, Integer> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.summingInt(
                                Employee::getSalary
                        )
                ));
```

 Output:

```
IT = 250000
HR = 150000
```

---

 # 11\. `groupingBy()` \+ `averagingInt()`

 ### Scenario: Average salary by department

```
Map<String, Double> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.averagingInt(
                                Employee::getSalary
                        )
                ));
```

---

 # 12\. `groupingBy()` \+ `maxBy()`

 ### Scenario: Highest salary employee per department

```
Map<String, Optional<Employee>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.maxBy(
                                Comparator.comparingInt(
                                        Employee::getSalary
                                )
                        )
                ));
```

 This combination is very common:

```
groupingBy
    +
maxBy
    +
comparingInt
```

---

 # 13\. `groupingBy()` \+ `minBy()`

 ### Lowest salary per department

```
Map<String, Optional<Employee>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.minBy(
                                Comparator.comparingInt(
                                        Employee::getSalary
                                )
                        )
                ));
```

---

 # 14\. `groupingBy()` + `summarizingInt()`

 This gives:

```
count
sum
min
max
average
```

 all together.

```
Map<String, IntSummaryStatistics> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.summarizingInt(
                                Employee::getSalary
                        )
                ));
```

 Then:

```
result.get("IT").getCount();
result.get("IT").getSum();
result.get("IT").getMin();
result.get("IT").getMax();
result.get("IT").getAverage();
```

 Very useful when the question asks for **multiple statistics**.

---

 # 15\. `partitioningBy()`

 This is different from `groupingBy()`.

 ### Scenario: Divide employees into two groups

```
Map<Boolean, List<Employee>> result =
        employees.stream()
                .collect(Collectors.partitioningBy(
                        e -> e.getSalary() > 50000
                ));
```

 Result:

```
true → salary > 50000
false → salary <= 50000
```

 ### Key difference

 `groupingBy()`:

```
Many groups
```

 `partitioningBy()`:

```
Exactly two groups: true / false
```

---

 # 16\. `partitioningBy()` \+ `counting()`

```
Map<Boolean, Long> result =
        employees.stream()
                .collect(Collectors.partitioningBy(
                        e -> e.getSalary() > 50000,
                        Collectors.counting()
                ));
```

---

 # 17\. `toMap()`

 ### Scenario: Convert Employee list into Map

```
Map<Integer, String> result =
        employees.stream()
                .collect(Collectors.toMap(
                        Employee::getId,
                        Employee::getName
                ));
```

 Output:

```
101 → John
102 → Mike
103 → Sam
```

---

 # 18\. `toMap()` with duplicate keys

 This is a **very common interview trap**.

 Suppose two employees have the same department.

 This will fail:

```
.collect(Collectors.toMap(
        Employee::getDepartment,
        Employee::getName
));
```

 because duplicate keys cause an exception.

 Use a merge function:

```
.collect(Collectors.toMap(
        Employee::getDepartment,
        Employee::getName,
        (oldValue, newValue) -> oldValue
));
```

 Or:

```
(newValue)
```

 if you want the latest value.

---

 # 19\. `toMap()` \+ maximum value

 ### Scenario: Highest-paid employee per department

```
Map<String, Employee> result =
        employees.stream()
                .collect(Collectors.toMap(
                        Employee::getDepartment,
                        Function.identity(),
                        BinaryOperator.maxBy(
                                Comparator.comparingInt(
                                        Employee::getSalary
                                )
                        )
                ));
```

 This is an **excellent interview question**.

---

 # 20\. `collectingAndThen()`

 This is used when you want to **finish a collection operation and then transform the result**.

 ### Scenario: Highest-paid employee name per department

```
Map<String, String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.maxBy(
                                        Comparator.comparingInt(
                                                Employee::getSalary
                                        )
                                ),
                                e -> e.map(
                                        Employee::getName
                                ).orElse("")
                        )
                ));
```

 Pattern:

```
groupingBy
    ↓
maxBy
    ↓
Optional<Employee>
    ↓
collectingAndThen
    ↓
String
```

---

 # 21\. `reducing()`

 ### Scenario: Sum salaries

```
int total =
        employees.stream()
                .collect(Collectors.reducing(
                        0,
                        Employee::getSalary,
                        Integer::sum
                ));
```

 Usually `mapToInt().sum()` is simpler, but `reducing()` is useful when you need custom reduction logic.

---

 # 22\. `groupingBy()` \+ `reducing()`

 ### Scenario: Highest salary by department

```
Map<String, Optional<Employee>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.reducing(
                                BinaryOperator.maxBy(
                                        Comparator.comparingInt(
                                                Employee::getSalary
                                        )
                                )
                        )
                ));
```

---

 # 23\. `filtering()` — Java 9 note

 `Collectors.filtering()` is **not Java 8**. Since you're practicing Java 8, don't use it in a Java 8 interview.

 In Java 8, do:

```
employees.stream()
        .filter(e -> e.getSalary() > 50000)
        .collect(Collectors.groupingBy(
                Employee::getDepartment
        ));
```

---

 # 24\. `flatMapping()` — Java 9 note

 Also **not Java 8**.

 So for Java 8 interviews, focus on:

```
toList
toSet
toCollection
joining
counting
groupingBy
partitioningBy
mapping
toMap
summingInt
averagingInt
summarizingInt
maxBy
minBy
reducing
collectingAndThen
```

---

 # Comparator — Core Patterns

 Now let's connect `Comparator` with collectors.

 ## 25\. `Comparator.comparing()`

 For objects:

```
Comparator<Employee> comparator =
        Comparator.comparing(Employee::getName);
```

---

 ## 26\. `Comparator.comparingInt()`

 For primitive `int`:

```
Comparator<Employee> comparator =
        Comparator.comparingInt(Employee::getSalary);
```

 Prefer this for `int` because it avoids unnecessary boxing.

---

 ## 27\. `comparingLong()`

```
Comparator<Employee> comparator =
        Comparator.comparingLong(Employee::getSalary);
```

---

 ## 28\. `comparingDouble()`

```
Comparator<Product> comparator =
        Comparator.comparingDouble(Product::getPrice);
```

---

 # 29\. Reverse comparator

```
Comparator<Employee> comparator =
        Comparator.comparingInt(Employee::getSalary)
                  .reversed();
```

 Highest salary first.

---

 # 30\. `thenComparing()`

 ### Sort by salary, then name

```
employees.stream()
        .sorted(
            Comparator.comparingInt(Employee::getSalary)
                      .thenComparing(Employee::getName)
        )
        .collect(Collectors.toList());
```

---

 # 31\. Multiple `thenComparing()`

```
employees.stream()
        .sorted(
            Comparator.comparing(Employee::getDepartment)
                      .thenComparingInt(Employee::getSalary)
                      .thenComparing(Employee::getName)
        )
        .forEach(System.out::println);
```

 Order:

```
department
    ↓
salary
    ↓
name
```

---

 # 32\. Salary descending \+ name ascending

```
employees.stream()
        .sorted(
            Comparator.comparingInt(Employee::getSalary)
                      .reversed()
                      .thenComparing(Employee::getName)
        )
        .forEach(System.out::println);
```

---

 # 33. Null-safe Comparator

```
Comparator<Employee> comparator =
        Comparator.comparing(
                Employee::getName,
                Comparator.nullsLast(String::compareTo)
        );
```

 Or:

```
Comparator.comparing(
        Employee::getName,
        Comparator.nullsFirst(String::compareTo)
);
```

---

 # 🔥 Most Important Combinations

 These are the combinations I'd memorize conceptually.

 ### Group + count

```
groupingBy(key, counting())
```

 ### Group + list

```
groupingBy(key, toList())
```

 ### Group + names

```
groupingBy(
    key,
    mapping(value, toList())
)
```

 ### Group + sum

```
groupingBy(key, summingInt(value))
```

 ### Group + average

```
groupingBy(key, averagingInt(value))
```

 ### Group + maximum

```
groupingBy(
    key,
    maxBy(comparingInt(value))
)
```

 ### Group + minimum

```
groupingBy(
    key,
    minBy(comparingInt(value))
)
```

 ### Group + statistics

```
groupingBy(
    key,
    summarizingInt(value)
)
```

 ### Group + highest object

```
toMap(
    key,
    identity(),
    maxBy(comparingInt(value))
)
```

 ### Group + maximum + extract field

```
groupingBy(
    key,
    collectingAndThen(
        maxBy(comparingInt(value)),
        extract
    )
)
```

---

 # 🧠 Interview-level scenarios

 Try solving these without looking at the solution:

 ### Easy

 1. Convert List to Set.
2. Remove duplicate employees by ID.
3. Count employees.
4. Join all employee names.
5. Find maximum salary.
6. Find minimum salary.
7. Find average salary.

 ### Medium

 8. Group employees by department.
9. Count employees per department.
10. Find total salary per department.
11. Find average salary per department.
12. Find highest salary per department.
13. Find lowest salary per department.
14. Get employee names by department.
15. Partition employees based on salary.
16. Convert employees to `Map<id, name>`.
17. Handle duplicate keys in `toMap()`.

 ### 🔥 Hard

 18. Highest-paid employee in each department.
19. Highest-paid employee **name** in each department.
20. Second-highest salary per department.
21. Employees sorted by department → salary descending → name.
22. Department with highest total salary.
23. Department with highest average salary.
24. Count employees earning more than department average.
25. Find duplicate employee names.
26. Find department having maximum number of employees.
27. Find youngest/oldest employee per department.
28. Group by department and then by gender.
29. Group by department → salary range.
30. Find top 3 salaries per department.

---

 ## The mental model

 For almost every Java 8 Stream problem, ask:

```
Do I need a collection?
        ↓
     collect()
        ↓
What structure?
        ↓
 ┌──────┼──────────┐
 ↓ ↓ ↓
List Set Map
 ↓ ↓ ↓
toList toSet groupingBy
                  ↓
          What do I need?
                  ↓
     ┌────────────┼────────────┐
     ↓ ↓ ↓
 counting mapping maxBy/minBy
     ↓ ↓ ↓
 summing toList comparing
 averaging
 summarizing
```

 And when you see **"highest", "lowest", "sort by", "top", "second highest"**, immediately think:

```
Comparator.comparing(...)
Comparator.comparingInt(...)
.thenComparing(...)
.reversed()
.max(...)
.min(...)
Collectors.maxBy(...)
Collectors.minBy(...)
```

 That combination of **`collect()` \+ `Collectors` \+ `Comparator`** covers a huge portion of Java 8 Stream interview questions.

 ---

 Sure. Below are the answers/solutions for the 30 interview scenarios from above, using Java 8 Stream, Collectors, Map, and Comparator.

Assume this model:

class Employee {
    private int id;
    private String name;
    private String department;
    private String gender;
    private int age;
    private int salary;

    // constructor + getters
}
And:

List<Employee> employees = ...;
Easy
1. Convert List to Set
Set<Employee> result = employees.stream()
        .collect(Collectors.toSet());
Complexity: O(n)

2. Remove duplicate employees by ID
Map<Integer, Employee> map = employees.stream()
        .collect(Collectors.toMap(
                Employee::getId,
                Function.identity(),
                (oldValue, newValue) -> oldValue
        ));

List<Employee> result = new ArrayList<>(map.values());
Complexity: O(n) average.

3. Count employees
long count = employees.stream()
        .collect(Collectors.counting());
Or simply:

long count = employees.stream().count();
Complexity: O(n) conceptually.

4. Join all employee names
String result = employees.stream()
        .map(Employee::getName)
        .collect(Collectors.joining(", "));

System.out.println(result);
Output:

John, Mike, David, Alex
Complexity: O(n)

5. Find maximum salary
Employee result = employees.stream()
        .max(Comparator.comparingInt(Employee::getSalary))
        .orElse(null);
Complexity: O(n)

6. Find minimum salary
Employee result = employees.stream()
        .min(Comparator.comparingInt(Employee::getSalary))
        .orElse(null);
Complexity: O(n)

7. Find average salary
double result = employees.stream()
        .collect(Collectors.averagingInt(Employee::getSalary));

System.out.println(result);
Complexity: O(n)

Medium
8. Group employees by department
Map<String, List<Employee>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment
                ));
Output concept:

IT -> [John, Mike]
HR -> [David, Alex]
Complexity: O(n) average.

9. Count employees per department
Map<String, Long> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.counting()
                ));
Example:

IT = 5
HR = 3
Finance = 4
10. Total salary per department
Map<String, Integer> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.summingInt(
                                Employee::getSalary
                        )
                ));
11. Average salary per department
Map<String, Double> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.averagingInt(
                                Employee::getSalary
                        )
                ));
12. Highest salary per department
Map<String, Optional<Employee>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.maxBy(
                                Comparator.comparingInt(
                                        Employee::getSalary
                                )
                        )
                ));
Without Optional
Map<String, Employee> result =
        employees.stream()
                .collect(Collectors.toMap(
                        Employee::getDepartment,
                        Function.identity(),
                        BinaryOperator.maxBy(
                                Comparator.comparingInt(
                                        Employee::getSalary
                                )
                        )
                ));
The second version is particularly useful in interviews.

13. Lowest salary per department
Map<String, Optional<Employee>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.minBy(
                                Comparator.comparingInt(
                                        Employee::getSalary
                                )
                        )
                ));
14. Get employee names by department
Map<String, List<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.toList()
                        )
                ));
Example:

IT -> [John, Mike, Sam]
HR -> [David, Alex]
This is an important pattern:

groupingBy()
+
mapping()
+
toList()
15. Partition employees based on salary
Employees earning above 50,000:

Map<Boolean, List<Employee>> result =
        employees.stream()
                .collect(Collectors.partitioningBy(
                        e -> e.getSalary() > 50000
                ));
Result:

true  -> salary > 50000
false -> salary <= 50000
16. Convert employees to Map<id, name>
Map<Integer, String> result =
        employees.stream()
                .collect(Collectors.toMap(
                        Employee::getId,
                        Employee::getName
                ));
17. Handle duplicate keys in toMap()
If IDs can be duplicated:

Map<Integer, Employee> result =
        employees.stream()
                .collect(Collectors.toMap(
                        Employee::getId,
                        Function.identity(),
                        (oldEmployee, newEmployee) -> oldEmployee
                ));
Keep the latest instead:

(oldEmployee, newEmployee) -> newEmployee
🔥 Hard
18. Highest-paid employee in each department
Map<String, Employee> result =
        employees.stream()
                .collect(Collectors.toMap(
                        Employee::getDepartment,
                        Function.identity(),
                        BinaryOperator.maxBy(
                                Comparator.comparingInt(
                                        Employee::getSalary
                                )
                        )
                ));
Complexity: O(n) average.

19. Highest-paid employee name in each department
Map<String, String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.maxBy(
                                        Comparator.comparingInt(
                                                Employee::getSalary
                                        )
                                ),
                                e -> e.map(
                                        Employee::getName
                                ).orElse("")
                        )
                ));
Output:

IT -> John
HR -> David
Finance -> Robert
20. Second-highest salary per department
This is trickier.

Map<String, Optional<Integer>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getSalary,
                                Collectors.collectingAndThen(
                                        Collectors.toSet(),
                                        salaries -> salaries.stream()
                                                .sorted(Comparator.reverseOrder())
                                                .skip(1)
                                                .findFirst()
                                )
                        )
                ));
The toSet() is important if duplicate salaries should count only once.

Complexity: approximately O(n log n) within groups.

21. Sort by department → salary descending → name
List<Employee> result =
        employees.stream()
                .sorted(
                        Comparator.comparing(
                                Employee::getDepartment
                        )
                        .thenComparing(
                                Employee::getSalary,
                                Comparator.reverseOrder()
                        )
                        .thenComparing(
                                Employee::getName
                        )
                )
                .collect(Collectors.toList());
Order:

Department ASC
       ↓
Salary DESC
       ↓
Name ASC
Complexity: O(n log n)

22. Department having highest total salary
First calculate total:

Map<String, Integer> totals =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.summingInt(
                                Employee::getSalary
                        )
                ));
Then find maximum:

Map.Entry<String, Integer> result =
        totals.entrySet()
                .stream()
                .max(Map.Entry.comparingByValue())
                .orElse(null);
Complexity: O(n)

23. Department having highest average salary
Map<String, Double> averages =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.averagingInt(
                                Employee::getSalary
                        )
                ));

Map.Entry<String, Double> result =
        averages.entrySet()
                .stream()
                .max(Map.Entry.comparingByValue())
                .orElse(null);
24. Employees earning more than department average
First calculate averages:

Map<String, Double> averageSalary =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.averagingInt(
                                Employee::getSalary
                        )
                ));
Then filter:

List<Employee> result =
        employees.stream()
                .filter(e ->
                        e.getSalary() >
                        averageSalary.get(e.getDepartment())
                )
                .collect(Collectors.toList());
Complexity: O(n) average.

This is a very good interview question because it requires two logical passes.

25. Find duplicate employee names
List<String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getName,
                        Collectors.counting()
                ))
                .entrySet()
                .stream()
                .filter(e -> e.getValue() > 1)
                .map(Map.Entry::getKey)
                .collect(Collectors.toList());
26. Department having maximum number of employees
Map.Entry<String, Long> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.counting()
                ))
                .entrySet()
                .stream()
                .max(Map.Entry.comparingByValue())
                .orElse(null);
27. Youngest employee per department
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
Oldest:

Map<String, Optional<Employee>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.maxBy(
                                Comparator.comparingInt(
                                        Employee::getAge
                                )
                        )
                ));
28. Group by department and then gender
This is a nested groupingBy() problem.

Map<String, Map<String, List<Employee>>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.groupingBy(
                                Employee::getGender
                        )
                ));
Result:

IT
 ├── Male   -> [...]
 └── Female -> [...]

HR
 ├── Male   -> [...]
 └── Female -> [...]
29. Group employees by salary range
For example:

< 30000       -> LOW
30000-70000   -> MEDIUM
> 70000       -> HIGH
Create a classification function:

Function<Employee, String> salaryRange =
        e -> e.getSalary() < 30000
                ? "LOW"
                : e.getSalary() <= 70000
                    ? "MEDIUM"
                    : "HIGH";
Then:

Map<String, List<Employee>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        salaryRange
                ));
30. Top 3 salaries per department
Map<String, List<Integer>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getSalary,
                                Collectors.collectingAndThen(
                                        Collectors.toSet(),
                                        salaries -> salaries.stream()
                                                .sorted(Comparator.reverseOrder())
                                                .limit(3)
                                                .collect(Collectors.toList())
                                )
                        )
                ));
Output concept:

IT      -> [100000, 90000, 85000]
HR      -> [80000, 75000, 70000]
Finance -> [120000, 110000, 95000]
⭐ The patterns to memorize
Instead of memorizing 30 programs, learn these combinations.

1. Group + count
Collectors.groupingBy(
    Employee::getDepartment,
    Collectors.counting()
)
2. Group + sum
Collectors.groupingBy(
    Employee::getDepartment,
    Collectors.summingInt(Employee::getSalary)
)
3. Group + average
Collectors.groupingBy(
    Employee::getDepartment,
    Collectors.averagingInt(Employee::getSalary)
)
4. Group + names
Collectors.groupingBy(
    Employee::getDepartment,
    Collectors.mapping(
        Employee::getName,
        Collectors.toList()
    )
)
5. Group + highest
Collectors.groupingBy(
    Employee::getDepartment,
    Collectors.maxBy(
        Comparator.comparingInt(Employee::getSalary)
    )
)
6. Group + lowest
Collectors.groupingBy(
    Employee::getDepartment,
    Collectors.minBy(
        Comparator.comparingInt(Employee::getSalary)
    )
)
7. Group + statistics
Collectors.groupingBy(
    Employee::getDepartment,
    Collectors.summarizingInt(Employee::getSalary)
)
8. Map + maximum value
map.entrySet()
   .stream()
   .max(Map.Entry.comparingByValue())
9. Sort multiple fields
Comparator.comparing(Employee::getDepartment)
          .thenComparingInt(Employee::getSalary)
          .thenComparing(Employee::getName)
10. Group + highest + extract field
groupingBy(
    Employee::getDepartment,
    collectingAndThen(
        maxBy(Comparator.comparingInt(Employee::getSalary)),
        optional -> ...
    )
)
Complexity rule
Remember these interview rules:

filter/map              → O(n)
groupingBy              → O(n) average
toMap                   → O(n) average
counting                → O(n)
summing                 → O(n)
maxBy/minBy              → O(n)
sorted                  → O(n log n)
group + sorted          → O(n log n) overall
top K using sorting     → O(n log n)
HashMap lookup          → O(1) average
One important Java 8 interview point: don't force Stream everywhere. If a simple loop gives a clearer O(n) solution, use the loop. Streams are most valuable when they make transformations, grouping, aggregation, and comparator logic clearer.



Absolutely. For **Java 8 Stream API interview practice**, hobby-related employee data is excellent because it lets you combine `groupingBy`, `mapping`, `flatMap`, `filter`, `counting`, `maxBy`, `minBy`, `toMap`, `collectingAndThen`, and `Comparator`.



 Below are **hard, interview-style scenarios with complete solutions**.



 ## Sample model



```

class Employee {

    private int id;

    private String name;

    private String department;

    private String gender;

    private int age;

    private double salary;

    private List<String> hobbies;



    // constructors, getters, setters

}

```



 Example data:



```

Employee e1 = new Employee(

    101, "Amit", "IT", "Male", 30, 80000,

    Arrays.asList("Cricket", "Music", "Reading")

);



Employee e2 = new Employee(

    102, "Priya", "IT", "Female", 28, 90000,

    Arrays.asList("Music", "Painting", "Reading")

);



Employee e3 = new Employee(

    103, "Rahul", "HR", "Male", 35, 70000,

    Arrays.asList("Cricket", "Traveling")

);



Employee e4 = new Employee(

    104, "Sneha", "HR", "Female", 31, 85000,

    Arrays.asList("Painting", "Traveling", "Music")

);



Employee e5 = new Employee(

    105, "Raj", "Finance", "Male", 40, 95000,

    Arrays.asList("Cricket", "Reading", "Traveling")

);



List<Employee> employees =

    Arrays.asList(e1, e2, e3, e4, e5);

```



---



 # 1\. Find all unique hobbies



 This is one of the most important `flatMap()` problems.



```

Set<String> hobbies = employees.stream()

        .flatMap(e -> e.getHobbies().stream())

        .collect(Collectors.toSet());

```



 Result:



```

[Cricket, Music, Reading, Painting, Traveling]

```



 ### Pattern



```

stream()

    .flatMap(employee -> employee.getHobbies().stream())

    .collect(toSet())

```



 **Complexity:** O(total number of hobbies)



---



 # 2\. Count employees having each hobby



```

Map<String, Long> result =

        employees.stream()

                .flatMap(e -> e.getHobbies().stream()

                        .map(hobby ->

                                new AbstractMap.SimpleEntry<>(

                                        hobby, e.getId()

                                )))

                .collect(Collectors.groupingBy(

                        Map.Entry::getKey,

                        Collectors.mapping(

                                Map.Entry::getValue,

                                Collectors.counting()

                        )

                ));

```



 A simpler version, when every employee has unique hobbies:



```

Map<String, Long> result =

        employees.stream()

                .flatMap(e -> e.getHobbies().stream())

                .collect(Collectors.groupingBy(

                        Function.identity(),

                        Collectors.counting()

                ));

```



 Output:



```

Cricket -> 3

Music -> 3

Reading -> 3

Painting -> 2

Traveling -> 3

```



---



 # 3\. Find the most popular hobby



```

Map.Entry<String, Long> result =

        employees.stream()

                .flatMap(e -> e.getHobbies().stream())

                .collect(Collectors.groupingBy(

                        Function.identity(),

                        Collectors.counting()

                ))

                .entrySet()

                .stream()

                .max(Map.Entry.comparingByValue())

                .orElse(null);

```



 **Complexity:** O(n)



---



 # 4\. Find employees who have "Cricket"



```

List<Employee> result =

        employees.stream()

                .filter(e -> e.getHobbies().contains("Cricket"))

                .collect(Collectors.toList());

```



---



 # 5\. Find employees having both Cricket AND Music



```

List<Employee> result =

        employees.stream()

                .filter(e ->

                        e.getHobbies().contains("Cricket")

                        &&

                        e.getHobbies().contains("Music")

                )

                .collect(Collectors.toList());

```



 This is different from:



```

.filter(e -> e.getHobbies().contains("Cricket")

          || e.getHobbies().contains("Music"))

```



 `&&` means **both**.



 `||` means **either**.



---



 # 6\. Find employees having at least 3 hobbies



```

List<Employee> result =

        employees.stream()

                .filter(e -> e.getHobbies().size() >= 3)

                .collect(Collectors.toList());

```



---



 # 7\. Find employees having exactly 2 hobbies



```

List<Employee> result =

        employees.stream()

                .filter(e -> e.getHobbies().size() == 2)

                .collect(Collectors.toList());

```



---



 # 8\. Find employees whose hobby is unique to them



 This is more interesting.



 A hobby is unique if only one employee has it.



```

Map<String, Long> hobbyCount =

        employees.stream()

                .flatMap(e -> e.getHobbies().stream())

                .collect(Collectors.groupingBy(

                        Function.identity(),

                        Collectors.counting()

                ));



List<String> uniqueHobbies =

        hobbyCount.entrySet()

                .stream()

                .filter(e -> e.getValue() == 1)

                .map(Map.Entry::getKey)

                .collect(Collectors.toList());

```



---



 # 9\. Find employees with a unique hobby



```

Set<String> uniqueHobbies =

        hobbyCount.entrySet()

                .stream()

                .filter(e -> e.getValue() == 1)

                .map(Map.Entry::getKey)

                .collect(Collectors.toSet());



List<Employee> result =

        employees.stream()

                .filter(e ->

                        e.getHobbies().stream()

                                .anyMatch(uniqueHobbies::contains)

                )

                .collect(Collectors.toList());

```



 This combines:



```

flatMap

+

groupingBy

+

counting

+

anyMatch

```



---



 # 10\. Find employee with maximum number of hobbies



```

Employee result =

        employees.stream()

                .max(

                    Comparator.comparingInt(

                        e -> e.getHobbies().size()

                    )

                )

                .orElse(null);

```



 **Complexity:** O(n)



---



 # 11\. Find employee with minimum number of hobbies



```

Employee result =

        employees.stream()

                .min(

                    Comparator.comparingInt(

                        e -> e.getHobbies().size()

                    )

                )

                .orElse(null);

```



---



 # 12\. Department-wise hobbies



 Find all unique hobbies used by employees in each department.



```

Map<String, Set<String>> result =

        employees.stream()

                .collect(Collectors.groupingBy(

                        Employee::getDepartment,

                        Collectors.flatMapping(

                                e -> e.getHobbies().stream(),

                                Collectors.toSet()

                        )

                ));

```



 ⚠️ `Collectors.flatMapping()` is **Java 9**, not Java 8.



 For **Java 8**, use:



```

Map<String, Set<String>> result =

        employees.stream()

                .collect(Collectors.groupingBy(

                        Employee::getDepartment,

                        Collectors.mapping(

                                Employee::getHobbies,

                                Collectors.toSet()

                        )

                ));

```



 But that produces `Set<List<String>>`, not a flattened set.



 For true Java 8 flattening:



```

Map<String, Set<String>> result =

        employees.stream()

                .flatMap(e -> e.getHobbies().stream()

                        .map(h -> new AbstractMap.SimpleEntry<>(

                                e.getDepartment(), h)))

                .collect(Collectors.groupingBy(

                        Map.Entry::getKey,

                        Collectors.mapping(

                                Map.Entry::getValue,

                                Collectors.toSet()

                        )

                ));

```



 This is a **good hard Java 8 question**.



---



 # 13\. Department having the most hobby diversity



 Count unique hobbies per department:



```

Map<String, Set<String>> departmentHobbies =

        employees.stream()

                .flatMap(e -> e.getHobbies().stream()

                        .map(h -> new AbstractMap.SimpleEntry<>(

                                e.getDepartment(), h)))

                .collect(Collectors.groupingBy(

                        Map.Entry::getKey,

                        Collectors.mapping(

                                Map.Entry::getValue,

                                Collectors.toSet()

                        )

                ));



Map.Entry<String, Set<String>> result =

        departmentHobbies.entrySet()

                .stream()

                .max(

                    Comparator.comparingInt(

                        e -> e.getValue().size()

                    )

                )

                .orElse(null);

```



 This tests:



```

flatMap

→ groupingBy

→ mapping

→ toSet

→ comparingInt

→ max

```



---



 # 14\. Most popular hobby in each department



```

Map<String, Map<String, Long>> counts =

        employees.stream()

                .flatMap(e -> e.getHobbies().stream()

                        .map(h -> new AbstractMap.SimpleEntry<>(

                                e.getDepartment(), h)))

                .collect(Collectors.groupingBy(

                        Map.Entry::getKey,

                        Collectors.groupingBy(

                                Map.Entry::getValue,

                                Collectors.counting()

                        )

                ));

```



 Then:



```

Map<String, String> result =

        counts.entrySet()

                .stream()

                .collect(Collectors.toMap(

                        Map.Entry::getKey,

                        e -> e.getValue()

                                .entrySet()

                                .stream()

                                .max(Map.Entry.comparingByValue())

                                .map(Map.Entry::getKey)

                                .orElse("")

                ));

```



 Output concept:



```

IT -> Music

HR -> Traveling

Finance -> Cricket

```



---



 # 15\. Highest-paid employee who likes Cricket



```

Employee result =

        employees.stream()

                .filter(e ->

                        e.getHobbies().contains("Cricket"))

                .max(

                    Comparator.comparingDouble(

                        Employee::getSalary

                    )

                )

                .orElse(null);

```



 This pattern is extremely common:



```

filter()

   ↓

max()

   ↓

Comparator

```



---



 # 16\. Highest-paid employee for each hobby



 This is harder.



```

Map<String, Employee> result =

        employees.stream()

                .flatMap(e -> e.getHobbies().stream()

                        .map(hobby ->

                                new AbstractMap.SimpleEntry<>(

                                        hobby, e

                                )))

                .collect(Collectors.toMap(

                        Map.Entry::getKey,

                        Map.Entry::getValue,

                        BinaryOperator.maxBy(

                                Comparator.comparingDouble(

                                        Employee::getSalary

                                )

                        )

                ));

```



 This is an excellent interview problem.



 The key is:



```

toMap(

    hobby,

    employee,

    maxSalaryEmployee

)

```



---



 # 17\. Average salary of employees interested in each hobby



```

Map<String, Double> result =

        employees.stream()

                .flatMap(e -> e.getHobbies().stream()

                        .map(hobby ->

                                new AbstractMap.SimpleEntry<>(

                                        hobby, e

                                )))

                .collect(Collectors.groupingBy(

                        Map.Entry::getKey,

                        Collectors.averagingDouble(

                                e -> e.getValue().getSalary()

                        )

                ));

```



---



 # 18\. Total salary associated with each hobby



```

Map<String, Double> result =

        employees.stream()

                .flatMap(e -> e.getHobbies().stream()

                        .map(hobby ->

                                new AbstractMap.SimpleEntry<>(

                                        hobby, e

                                )))

                .collect(Collectors.groupingBy(

                        Map.Entry::getKey,

                        Collectors.summingDouble(

                                e -> e.getValue().getSalary()

                        )

                ));

```



---



 # 19\. Sort employees by number of hobbies



 Descending:



```

List<Employee> result =

        employees.stream()

                .sorted(

                    Comparator.comparingInt(

                        (Employee e) -> e.getHobbies().size()

                    ).reversed()

                )

                .collect(Collectors.toList());

```



---



 # 20\. Sort by hobby count, then salary



```

List<Employee> result =

        employees.stream()

                .sorted(

                    Comparator.comparingInt(

                        (Employee e) ->

                            e.getHobbies().size()

                    )

                    .reversed()

                    .thenComparing(

                        Employee::getSalary,

                        Comparator.reverseOrder()

                    )

                )

                .collect(Collectors.toList());

```



 Priority:



```

More hobbies

     ↓

Higher salary

```



---



 # 🔥 21. Find employees sharing at least one hobby



 Suppose you want to identify employees who have **at least one hobby in common**.



 For each employee:



```

Map<Integer, Set<String>> employeeHobbies =

        employees.stream()

                .collect(Collectors.toMap(

                        Employee::getId,

                        e -> new HashSet<>(e.getHobbies())

                ));

```



 Then compare employees:



```

List<String> pairs =

        IntStream.range(0, employees.size())

                .boxed()

                .flatMap(i ->

                    IntStream.range(i + 1, employees.size())

                            .filter(j ->

                                employees.get(i)

                                    .getHobbies()

                                    .stream()

                                    .anyMatch(

                                        employees.get(j)

                                            .getHobbies()::contains

                                    )

                            )

                            .mapToObj(j ->

                                employees.get(i).getName()

                                + " - "

                                + employees.get(j).getName()

                            )

                )

                .collect(Collectors.toList());

```



 This is a **tricky `IntStream` \+ nested comparison** problem.



---



 # 🔥 22. Employees having exactly the same hobbies



 Normalize hobbies into a sorted string:



```

Map<String, List<Employee>> result =

        employees.stream()

                .collect(Collectors.groupingBy(

                        e -> e.getHobbies()

                                .stream()

                                .sorted()

                                .collect(Collectors.joining(","))

                ));

```



 Employees with identical hobby sets will be grouped together.



 Example:



```

Cricket,Music,Reading

```



 and



```

Reading,Cricket,Music

```



 produce the same key.



 This is very similar to the **anagram/grouping** pattern.



---



 # 🔥 23. Find hobby combinations shared by employees



 For example, find employees who have both:



```

Music + Reading

```



```

List<Employee> result =

        employees.stream()

                .filter(e ->

                        e.getHobbies().containsAll(

                                Arrays.asList(

                                    "Music",

                                    "Reading"

                                )

                        )

                )

                .collect(Collectors.toList());

```



---



 # 🔥 24. Department with the highest hobby count



 Count **hobby occurrences** per department:



```

Map<String, Long> result =

        employees.stream()

                .flatMap(e -> e.getHobbies().stream()

                        .map(hobby -> e.getDepartment()))

                .collect(Collectors.groupingBy(

                        Function.identity(),

                        Collectors.counting()

                ));



Map.Entry<String, Long> highest =

        result.entrySet()

                .stream()

                .max(Map.Entry.comparingByValue())

                .orElse(null);

```



---



 # 🔥 25. Department with the highest number of unique hobbies



```

Map<String, Set<String>> result =

        employees.stream()

                .flatMap(e -> e.getHobbies().stream()

                        .map(hobby ->

                                new AbstractMap.SimpleEntry<>(

                                        e.getDepartment(),

                                        hobby

                                )))

                .collect(Collectors.groupingBy(

                        Map.Entry::getKey,

                        Collectors.mapping(

                                Map.Entry::getValue,

                                Collectors.toSet()

                        )

                ));



Map.Entry<String, Set<String>> answer =

        result.entrySet()

                .stream()

                .max(

                    Comparator.comparingInt(

                        e -> e.getValue().size()

                    )

                )

                .orElse(null);

```



---



 # 🔥 26. Top 2 highest-paid employees who like each hobby



```

Map<String, List<Employee>> result =

        employees.stream()

                .flatMap(e -> e.getHobbies().stream()

                        .map(hobby ->

                                new AbstractMap.SimpleEntry<>(

                                        hobby, e

                                )))

                .collect(Collectors.groupingBy(

                        Map.Entry::getKey,

                        Collectors.mapping(

                                Map.Entry::getValue,

                                Collectors.collectingAndThen(

                                    Collectors.toList(),

                                    list -> list.stream()

                                            .sorted(

                                                Comparator

                                                    .comparingDouble(

                                                        Employee::getSalary

                                                    )

                                                    .reversed()

                                            )

                                            .limit(2)

                                            .collect(

                                                Collectors.toList()

                                            )

                                )

                        )

                ));

```



 This combines:



```

flatMap

+

groupingBy

+

mapping

+

collectingAndThen

+

sorted

+

Comparator

+

limit

```



---



 # 🔥 27. Employee with maximum salary and maximum hobbies



 Priority:



 1. Number of hobbies

2. Salary



```

Employee result =

        employees.stream()

                .max(

                    Comparator

                        .comparingInt(

                            (Employee e) ->

                                e.getHobbies().size()

                        )

                        .thenComparingDouble(

                            Employee::getSalary

                        )

                )

                .orElse(null);

---

Yes. If you specifically want **`Collectors.mapping()`-related hard scenarios**, this is an important Java 8 topic. The key is to understand the difference between **`Stream.map()`** and **`Collectors.mapping()`**.

 # 1\. `map()` vs `Collectors.mapping()`

 ### `Stream.map()`

 Transforms every element **before** collecting:

```
List<String> names = employees.stream()
        .map(Employee::getName)
        .collect(Collectors.toList());
```

 Think:

```
Employee
   ↓ map()
String
   ↓
List<String>
```

 ### `Collectors.mapping()`

 Transforms elements **inside another collector**:

```
Map<String, List<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.toList()
                        )
                ));
```

 Think:

```
Employee
   ↓ groupingBy(department)
Department
   ↓ mapping(name)
List<String>
```

 This distinction is extremely important in interviews.

---

 # 2\. Group employees → names

```
Map<String, List<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.toList()
                        )
                ));
```

 Output:

```
IT -> [Amit, Priya]
HR -> [Rahul, Sneha]
Finance -> [Raj]
```

---

 # 3\. Group employees → unique names

```
Map<String, Set<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.toSet()
                        )
                ));
```

 Pattern:

```
groupingBy()
    +
mapping()
    +
toSet()
```

---

 # 4\. Group employees → joined names

```
Map<String, String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.joining(", ")
                        )
                ));
```

 Result:

```
IT -> Amit, Priya
HR -> Rahul, Sneha
```

 This is a very good interview question.

---

 # 5\. Group employees → count distinct names

```
Map<String, Long> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.collectingAndThen(
                                        Collectors.toSet(),
                                        Set::size
                                )
                        )
                ));
```

---

 # 6\. Group employees → salaries

```
Map<String, List<Double>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getSalary,
                                Collectors.toList()
                        )
                ));
```

 Result:

```
IT -> [80000, 90000]
HR -> [70000, 85000]
```

---

 # 7\. Group employees → total salary

 Here `mapping()` is not necessary because `summingDouble()` already accepts a mapper.

```
Map<String, Double> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.summingDouble(
                                Employee::getSalary
                        )
                ));
```

 But conceptually:

```
groupingBy(department)
       ↓
extract salary
       ↓
sum
```

---

 # 8\. Group employees → average salary

```
Map<String, Double> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.averagingDouble(
                                Employee::getSalary
                        )
                ));
```

---

 # 9\. Group employees → list of hobbies

 Suppose:

```
Employee::getHobbies
```

 returns:

```
List<String>
```

 This:

```
Map<String, Set<List<String>>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getHobbies,
                                Collectors.toSet()
                        )
                ));
```

 produces a collection of **lists**, not individual hobbies.

 For Java 8, if you need to flatten hobbies, use `flatMap()` before grouping:

```
Map<String, Set<String>> result =
        employees.stream()
                .flatMap(e -> e.getHobbies().stream()
                        .map(hobby ->
                                new AbstractMap.SimpleEntry<>(
                                        e.getDepartment(),
                                        hobby
                                )))
                .collect(Collectors.groupingBy(
                        Map.Entry::getKey,
                        Collectors.mapping(
                                Map.Entry::getValue,
                                Collectors.toSet()
                        )
                ));
```

 This distinction is a common interview trap.

---

 # 10\. Group → map name → sort names

```
Map<String, List<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.collectingAndThen(
                                        Collectors.toList(),
                                        list -> list.stream()
                                                .sorted()
                                                .collect(Collectors.toList())
                                )
                        )
                ));
```

---

 # 11\. Group → map name → longest name

```
Map<String, Optional<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.maxBy(
                                        Comparator.comparingInt(
                                                String::length
                                        )
                                )
                        )
                ));
```

 Very useful pattern:

```
groupingBy
   ↓
mapping
   ↓
maxBy
   ↓
comparingInt
```

---

 # 12\. Group → map name → shortest name

```
Map<String, Optional<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.minBy(
                                        Comparator.comparingInt(
                                                String::length
                                        )
                                )
                        )
                ));
```

---

 # 13\. Group → names → highest salary employee's name

 This is harder.

```
Map<String, String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.maxBy(
                                        Comparator.comparingDouble(
                                                Employee::getSalary
                                        )
                                ),
                                employee -> employee
                                        .map(Employee::getName)
                                        .orElse("")
                        )
                ));
```

 Notice that `mapping()` isn't needed here because we must compare the **whole Employee** by salary before extracting the name.

 This is an important design decision.

---

 # 14\. Group → unique names → alphabetical order

```
Map<String, List<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.collectingAndThen(
                                        Collectors.toSet(),
                                        set -> set.stream()
                                                .sorted()
                                                .collect(Collectors.toList())
                                )
                        )
                ));
```

---

 # 15\. Group → names → comma-separated String

```
Map<String, String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.joining(" | ")
                        )
                ));
```

 Output:

```
IT -> Amit | Priya
HR -> Rahul | Sneha
```

---

 # 🔥 16. Nested grouping \+ mapping

 Group by department and then gender, but store only names:

```
Map<String, Map<String, List<String>>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.groupingBy(
                                Employee::getGender,
                                Collectors.mapping(
                                        Employee::getName,
                                        Collectors.toList()
                                )
                        )
                ));
```

 Result:

```
IT
 ├── Male -> [Amit]
 └── Female -> [Priya]

HR
 ├── Male -> [Rahul]
 └── Female -> [Sneha]
```

 This is a **very common senior-level Stream question**.

---

 # 🔥 17. Department → gender → unique names

```
Map<String, Map<String, Set<String>>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.groupingBy(
                                Employee::getGender,
                                Collectors.mapping(
                                        Employee::getName,
                                        Collectors.toSet()
                                )
                        )
                ));
```

---

 # 🔥 18. Department → names → count

```
Map<String, Long> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.counting()
                        )
                ));
```

 If duplicate names must be ignored:

```
Map<String, Integer> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.collectingAndThen(
                                        Collectors.toSet(),
                                        Set::size
                                )
                        )
                ));
```

---

 # 🔥 19. Group → extract salary → highest salary

```
Map<String, Optional<Double>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getSalary,
                                Collectors.maxBy(
                                        Comparator.naturalOrder()
                                )
                        )
                ));
```

 This is a beautiful example of `mapping()` being useful because we're comparing **salary values**, not Employees.

---

 # 🔥 20. Group → extract salary → second highest

```
Map<String, Optional<Double>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getSalary,
                                Collectors.collectingAndThen(
                                        Collectors.toSet(),
                                        salaries -> salaries.stream()
                                                .sorted(
                                                    Comparator.reverseOrder()
                                                )
                                                .skip(1)
                                                .findFirst()
                                )
                        )
                ));
```

 Pattern:

```
groupingBy
    ↓
mapping(salary)
    ↓
toSet
    ↓
sorted DESC
    ↓
skip(1)
    ↓
findFirst
```

---

 # 🔥 21. Group → extract salary → top 3

```
Map<String, List<Double>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getSalary,
                                Collectors.collectingAndThen(
                                        Collectors.toSet(),
                                        salaries -> salaries.stream()
                                                .sorted(
                                                    Comparator.reverseOrder()
                                                )
                                                .limit(3)
                                                .collect(
                                                    Collectors.toList()
                                                )
                                )
                        )
                ));
```

---

 # 🔥 22. Group → map names → longest name

```
Map<String, String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.collectingAndThen(
                                        Collectors.maxBy(
                                            Comparator.comparingInt(
                                                String::length
                                            )
                                        ),
                                        optional -> optional.orElse("")
                                )
                        )
                ));
```

---

 # 🔥 23. Group → map hobbies → unique hobbies

 For a flat list of hobbies in each department, Java 8 needs `flatMap()`:

```
Map<String, Set<String>> result =
        employees.stream()
                .flatMap(e -> e.getHobbies().stream()
                        .map(hobby ->
                                new AbstractMap.SimpleEntry<>(
                                        e.getDepartment(),
                                        hobby
                                )))
                .collect(Collectors.groupingBy(
                        Map.Entry::getKey,
                        Collectors.mapping(
                                Map.Entry::getValue,
                                Collectors.toSet()
                        )
                ));
```

 This is a **very important combination**:

```
Employee
   ↓
flatMap
   ↓
(department, hobby)
   ↓
groupingBy
   ↓
mapping
   ↓
toSet
```

---

 # 🔥 24. Group → hobby → employee names

```
Map<String, List<String>> result =
        employees.stream()
                .flatMap(e -> e.getHobbies().stream()
                        .map(hobby ->
                                new AbstractMap.SimpleEntry<>(
                                        hobby, e.getName()
                                )))
                .collect(Collectors.groupingBy(
                        Map.Entry::getKey,
                        Collectors.mapping(
                                Map.Entry::getValue,
                                Collectors.toList()
                        )
                ));
```

 Result:

```
Music -> [Amit, Priya, Sneha]
Cricket -> [Amit, Rahul, Raj]
Reading -> [Amit, Priya, Raj]
```

---

 # 🔥 25. Hobby → highest-paid employee name

```
Map<String, String> result =
        employees.stream()
                .flatMap(e -> e.getHobbies().stream()
                        .map(hobby ->
                                new AbstractMap.SimpleEntry<>(
                                        hobby, e
                                )))
                .collect(Collectors.toMap(
                        Map.Entry::getKey,
                        e -> e.getValue().getName(),
                        (name1, name2) -> {

                            Employee emp1 = employees.stream()
                                    .filter(e ->
                                        e.getName().equals(name1))
                                    .findFirst()
                                    .orElse(null);

                            Employee emp2 = employees.stream()
                                    .filter(e ->
                                        e.getName().equals(name2))
                                    .findFirst()
                                    .orElse(null);

                            return emp1.getSalary() >
                                   emp2.getSalary()
                                   ? name1 : name2;
                        }
                ));
```

 This works, but **don't use this implementation in an interview** because it repeatedly searches the employee list.

 Better:

```
Map<String, Employee> result =
        employees.stream()
                .flatMap(e -> e.getHobbies().stream()
                        .map(hobby ->
                                new AbstractMap.SimpleEntry<>(
                                        hobby, e
                                )))
                .collect(Collectors.toMap(
                        Map.Entry::getKey,
                        Map.Entry::getValue,
                        BinaryOperator.maxBy(
                                Comparator.comparingDouble(
                                    Employee::getSalary
                                )
                        )
                ));
```

 Then extract names:

```
Map<String, String> names =
        result.entrySet()
                .stream()
                .collect(Collectors.toMap(
                        Map.Entry::getKey,
                        e -> e.getValue().getName()
                ));
```

 **This is the better interview solution.**

---

 # 🧠 Mapping cheat sheet

 Memorize these:

```
// Employee → Name → List
Collectors.mapping(
    Employee::getName,
    Collecto

---

Yes — `Collectors.collectingAndThen()` is one of the most useful **advanced Java 8 Stream API** concepts, especially when combined with `groupingBy`, `mapping`, `toList`, `toSet`, `maxBy`, `minBy`, and `Comparator`.

 ## 1\. Basic idea

 Syntax:

```
Collectors.collectingAndThen(
    collector,
    finisherFunction
)
```

 Meaning:

 > First perform the collection, **then transform the collected result**.

 For example:

```
List<String> names = Arrays.asList("Amit", "Raj", "Priya");

String result = names.stream()
        .collect(Collectors.collectingAndThen(
                Collectors.toList(),
                list -> String.join(",", list)
        ));
```

 Flow:

```
Stream
  ↓
toList()
  ↓
List<String>
  ↓
finisher
  ↓
String
```

---

 # 2\. Find longest name

```
String result = employees.stream()
        .map(Employee::getName)
        .collect(Collectors.collectingAndThen(
                Collectors.maxBy(
                        Comparator.comparingInt(String::length)
                ),
                optional -> optional.orElse("")
        ));
```

 The important part is:

```
maxBy(...)
```

 returns:

```
Optional<String>
```

 Then:

```
collectingAndThen(...)
```

 converts the `Optional<String>` into `String`.

---

 # 3\. Group department → longest employee name

 Very common interview question:

```
Map<String, String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.maxBy(
                                        Comparator.comparingInt(
                                                e -> e.getName().length()
                                        )
                                ),
                                optional -> optional
                                        .map(Employee::getName)
                                        .orElse("")
                        )
                ));
```

 Result:

```
IT -> Priyanka
HR -> Rahul
Finance -> Rajesh
```

 Pattern:

```
groupingBy
    ↓
collectingAndThen
    ↓
maxBy
    ↓
Comparator
    ↓
extract name
```

---

 # 4\. Highest-paid employee per department

```
Map<String, Employee> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.maxBy(
                                        Comparator.comparingDouble(
                                                Employee::getSalary
                                        )
                                ),
                                Optional::get
                        )
                ));
```

 Safer version:

```
Map<String, Employee> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.maxBy(
                                        Comparator.comparingDouble(
                                                Employee::getSalary
                                        )
                                ),
                                optional -> optional.orElse(null)
                        )
                ));
```

---

 # 5\. Highest-paid employee's name per department

```
Map<String, String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.maxBy(
                                        Comparator.comparingDouble(
                                                Employee::getSalary
                                        )
                                ),
                                optional -> optional
                                        .map(Employee::getName)
                                        .orElse("")
                        )
                ));
```

 This is a **very important interview pattern**.

---

 # 6\. Department → employee count → only departments with \> 2 employees

```
Map<String, Integer> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.counting(),
                                Long::intValue
                        )
                ));
```

 Then filter:

```
Map<String, Integer> filtered =
        result.entrySet()
                .stream()
                .filter(e -> e.getValue() > 2)
                .collect(Collectors.toMap(
                        Map.Entry::getKey,
                        Map.Entry::getValue
                ));
```

---

 # 7\. Department → unique employee names → count

```
Map<String, Integer> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.mapping(
                                        Employee::getName,
                                        Collectors.toSet()
                                ),
                                Set::size
                        )
                ));
```

 This is a great combination:

```
groupingBy
    ↓
mapping
    ↓
toSet
    ↓
collectingAndThen
    ↓
size
```

---

 # 8\. Department → sorted employee names

```
Map<String, List<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.mapping(
                                        Employee::getName,
                                        Collectors.toList()
                                ),
                                list -> list.stream()
                                        .sorted()
                                        .collect(Collectors.toList())
                        )
                ));
```

---

 # 9\. Department → top 2 salaries

```
Map<String, List<Double>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.mapping(
                                        Employee::getSalary,
                                        Collectors.toList()
                                ),
                                list -> list.stream()
                                        .sorted(
                                            Comparator.reverseOrder()
                                        )
                                        .limit(2)
                                        .collect(Collectors.toList())
                        )
                ));
```

 Result:

```
IT -> [100000, 90000]
HR -> [85000, 80000]
```

---

 # 10\. Department → second-highest salary

```
Map<String, Optional<Double>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.mapping(
                                        Employee::getSalary,
                                        Collectors.toSet()
                                ),
                                salaries -> salaries.stream()
                                        .sorted(
                                            Comparator.reverseOrder()
                                        )
                                        .skip(1)
                                        .findFirst()
                        )
                ));
```

 Why `toSet()`?

 Suppose salaries are:

```
100000
100000
90000
80000
```

 If you want the **second distinct highest**, `toSet()` gives:

```
100000
90000
80000
```

 Then:

```
sorted DESC
   ↓
skip(1)
   ↓
90000
```

---

 # 11\. Employee with maximum number of hobbies

```
Employee result =
        employees.stream()
                .collect(Collectors.collectingAndThen(
                        Collectors.maxBy(
                                Comparator.comparingInt(
                                        e -> e.getHobbies().size()
                                )
                        ),
                        optional -> optional.orElse(null)
                ));
```

---

 # 12\. Department → employee with maximum hobbies

```
Map<String, Employee> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.maxBy(
                                        Comparator.comparingInt(
                                                e -> e.getHobbies().size()
                                        )
                                ),
                                optional -> optional.orElse(null)
                        )
                ));
```

---

 # 13\. Department → employee with most hobbies → employee name

```
Map<String, String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.maxBy(
                                        Comparator.comparingInt(
                                                e -> e.getHobbies().size()
                                        )
                                ),
                                optional -> optional
                                        .map(Employee::getName)
                                        .orElse("")
                        )
                ));
```

---

 # 🔥 14. Department → unique hobbies → count

 Suppose each employee has:

```
Amit -> Cricket, Music, Reading
Priya -> Music, Reading, Painting
Raj -> Cricket, Traveling
```

 We want:

```
IT -> 4 unique hobbies
```

 Java 8:

```
Map<String, Integer> result =
        employees.stream()
                .flatMap(e -> e.getHobbies()
                        .stream()
                        .map(hobby ->
                                new AbstractMap.SimpleEntry<>(
                                        e.getDepartment(),
                                        hobby
                                )))
                .collect(Collectors.groupingBy(
                        Map.Entry::getKey,
                        Collectors.collectingAndThen(
                                Collectors.mapping(
                                        Map.Entry::getValue,
                                        Collectors.toSet()
                                ),
                                Set::size
                        )
                ));
```

 This is a **hard interview-level combination**.

---

 # 🔥 15. Department → most popular hobby

```
Map<String, String> result =
        employees.stream()
                .flatMap(e -> e.getHobbies()
                        .stream()
                        .map(hobby ->
                                new AbstractMap.SimpleEntry<>(
                                        e.getDepartment(),
                                        hobby
                                )))
                .collect(Collectors.groupingBy(
                        Map.Entry::getKey,
                        Collectors.collectingAndThen(
                                Collectors.groupingBy(
                                        Map.Entry::getValue,
                                        Collectors.counting()
                                ),
                                hobbyCount -> hobbyCount.entrySet()
                                        .stream()
                                        .max(
                                            Map.Entry
                                                .comparingByValue()
                                        )
                                        .map(Map.Entry::getKey)
                                        .orElse("")
                        )
                ));
```

 Understand the layers:

```
Employee
   ↓
flatMap
   ↓
(department, hobby)
   ↓
groupingBy department
   ↓
groupingBy hobby + counting
   ↓
max
   ↓
hobby name
```

---

 # 🔥 16. Department → average salary → rounded integer

```
Map<String, Integer> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.averagingDouble(
                                        Employee::getSalary
                                ),
                                avg -> (int) Math.round(avg)
                        )
                ));
```

 This shows why `collectingAndThen()` exists: perform normal collection first, then apply custom logic.

---

 # 🔥 17. Department → salary list → range

 Find:

```
maximum salary - minimum salary
```

```
Map<String, Double> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.mapping(
                                        Employee::getSalary,
                                        Collectors.toList()
                                ),
                                salaries ->
                                        salaries.stream()
                                                .max(
                                                    Comparator.naturalOrder()
                                                )
                                                .orElse(0.0)
                                        -
                                        salaries.stream()
                                                .min(
                                                    Comparator.naturalOrder()
                                                )
                                                .orElse(0.0)
                        )
                ));
```

---

 # 🔥 18. Department → employee names → uppercase joined string

```
Map<String, String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.mapping(
                                        Employee::getName,
                                        Collectors.toList()
                                ),
                                names -> names.stream()
                                        .map(String::toUpperCase)
                                        .sorted()
                                        .collect(
                                            Collectors.joining(", ")
                                        )
                        )
                ));
```

---

 # 🔥 19. Department → top-paid employee, tie-break by name

 Suppose two employees have the same salary.

```
Map<String, Employee> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.maxBy(
                                        Comparator
                                            .comparingDouble(
                                                Employee::getSalary
                                            )
                                            .thenComparing(
                                                Employee::getName,
                                                Comparator.reverseOrder()
                                            )
                                ),
                                optional -> optional.orElse(null)
                        )
                ));
```

 You can change the tie-breaking direction depending on the requirement.

---

 # 🔥 20. The most important pattern

 If you see a question like:

 > "Group by X, perform some collection, and then transform the final result."

 Think:

```
Collectors.groupingBy(
    X,
    Collectors.collectingAndThen(
        SOME_COLLECTOR,
        FINISHER
    )
)
```

 For example:

```
groupingBy(
    Employee::getDepartment,

    collectingAndThen(
        toSet(),

        Set::size
    )
)
```

 means:

```
Employee
   ↓
group by department
   ↓
Set
   ↓
Set.size()
   ↓
Map<Department, Integer>
```

 Another:

```
groupingBy(
    Employee::getDepartment,

    collectingAndThen(
        maxBy(comparing(Employee::getSalary)),

        optional -> optional
            .map(Employee::getName)
            .orElse("")
    )
)
```

 means:

```
Employee
   ↓
group department
   ↓
find maximum salary Employee
   ↓
Optional<Employee>
   ↓
extract name
   ↓
Map<Department, String>
```

 ## `collectingAndThen()` interview cheat sheet

 | Requirement | Pattern |
| --- | --- |
| Group → count → integer | `groupingBy + collectingAndThen(counting(), ...)` |
| Group → unique values → count | `groupingBy + collectingAndThen(toSet(), Set::size)` |
| Group → max → actual object | `groupingBy + collectingAndThen(maxBy(), Optional::get)` |
| Group → max → property | `groupingBy + collectingAndThen(maxBy(), ...)` |
| Group → list → sort | `groupingBy + collectingAndThen(toList(), list -> ...)` |
| Group → list → top N | `groupingBy + collectingAndThen(toList(), list -> ...)` |
| Group → set → custom calculation | `groupingBy + collectingAndThen(toSet(), ...)` |
| Group → average → custom conversion | `groupingBy + collectingAndThen(averagingDouble(), ...)` |

**Core mental model:**

```
                 COLLECT
                    ↓
             Intermediate result
                    ↓
             collectingAndThen
                    ↓
              FINISHER LOGIC
                    ↓
                Final result
```

 Once you understand this, `collectingAndThen()` becomes much easier than memorizing individual programs.

 ---

 Yes. If you specifically want **`Collectors.mapping()`-related hard scenarios**, this is an important Java 8 topic. The key is to understand the difference between **`Stream.map()`** and **`Collectors.mapping()`**.

 # 1\. `map()` vs `Collectors.mapping()`

 ### `Stream.map()`

 Transforms every element **before** collecting:

```
List<String> names = employees.stream()
        .map(Employee::getName)
        .collect(Collectors.toList());
```

 Think:

```
Employee
   ↓ map()
String
   ↓
List<String>
```

 ### `Collectors.mapping()`

 Transforms elements **inside another collector**:

```
Map<String, List<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.toList()
                        )
                ));
```

 Think:

```
Employee
   ↓ groupingBy(department)
Department
   ↓ mapping(name)
List<String>
```

 This distinction is extremely important in interviews.

---

 # 2\. Group employees → names

```
Map<String, List<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.toList()
                        )
                ));
```

 Output:

```
IT -> [Amit, Priya]
HR -> [Rahul, Sneha]
Finance -> [Raj]
```

---

 # 3\. Group employees → unique names

```
Map<String, Set<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.toSet()
                        )
                ));
```

 Pattern:

```
groupingBy()
    +
mapping()
    +
toSet()
```

---

 # 4\. Group employees → joined names

```
Map<String, String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.joining(", ")
                        )
                ));
```

 Result:

```
IT -> Amit, Priya
HR -> Rahul, Sneha
```

 This is a very good interview question.

---

 # 5\. Group employees → count distinct names

```
Map<String, Long> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.collectingAndThen(
                                        Collectors.toSet(),
                                        Set::size
                                )
                        )
                ));
```

---

 # 6\. Group employees → salaries

```
Map<String, List<Double>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getSalary,
                                Collectors.toList()
                        )
                ));
```

 Result:

```
IT -> [80000, 90000]
HR -> [70000, 85000]
```

---

 # 7\. Group employees → total salary

 Here `mapping()` is not necessary because `summingDouble()` already accepts a mapper.

```
Map<String, Double> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.summingDouble(
                                Employee::getSalary
                        )
                ));
```

 But conceptually:

```
groupingBy(department)
       ↓
extract salary
       ↓
sum
```

---

 # 8\. Group employees → average salary

```
Map<String, Double> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.averagingDouble(
                                Employee::getSalary
                        )
                ));
```

---

 # 9\. Group employees → list of hobbies

 Suppose:

```
Employee::getHobbies
```

 returns:

```
List<String>
```

 This:

```
Map<String, Set<List<String>>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getHobbies,
                                Collectors.toSet()
                        )
                ));
```

 produces a collection of **lists**, not individual hobbies.

 For Java 8, if you need to flatten hobbies, use `flatMap()` before grouping:

```
Map<String, Set<String>> result =
        employees.stream()
                .flatMap(e -> e.getHobbies().stream()
                        .map(hobby ->
                                new AbstractMap.SimpleEntry<>(
                                        e.getDepartment(),
                                        hobby
                                )))
                .collect(Collectors.groupingBy(
                        Map.Entry::getKey,
                        Collectors.mapping(
                                Map.Entry::getValue,
                                Collectors.toSet()
                        )
                ));
```

 This distinction is a common interview trap.

---

 # 10\. Group → map name → sort names

```
Map<String, List<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.collectingAndThen(
                                        Collectors.toList(),
                                        list -> list.stream()
                                                .sorted()
                                                .collect(Collectors.toList())
                                )
                        )
                ));
```

---

 # 11\. Group → map name → longest name

```
Map<String, Optional<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.maxBy(
                                        Comparator.comparingInt(
                                                String::length
                                        )
                                )
                        )
                ));
```

 Very useful pattern:

```
groupingBy
   ↓
mapping
   ↓
maxBy
   ↓
comparingInt
```

---

 # 12\. Group → map name → shortest name

```
Map<String, Optional<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.minBy(
                                        Comparator.comparingInt(
                                                String::length
                                        )
                                )
                        )
                ));
```

---

 # 13\. Group → names → highest salary employee's name

 This is harder.

```
Map<String, String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.collectingAndThen(
                                Collectors.maxBy(
                                        Comparator.comparingDouble(
                                                Employee::getSalary
                                        )
                                ),
                                employee -> employee
                                        .map(Employee::getName)
                                        .orElse("")
                        )
                ));
```

 Notice that `mapping()` isn't needed here because we must compare the **whole Employee** by salary before extracting the name.

 This is an important design decision.

---

 # 14\. Group → unique names → alphabetical order

```
Map<String, List<String>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.collectingAndThen(
                                        Collectors.toSet(),
                                        set -> set.stream()
                                                .sorted()
                                                .collect(Collectors.toList())
                                )
                        )
                ));
```

---

 # 15\. Group → names → comma-separated String

```
Map<String, String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.joining(" | ")
                        )
                ));
```

 Output:

```
IT -> Amit | Priya
HR -> Rahul | Sneha
```

---

 # 🔥 16. Nested grouping \+ mapping

 Group by department and then gender, but store only names:

```
Map<String, Map<String, List<String>>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.groupingBy(
                                Employee::getGender,
                                Collectors.mapping(
                                        Employee::getName,
                                        Collectors.toList()
                                )
                        )
                ));
```

 Result:

```
IT
 ├── Male -> [Amit]
 └── Female -> [Priya]

HR
 ├── Male -> [Rahul]
 └── Female -> [Sneha]
```

 This is a **very common senior-level Stream question**.

---

 # 🔥 17. Department → gender → unique names

```
Map<String, Map<String, Set<String>>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.groupingBy(
                                Employee::getGender,
                                Collectors.mapping(
                                        Employee::getName,
                                        Collectors.toSet()
                                )
                        )
                ));
```

---

 # 🔥 18. Department → names → count

```
Map<String, Long> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.counting()
                        )
                ));
```

 If duplicate names must be ignored:

```
Map<String, Integer> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.collectingAndThen(
                                        Collectors.toSet(),
                                        Set::size
                                )
                        )
                ));
```

---

 # 🔥 19. Group → extract salary → highest salary

```
Map<String, Optional<Double>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getSalary,
                                Collectors.maxBy(
                                        Comparator.naturalOrder()
                                )
                        )
                ));
```

 This is a beautiful example of `mapping()` being useful because we're comparing **salary values**, not Employees.

---

 # 🔥 20. Group → extract salary → second highest

```
Map<String, Optional<Double>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getSalary,
                                Collectors.collectingAndThen(
                                        Collectors.toSet(),
                                        salaries -> salaries.stream()
                                                .sorted(
                                                    Comparator.reverseOrder()
                                                )
                                                .skip(1)
                                                .findFirst()
                                )
                        )
                ));
```

 Pattern:

```
groupingBy
    ↓
mapping(salary)
    ↓
toSet
    ↓
sorted DESC
    ↓
skip(1)
    ↓
findFirst
```

---

 # 🔥 21. Group → extract salary → top 3

```
Map<String, List<Double>> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getSalary,
                                Collectors.collectingAndThen(
                                        Collectors.toSet(),
                                        salaries -> salaries.stream()
                                                .sorted(
                                                    Comparator.reverseOrder()
                                                )
                                                .limit(3)
                                                .collect(
                                                    Collectors.toList()
                                                )
                                )
                        )
                ));
```

---

 # 🔥 22. Group → map names → longest name

```
Map<String, String> result =
        employees.stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.mapping(
                                Employee::getName,
                                Collectors.collectingAndThen(
                                        Collectors.maxBy(
                                            Comparator.comparingInt(
                                                String::length
                                            )
                                        ),
                                        optional -> optional.orElse("")
                                )
                        )
                ));
```

---

 # 🔥 23. Group → map hobbies → unique hobbies

 For a flat list of hobbies in each department, Java 8 needs `flatMap()`:

```
Map<String, Set<String>> result =
        employees.stream()
                .flatMap(e -> e.getHobbies().stream()
                        .map(hobby ->
                                new AbstractMap.SimpleEntry<>(
                                        e.getDepartment(),
                                        hobby
                                )))
                .collect(Collectors.groupingBy(
                        Map.Entry::getKey,
                        Collectors.mapping(
                                Map.Entry::getValue,
                                Collectors.toSet()
                        )
                ));
```

 This is a **very important combination**:

```
Employee
   ↓
flatMap
   ↓
(department, hobby)
   ↓
groupingBy
   ↓
mapping
   ↓
toSet
```

---

 # 🔥 24. Group → hobby → employee names

```
Map<String, List<String>> result =
        employees.stream()
                .flatMap(e -> e.getHobbies().stream()
                        .map(hobby ->
                                new AbstractMap.SimpleEntry<>(
                                        hobby, e.getName()
                                )))
                .collect(Collectors.groupingBy(
                        Map.Entry::getKey,
                        Collectors.mapping(
                                Map.Entry::getValue,
                                Collectors.toList()
                        )
                ));
```

 Result:

```
Music -> [Amit, Priya, Sneha]
Cricket -> [Amit, Rahul, Raj]
Reading -> [Amit, Priya, Raj]
```

---

 # 🔥 25. Hobby → highest-paid employee name

```
Map<String, String> result =
        employees.stream()
                .flatMap(e -> e.getHobbies().stream()
                        .map(hobby ->
                                new AbstractMap.SimpleEntry<>(
                                        hobby, e
                                )))
                .collect(Collectors.toMap(
                        Map.Entry::getKey,
                        e -> e.getValue().getName(),
                        (name1, name2) -> {

                            Employee emp1 = employees.stream()
                                    .filter(e ->
                                        e.getName().equals(name1))
                                    .findFirst()
                                    .orElse(null);

                            Employee emp2 = employees.stream()
                                    .filter(e ->
                                        e.getName().equals(name2))
                                    .findFirst()
                                    .orElse(null);

                            return emp1.getSalary() >
                                   emp2.getSalary()
                                   ? name1 : name2;
                        }
                ));
```

 This works, but **don't use this implementation in an interview** because it repeatedly searches the employee list.

 Better:

```
Map<String, Employee> result =
        employees.stream()
                .flatMap(e -> e.getHobbies().stream()
                        .map(hobby ->
                                new AbstractMap.SimpleEntry<>(
                                        hobby, e
                                )))
                .collect(Collectors.toMap(
                        Map.Entry::getKey,
                        Map.Entry::getValue,
                        BinaryOperator.maxBy(
                                Comparator.comparingDouble(
                                    Employee::getSalary
                                )
                        )
                ));
```

 Then extract names:

```
Map<String, String> names =
        result.entrySet()
                .stream()
                .collect(Collectors.toMap(
                        Map.Entry::getKey,
                        e -> e.getValue().getName()
                ));
```

 **This is the better interview solution.**

---

 # 🧠 Mapping cheat sheet

 Memorize these:

```
// Employee → Name → List
Collectors.mapping(
    Employee::getName,
    Collecto

---


Firoz Khan <mr.firozkhan1980@gmail.com>
Tue, Oct 6, 9:24 PM
to me

If by **“best Spring microservices and UI design based on architecture level”** you mean _how to design a production-grade Spring Boot microservices system together with the UI, from high-level architecture down to code structure_, I’d recommend a **business-domain + API/BFF + modular UI architecture** rather than simply creating many small services.

 Spring itself recommends Spring Boot for production-grade services and Spring Cloud for distributed-system concerns such as routing, service discovery, configuration, circuit breaking, and messaging. Home+1

 ## 1\. Recommended architecture

```
                         ┌─────────────────────┐
                         │ Users │
                         │ Web / Mobile / Admin │
                         └──────────┬──────────┘
                                    │
                             HTTPS / OAuth2
                                    │
                         ┌──────────▼──────────┐
                         │ CDN / WAF / Ingress │
                         └──────────┬──────────┘
                                    │
                         ┌──────────▼──────────┐
                         │ API Gateway │
                         │ Spring Cloud Gateway│
                         └──────────┬──────────┘
                                    │
                 ┌──────────────────┼──────────────────┐
                 │ │ │
          ┌──────▼──────┐ ┌──────▼──────┐ ┌──────▼──────┐
          │ BFF / API │ │ BFF / API │ │ BFF / API │
          │ Customer │ │ Admin │ │ Mobile │
          └──────┬──────┘ └──────┬──────┘ └──────┬──────┘
                 │ │ │
        ┌────────┼────────┐ │ ┌────────┼────────┐
        │ │ │ │ │ │ │
        ▼ ▼ ▼ ▼ ▼ ▼ ▼
    ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
    │User │ │Order │ │Payment│ │Admin │ │Search│ │Notify│ │Report│
    │Svc │ │Svc │ │Svc │ │Svc │ │Svc │ │Svc │ │Svc │
    └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘ └──────┘ └──────┘ └──────┘
       │ │ │ │
     DB DB DB DB
```

 The important principle is **business capability**, not technical layers. A microservice should own a meaningful business capability and ideally its data rather than having one giant shared database. This aligns with the classic microservices guidance from Martin Fowler and James Lewis. martinfowler.com+1

---

 # 2\. Architecture levels

 ### Level 1 — System architecture

 Start with:

```
UI
 ↓
API Gateway
 ↓
BFF / APIs
 ↓
Business Microservices
 ↓
Databases / Messaging / External Systems
```

 Cross-cutting infrastructure:

```
Authentication
Authorization
Observability
Configuration
Secrets
Service discovery
Resilience
Messaging
CI/CD
```

 For Spring, Spring Cloud provides many of these distributed-system patterns, including routing, service discovery, load balancing, circuit breakers, configuration and messaging. Home

---

 ### Level 2 — Domain architecture

 Don't create services like:

```
UserControllerService
UserDatabaseService
PaymentRepositoryService
```

 Prefer:

```
Customer
Order
Payment
Inventory
Notification
Catalog
Reporting
```

 For example:

```
                    E-Commerce Platform

 ┌──────────┐
 │ Customer │
 └────┬─────┘
      │
      ▼
 ┌──────────┐ ┌───────────┐
 │ Order │──────►│ Inventory │
 └────┬─────┘ └───────────┘
      │
      ▼
 ┌──────────┐
 │ Payment │
 └────┬─────┘
      │
      ▼
 ┌────────────┐
 │ Notification│
 └────────────┘
```

 Each service should ideally have:

```
Order Service
 ├── API
 ├── Application
 ├── Domain
 ├── Infrastructure
 └── Database
```

 This is also consistent with Spring Boot's guidance to structure code around domains when appropriate. Home

---

 # 3\. Inside each Spring Boot microservice

 I recommend **Hexagonal/Clean Architecture + DDD-lite**.

```
order-service/
│
├── api/
│ ├── OrderController.java
│ ├── OrderRequest.java
│ └── OrderResponse.java
│
├── application/
│ ├── CreateOrderUseCase.java
│ ├── GetOrderUseCase.java
│ └── CancelOrderUseCase.java
│
├── domain/
│ ├── Order.java
│ ├── OrderItem.java
│ ├── OrderStatus.java
│ └── OrderRepository.java
│
├── infrastructure/
│ ├── persistence/
│ ├── messaging/
│ └── clients/
│
└── configuration/
```

 The dependency direction should be roughly:

```
Controller
    ↓
Application
    ↓
Domain
    ↑
Infrastructure
```

 This keeps business rules independent of Spring, databases and external APIs.

---

 # 4\. UI architecture

 For the UI, I would **not automatically use micro-frontends**.

 For most projects:

```
React / Angular
       │
       ▼
     Shell
       │
 ┌─────┼─────┐
 ▼ ▼ ▼
Home Orders Profile
```

 A good UI structure is:

```
src/
├── app/
│ ├── routing
│ ├── authentication
│ └── configuration
│
├── shared/
│ ├── components
│ ├── design-system
│ ├── hooks
│ └── utilities
│
├── features/
│ ├── customer/
│ ├── orders/
│ ├── payments/
│ └── reports/
│
└── services/
    ├── api/
    └── authentication/
```

 The UI should be organized around **user/business features**, not around backend technical layers.

---

 # 5\. When to use Micro Frontends

 For a large enterprise application with multiple independent teams, you can evolve to:

```
                    UI Shell
                       │
       ┌───────────────┼────────────────┐
       │ │ │
       ▼ ▼ ▼
 Customer MFE Orders MFE Admin MFE
       │ │ │
       ▼ ▼ ▼
 Customer BFF Order BFF Admin BFF
       │ │ │
       ▼ ▼ ▼
 Customer Svc Order Svc Admin Svc
```

 Micro-frontends can provide independently deployable frontend applications and allow teams to work more independently, but they also introduce complexity and duplication. martinfowler.com

 So my rule is:

 - **Small/medium application:** modular frontend.
- **Large application, several teams:** consider micro-frontends.
- **Huge enterprise platform:** micro-frontends + BFF can make sense.

 Don't introduce micro-frontends simply because the backend uses microservices.

---

 # 6\. BFF is particularly useful

 A very strong architecture is:

```
Web UI ───────► Web BFF ─────► Microservices
                         ├────► Customer
                         ├────► Orders
                         └────► Payments

Mobile UI ────► Mobile BFF ──► Microservices
                         ├────► Customer
                         ├────► Orders
                         └────► Payments
```

 The BFF can aggregate APIs and shape responses specifically for the UI.

 For example, instead of the browser making:

```
GET /customer
GET /orders
GET /payments
GET /notifications
GET /addresses
```

 the BFF can expose:

```
GET /customer-dashboard
```

 and return:

```
{
  "customer": {},
  "recentOrders": [],
  "paymentSummary": {},
  "notifications": []
}
```

 This is especially useful when web and mobile experiences have different data requirements. Fowler's micro-frontend discussion also describes BFFs as an option when frontend teams need autonomy from downstream services. martinfowler.com

---

 # 7\. Communication design

 Use **REST/gRPC for synchronous operations**:

```
UI
 ↓
BFF
 ↓
Order Service
```

 Use **Kafka/RabbitMQ/event messaging for asynchronous workflows**:

```
Order Service
      │
      │ OrderCreated
      ▼
    Kafka
   ┌──┼───────────┐
   ▼ ▼ ▼
Payment Inventory Notification
```

 For example:

```
POST /orders

Order Service
     │
     └── publishes OrderCreated
                    │
             ┌──────┼──────┐
             ▼ ▼ ▼
          Payment Inventory Email
```

 This reduces synchronous coupling between services.

---

 # 8\. Data architecture

 A strong microservice rule is:

```
Customer Service ──► Customer DB
Order Service ─────► Order DB
Payment Service ───► Payment DB
Inventory Service ─► Inventory DB
```

 Avoid:

```
                 ┌─────────────┐
Customer ───────►│ │
Order ──────────►│ ONE GIANT │
Payment ────────►│ DATABASE │
Inventory ──────►│ │
                 └─────────────┘
```

 The second design creates strong coupling and makes independent evolution difficult.

---

 # 9\. Security architecture

 A good production design:

```
                    Identity Provider
                          │
                    OAuth2 / OIDC
                          │
                          ▼
User ───────► API Gateway ───────► Services
                   │ │
                   │ JWT │ Authorization
                   ▼ ▼
               Authentication Business rules
```

 Use centralized authentication, but **authorization should still be enforced at the service/business level**.

---

 # 10\. Observability

 For production:

```
Microservices
     │
     ├── Logs ───────► Central Logging
     │
     ├── Metrics ────► Prometheus
     │
     └── Traces ─────► OpenTelemetry / Tracing backend
```

 Every request should ideally have:

```
traceId
correlationId
user/request context
service name
timestamp
```

 Spring Boot provides production-oriented features such as health checks and metrics, while Spring's observability ecosystem supports metrics and tracing. Home+1

---

 # 11\. My recommended technology stack

 | Layer | Recommendation |
| --- | --- |
| UI | React or Angular |
| UI architecture | Modular frontend |
| Large enterprise UI | Micro-frontends when justified |
| API Gateway | Spring Cloud Gateway |
| Backend | Spring Boot |
| Architecture | Hexagonal/Clean + DDD |
| Authentication | OAuth2/OIDC |
| Authorization | Spring Security |
| Sync communication | REST / gRPC |
| Async communication | Kafka |
| Database | PostgreSQL |
| Cache | Redis |
| Observability | OpenTelemetry + Prometheus/Grafana |
| Container | Docker |
| Orchestration | Kubernetes |
| CI/CD | GitHub Actions/GitLab/Jenkins |
| Configuration | Externalized configuration/secrets |
| Deployment | Kubernetes + Helm |

One current-version note: as of October 2026, **Spring Cloud 2026.0.0 is still a milestone release**, while the Spring Cloud documentation lists **2025.1.3 as the latest stable train**, so I would use the stable train for production rather than adopting the 2026.0 milestone without a specific reason. Home+1

 ## The architecture I'd choose

 For a serious enterprise application, my preferred target would be:

```
                    ┌──────────────────────┐
                    │ Web UI │
                    │ React / Angular │
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │ API Gateway │
                    └──────────┬───────────┘
                               │
                    ┌──────────▼───────────┐
                    │ BFF │
                    └──────────┬───────────┘
                               │
          ┌────────────────────┼─────────────────────┐
          │ │ │
          ▼ ▼ ▼
     Customer Order Payment
     Service Service Service
          │ │ │
       Customer DB Order DB Payment DB
          │ │ │
          └────────────────┬───┴─────────────────────┘
                           │
                         Kafka
                           │
                ┌──────────┼──────────┐
                ▼ ▼ ▼
             Notify Inventory Analytics

        ─────────────────────────────────────
        Security / Observability / Config / CI-CD
```

 **Key idea:** don't design the system as _“UI → 20 microservices.”_ Design it as **business domains → independently deployable services → UI experiences**, with Gateway/BFF providing a clean boundary.

 If you tell me whether you're using **React or Angular**, I can next give you a **complete architecture diagram + Spring Boot package structure + database design + API design + UI folder structure** for a real project.
