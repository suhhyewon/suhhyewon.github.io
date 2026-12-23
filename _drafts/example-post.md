---
title: Example post
description: One line that shows under the title on the blog page.
math: true
---

Write in plain Markdown. Files in `_drafts/` stay off the site, but anyone can read them in a public repo.

## A section

Links look like [this](https://example.com), and code looks like this:

```python
def reward(trajectory, constraints):
    return sum(c.holds(trajectory) for c in constraints) / len(constraints)
```

With `math: true` at the top, LaTeX works inline, \\(r = \frac{1}{n}\sum_i c_i\\), and on its own line:

$$
\nabla_\theta J(\theta) = \mathbb{E}\left[\nabla_\theta \log \pi_\theta(a \mid s)\, A(s, a)\right]
$$

> Quotes look like this.

To add a figure, put the image in `assets/` and write `![What it shows](/assets/figure.png)`.
