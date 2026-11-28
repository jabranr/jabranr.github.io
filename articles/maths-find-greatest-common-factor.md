---
layout: post
title: Find Greatest Common Factor (Maths series)
date: 2025-10-20 09:00:00
categories: articles
tags: ['articles', 'maths', 'programming', 'formulas', 'algorithm', 'factor', 'gcf', 'gcd', 'hcf', 'hcd']
excerpt: I'm re-learning maths while helping my son prepare for his 11+ test. This one is about finding the Greatest Common Factor (GCF) of a set of numbers.
comment: false
private: false
---

The GCF (or HCF) is the largest positive whole number that divides all the given numbers with no remainder. The GCF of 18 and 27 is 9.

Here are factor trees for both. Break each number into factors, then pick the highest one they share:

<div class='sm:flex sm:gap-4 sm:justify-evenly sm:[&>*]:grow'>

```js
         18
       /    \
      9      2
    /  \       \
  3     3       1
 /     /
 1    1

```

```js
         27
       /    \
      9      3
    /  \       \
  3     3       1
 /     /
 1    1
```

</div>

### Problem

A real life example:

- A baker has 24 chocolate muffins and 36 vanilla muffins.
- He wants to pack them into boxes so every box has the same number of muffins and none are left over.

### Solution

Use [Euclid's algorithm](https://en.wikipedia.org/wiki/Euclidean_algorithm):

- Subtract the smaller number from the larger one
- Keep subtracting the smaller number from the result until you reach zero
- The GCF is the number just before zero

In the example the larger number is 36 and the smaller is 24:

```md
36 - 24 = 12
24 - 12 = 12
12 - 12 = 0
```

The GCF is 12, so the baker can split both kinds of muffin evenly with nothing left over.

In JavaScript:

```js
function gcf(num1, num2) {
  const max = Math.max(num1, num2);
  const min = Math.min(num1, num2);
  const diff = max - min;

  if (diff > 0) return gcf(min, diff);
  return min;
}
```

Example:

```js
gcf(24, 36); // 12
```

### GCF for more than two numbers

With more than two numbers it gets more interesting. You can use the same algorithm on the two largest numbers first, then on that result and the next number. For 20, 50 and 125:

```
answer = GCF(GCF(125, 50), 20)
```

A helper to get the two largest numbers from a list:

```js
function getTwoLargest(...args) {
  const max = Math.max(...args);
  const rest = args.filter((n) => n !== max);
  const secondMax = Math.max(...rest);
  return [max, secondMax];
}
```

And the GCF function updated to use it:

```js
// accept unknown list of numbers
function gcf(...args) {
  // reduce to 2 max numbers if needed
  const [num1, num2] = args.length > 2 ? getTwoLargest(...args) : args;

  // rest of the methods remains same as before
  const max = Math.max(num1, num2);
  const min = Math.min(num1, num2);
  const diff = max - min;

  if (diff > 0) return gcf(min, diff);
  return min;
}
```

Example:

```js
gcf(20, 50, 125); // GCF of all three is 25
```

The same method also finds:

- Greatest Common Denominator (GCD)
- Greatest Common Divisor (GCD)

> ### Maths meets programming
>
> Helping my son, Omer, prepare for the 11+ test got me interested in maths again. I've been programming for over 20 years, so I kept turning the formulas we covered into code. These posts are my notes from that.
>
> > These problems are simple and you'll find them solved on plenty of coding sites. This is just me working through them.

### Others in the Maths series

- [Find sum of Consecutive numbers](/articles/maths-sum-of-consecutive-numbers/)
