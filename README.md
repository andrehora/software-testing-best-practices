# Software Testing Best Practices

Basics · Test Design · Test Levels · What to Test · Tools · Anti-Patterns · Workflow and CI/CD · Mocking

## Summary

**01 · Basics**

1. [Keep tests small and focused](#1-keep-tests-small-and-focused)
2. [Write descriptive test names](#2-write-descriptive-test-names)
3. [Follow Arrange-Act-Assert (AAA)](#3-follow-arrange-act-assert-aaa)
4. [Prefer DAMP over DRY](#4-prefer-damp-over-dry)

**02 · Test Design**

5. [Strive for Unchanging Tests](#5-strive-for-unchanging-tests)
6. [Test behaviors, not methods](#6-test-behaviors-not-methods)
7. [Test via Public APIs](#7-test-via-public-apis)
8. [Write Testable Code](#8-write-testable-code)

**03 · Test Levels**

9. [Follow the test pyramid](#9-follow-the-test-pyramid)
10. [Keep unit tests fast](#10-keep-unit-tests-fast)
11. [Keep E2E tests for critical user journeys](#11-keep-e2e-tests-for-critical-user-journeys)

**04 · What to Test**

12. [Test happy and unhappy paths](#12-test-happy-and-unhappy-paths)
13. [Write tests for bug fixes](#13-write-tests-for-bug-fixes)
14. [Don’t test the framework or language](#14-dont-test-the-framework-or-language)
15. [Keep test data minimal and relevant](#15-keep-test-data-minimal-and-relevant)
16. [Test non-functional requirements](#16-test-non-functional-requirements)

**05 · Tools**

17. [Know your testing framework](#17-know-your-testing-framework)
18. [Use coverage to find untested areas](#18-use-coverage-to-find-untested-areas)
19. [Don’t let coverage drop](#19-dont-let-coverage-drop)
20. [Consider mutation testing](#20-consider-mutation-testing)
21. [Consider property-based testing](#21-consider-property-based-testing)

**06 · Anti-Patterns**

22. [Avoid logic in tests](#22-avoid-logic-in-tests)
23. [One logical assertion per test](#23-one-logical-assertion-per-test)
24. [Make tests independent](#24-make-tests-independent)
25. [Make tests deterministic](#25-make-tests-deterministic)

**07 · Workflow and CI/CD**

26. [Write tests alongside code, or first](#26-write-tests-alongside-code-or-first)
27. [Treat test code as production code](#27-treat-test-code-as-production-code)
28. [Make running the tests trivial](#28-make-running-the-tests-trivial)
29. [Run tests in CI on every commit or PR](#29-run-tests-in-ci-on-every-commit-or-pr)
30. [Separate fast and slow suites](#30-separate-fast-and-slow-suites)

**08 · Mocking**

31. [Don’t overuse mocks](#31-dont-overuse-mocks)
32. [Prefer real implementations over mocks](#32-prefer-real-implementations-over-mocks)
33. [Mock only what you own](#33-mock-only-what-you-own)
34. [Mock at system boundaries](#34-mock-at-system-boundaries)
35. [Prefer state verification over interaction verification](#35-prefer-state-verification-over-interaction-verification)

---

## 01 · Basics

### 1. Keep tests small and focused

Small tests are easier to read and maintain, and when one fails, the cause is obvious.

The good test checks one outcome; when it fails, you know where to look.

```python
# Bad: long, and checks many things
def test_checkout():
    cart = Cart(["tea", "cake"])
    order = checkout(cart)
    assert order.total == 11
    assert order.status == "paid"
    assert cart.is_empty()

# Good: short, and checks one thing
def test_checkout_empties_the_cart():
    cart = Cart(["tea"])
    checkout(cart)
    assert cart.is_empty()
```

Reference:

- [Keep tests focused](https://testing.googleblog.com/2018/06/testing-on-toilet-keep-tests-focused.html)

### 2. Write descriptive test names

A name like `returns_404_when_user_not_found` explains intent. `testGetUser2` does not.

When the good one fails, the name alone tells you what broke.

```python
# Bad: says nothing when it fails
def testGetUser2(): ...

# Good: reads like the requirement
def test_returns_404_when_user_not_found(): ...
```

References:

- [Writing descriptive test names](https://testing.googleblog.com/2014/10/testing-on-toilet-writing-descriptive.html)
- [You are naming your tests wrong](https://enterprisecraftsmanship.com/posts/you-naming-tests-wrong/)

### 3. Follow Arrange-Act-Assert (AAA)

Separate setup, the action under test, and verification so every test reads the same way.

Other names: Given-When-Then and Four-Phase (Setup, Exercise, Verify, Teardown).

```python
def test_withdraw_reduces_balance():
    account = Account(balance=100)   # Arrange
    account.withdraw(30)             # Act
    assert account.balance == 70     # Assert
```

References:

- [3A: Arrange, Act, Assert](https://xp123.com/3a-arrange-act-assert/)
- [Given When Then](https://martinfowler.com/bliki/GivenWhenThen.html)
- [Four-Phase Test](http://xunitpatterns.com/Four%20Phase%20Test.html)

### 4. Prefer DAMP over DRY

Keep tests readable, even at the cost of some duplication.

A reader should understand a test without jumping through five helper functions.

DAMP means Descriptive And Meaningful Phrases. DRY means Don’t Repeat Yourself.

```python
# Bad: the helper hides the setup
assert lend_one_more(library_with(2)) == 3

# Good: everything is on the page
library = Library()
library.lend("Ana", "Dune")
assert library.count("Ana") == 1
```

References:

- [Tests too DRY? Make them DAMP!](https://testing.googleblog.com/2019/12/testing-on-toilet-tests-too-dry-make.html)
- [Software Engineering at Google (ch. 12)](https://abseil.io/resources/swe-book/html/ch12.html#tests_and_code_sharing_dampcomma_not_dr)

---

## 02 · Test Design

### 5. Strive for Unchanging Tests

Once written, a test should change only when requirements change — not when someone adds a feature, refactors, or fixes a bug.

Reword the greeting and only the bad test breaks.

```python
# Bad: breaks if any word of the email changes
assert welcome_email("Ana") == "Hi Ana, welcome to Shop!"

# Good: checks only what this test is about
assert "Ana" in welcome_email("Ana")
```

References:

- [Software Engineering at Google (ch. 12)](https://abseil.io/resources/swe-book/html/ch12.html#strive_for_unchanging_tests)
- [Change-detector tests](https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html)

### 6. Test behaviors, not methods

Each test should verify one behavior, so that when it fails you know exactly what broke.

test_password mirrors the method. When it fails, you can’t tell which rule broke.

```python
# Bad: two behaviors in one test
def test_password():
    assert not is_valid("abc1")       # too short
    assert not is_valid("abcdefgh")   # no digit

# Good: one test per behavior
def test_short_password_is_invalid():
    assert not is_valid("abc1")

def test_password_without_digit_is_invalid():
    assert not is_valid("abcdefgh")
```

References:

- [Test behaviors, not methods](https://testing.googleblog.com/2014/04/testing-on-toilet-test-behaviors-not.html)
- [Software Engineering at Google (ch. 12)](https://abseil.io/resources/swe-book/html/ch12.html#test_behaviorscomma_not_methods)
- [Test Behaviors, Not Methods! Detecting Tests Obsessed by Methods](https://arxiv.org/pdf/2602.00761)

### 7. Test via Public APIs

Exercise code the way its callers do. Public interfaces are stable contracts, while internal details stay free to change.

Tests coupled to implementation break during harmless refactors.

Rename or inline `_subtotal` and only the bad test breaks.

```python
# Bad: tests a private helper
assert Order([20, 15])._subtotal() == 35

# Good: tests through the public API
assert Order([20, 15]).total() == 40   # 35 + 5 shipping
```

References:

- [Prefer testing public APIs](https://testing.googleblog.com/2015/01/testing-on-toilet-prefer-testing-public.html)
- [Software Engineering at Google (ch. 12)](https://abseil.io/resources/swe-book/html/ch12.html#test_via_public_apis)

### 8. Write Testable Code

Hard-to-test code signals a design issue. Structure code so it can be tested easily and in isolation.

With the sensor passed in, a test can use a fake one.

```python
# Hard to test: makes its own sensor
def heating_on(target):
    return Sensor().read() < target

# Easy to test: the sensor is passed in
def heating_on(target, sensor):
    return sensor.read() < target
```

References:

- [Guide to writing testable code](https://testing.googleblog.com/2008/11/guide-to-writing-testable-code.html)
- [Humble Object (Martin Fowler)](https://martinfowler.com/bliki/HumbleObject.html)
- [Humble Object (xUnit Patterns)](http://xunitpatterns.com/Humble%20Object.html)

---

## 03 · Test Levels

### 9. Follow the test pyramid

Write many fast unit tests, fewer integration tests, and a small number of end-to-end tests.

One folder per layer makes each one easy to run on its own.

The 80/15/5 split is a common rule of thumb, not a strict target.

```text
tests/
    unit/          # 80%: many, fast
    integration/   # 15%: fewer
    e2e/           #  5%: few, slow
```

Reference:

- [Test Pyramid](https://martinfowler.com/bliki/TestPyramid.html)

### 10. Keep unit tests fast

Milliseconds each. Slow suites get skipped.

The first test needs a running database and waits on it. The second only creates an object, so it runs in microseconds.

```python
# Slow: talks to a real database
def test_new_account_has_zero_balance():
    db = connect("postgresql://localhost/test")
    account = AccountRepository(db).create("ana")
    assert account.balance == 0

# Fast: just creates the object
def test_new_account_has_zero_balance():
    account = Account("ana")
    assert account.balance == 0
```

Reference:

- [Unit Test](https://martinfowler.com/bliki/UnitTest.html)

### 11. Keep E2E tests for critical user journeys

Login, checkout, and signup are worth it.

Skip E2E for every edge case, because these tests are slow and brittle.

One journey through the real UI, written with pytest-playwright.

```python
def test_user_can_log_in(page):
    page.goto("/login")
    page.get_by_label("Email").fill("ana@example.com")
    page.get_by_label("Password").fill("secret123")
    page.get_by_role("button", name="Log in").click()
    expect(page.get_by_text("Welcome, Ana")).to_be_visible()
```

References:

- [What makes a good end-to-end test?](https://testing.googleblog.com/2016/09/testing-on-toilet-what-makes-good-end.html)
- [Just say no to more end-to-end tests](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html)
- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html#End-to-endTests)

---

## 04 · What to Test

### 12. Test happy and unhappy paths

Test edge cases and boundaries, not just the happy path.

Include empty inputs, null, zero, negative numbers, max values, errors, exceptions, timeouts, and invalid input.

One happy path and three unhappy ones: empty, not a number, and negative.

```python
# Happy path
def test_reads_a_valid_age():
    assert parse_age("42") == 42

# Unhappy paths
def test_empty_age_is_refused():
    with pytest.raises(ValueError):
        parse_age("")

def test_non_numeric_age_is_refused():
    with pytest.raises(ValueError):
        parse_age("abc")

def test_negative_age_is_refused():
    with pytest.raises(ValueError):
        parse_age("-5")
```

Reference:

- [Test polarity](https://andrehora.github.io/pub/2024-fse-test-polarity.pdf)

### 13. Write tests for bug fixes

Reproduce the bug in a failing test first, then fix it.

Avoid pasting a user’s reported scenario straight into a test, preferring a reduced reproduction that checks the expected output.

The test stays in the suite, so the bug can’t quietly come back.

```python
# Bug: average([]) raised ZeroDivisionError
def test_average_of_empty_list_is_zero():
    assert average([]) == 0
```

References:

- [Understanding Bug-Reproducing Tests: A First Empirical Study](https://arxiv.org/pdf/2602.02965)
- [SQLite: regression testing](https://sqlite.org/testing.html#regression_testing)

### 14. Don’t test the framework or language

You don’t need to verify that getters return values or that the ORM can save an object.

Spend the effort on rules your team wrote.

```python
# Not needed: tests Python itself
assert User(name="Ana").name == "Ana"

# Needed: tests your rule
assert not can_log_in(User(active=False))
```

Reference:

- [The Pragmatics of TDD](https://blog.cleancoder.com/uncle-bob/2013/03/06/ThePragmaticsOfTDD.html)

### 15. Keep test data minimal and relevant

Generate or anonymize data instead. Try fake data libraries.

Never use production data in tests.

Faker makes realistic values, so no real person’s data is needed.

```python
# Bad: rows copied from the production database
customers = load("prod_dump.csv")

# Good: realistic, but not real
fake = Faker()
customer = Customer(name=fake.name(), email=fake.email())
```

References:

- [Faker (Python)](https://faker.readthedocs.io)
- [Faker (JavaScript)](https://fakerjs.dev)

### 16. Test non-functional requirements

For example, security, performance, load, and accessibility.

Include authorization checks, input validation, and injection attempts.

Load and performance tests usually run apart from unit tests, for example in a nightly job.

```python
# Security: an authorization check
def test_cannot_see_another_users_invoice(client):
    client.login("ana")
    assert client.get("/invoices/ben").status_code == 403

# Load: many simulated users (Locust)
class Shopper(HttpUser):
    @task
    def search(self):
        self.client.get("/search?q=tea")
```

References:

- [Apache JMeter](https://jmeter.apache.org)
- [Locust](https://locust.io)
- [Playwright: accessibility testing](https://playwright.dev/docs/accessibility-testing)

---

## 05 · Tools

### 17. Know your testing framework

Learn the features it already gives you, such as fixtures, parametrized tests, and markers.

Built-in features make tests shorter, clearer, and easier for others to read.

```python
# Without: a hand-made loop; the first failure hides the rest
def test_invalid_passwords():
    for pw in ["abc1", "abcdefgh", ""]:
        assert not is_valid(pw)

# With parametrize: each case is its own test
@pytest.mark.parametrize("pw", ["abc1", "abcdefgh", ""])
def test_invalid_password(pw):
    assert not is_valid(pw)

# With a marker: tag slow tests, skip them with -m "not slow"
@pytest.mark.slow
def test_full_import(): ...
```

References:

- [pytest](http://docs.pytest.org)
- [Jest](https://jestjs.io)
- [JUnit](https://junit.org)

### 18. Use coverage to find untested areas

Treat coverage as a signal, not a goal. Use line and branch coverage to find untested areas, not as a quality metric.

Coverage of 100% with weak assertions is worthless. Code with 100% line and branch coverage may still contain bugs.

Here, line 4 never runs.

```python
def shipping_fee(total):
    if total >= 50:
        return 0
    return 5                 # never run by the test below

def test_large_orders_ship_free():
    assert shipping_fee(60) == 0

# $ pytest --cov=shop --cov-report=term-missing
# Name      Stmts   Miss  Cover   Missing
# shop.py       4      1    75%   4
```

References:

- [Test Coverage](https://martinfowler.com/bliki/TestCoverage.html)
- [Code coverage best practices](https://testing.googleblog.com/2020/08/code-coverage-best-practices.html)
- [Coverage.py](https://coverage.readthedocs.io)
- [Istanbul](https://istanbul.js.org)
- [JaCoCo](https://github.com/jacoco/jacoco)

### 19. Don’t let coverage drop

New and modified lines matter most. coverage in CI and fail the build if a change lowers it.

Try Codecov and Coveralls to track coverage history.

```yaml
# codecov.yml
coverage:
  status:
    project:
      default:
        target: auto     # fail if total coverage drops
    patch:
      default:
        target: 90%      # new and modified lines

# Without a service: keep a floor in CI
#   pytest --cov=shop --cov-fail-under=85
```

References:

- [Codecov](https://about.codecov.io)
- [Coveralls](https://coveralls.io)

### 20. Consider mutation testing

Mutation testing introduces bugs into code to evaluate the tests.

Tools like Stryker (JavaScript), mutmut (Python), and pitest (Java) show whether your tests actually catch bugs.

Each injected bug is a mutant; a test that fails on it “kills” it.

```python
# Code under test: score >= 90 is an "A"

# Weak: still passes if >= becomes >
assert letter(95) == "A"

# Strong: fails if >= becomes >
assert letter(90) == "A"
```

References:

- [mutmut](http://mutmut.readthedocs.io)
- [StrykerJS](https://github.com/stryker-mutator/stryker-js)
- [pitest](https://github.com/hcoles/pitest)
- [Practical Mutation Testing at Scale: A view from Google](https://arxiv.org/pdf/2102.11378)

### 21. Consider property-based testing

Property-based testing can verify invariants like “decode(encode(x)) == x” across many generated inputs. 

Check Hypothesis, fast-check, or QuickCheck. Hypothesis tries many strings, including odd ones you might not think of.

```python
from hypothesis import given, strategies as st

@given(st.text())
def test_decode_reverses_encode(s):
    assert decode(encode(s)) == s
```

References:

- [Hypothesis](http://hypothesis.readthedocs.io/)
- [fast-check](https://github.com/dubzzz/fast-check)
- [QuickCheck](https://github.com/nick8325/quickcheck)

---

## 06 · Anti-Patterns

### 22. Avoid logic in tests

Loops, conditionals, and calculations in tests can hide bugs. Prefer explicit, expected values.

The formula is wrong for 1900, and the loop never tries it.

```python
# Bad: a loop and a formula
for year in range(2000, 2030):
    assert is_leap(year) == (year % 4 == 0)

# Good: plain values
assert not is_leap(1900)
```

References:

- [Don’t put logic in tests](https://testing.googleblog.com/2014/07/testing-on-toilet-dont-put-logic-in.html)
- [Software Engineering at Google (ch. 12)](https://abseil.io/resources/swe-book/html/ch12.html#donapostrophet_put_logic_in_tests)
- [Conditional Test Logic](http://xunitpatterns.com/Conditional%20Test%20Logic.html)

### 23. One logical assertion per test

Several assert lines are fine if they all check one concept, such as the fields of a single returned object.

The first test checks one object; the second mixes parsing with email validation.

```python
# Fine: several asserts, one concept (the parsed user)
def test_parses_user():
    user = parse_user("Ana,32,ana@example.com")
    assert user.name == "Ana"
    assert user.age == 32
    assert user.email == "ana@example.com"

# Avoid: unrelated concepts in one test
def test_user():
    assert parse_user("Ana,32,ana@example.com").age == 32
    assert not is_valid_email("ana@")
```

Reference:

- [Multiple assertions per test are fine](https://stackoverflow.blog/2022/11/03/multiple-assertions-per-test-are-fine/)

### 24. Make tests independent

No test should depend on another test’s execution order or leftover state.

Avoid shared state and shared files.

Each test builds its own state. For files, use pytest’s `tmp_path` folder.

```python
# Bad: one list shared by all tests
guests = GuestList()

# Good: a new list in each test
def test_add_a_guest():
    guests = GuestList()
    guests.add("Ana")
    assert guests.count() == 1
```

Reference:

- [Unit tests are FIRST](https://medium.com/pragmatic-programmers/unit-tests-are-first-fast-isolated-repeatable-self-verifying-and-timely-a83e8070698e)

### 25. Make tests deterministic

The same code should give the same result every run. Control time, randomness, and concurrency.

Fix or quarantine flaky tests immediately. Flaky tests teach the team to ignore failures.

```python
# Bad: depends on the real clock (happy hour 5–7 pm)
assert drink_price(4) == 4

# Good: the test sets the time
assert drink_price(4, hour=16) == 4
```

References:

- [Test flakiness](https://testing.googleblog.com/2020/12/test-flakiness-one-of-main-challenges.html)
- [Where do our flaky tests come from?](https://testing.googleblog.com/2017/04/where-do-our-flaky-tests-come-from.html)
- [Flaky tests at Google](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html)
- [Eradicating non-determinism in tests](https://martinfowler.com/articles/nonDeterminism.html)

---

## 07 · Workflow and CI/CD

### 26. Write tests alongside code, or first

Tests written much later tend to confirm whatever the code does, bugs included.

Ideally, see the test fail first. A test that has never failed might not be testing anything.

```python
# 1. Red: write a failing test
def test_password_needs_a_digit():
    assert not is_valid("abcdefgh")

# 2. Green: the simplest code that passes
def is_valid(password):
    return any(c.isdigit() for c in password)

# 3. Refactor, keeping the test green
```

Reference:

- [The advantages of unit testing early](https://testing.googleblog.com/2009/07/by-shyam-seshadri-nowadays-when-i-talk.html)

### 27. Treat test code as production code

Review it, refactor it, and keep it clean.

Delete obsolete or redundant tests. Tests have maintenance costs, so remove ones that add no value.

```python
# Before
def test_1(): assert f(User("a", 3)) == 1

# After
def test_admins_can_see_reports():
    assert can_see_reports(User(role="admin"))
```

Reference:

- [testrefactoring.org](https://testrefactoring.org)

### 28. Make running the tests trivial

A single command, such as npm test or make test, with no manual setup.

No setup steps to remember.

```makefile
# Makefile
test:
    pytest

# From a fresh clone:
#   make test
```

### 29. Run tests in CI on every commit or PR

Consider running on multiple OSs and platforms. Block merges on failures.

The matrix runs the same tests on Ubuntu, Windows, and macOS.

Add branch protection so a red run blocks the merge.

```yaml
on: [push, pull_request]
jobs:
  test:
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
      - run: pip install pytest && pytest
```

Reference:

- [Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)

### 30. Separate fast and slow suites

Developers should be able to run unit tests locally in seconds and leave the slow suites to CI.

Mark the slow tests once; everyone can skip them locally.

```python
@pytest.mark.slow
def test_full_import():
    ...

# Locally:  pytest -m "not slow"
# In CI:    pytest
```

---

## 08 · Mocking

### 31. Don’t overuse mocks

Heavy mocking produces tests that pass while the real system is broken, and that fail on every refactor.

Break Cart, Prices or Tax and the bad test still passes: it only tests the mocks.

```python
# Bad: everything is mocked
def test_checkout():
    cart, prices, tax = Mock(), Mock(), Mock()
    cart.items.return_value = ["tea"]
    prices.of.return_value = 10
    tax.percent.return_value = 10
    assert checkout(cart, prices, tax) == 11

# Good: real objects, cheap to build
def test_checkout():
    cart = Cart(["tea"])
    assert checkout(cart, Prices({"tea": 10}), Tax(10)) == 11
```

References:

- [Don’t overuse mocks](https://testing.googleblog.com/2013/05/testing-on-toilet-dont-overuse-mocks.html)
- [Software Engineering at Google (ch. 13)](https://abseil.io/resources/swe-book/html/ch13.html#the_dangers_of_overusing_stubbing)
- [DoNotMock (Mockito)](https://javadoc.io/doc/org.mockito/mockito-core/latest/org.mockito/org/mockito/DoNotMock.html)
- [DoNotMock (Error Prone)](https://errorprone.info/api/latest/com/google/errorprone/annotations/DoNotMock.html)

### 32. Prefer real implementations over mocks

Use the simplest test double that gets the job done.

The more your tests use real code, the more confidence they provide.

An in-memory repository is often better than 10 stubs.

```python
# Preference order (most to least preferred):
# 1. Real implementation  → highest confidence
# 2. Fake                 → in-memory version (e.g., fake DB)
# 3. Stub                 → returns canned data, no behavior
# 4. Mock (interaction)   → verifies calls; use sparingly

def test_sign_up_saves_the_user():
    users = FakeUsers()        # 2. a fake, not a mock
    sign_up("ana@example.com", users)
    assert users.saved == ["ana@example.com"]
```

References:

- [Increase test fidelity by avoiding mocks](https://testing.googleblog.com/2024/02/increase-test-fidelity-by-avoiding-mocks.html)
- [Fake your way to better tests](https://testing.googleblog.com/2013/06/testing-on-toilet-fake-your-way-to.html)
- [agent-skills: TDD skill](https://github.com/addyosmani/agent-skills/blob/main/skills/test-driven-development/SKILL.md)
- [Software Engineering at Google (ch. 13)](https://abseil.io/resources/swe-book/html/ch13.html#prefer_realism_over_isolation)
- [Mocks, Fakes, Stubs and Dummies](http://xunitpatterns.com/Mocks,%20Fakes,%20Stubs%20and%20Dummies.html)

### 33. Mock only what you own

Put third-party APIs behind your own interface and mock that interface.

Payments wraps the vendor’s SDK. If the SDK changes, only Payments changes — not the tests.

```python
# Bad: mocks the vendor's payment SDK
payment_sdk = Mock()

# Good: mocks Payments, your own wrapper
payments = Mock()
payments.charge.return_value = "declined"
assert checkout(20, payments) == "Payment declined"
```

Reference:

- [Don’t mock types you don’t own](https://testing.googleblog.com/2020/07/testing-on-toilet-dont-mock-types-you.html)

### 34. Mock at system boundaries

Good candidates are network, filesystem, clock, payment gateways, and email.

Avoid mocking your own domain logic.

Email is the boundary, so it is mocked; the overdue rule runs for real.

```python
# Mock the email, not your own rules
def test_an_overdue_invoice_sends_a_reminder():
    mailer = Mock()
    remind(due_day=10, today=11, mailer=mailer)
    mailer.send.assert_called_once()
```

Reference:

- [When to mock](https://enterprisecraftsmanship.com/posts/when-to-mock/)

### 35. Prefer state verification over interaction verification

Check the result rather than `verify(x).wasCalledWith(...)`, unless the interaction itself is the behavior, such as "an email was sent".

When sending an email is the behavior, checking the call is right.

```python
# Bad: checks a call
store.add.assert_called_once()

# Good: checks the result
assert newsletter.count() == 1
```

References:

- [Software Engineering at Google (ch. 13)](https://abseil.io/resources/swe-book/html/ch13.html#prefer_state_testing_over_interaction_t)
- [Mocks Aren’t Stubs](https://martinfowler.com/articles/mocksArentStubs.html)
