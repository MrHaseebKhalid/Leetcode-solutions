<h1 align="center">LeetCode Solutions</h1>

<p align="center">
  My LeetCode practice in Python, synced automatically from my LeetCode account.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Solved-26-FF8A3D?style=flat-square" alt="26 problems solved" />
  <a href="https://github.com/MrHaseebKhalid/Leetcode-solutions/actions/workflows/leetcode.yml"><img src="https://github.com/MrHaseebKhalid/Leetcode-solutions/actions/workflows/leetcode.yml/badge.svg" alt="Sync LeetCode workflow" /></a>
</p>

---

## Why this repo exists

I direct AI agents to write most of my production code, so I keep my own problem-solving sharp here: arrays, strings, hashing, two pointers, stacks and linked lists, solved by hand.

## How it works

- Each problem lives in its own folder, named `<problem-number>-<problem-slug>`.
- Every folder holds the problem statement (`README.md`) and my accepted solution (`solution.py`).
- A GitHub Actions workflow ([`leetcode.yml`](.github/workflows/leetcode.yml)) runs [`joshcai/leetcode-sync`](https://github.com/joshcai/leetcode-sync) every day at 08:00 UTC and commits new accepted submissions. It reads my LeetCode session from repository secrets, so no credentials live in the code.

## Problems

The table below lists the 26 problems synced so far. New ones appear as folders first.

| # | Problem | Solution |
| ---: | :--- | :--- |
| 1 | [Two Sum](https://leetcode.com/problems/two-sum/) | [Python](./0001-two-sum/solution.py) |
| 9 | [Palindrome Number](https://leetcode.com/problems/palindrome-number/) | [Python](./0009-palindrome-number/solution.py) |
| 13 | [Roman to Integer](https://leetcode.com/problems/roman-to-integer/) | [Python](./0013-roman-to-integer/solution.py) |
| 14 | [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/) | [Python](./0014-longest-common-prefix/solution.py) |
| 15 | [3Sum](https://leetcode.com/problems/3sum/) | [Python](./0015-3sum/solution.py) |
| 20 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | [Python](./0020-valid-parentheses/solution.py) |
| 21 | [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | [Python](./0021-merge-two-sorted-lists/solution.py) |
| 28 | [Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/) | [Python](./0028-find-the-index-of-the-first-occurrence-in-a-string/solution.py) |
| 58 | [Length of Last Word](https://leetcode.com/problems/length-of-last-word/) | [Python](./0058-length-of-last-word/solution.py) |
| 66 | [Plus One](https://leetcode.com/problems/plus-one/) | [Python](./0066-plus-one/solution.py) |
| 67 | [Add Binary](https://leetcode.com/problems/add-binary/) | [Python](./0067-add-binary/solution.py) |
| 88 | [Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) | [Python](./0088-merge-sorted-array/solution.py) |
| 125 | [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) | [Python](./0125-valid-palindrome/solution.py) |
| 136 | [Single Number](https://leetcode.com/problems/single-number/) | [Python](./0136-single-number/solution.py) |
| 168 | [Excel Sheet Column Title](https://leetcode.com/problems/excel-sheet-column-title/) | [Python](./0168-excel-sheet-column-title/solution.py) |
| 171 | [Excel Sheet Column Number](https://leetcode.com/problems/excel-sheet-column-number/) | [Python](./0171-excel-sheet-column-number/solution.py) |
| 217 | [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) | [Python](./0217-contains-duplicate/solution.py) |
| 219 | [Contains Duplicate II](https://leetcode.com/problems/contains-duplicate-ii/) | [Python](./0219-contains-duplicate-ii/solution.py) |
| 242 | [Valid Anagram](https://leetcode.com/problems/valid-anagram/) | [Python](./0242-valid-anagram/solution.py) |
| 268 | [Missing Number](https://leetcode.com/problems/missing-number/) | [Python](./0268-missing-number/solution.py) |
| 283 | [Move Zeroes](https://leetcode.com/problems/move-zeroes/) | [Python](./0283-move-zeroes/solution.py) |
| 290 | [Word Pattern](https://leetcode.com/problems/word-pattern/) | [Python](./0290-word-pattern/solution.py) |
| 344 | [Reverse String](https://leetcode.com/problems/reverse-string/) | [Python](./0344-reverse-string/solution.py) |
| 345 | [Reverse Vowels of a String](https://leetcode.com/problems/reverse-vowels-of-a-string/) | [Python](./0345-reverse-vowels-of-a-string/solution.py) |
| 383 | [Ransom Note](https://leetcode.com/problems/ransom-note/) | [Python](./0383-ransom-note/solution.py) |
| 1386 | [Shift 2D Grid](https://leetcode.com/problems/shift-2d-grid/) | [Python](./1386-shift-2d-grid/solution.py) |

## Run a solution

Solutions are written for LeetCode's Python 3 judge, so each file defines a `Solution` class. To try one locally, add the `typing` import LeetCode provides and a call at the bottom of the file:

```python
from typing import List  # first line of the file

print(Solution().twoSum([2, 7, 11, 15], 9))  # [0, 1]
```

## Author

**Haseeb Khalid** · [mrhaseebkhalid.com](https://mrhaseebkhalid.com) · [GitHub](https://github.com/MrHaseebKhalid) · [LinkedIn](https://linkedin.com/in/mrhaseebkhalid)
