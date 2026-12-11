---
name: test-gate
description: "Checks that a test fails on some plausible wrong code, such as a guard that always allows or always refuses, an empty result, an identity transform or a missing lock, and gates each new test on five answers: behaviour, regression, owner, seam and stable. Use when writing, changing or reviewing tests: a regression test for a fix, a PR or diff that adds tests, a coverage push, a green suite that may not catch a bug, or a flaky test. Triggers on 'add a test for', 'review these tests', 'is this test enough', fail-closed guards and health checks, locks and concurrency tests, checks that loop over outputs, boundary comparisons, mocks or fixtures that already hold the answer, and tests that sleep, read the clock or assert private calls. Not for changing an existing expected value (use change-asserted-value) or deriving a property the output must satisfy (use prove-invariant)."
---

# test-gate

## The rule

A test earns its place only if some wrong code makes it fail. For every test you write or
review, name the cheapest wrong code that a real bug could produce, and check that the test
fails on it. If a plausible wrong version still passes, the test is not done.

The rule has a second half: every right version must pass. A test that fails after a
refactor that kept the behaviour, or on a rerun of the same code, reports a bug that is not
there, and a team soon learns to ignore it.

## Gate for a new test

Answer all five before adding it. A blank answer means do not add it yet.

1. **Behaviour:** the observable behaviour or contract it protects.
2. **Regression:** the credible bug that makes it fail. For a bug fix, run the test on the
   pre-fix code and watch it fail for that reason.
3. **Owner:** why existing tests miss that bug. One contract has one primary test at the
   strongest boundary; extend a parametrised case before adding a near-duplicate. A test that
   walks a whole lifecycle (create, borrow, renew, return) owns several contracts and does not
   say which one broke: split it, one behaviour per test.
4. **Seam:** if it needs an export, flag or hook that no production caller uses, test through
   the real entry point instead and drop the seam. A clock or random generator that the code
   takes as a parameter with a production default is a dependency, not a seam.
5. **Stable:** it gives the same result on every run and survives a refactor that keeps the
   behaviour (see "Signs a test fails on right code").

## Wrong code to try

Try each row that applies, in both directions.

| Code under test | Wrong versions the test must fail on |
|:---|:---|
| Guard, validator, permission or health check | always refuses, **and** always allows |
| Returns a collection | returns empty, returns everything |
| Returns a single value | `None` or null, a default value |
| Cache, dedupe, run-once | ignores the cache, runs every time |
| Lock or other concurrency control | no lock, with callers that really overlap (a `Barrier` and a slow body) |
| Transform or formatter | identity, a constant |
| Error path | nothing raised |
| TTL or timeout | a margin smaller than the clock's resolution |
| Comparison or limit (`< 5`, `>= min`) | `<` ↔ `<=`, the limit one higher, the limit one lower; needs the inputs on both sides of the edge (4 and 5 for `< 5`) |
| Compound condition (`a && b`, `!x`) | `&&` ↔ `\|\|`, the `!` dropped; each operand needs a case where it alone decides |
| Side effect (save, notify, publish) | the call removed, the call made twice; check the stored record or a fake that records the call |
| Query, SQL or HTTP route | a wrong `WHERE` clause, column or path; a mock that returns canned rows for any query cannot fail on these |

**A guard is two contracts.** "Refuses when unhealthy" also passes on a guard that refuses
everything, which is a total outage. A fail-closed check needs a test that the healthy path
still gets through. That test is required, not optional.

**A check that loops over outputs passes on no output.** "Every span is valid" holds for an
empty list. Add inputs that must produce output, with exact expected values.

**Queries need the real engine.** When the query row applies and the test mocks the
database, no wrong version from that row can make it fail. Say so in the report and propose
an integration test against the same database engine as production (a container, not an
in-memory substitute that accepts other types and syntax), labelled and run apart from the
unit tests. Do not build that infrastructure during the review.

## Signs a test cannot fail

- No assertion, or `try/except: pass` where `pytest.raises` belongs.
- The expected value comes from the code under test, or is imported from it.
- A mock or fixture already supplies the asserted answer: a backend mock that returns the
  cached value, or an autouse fixture that pre-seeds state.
- A "concurrent" test whose callers never overlap.
- A name that promises more than its input exercises.
- A production helper, export or flag that exists only for the test.
- The only assertions are "not null" or "does not throw".
- The only assertion is that a mock was called, when the call is not itself the behaviour.
  A call count is the behaviour for a cache or a run-once; for most code the result is.

## Signs a test fails on right code

- **Implementation, not behaviour:** it asserts that a private method was called, the order
  of calls that do not depend on each other, or a private field, so a refactor breaks it.
  Assert what a caller can see: the result, the raised error, the stored record, the emitted
  event.
- **Not deterministic:** it waits with `sleep` for something to happen, reads the system
  clock or time zone, uses an unseeded random generator or one created inside the code under
  test, talks to a real network service, or shares files or state with other tests. Pass in
  a fake clock and advance it, or freeze time (freezegun, time-machine) where the code
  cannot take a clock; pass a seeded generator; use a temporary directory per test. A sleep
  that only makes concurrent callers overlap, as in the lock row, is not this sign. The same
  input must give the same result on every run; if it does not, the test is broken.

## Review procedure

1. Copy the tree to a fresh directory of your own (`mktemp -d`); a shared scratch directory
   can hold another run's files. Check that the copy's tests import the copy, not an editable
   install of the real tree (print `<pkg>.__file__`). Leave the real tree as you found it.
2. For each test and fixture, pick the wrong versions from the table, in both directions.
3. Run each wrong version in the copy. A test that still passes on one is not done: fix it and
   return to this step. "Would fail" counts only after you have seen it fail.
4. Read each test for the signs it fails on right code. For a suspected flaky test, run it 20
   times; one failure is enough. Where the project has the tools, also run it in random order
   (pytest-randomly) and with another time zone (`TZ=...`). After fixing a test here, return
   to step 3: a fake clock or a fixed seed can leave a test that no longer fails on anything.
5. Report one line per test and fixture: keep, change or drop; the wrong versions you ran and
   whether the test failed on each; any sign it fails on right code; the fix, for anything
   that is not a keep.

Related: `prove-invariant` for deriving a property the output must satisfy.

The limit, single-value, compound-condition, side-effect and query rows and the "fails on
right code" signs follow Golo Roden, "Software testing: Common mistakes and how to avoid
them", heise online / iX 13/2026,
<https://www.heise.de/en/background/Software-testing-Common-mistakes-and-how-to-avoid-them-11554580.html>.
