# Swift String Notes


## 0. Swift String Basics to Remember

Swift `String` is Unicode-aware and does **not** support integer
subscripting like `text[0]`.

For interview algorithms where two-pointer/index access is useful:

``` swift
let chars = Array(text)
```

Useful collection choices:

-   **Set** → membership, uniqueness, duplicates, "have I seen this?"
-   **Dictionary** → frequency/counting, last-seen index
-   **Two pointers** → palindrome, manual reverse
-   **Sliding window** → longest substring without repeating characters

Useful frequency syntax:

``` swift
frequency[char, default: 0] += 1
```

------------------------------------------------------------------------

# 1. Pangram --- Contains All A--Z

### Problem

Return `true` if the input contains every English alphabet letter `A`
through `Z` at least once.

Examples:

``` text
"The quick brown fox jumps over the lazy dog" -> true
"Hello world" -> false
"🔥123! The quick brown fox 🦊 jumps over the lazy dog 😂" -> true
```

### Interview clarification

Before coding, ask:

> Do you mean the 26 English letters A--Z, case-insensitive? Should
> numbers, spaces, punctuation, and other Unicode characters such as
> emojis be ignored?

### Solution 1 --- Set + filtering

``` swift
func isPangram(_ input: String) -> Bool {
    var letters = Set<Character>()

    for char in input.lowercased() {
        if char >= "a" && char <= "z" {
            letters.insert(char)

            if letters.count == 26 {
                return true
            }
        }
    }

    return false
}
```

### Why emojis are okay

Swift `Character` is Unicode-aware. Emojis can exist in the input, but
this requirement is specifically `a...z`, so everything else is ignored.

### Solution 2 --- Subset approach

``` swift
func isPangram(_ input: String) -> Bool {
    let alphabet = Set("abcdefghijklmnopqrstuvwxyz")
    let inputCharacters = Set(input.lowercased())

    return alphabet.isSubset(of: inputCharacters)
}
```

This is especially readable because it directly expresses:

> Are all required alphabet characters contained in the input?

**Time:** `O(n)`\
**Extra space:** effectively `O(1)` for the English alphabet
requirement, although the second version may store all distinct input
characters.

------------------------------------------------------------------------

# 2. Palindrome

### Problem

Determine whether a string reads the same forward and backward.

``` text
"madam" -> true
"racecar" -> true
"hello" -> false
```

### Solution --- Two pointers

``` swift
func isPalindrome(_ text: String) -> Bool {
    let chars = Array(text)

    var left = 0
    var right = chars.count - 1

    while left < right {
        if chars[left] != chars[right] {
            return false
        }

        left += 1
        right -= 1
    }

    return true
}
```

**Pattern:** Two pointers\
**Time:** `O(n)`\
**Space:** `O(n)` because of `Array(text)`.

------------------------------------------------------------------------

# 3. First Unique Character

### Problem

Return the first character that occurs exactly once.

``` text
"leetcode" -> "l"
"aabbcddee" -> "c"
"programming" -> "p"
```

### Solution --- Frequency dictionary

``` swift
func firstUniqueCharacter(_ text: String) -> Character? {
    var frequency: [Character: Int] = [:]

    for char in text {
        frequency[char, default: 0] += 1
    }

    for char in text {
        if frequency[char] == 1 {
            return char
        }
    }

    return nil
}
```

**Pattern:** Dictionary / frequency counting\
**Time:** `O(n)`\
**Space:** `O(n)`

### Interview follow-up

Two passes are still `O(n)`:

``` text
O(n) + O(n) = O(2n) = O(n)
```

------------------------------------------------------------------------

# 4. Reverse String

### Simple Swift solution

``` swift
func reverseString(_ text: String) -> String {
    String(text.reversed())
}
```

### Manual interview solution

``` swift
func reverseString(_ text: String) -> String {
    var chars = Array(text)

    var left = 0
    var right = chars.count - 1

    while left < right {
        chars.swapAt(left, right)
        left += 1
        right -= 1
    }

    return String(chars)
}
```

