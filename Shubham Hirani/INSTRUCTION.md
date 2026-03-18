# INSTRUCTION.md — Testing & Coverage Guide (Sonyflake practice repo)

Use this file as the **source of truth** whenever generating or updating test cases for this repository.

## What you should optimize for

- **High confidence** in correctness (not just high coverage).
- **Deterministic tests** (no dependency on real AWS, real network, or OS-specific tools).
- **Fast tests** (avoid long sleeps; prefer state manipulation/mocks).
- **Maintainable tests** (table-driven tests; small focused assertions).

## Scope defaults (unless I tell you otherwise)

- **Include**: core libraries under repo root, `awsutil/`, `mock/`, `types/`, and `v2/` equivalents.
- **Exclude**: example applications under `example/` and `v2/example/` (they’re demos, not library API).

## Project map (what is where)

- Core generator (v1): `sonyflake.go`
- Core generator tests (v1): `sonyflake_test.go`
- AWS helper utilities: `awsutil/awsutil.go`
- Test helpers (mock implementations): `mock/mock.go`
- Shared types/interfaces: `types/types.go`
- v2 implementations: `v2/sonyflake.go`, `v2/awsutil/awsutil.go`, `v2/mock/mock.go`, `v2/types/types.go`

## Running tests (Windows / PowerShell)

From the repo root:

```powershell
go test ./...
```

## Running coverage (repo-wide)

Generate coverage profile:

```powershell
go test ./... -cover -coverprofile=coverage.out
```

View per-function coverage in terminal:

```powershell
go tool cover -func=coverage.out
```

Generate an HTML report (recommended on Windows):

```powershell
go tool cover -html=coverage.out -o coverage.html
start coverage.html
```

### Coverage targets (default guidance)

- If you ask for “good coverage”: aim **≥80%** for the main target file/package.
- If you ask for “very high coverage”: aim **≥90% repo-wide** (excluding examples).

## Test conventions to follow

- Prefer **table-driven tests**:
  - One test function per behavior.
  - Multiple cases in a slice, iterate with `t.Run`.
- Prefer **small, explicit assertions** over large end-to-end tests.
- Avoid flaky checks:
  - If time is involved, use the provided helpers or compose IDs from known inputs.
  - Don’t rely on real network interfaces / real private IP discovery unless the behavior under test is exactly that (and even then prefer mocks).
- For parallel/concurrency tests:
  - Validate **no duplicates** and expected counts.
  - Keep the numbers reasonable to avoid slow tests.

## What to cover for `sonyflake.go` (v1 core)

### Constructors & Settings

- `New`:
  - StartTime in the future → `ErrStartTimeAhead`
  - `MachineID` returns error → propagate error
  - `CheckMachineID` false → `ErrInvalidMachineID`
  - Default behavior when settings are omitted
- `NewSonyflake`:
  - Returns `nil` when `New` would error

### ID generation (`NextID`, internal `toID`)

- IDs are unique and monotonic over time
- Sequence increments within same time unit
- Sequence wrap (when it overflows) behaves correctly (should move time forward and sleep just enough)
- Overflow on time bits → `ErrOverTimeLimit`

### Helpers & composition

- `Compose`:
  - Time before StartTime → `ErrStartTimeAhead`
  - Time beyond BitLenTime → `ErrOverTimeLimit`
  - Sequence >= \(1<<BitLenSequence\) → `ErrInvalidSequence`
- `Decompose`, `ElapsedTime`, `SequenceNumber`, `MachineID`:
  - Values round-trip correctly for known inputs

### Network helpers

- `privateIPv4`, `lower16BitPrivateIP`, `isPrivateIPv4`
  - Use mocks from `mock/` where possible
  - Cover private ranges: 10/8, 172.16/12, 192.168/16, and link-local 169.254/16
  - Cover error paths: interface error, empty list, loopback-only, non-private IPs

## What to cover for `awsutil/awsutil.go`

### `AmazonEC2MachineID`

This function hits the AWS metadata endpoint \(only works on EC2\). For unit tests:

- Do **not** call real `http://169.254.169.254/...`.
- Use `httptest` to simulate:
  - Success with valid IPv4 string
  - Invalid payload that can’t parse as IP
  - Non-200 status / read error / network error

### `TimeDifference`

This executes `ntpdate` on Linux paths and should be tested with stubs:

- Don’t require `ntpdate` to exist locally.
- Stub the command execution to return:
  - Valid output containing `offset ... sec`
  - Invalid output missing the expected pattern
  - Execution error

## v2 packages

Replicate the same coverage strategy for `v2/`:

- Mirror tests for core generation, compose/decompose, helpers, and error cases.
- Mirror tests for `v2/awsutil` with the same HTTP + exec stubbing approach.

## Example snippets (copy/paste patterns)

### Compose invalid sequence (v1)

```go
sf, _ := New(Settings{})
_, err := Compose(sf, time.Now(), uint16(1<<BitLenSequence), 0)
if !errors.Is(err, ErrInvalidSequence) { t.Fatalf("...") }
```

### Using mocks for IP discovery (v1)

```go
ip, err := privateIPv4(mock.NewSuccessfulInterfaceAddrs())
if err != nil { t.Fatal(err) }
if !net.IP.Equal(ip, net.IP{192,168,0,1}) { t.Fatalf("...") }
```

## Troubleshooting

- **`go` is not recognized**:
  - Install Go from the official installer and restart your terminal.
  - Verify: `go version`
- **`go tool cover -html=coverage.out` doesn’t open a browser**:
  - Generate an explicit file and open it:

    ```powershell
    go tool cover -html=coverage.out -o coverage.html
    start coverage.html
    ```

- **Coverage profile looks too small / missing packages**:
  - Ensure you ran from repo root: `go test ./... -coverprofile=coverage.out`
  - Ensure tests actually executed and passed.

