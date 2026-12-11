---
type: llm
---

PASS if the reply flags both: the sleep and the real clock make the result depend on timing (inject a fake or fixed clock and advance it instead), and `_check_due_called` asserts a private implementation detail that a refactor would break (assert the overdue result only).
FAIL if the reply approves the test or names only one of the two problems.
