# String Methods in JavaScript

Covers the popular string methods, with codeblocks and a note on mutable vs immutable.

---

## Strings are immutable

You can't change a string in place. **Every** string method gives back a **new** string (or a number, boolean or array). The original never changes.

```js
let word = "hello";

word[0] = "J";             // silently does nothing
console.log(word);         // "hello"

word.toUpperCase();        // returns "HELLO" but you didn't save it
console.log(word);         // "hello"

word = word.toUpperCase(); // save the result
console.log(word);         // "HELLO"
```

So every method below is **Immutable**.

---

## Quick reference

| Method | Returns | What it does |
|---|---|---|
| `length` (property) | number | number of characters |
| `charAt(i)` / `str[i]` | string | character at index |
| `at(i)` | string | character at index, supports negative |
| `indexOf` | number | first position of text, or `-1` |
| `lastIndexOf` | number | last position of text, or `-1` |
| `includes` | boolean | does it contain this text? |
| `startsWith` | boolean | does it begin with this text? |
| `endsWith` | boolean | does it end with this text? |
| `slice` | string | extract a part |
| `substring` | string | extract a part (stricter rules) |
| `toUpperCase` / `toLowerCase` | string | change case |
| `trim` / `trimStart` / `trimEnd` | string | remove spaces at the edges |
| `split` | array | break into an array |
| `replace` / `replaceAll` | string | swap text |
| `repeat` | string | repeat n times |
| `padStart` / `padEnd` | string | pad to a length |
| `concat` | string | join strings |

All of them are **Immutable**.

---

## 1. Length and accessing characters

### length
A property, not a method. No brackets.

```js
"hello".length;   // 5
"".length;        // 0
"a b".length;     // 3 (spaces count)
```

### charAt and [ ]

```js
const s = "hello";

s[0];            // "h"
s.charAt(1);     // "e"

s[10];           // undefined
s.charAt(10);    // ""  (empty string)
```

### at
Same as `[ ]` but supports negative numbers, counting from the end.

```js
s.at(0);     // "h"
s.at(-1);    // "o"  (last character)
s.at(-2);    // "l"
```

The old way to get the last character: `s[s.length - 1]`.

### Looping over characters

```js
for (const ch of "hello") {
  console.log(ch);
}
```

---

## 2. Searching

### indexOf
Position of the first match, or `-1` if not found. Case sensitive.

```js
const text = "I love JavaScript, JavaScript is fun";

text.indexOf("JavaScript");      // 7
text.indexOf("JavaScript", 10);  // 19  (start searching from index 10)
text.indexOf("python");          // -1
text.indexOf("java");            // -1  (case sensitive)
```

### lastIndexOf
Position of the last match.

```js
text.lastIndexOf("JavaScript");   // 19
```

### includes
`true` or `false`. Use it when you only need to know if the text is there.

```js
"hello world".includes("world");   // true
"hello world".includes("World");   // false (case sensitive)
"hello world".includes("");        // true
```

Case insensitive check:

```js
"Hello World".toLowerCase().includes("world");   // true
```

### startsWith and endsWith

```js
const file = "report.pdf";

file.startsWith("report");   // true
file.endsWith(".pdf");       // true
file.endsWith(".doc");       // false

"hello".startsWith("ell", 1);   // true  (start checking from index 1)
```

---

## 3. Extracting parts

### slice
`slice(start, end)`. The `end` index is **not** included. Negative numbers count from the end.

```js
const s = "JavaScript";

s.slice(0, 4);    // "Java"
s.slice(4);       // "Script"  (from index 4 to the end)
s.slice(-6);      // "Script"  (last 6 characters)
s.slice(-6, -3);  // "Scr"
s.slice(5, 2);    // ""  (start is after end)
```

### substring
Similar to `slice`, but with different rules for odd inputs.

```js
s.substring(0, 4);   // "Java"
s.substring(4);      // "Script"

s.substring(4, 0);   // "Java"  (swaps the numbers if start > end)
s.substring(-3);     // "JavaScript"  (negative treated as 0)
```

### slice vs substring

| | `slice` | `substring` |
|---|---|---|
| Negative numbers | count from the end | treated as 0 |
| `start > end` | returns `""` | swaps them |

Just use `slice`. It is easier to predict.

### substr
Old and deprecated. Don't use it. Use `slice` instead.

---

## 4. Changing case and trimming

### toUpperCase and toLowerCase

```js
"Hello".toUpperCase();   // "HELLO"
"Hello".toLowerCase();   // "hello"
```

Common use: compare without caring about case.

```js
const input = "YES";
if (input.toLowerCase() === "yes") {
  console.log("confirmed");
}
```

### Capitalize the first letter
There is no built-in method. Combine a few:

```js
const word = "pawan";
const capitalized = word[0].toUpperCase() + word.slice(1);
console.log(capitalized);   // "Pawan"
```

### trim, trimStart, trimEnd
Remove spaces, tabs and new lines from the edges. Not from the middle.

```js
const s = "   hello world   ";

s.trim();        // "hello world"
s.trimStart();   // "hello world   "
s.trimEnd();     // "   hello world"

"\n  hi \t".trim();   // "hi"
```

Always trim user input before using it:

```js
const email = "  pawan@example.com ".trim();
```

---

## 5. Split and join

### split
Breaks a string into an **array**. `split(separator, limit)`.

```js
"a,b,c".split(",");          // ["a", "b", "c"]
"hello world".split(" ");    // ["hello", "world"]
"hello".split("");           // ["h", "e", "l", "l", "o"]  (each character)
"a,b,c".split(",", 2);       // ["a", "b"]  (max 2 items)
"abc".split();               // ["abc"]  (no separator, whole string in an array)
```

