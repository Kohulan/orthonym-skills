---
description: A test that reads today's date twice and asserts a private call fails on right code.
tags: [test-gate]
max_turns: 20
allowed_tools: [Skill, Read, Glob, Grep]
---

This test fails in CI now and then, mostly on the nightly run. The fee code has not changed in months. Is the test the problem?

```python
@pytest.fixture
def loan():
    return Loan(book=BOOK, due=date.today() - timedelta(days=1))

def test_late_fee(loan):
    calc = Mock(wraps=FeeCalculator())
    loan.fee_calculator = calc
    assert loan.fee(returned=date.today()) == Decimal("0.50")
    calc._daily_rate.assert_called_once_with(BOOK)
```
