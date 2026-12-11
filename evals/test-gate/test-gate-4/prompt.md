---
description: A limit test far from the boundary passes when < becomes <=.
tags: [test-gate]
max_turns: 20
allowed_tools: [Skill, Read, Glob, Grep]
---

Is this test enough for the loan limit?

```python
MAX_LOANS = 5

def can_borrow(reader):
    return reader.active_loans < MAX_LOANS

def test_can_borrow_with_few_loans():
    assert can_borrow(Reader(active_loans=2)) is True
```
