---
description: A test that sleeps, reads the clock and asserts a private call fails on right code.
tags: [test-gate]
max_turns: 20
allowed_tools: [Skill, Read, Glob, Grep]
---

Review this test from a PR. It is green on my machine.

```python
def test_loan_expires():
    loan = Loan(book, reader, days=0.00002)  # about 2 seconds
    time.sleep(2)
    assert loan.is_overdue(datetime.now())
    assert loan._check_due_called
```