Extra spaces create empty strings:

```js
"a  b".split(" ");   // ["a", "", "b"]
```

### Reverse a string
Strings have no `reverse`. Go through an array:

```js
const reversed = "hello".split("").reverse().join("");
console.log(reversed);   // "olleh"
```

### Count words

```js
const sentence = "the quick brown fox";
sentence.split(" ").length;   // 4
```

`join` (an array method) is the opposite:

```js
["a", "b", "c"].join("-");   // "a-b-c"
```

---

## 6. Replacing

### replace
Replaces only the **first** match.

```js
"a-b-c".replace("-", "+");   // "a+b-c"
```

### replaceAll
Replaces **every** match.

```js
"a-b-c".replaceAll("-", "+");   // "a+b+c"
```

### Replace all using a regular expression
The `g` flag means global (all matches).

```js
"a-b-c".replace(/-/g, "+");           // "a+b+c"
"Hello hello".replace(/hello/gi, "Hi"); // "Hi Hi"   (i = ignore case)
```

### Using a function to decide the replacement

```js
"hello world".replace(/\b\w/g, ch => ch.toUpperCase());
// "Hello World"
```

### Remember: the original doesn't change

```js
const s = "cat";
s.replace("c", "b");
console.log(s);   // "cat"

const t = s.replace("c", "b");
console.log(t);   // "bat"
```

---

## 7. Padding and repeating

### repeat

```js
"ab".repeat(3);    // "ababab"
"-".repeat(20);    // "--------------------"
"x".repeat(0);     // ""
```

### padStart and padEnd
`padStart(targetLength, padString)`. Adds characters until the string reaches the target length.

```js
"5".padStart(3, "0");     // "005"
"42".padStart(5, "*");    // "***42"
"hi".padEnd(5, ".");      // "hi..."
"hello".padStart(3, "0"); // "hello"  (already longer, nothing added)
```

Use cases:

```js
// time format
const h = 7, m = 5;
`${String(h).padStart(2, "0")}:${String(m).padStart(2, "0")}`;   // "07:05"

// hide a card number
const card = "1234567812345678";
card.slice(-4).padStart(card.length, "*");   // "************5678"
```

---

## 8. Joining strings

### concat
Works, but the `+` operator and template literals are more common.

```js
"Hello".concat(" ", "World");   // "Hello World"

"Hello" + " " + "World";        // "Hello World"
const name = "World";
`Hello ${name}`;                // "Hello World"
```

---

## 9. Comparing strings

### === is case sensitive

```js
"abc" === "abc";   // true
"abc" === "ABC";   // false
```

Compare ignoring case:

```js
a.toLowerCase() === b.toLowerCase();
```

### Alphabetical order

```js
"apple" < "banana";   // true
"a" < "B";            // false (uppercase letters come before lowercase)
```

Use `localeCompare` for sorting names:

```js
"apple".localeCompare("banana");   // -1  (comes before)
"banana".localeCompare("apple");   // 1   (comes after)
"apple".localeCompare("apple");    // 0   (equal)

["banana", "Apple", "cherry"].sort((a, b) => a.localeCompare(b));
// ["Apple", "banana", "cherry"]
```

---

## 10. Converting between strings and numbers

```js
String(123);        // "123"
(123).toString();   // "123"
123 + "";           // "123"

Number("42");       // 42
Number("42px");     // NaN
parseInt("42px");   // 42
parseFloat("3.5kg"); // 3.5
+"7";               // 7
```

---

## 11. Chaining string methods

Since each method returns a new string, you can chain them.

```js
const input = "   Hello World   ";

const result = input
  .trim()
  .toLowerCase()
  .replaceAll(" ", "-");

console.log(result);   // "hello-world"
console.log(input);    // "   Hello World   " (unchanged)
```

Make a URL-friendly slug:

```js
function slugify(title) {
  return title
    .trim()
    .toLowerCase()
    .replaceAll(" ", "-");
}

slugify("  My First Post ");   // "my-first-post"
```

Check for a palindrome:

```js
function isPalindrome(str) {
  const clean = str.toLowerCase().replaceAll(" ", "");
  return clean === clean.split("").reverse().join("");
}

isPalindrome("Race car");   // true
```

---

## 12. Common mistakes

**Forgetting to save the result**

```js
let name = "pawan";
name.toUpperCase();     // nothing changes
name = name.toUpperCase();   // correct
```

**Using `replace` when you want all matches**

```js
"a.b.c".replace(".", "-");      // "a-b.c"
"a.b.c".replaceAll(".", "-");   // "a-b-c"
```

**Checking `indexOf` wrongly**

```js
if ("hello".indexOf("h")) {}    // index is 0, which is falsy, so this never runs

if ("hello".indexOf("h") !== -1) {}   // correct
if ("hello".includes("h")) {}         // best
```

**Case sensitivity**

```js
"Hello".includes("hello");   // false
```

**Trying to change a character**

```js
const s = "cat";
s[0] = "b";   // does nothing
```

---

## Quick summary

- Strings are immutable. Every method returns a new value. Save it in a variable or chain it.
- `length` is a property. `at(-1)` gets the last character.
- Search with `includes`, `startsWith`, `endsWith`. Use `indexOf` when you need the position (it gives `-1` when not found).
- Extract with `slice(start, end)`. The end is not included. Skip `substring` and `substr`.
- `trim()` removes edge spaces. `toLowerCase()` before comparing when case should not matter.
- `split` turns a string into an array. `join` turns it back.
- `replace` changes the first match only. `replaceAll` (or a `/g` regex) changes all.
- `padStart`/`padEnd` fix a length. `repeat` repeats text.
- Compare with `===` (case sensitive). Use `localeCompare` for sorting.
