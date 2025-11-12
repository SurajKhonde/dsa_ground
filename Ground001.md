## DSA 
### String
 #### 1.reverse a string — two pointers / in-place vs new string
 ##### Brute Force
 ```js
     function ReverseString(str) {
  let reverseStr = '';
  const splitString = str.split('');
  for (let i = splitString.length - 1; i >= 0; i--) {
    reverseStr += splitString[i];
  }
  return reverseStr;
}
 ```
 - **the built-in way:**
  ```js
  const reverseString = (s) => s.split('').reverse().join('');
  ``` 
  ##### Efficient Way 
  ```js
  function reverseString(str) {
  const arr = str.split('');
  let left = 0;
  let right = arr.length - 1;

  while (left < right) {
    [arr[left], arr[right]] = [arr[right], arr[left]];
    left++;
    right--;
  }
  return arr.join('');
  }
  ```
  #### 2.reverse words in a sentence — split/join vs manual scan

- You want to reverse the order of words in a sentence (not characters). That means:
    - Input: "I love JavaScript"
    - Output: "JavaScript love I"
A “word” usually means a maximal run of non-whitespace characters. The tricky parts are:
 - Multiple spaces/tabs/newlines between words
 - Leading/trailing spaces

Whether you want to preserve the original spacing or normalize it to single spaces
- **1) Split → Reverse → Join (clean & common)**
  **Idea**
    - Break the string into words.
    - Reverse the array of words.
    - Join back.
If you use split(/\s+/), you normalize whitespace: multiple spaces collapse into one, and leading/trailing spaces disappear.
```js
function reverseWordsSimple(s) {
  // Trim to remove leading/trailing whitespace,
  // split on one-or-more whitespace, reverse, join with single space
  return s.trim().split(/\s+/).reverse().join(' ');
}
// "  hello   world \n from JS  " -> "JS from world hello"
```
**When to use**
- You don’t care about preserving exact spacing.
- You want short, readable code.

Complexity: O(n) time, O(n) extra space for the array of words.

 **2) Manual scan from the end (no big intermediate arrays)**
 Idea

- Scan from right to left.
- Skip whitespace.
- Grab a word, append it to output.
- Insert a single space between words you append.

This also normalizes whitespace but avoids building a big words[] array.
```js
function reverseWordsScan(s) {
  let i = s.length - 1;
  let out = '';
  let first = true;

  while (i >= 0) {
    // skip whitespace
    while (i >= 0 && /\s/.test(s[i])) i--;
    if (i < 0) break;
    // mark end of a word
    let end = i;

    // move left over the word
    while (i >= 0 && !/\s/.test(s[i])) i--;
    let start = i + 1;

    // add space between words in output
    if (!first) out += ' ';
    out += s.slice(start, end + 1);
    first = false;
  }

  return out;
}

```