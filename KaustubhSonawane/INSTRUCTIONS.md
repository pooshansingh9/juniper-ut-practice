# Objective

Increase **branch / statement coverage to ≥ 80%** for this Go repository using **high-quality unit tests**.

Optimization goal:

> Maximize `f(coverage, test_quality)` while minimizing:
>
> * tokens consumed by the agent
> * number of iterations
> * unnecessary reasoning / exploration

The agent must follow a **coverage-driven incremental strategy**.

---

# Global Strategy

1. Always work **coverage-first, not file-first**.
2. Target **highest coverage gain per test written**.
3. Prefer **table-driven tests** to cover multiple branches in one test.
4. Prioritize:

   * untested packages (0% coverage)
   * partially covered functions (<80%)
5. Avoid testing example server runtime behavior unless required for coverage target.
6. Do not refactor production code unless essential for testability.

---

# Execution Plan

## Step 1 — Establish Coverage Baseline

Run:

```
go test ./... -coverprofile=coverage.out
go tool cover -func=coverage.out
```

Sort mentally by:

* coverage == 0%
* coverage < 70%
* coverage ≥ 90% (ignore initially)

---

## Step 2 — Attack High ROI Packages First

### Priority 1 — `mock` package

Write tests to cover:

* successful interface address retrieval
* failing interface address retrieval
* nil interface address retrieval

Goal:

* trigger success path
* trigger error path
* trigger nil/empty path

These functions are deterministic → minimal token reasoning required.

---

### Priority 2 — Partially Covered Core Functions

Focus on functions with **medium coverage (50–80%)** such as:

* compose / id construction logic
* private IP extraction logic

Use **table-driven tests** covering:

* normal inputs
* boundary values
* invalid / edge inputs
* multiple branch outcomes

Each table should aim to cover **multiple logical branches per iteration**.

---

### Priority 3 — `awsutil` package

Cover:

* metadata retrieval success
* metadata retrieval failure
* invalid IP parsing
* time difference computation edge cases

Mock external dependencies instead of performing real network calls.

---

### Priority 4 — Example Server Code (Only if Needed)

Only attempt coverage of:

* handler logic
* initialization paths

Skip full HTTP lifecycle testing unless coverage is still <80%.

---

# Test Design Rules (Token Efficient)

1. Prefer **single table-driven test over multiple individual tests**.
2. Avoid redundant assertions.
3. Only assert behavior that influences control flow.
4. Avoid deep structural verification if branch already covered.
5. Reuse fixtures / helpers.
6. Minimize test setup verbosity.

---

# Iteration Control

After every batch of tests:

```
go test ./... -coverprofile=coverage.out
go tool cover -func=coverage.out
```

Stop when:

* total coverage ≥ 80%
* additional coverage gain per test becomes marginal.

Do NOT over-test already ≥90% covered functions.

---

# Quality Constraints

Tests must:

* be deterministic
* avoid real network / time dependencies
* validate both success and failure paths
* improve meaningful branch coverage (not just statement count)

---

# Final Validation

Run:

```
go test ./... -cover
```

Ensure:

* coverage ≥ 80%
* all tests pass
* no flaky behavior