**Pattern:** Two pointers\
**Time:** `O(n)`

------------------------------------------------------------------------

# 5. Longest Substring Without Repeating Characters

### Problem

Find the length of the longest substring containing no repeated
characters.

``` text
"abcabcbb" -> 3   // "abc"
"bbbbb"    -> 1   // "b"
"pwwkew"   -> 3   // "wke"
```

## Solution 1 --- Sliding Window + Set

``` swift
func lengthOfLongestSubstring(_ text: String) -> Int {
    let chars = Array(text)

    var seen = Set<Character>()
    var left = 0
    var maxLength = 0

    for right in 0..<chars.count {
        while seen.contains(chars[right]) {
            seen.remove(chars[left])
            left += 1
        }

        seen.insert(chars[right])
        maxLength = max(maxLength, right - left + 1)
    }

    return maxLength
}
```

### Explanation

Maintain a window containing unique characters.

When the new character already exists:

1.  Remove characters from the left.
2.  Continue until the duplicate is gone.
3.  Insert the new character.
4.  Update the maximum window length.

**Pattern:** Sliding window\
**Time:** `O(n)`\
**Space:** `O(n)`

## Solution 2 --- Last Seen Index

``` swift
func lengthOfLongestSubstring(_ text: String) -> Int {
    let chars = Array(text)

    var lastSeen: [Character: Int] = [:]
    var left = 0
    var maxLength = 0

    for right in 0..<chars.count {
        let char = chars[right]

        if let previousIndex = lastSeen[char],
           previousIndex >= left {
            left = previousIndex + 1
        }

        lastSeen[char] = right
        maxLength = max(maxLength, right - left + 1)
    }

    return maxLength
}
```

------------------------------------------------------------------------

# 6. Anagram

### Problem

Two strings are anagrams if they contain the same characters with the
same frequencies, but possibly in a different order.

``` text
"listen", "silent" -> true
"triangle", "integral" -> true
"hello", "world" -> false
```

## Solution 1 --- Frequency Dictionary

``` swift
func isAnagram(_ first: String, _ second: String) -> Bool {
    guard first.count == second.count else {
        return false
    }

    var frequency: [Character: Int] = [:]

    for char in first {
        frequency[char, default: 0] += 1
    }

    for char in second {
        guard let count = frequency[char],
              count > 0 else {
            return false
        }

        frequency[char] = count - 1
    }

    return true
}
```

**Time:** `O(n)`\
**Space:** `O(n)`

## Solution 2 --- Sorting

``` swift
func isAnagram(_ first: String, _ second: String) -> Bool {
    first.sorted() == second.sorted()
}
```

**Time:** `O(n log n)`

### Interview answer

Mention both approaches:

> Sorting gives a very simple solution, but it is `O(n log n)`. A
> frequency dictionary can solve it in `O(n)` time.

### Clarify case sensitivity

``` text
"Listen" vs "Silent"
```

Ask whether these should be considered anagrams. If comparison is
case-insensitive, normalize first:

``` swift
let first = first.lowercased()
let second = second.lowercased()
```

------------------------------------------------------------------------

# 7. Character Frequency

### Problem

Count how many times each character occurs.

``` text
"banana"

b -> 1
a -> 3
n -> 2
```

### Solution

``` swift
func characterFrequency(_ text: String) -> [Character: Int] {
    var frequency: [Character: Int] = [:]

    for char in text {
        frequency[char, default: 0] += 1
    }

    return frequency
}
```

**Pattern:** Dictionary\
**Time:** `O(n)`

Memorize:

``` swift
dictionary[key, default: 0] += 1
```

------------------------------------------------------------------------

# 8. Remove Duplicate Characters

### Problem

Remove repeated characters while preserving their first occurrence.

``` text
"banana" -> "ban"
"programming" -> "progamin"
```

### Solution

``` swift
func removeDuplicates(_ text: String) -> String {
    var seen = Set<Character>()
    var result = ""

    for char in text {
        if seen.insert(char).inserted {
            result.append(char)
        }
    }

    return result
}
```

