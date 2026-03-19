# Cursor IDE Branch Coverage Guide: Achieving ≥80% for Sonyflake

## Overview

This guide provides detailed instructions for Cursor IDE (Hobby mode) to achieve ≥80% branch coverage for the Sonyflake Go project. Branch coverage measures whether both true and false branches of conditional statements are executed during testing.

**Current Status (as of analysis):**

- Total coverage: 54.3%
- Main package: ~96% statement coverage, but missing error branches
- awsutil package: 0% coverage
- mock package: 0% coverage
- example package: 0% coverage
- types package: No test files (interfaces only)

**Target:** ≥80% branch coverage across all packages

## Prerequisites

- Go 1.19+ installed
- Basic understanding of Go testing
- Cursor IDE with Go extension

## Phase 1: Initial Setup and Analysis

### 1.1 Run Current Coverage Analysis

```bash
# Generate coverage profile
go test -covermode=count -coverprofile=coverage.out ./...

# View function-level coverage
go tool cover -func=coverage.out

# Generate HTML report for visual analysis
go tool cover -html=coverage.out -o coverage.html
```

### 1.2 Identify Missing Branches

Use Cursor's code analysis to identify:

- `if` statements without `else` branches tested
- Conditional expressions in loops
- Switch statements with untested cases
- Error return paths

## Phase 2: Enhance Main Package Branch Coverage

The `sonyflake.go` file has good statement coverage but misses error branches in the `Compose` function.

### 2.1 Add Compose Function Error Tests

**Current Issue:** `Compose` function has 62.5% coverage - missing 3 error conditions.

**Location:** `sonyflake.go:218-237`

**Missing Test Cases:**

1. `elapsedTime < 0` → returns `ErrStartTimeAhead`
2. `elapsedTime >= 1<<BitLenTime` → returns `ErrOverTimeLimit`
3. `sequence >= 1<<BitLenSequence` → returns `ErrInvalidSequence`

**Implementation Steps:**

1. In `sonyflake_test.go`, add a new test function `TestComposeErrors`
2. Test each error condition with table-driven tests
3. Use time manipulation to create invalid elapsed times
4. Test invalid sequence numbers

**Example Test Structure:**

```go
func TestComposeErrors(t *testing.T) {
    sf, _ := New(Settings{StartTime: time.Now()})

    tests := []struct {
        name      string
        time      time.Time
        sequence  uint16
        machineID uint16
        wantErr   error
    }{
        {
            name:      "time ahead of start time",
            time:      time.Now().Add(-time.Hour), // Past time
            sequence:  0,
            machineID: 0,
            wantErr:   ErrStartTimeAhead,
        },
        // Add other error cases...
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            _, err := Compose(sf, tt.time, tt.sequence, tt.machineID)
            if !errors.Is(err, tt.wantErr) {
                t.Errorf("Compose() error = %v, wantErr %v", err, tt.wantErr)
            }
        })
    }
}
```

## Phase 3: Create awsutil Package Tests

**Location:** `awsutil/awsutil.go`

**Functions to Test:**

1. `amazonEC2PrivateIPv4()` - private function
2. `AmazonEC2MachineID()` - public function
3. `TimeDifference()` - public function

### 3.1 Create Test File

Create `awsutil/awsutil_test.go`

### 3.2 Test AmazonEC2MachineID

**Test Cases:**

- Successful HTTP response with valid IP
- HTTP request failure
- Invalid IP in response
- Network timeout

**Implementation:**

- Use `httptest` server to mock AWS metadata service
- Test IP parsing and lower 16-bit extraction
- Mock network failures

### 3.3 Test TimeDifference

**Test Cases:**

- Valid NTP response parsing
- NTP command failure
- Malformed NTP output
- Regex parsing failures

**Implementation:**

- Mock `exec.Command` using build tags or interfaces
- Test regex pattern matching
- Test float parsing

**Example Test Structure:**

```go
func TestAmazonEC2MachineID(t *testing.T) {
    // Mock HTTP server
    server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.WriteHeader(http.StatusOK)
        w.Write([]byte("192.168.1.100"))
    }))
    defer server.Close()

    // Mock the metadata URL (requires function refactoring for testability)
    // Test successful case
    // Test error cases
}
```

## Phase 4: Create mock Package Tests

**Location:** `mock/mock.go`

**Functions to Test:**

1. `NewSuccessfulInterfaceAddrs()`
2. `NewFailingInterfaceAddrs()`
3. `NewNilInterfaceAddrs()`

### 4.1 Create Test File

Create `mock/mock_test.go`

### 4.2 Test Mock Functions

**Test Cases:**

- Verify correct IP address return
- Verify error return
- Verify empty slice return
- Test function execution

**Implementation:**

