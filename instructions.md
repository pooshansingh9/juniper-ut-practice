# instructions.md (AI) — Unit tests >90% branch coverage

## Goal

- Generate/extend Go unit tests to hit **>90% branch coverage** (force every decision outcome), while staying deterministic + fast.
- The agent must follow a **coverage-driven incremental strategy**.


## Stack (assume)

- **Test**: stdlib `testing`
- **Mock**: `go.uber.org/mock/gomock` + `mockgen`
  - Install if missing: `go get go.uber.org/mock/gomock` and `go install go.uber.org/mock/mockgen@latest`
- **Stdlib fakes**: `net/http/httptest` for HTTP, do not touch real network/OS.

## Scope

- Include: `sonyflake.go`, `types/`*, `mock/*` (and any library pkgs under repo root).
- Exclude from coverage goals: `example/*`.
- The AI must never modify, refactor, or alter any production source file. All changes are strictly limited to `*_test.go` files and mock generation artifacts.


# Test Design Rules (Token Efficient)

1. Prefer **single table-driven test over multiple individual tests**.
2. Avoid redundant assertions.
3. Only assert behavior that influences control flow.
4. Avoid deep structural verification if branch already covered.
5. Reuse fixtures / helpers.
6. Minimize test setup verbosity.


## Hard rules (coverage)

- **Enumerate all logical branches** and write tests that *force both sides*:
  - `if/else if/else`, short-circuit boolean exprs, `switch`, loops (`break/continue/early return`), `defer`-dependent flows
  - Go “try/catch” analogs: **error returns**, `panic`/`recover` (if present)
  - - **Never touch production code.** Do not edit, refactor, rename, or reformat any non-`_test.go` file under any circumstance.
  - Type assertions + nil checks (`a.(*net.IPNet)` ok/fail, `ip == nil`, empty slice)
- Each test case must assert **observable behavior** that differs per branch (not just “no error”).
- Use only Gobco package to get the idea on the branch coverage.
- - **Minimum branch coverage: ≥ 80%** across every package that contains business logic.
- Every `if`, `else`, `switch case`, `default`, early `return`, `for` loop body, and `goroutine` path must have at least one test case exercising it.

## Hard rules (mocks)

- **Mock external deps strictly** (no permissive stubs):
  - Every external call must be mocked/stubbed: network interfaces (`types.InterfaceAddrs`), time/clock boundaries (use deterministic inputs), HTTP clients, OS/exec (if present in repo)
  - Generate mocks with [mockery](https://github.com/vektra/mockery):
  - Use Go's built-in `net/http/httptest` package for mocking HTTP dependencies


## Parallel Tests

- Always call `t.Parallel()` inside each `t.Run` sub-test when sub-tests are independent.
- **Never** call `t.Parallel()` at the top-level test function level if the test owns a shared resource (e.g., a single mock server or database connection).

## Required pattern: table-driven tests

Use table-driven tests for repetitive branch matrices.

Template (copy/paste; keep minimal):

```go
func TestXxx(t *testing.T) {
  t.Parallel()
  type args struct{ /* ... */ }
  tests := []struct{
    name string
    args args
    setup func(t *testing.T) (cleanup func())
    want any
    wantErr error
  }{
    {name: "case", args: args{/*...*/}, setup: func(t *testing.T) func(){ return func(){} }, want: /*...*/, wantErr: nil},
  }
  for _, tt := range tests {
    tt := tt
    t.Run(tt.name, func(t *testing.T) {
      if tt.setup != nil { cleanup := tt.setup(t); if cleanup != nil { defer cleanup() } }
      got, err := /* call */
      if tt.wantErr != nil {
        if err == nil || !errors.Is(err, tt.wantErr) { t.Fatalf("want err %v got %v", tt.wantErr, err) }
        return
      }
      if err != nil { t.Fatalf("unexpected err: %v", err) }
      _ = got; /* assert got == want */
    })
  }
}
```

## Error-path mandate (must be explicit)

- For each function with an `error` return, add cases for:
  - **happy path**
  - **each distinct error branch** (each `return ..., err`)
  - **boundary values** (min/max/just-over) that trigger different branches
  - **propagation**: verify returned error using `errors.Is`, not string compare.


## Deliverable rules

- Add tests alongside existing ones (e.g., `*_test.go` in same package).
- Keep tests small: one behavior per `TestXxx`, cases in tables.
- If adding gomock mocks, generate via `mockgen` and check in generated code only if project convention allows; otherwise prefer small manual fakes for tiny interfaces.