### Useful Swift API

``` swift
seen.insert(char).inserted
```

`Set.insert` returns information indicating whether the value was newly
inserted.

**Pattern:** Set\
**Time:** `O(n)`

------------------------------------------------------------------------

# 9. String Compression

### Problem

Compress consecutive repeated characters.

``` text
"aaabbccccd" -> "a3b2c4d1"
```

### Solution

``` swift
func compress(_ text: String) -> String {
    let chars = Array(text)

    guard !chars.isEmpty else {
        return ""
    }

    var result = ""
    var count = 1

    for index in 1..<chars.count {
        if chars[index] == chars[index - 1] {
            count += 1
        } else {
            result.append(chars[index - 1])
            result += String(count)
            count = 1
        }
    }

    result.append(chars[chars.count - 1])
    result += String(count)

    return result
}
```

**Pattern:** Sequential scan\
**Time:** `O(n)`

### Common mistake

Do not forget to append the **last group** after the loop.

------------------------------------------------------------------------

# 10. Reverse Words

### Problem

Reverse the order of words.

``` text
"Swift is awesome"
```

becomes:

``` text
"awesome is Swift"
```

### Solution

``` swift
func reverseWords(_ text: String) -> String {
    text
        .split(separator: " ")
        .reversed()
        .joined(separator: " ")
}
```

**Time:** `O(n)`

------------------------------------------------------------------------

# Pattern Recognition Cheat Sheet

  If the problem says...                  Think...
  --------------------------------------- -----------------
  Is this character/value present?        `Set`
  Need unique values                      `Set`
  Need all A--Z                           `Set` / subset
  Count occurrences                       `Dictionary`
  First non-repeating character           `Dictionary`
  Anagram                                 `Dictionary`
  Compare from both ends                  Two pointers
  Palindrome                              Two pointers
  Reverse manually                        Two pointers
  Longest/shortest contiguous substring   Sliding window
  Consecutive repeated characters         Sequential scan

------------------------------------------------------------------------

# Interview Workflow

Do not immediately start coding.

## Step 1 --- Clarify

For string questions, consider asking:

-   Is comparison case-sensitive?
-   Should spaces be considered?
-   Should punctuation be considered?
-   Can the input contain numbers?
-   Can it contain Unicode/emojis?
-   What should I return for an empty string?

Example for the pangram problem:

> "Just to clarify, we're checking for all 26 English letters A--Z,
> case-insensitive, and other characters such as spaces, numbers,
> punctuation, and emojis can be ignored. Correct?"

## Step 2 --- Identify the pattern

Examples:

``` text
unique / exists        -> Set
frequency / count      -> Dictionary
both ends              -> Two pointers
substring/window       -> Sliding window
```

## Step 3 --- Explain before coding

Example:

> "Since I only need to know whether each required letter has appeared,
> I'll use a Set. Sets remove duplicates and provide efficient
> membership checks."

## Step 4 --- Code

Keep the implementation simple and readable.

## Step 5 --- Test manually

Always test at least:

``` text
Normal input
Empty input
Duplicates
Uppercase/lowercase
Special characters
```

When relevant, test:

``` text
🔥 😂 123 ! @ #
```

## Step 6 --- Complexity

Be ready to state:

``` text
Time: O(n)
Space: O(n)
```

or explain when the space is bounded, such as the 26 English letters.

------------------------------------------------------------------------

# Rapid Revision

Before an interview, make sure you can write these without looking:

``` swift
var seen = Set<Character>()
```

``` swift
var frequency: [Character: Int] = [:]
```

``` swift
frequency[char, default: 0] += 1
```

``` swift
let chars = Array(text)
```

``` swift
seen.contains(char)
```

``` swift
seen.insert(char)
```

``` swift
alphabet.isSubset(of: characters)
```

``` swift
String(text.reversed())
```

``` swift
text.lowercased()
```

And remember the four core patterns:

**Set → Dictionary → Two Pointers → Sliding Window**
