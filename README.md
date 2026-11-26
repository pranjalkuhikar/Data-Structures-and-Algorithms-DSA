# Data Structures & Algorithms

**Working through the [Striver A2Z DSA sheet](https://takeuforward.org/strivers-a2z-dsa-course/strivers-a2z-dsa-course-sheet-2/) in JavaScript — problem by problem, with the approach and complexity noted next to every solution.**

![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E)
![Progress](https://img.shields.io/badge/progress-step_3_of_18-blue?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

---

## Why this repo exists

Two years of shipping product code teaches you architecture and nothing about
asymptotics. This is the deliberate counterweight: one problem at a time, brute
force first, then the optimised pass, with the complexity written down so future-me
can re-derive it in 30 seconds instead of re-solving it.

Each solution file follows the same shape:

```js
// Problem:  Two Sum
// Approach: hash map of seen values — trade O(n) space for O(n) time
// Time:     O(n)      Space: O(n)
// Note:     two-pointer variant needs a sorted input; not applicable here
```

## Progress

| Step | Topic | Status |
|:--|:--|:--:|
| Step 1 | Basics — patterns, maths, recursion, hashing | ✅ done |
| Step 2 | Sorting techniques | ✅ done |
| Step 3 | Arrays — easy & medium | ✅ done |
| Step 4 | Binary search | ⬜ next |
| Step 5+ | Strings → DP → graphs → trees | ⬜ planned |

## Layout

Every topic folder holds two files: `index.js` (the solutions) and `Readme.md`
(the write-up with a table of contents).

```
Step1/
├── Patterns/          # square, triangle and diamond grids
├── Basic_Maths/       # digits, divisors, primes, GCD
├── Basic_Recursion/   # recursion before DP
└── Basic_Hashing/     # frequency maps, prefix-style counting
Step2/
├── Searching/         # linear and binary search
├── Sorting-1/         # selection, bubble, insertion
└── Sorting-2/         # merge and quick sort
Step3/
├── Easy/              # array traversal, max/second-max, etc.
└── Medium/            # harder array patterns
```

Run any folder directly — no build step, no dependencies:

```bash
node Step3/Easy/index.js
```

## Conventions

- No dependencies — every folder runs with plain `node`.
- Each solution carries a header comment: question, then **Time** and **Space**
  complexity, so the approach is reviewable without reading the code.
- Brute force stays in the file when an optimised version replaces it, commented
  out — the reasoning is worth more than the final code.

---

## License

MIT © [Pranjal Kuhikar](https://pranjalkuhikar.com)
