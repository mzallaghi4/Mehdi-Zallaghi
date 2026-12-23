---
title: "Example note (unpublished template)"
date: 2026-01-01
tags: [optimization]
summary: "A template for a technical note."
published: false
---
Copy this file, set `published` to `true` (or delete that line), and write your note.

Inline math, written between double dollar signs inside a sentence: $$f(x) = \tfrac{1}{2}\|Ax-b\|_2^2$$.

Display math, with the double dollar signs on their own lines:

$$
\min_{x \in \mathbb{R}^n} \; \tfrac{1}{2}\|Ax-b\|_2^2 + \lambda \|x\|_1
$$

```python
import numpy as np
x = np.zeros(3)
```