```go
func TestNewSuccessfulInterfaceAddrs(t *testing.T) {
    mock := NewSuccessfulInterfaceAddrs()
    addrs, err := mock()

    if err != nil {
        t.Errorf("Expected no error, got %v", err)
    }

    if len(addrs) != 1 {
        t.Errorf("Expected 1 address, got %d", len(addrs))
    }

    ipNet, ok := addrs[0].(*net.IPNet)
    if !ok {
        t.Errorf("Expected *net.IPNet, got %T", addrs[0])
    }

    expectedIP := net.IP{192, 168, 0, 1}
    if !ipNet.IP.Equal(expectedIP) {
        t.Errorf("Expected IP %v, got %v", expectedIP, ipNet.IP)
    }
}
```

## Phase 5: Create example Package Tests

**Location:** `example/sonyflake_server.go`

**Functions to Test:**

1. `init()` - initialization
2. `handler()` - HTTP handler
3. `main()` - server startup

### 5.1 Create Test File

Create `example/sonyflake_server_test.go`

### 5.2 Test HTTP Handler

**Test Cases:**

- Successful ID generation and JSON response
- Sonyflake creation failure
- NextID error
- JSON marshaling error

**Implementation:**

- Use `httptest` for HTTP testing
- Mock AWS machine ID function
- Test different response scenarios

**Example Test Structure:**

```go
func TestHandler(t *testing.T) {
    // Setup mock sonyflake
    // Create test HTTP request/response
    // Test successful case
    // Test error cases

    req := httptest.NewRequest("GET", "/", nil)
    w := httptest.NewRecorder()

    handler(w, req)

    if w.Code != http.StatusOK {
        t.Errorf("Expected status 200, got %d", w.Code)
    }

    // Verify JSON response contains decomposed ID
}
```

### 5.3 Test Initialization

**Test Cases:**

- Successful initialization
- AWS machine ID failure (panic case)

## Phase 6: Coverage Verification and Iteration

### 6.1 Run Coverage After Each Phase

```bash
go test -covermode=count -coverprofile=coverage.out ./...
go tool cover -func=coverage.out | tail -1
```

### 6.2 Analyze Branch Coverage

- Open `coverage.html` in browser
- Look for red-highlighted lines (untested branches)
- Identify missed conditional branches
- Add targeted tests

### 6.3 Common Branch Coverage Issues

**Conditional Statements:**

```go
if condition {
    // Test both true and false cases
}
```

**Error Returns:**

```go
if err != nil {
    return err  // Test this path
}
// Test success path
```

**Range Checks:**

```go
if value < min || value > max {
    return error  // Test boundary conditions
}
```

## Phase 7: Advanced Testing Techniques

### 7.1 Mock External Dependencies

- Use interfaces for testability
- Create mock implementations
- Use build tags for different test environments

### 7.2 Time Manipulation

```go
// Fixed time for deterministic tests
fixedTime := time.Date(2023, 1, 1, 12, 0, 0, 0, time.UTC)
```

### 7.3 Concurrent Testing

```go
func TestConcurrentAccess(t *testing.T) {
    var wg sync.WaitGroup
    for i := 0; i < 10; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            // Test concurrent ID generation
        }()
    }
    wg.Wait()
}
```

## Phase 8: Final Verification

### 8.1 Comprehensive Test Run

```bash
# Run all tests with verbose output
go test -v -covermode=count -coverprofile=coverage.out ./...

# Check final coverage
go tool cover -func=coverage.out

# Verify branch coverage meets target
go tool cover -func=coverage.out | awk 'END {if ($3+0 < 80) exit 1}'
```

### 8.2 Coverage Report Analysis

- Ensure no package has 0% coverage
- Verify all major functions have >80% coverage
- Check that error paths are tested

## Success Criteria Checklist

- [ ] Overall branch coverage ≥80%
- [ ] awsutil package fully tested
- [ ] mock package fully tested
- [ ] example package fully tested
- [ ] All error branches in Compose function tested
- [ ] All conditional statements have both branches tested
- [ ] Edge cases and boundary conditions tested

## Tips for Cursor IDE

1. **Use Cursor's test runner** to run individual tests
2. **Enable coverage visualization** in test results
3. **Use Go extension** for code navigation and refactoring
4. **Leverage AI suggestions** for test case generation
5. **Run tests frequently** during development

## Troubleshooting

**Low Coverage Issues:**

- Check for untested error returns
- Verify all conditional branches
- Test edge cases and boundary values

**Test Flakiness:**

- Use fixed timestamps for deterministic tests
- Mock external dependencies
- Avoid race conditions in concurrent tests

**Build Failures:**

- Ensure test files are in correct packages
- Check import statements
- Verify function signatures match

## Additional Resources

- [Go Testing Documentation](https://golang.org/pkg/testing/)
- [Go Coverage Analysis](https://blog.golang.org/cover)
- [Sonyflake GitHub](https://github.com/sony/sonyflake)
- [HTTP Testing in Go](https://golang.org/pkg/net/http/httptest/)
