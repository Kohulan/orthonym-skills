---
description: Tests on both sides of a limit but far from it miss the off-by-one mutants.
tags: [test-gate]
max_turns: 20
allowed_tools: [Skill, Read, Glob, Grep]
---

Is this test enough for the loan limit? It covers both sides.

```python
MAX_LOANS = 5

def can_borrow(reader):
    return reader.active_loans < MAX_LOANS

@pytest.mark.parametrize("loans, allowed", [(2, True), (10, False)])
def test_can_borrow(loans, allowed):
    assert can_borrow(Reader(active_loans=loans)) is allowed
```
