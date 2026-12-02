---
layout: post
title: Sum of consecutive numbers (Maths series)
description: 'Sum consecutive numbers from 1 to n with the formula n(n + 1) / 2 instead of a loop, plus a short JavaScript function. Part of my maths series for the 11+.'
date: 2025-10-19 09:00:00
categories: articles
tags: ['articles', 'maths', 'programming', 'formulas', 'algorithm', 'sum']
excerpt: I'm re-learning maths while helping my son prepare for his 11+ test. This one is about adding up a run of consecutive numbers.
comment: false
private: false
---

> ### Maths meets programming
>
> Helping my son prepare for the 11+ test got me interested in maths again. I've been programming for over 20 years, so I kept turning the formulas we covered into code. These posts are my notes from that.
>
> > These problems are simple and you'll find them solved on plenty of coding sites. This is just me working through them.

The task: add up `n` consecutive numbers. For `1,2,3,4,5` that's `1 + 2 + 3 + 4 + 5 = 15`.

### Problem

With five numbers it's easy. With a few hundred it gets tedious fast.

### Solution

My first thought for `1, 2, 3, ..., n` was to loop through the numbers. You don't need to. This formula does it in one step:

<math>
  <mrow>
    <mi>x</mi>
    <mo>=</mo>
    <mfrac>
      <mrow>
        <mi>n</mi>
        <mo>(</mo>
        <mi>n</mi>
        <mo>+</mo>
        <mi>1</mi>
        <mo>)</mo>
      </mrow>
      <mrow>
        <mi>2</mi>
      </mrow>
    </mfrac>
  </mrow>
</math>

> `n` is the largest number in the list, so for `1,2,3,4...100`, `n = 100`.

In JavaScript:

```js
function sum(...args) {
  const n = Math.max(...args);
  return (n * (n + 1)) / 2;
}
```

Example:

```js
sum(1, 2, 3, 4, 5); // 15
```

### Others in the Maths series

- [Find Greatest Common Factor (GCF)](/articles/maths-find-greatest-common-factor/)
