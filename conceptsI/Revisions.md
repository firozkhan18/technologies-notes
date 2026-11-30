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
