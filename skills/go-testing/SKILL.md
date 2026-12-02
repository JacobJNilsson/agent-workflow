---
name: go-testing
description: Test methods and testable code in Go. Subtests, tables, testdata fixtures, golden files, test helpers, real network connections, subprocesses, and code that a test can configure. Use when writing or reviewing Go tests, and when making Go code testable.
---

# Go testing

Good tests need two things: test methods that work, and code that a test can
drive. Code that "can't be tested" can almost always be restructured so that
most of it can. Fix the code before you give up on the test.

Reach for an exported test helper, a table test, or a golden file when the
test needs one. Otherwise use the simpler form: a plain test with its want
written in the test body.

The rules below state methods. Where they leave a name, a file, or a layout
open, follow the codebase's existing convention.

The `legible-code` skill owns test readability and the assertion style. Read it
with this skill. This skill says which method to use and how to shape the code
for it.

Source: Mitchell Hashimoto, "Advanced Testing with Go", GopherCon 2017,
https://www.youtube.com/watch?v=8hQG7QlcLBk.

## Test methods

### Run each case as a subtest

- Run each case with `t.Run(name, func(t *testing.T) {...})`. The closure
  gives each case its own `defer` and its own `t.Cleanup`.
- A named subtest runs alone with `go test -run 'TestRender/two-servers'`.

### Write a rule with many cases as a table

- Use a table only for a rule with many cases. A test with one case is a
  plain test, not a table with one row.
- Give each row a name and pass it to `t.Run`. A failure such as
  "case 3014 failed" sends the reader to count rows.

### Keep test data in testdata

- `go test` runs each package's tests in the package's folder. Read fixtures
  by a relative path, such as `filepath.Join("testdata", "config.hcl")`.
- Put fixtures in a folder named `testdata`. The go tool ignores that folder
  when it builds packages.

### Compare large output with a golden file

- When the expected output is large or binary, keep it in a golden file
  under `testdata`.
- When the expected output is small, write the want in the test, as
  `legible-code` says. Do not move it to a golden file.
- Add a flag that switches the test to rewrite mode. With the flag, the test
  writes the output to the golden file. Without it, the test compares.
- Show a diff on failure, so that the reader sees the changed lines.
- Review each golden file that the flag changes before you commit it. The
  flag writes whatever the code produces, right or wrong.

```go
var update = flag.Bool("update", false, "rewrite the golden files")

func TestRender(t *testing.T) {
	tests := []struct {
		name  string
		input Config
	}{
		{name: "empty", input: Config{}},
		{name: "two-servers", input: Config{Servers: []string{"a", "b"}}},
	}
	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {
			golden := filepath.Join("testdata", tc.name+".golden")

			got := Render(tc.input)
			if *update {
				err := os.WriteFile(golden, got, 0o644)
				if err != nil {
					t.Fatalf("write %s: %s", golden, err)
				}
			}

			want, err := os.ReadFile(golden)
			if err != nil {
				t.Fatalf("read %s: %s", golden, err)
			}
			if d := cmp.Diff(string(want), string(got)); d != "" {
				t.Fatalf("render diff (-want, +got):\n%s", d)
			}
		})
	}
}
```

In this example, `go test -run TestRender -update` rewrites the files.

### Gate slow tests with a flag

- A test that is slow, or that changes something outside the process, runs
  only when a flag or an environment variable asks for it. Without it, the
  test calls `t.Skip` with the reason.
- An acceptance test against a real system still runs under `go test`. Gate
  it the same way. Do not build a separate runner.

### Write setup helpers that fail the test themselves

- A helper only sets up. The checks stay in the test body, as `legible-code`
  says. Assign the result to a variable before you compare it.
- A helper takes `t *testing.T` and calls `t.Helper()` first, so a failure
  points at the caller's line.
- A helper fails the test itself with `t.Fatalf`. It never returns an error.
  The caller then needs no error check, and setup reads as a short block.
- A helper registers its cleanup with `t.Cleanup`. Do not return a cleanup
  closure for the caller to defer. `t.Cleanup` exists since Go 1.14.

```go
func startServer(t *testing.T, cfg Config) *Server {
	t.Helper()

	srv, err := NewServer(cfg)
	if err != nil {
		t.Fatalf("NewServer: %s", err)
	}
	t.Cleanup(func() { srv.Close() })

	return srv
}
```

### Keep a test's logic in one place

- A reader follows a long test with its logic in one place more easily than
  a short test that calls helpers in four files.
- To test a similar case, copy the test and change it. Do not build an
  abstraction that runs many tests from one template.
- The next rule says what repeats in each test and what lives in helpers.

### Put the data in the test and the mechanics in helpers

- The test spells out every value its check depends on: inputs, amounts,
  and options. One struct literal passed to a setup helper often holds them.
- A builder helper may take the values that a test depends on, often as one
  configuration struct.
- A builder helper may build on another builder.
- The helper does the mechanics, such as creating records or sending
  requests. It never hides a default that the check depends on. The test
  passes every such value, so the reader sees each one in the test.
- The talk limits helpers to logic that many tests reuse. This skill allows
  any builder helper, as long as the test passes the values its check needs.
- A test may call a helper again to change the state it built.
- The data repeats in each test. The mechanics live in helpers, once.

```go
alice := makeUser(t, user{name: "Alice"})

makeOrder(t, order{
	user:  alice,
	items: []item{{name: "book", quantity: 2, price: 15}},
})
// Check the order total here.
```

A reader sees the user, the item, the quantity and the price next to the
check. No helper in another file holds a value that the check needs.

### Use a real connection, not a mock

- Never mock `net.Conn`. Open a real listener on `127.0.0.1` with port `0`,
  connect to it, and return both ends.
- The same holds for any protocol. Start a real server on a free port and
  talk to it.

```go
func connPair(t *testing.T) (client, server net.Conn) {
	t.Helper()

	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		t.Fatalf("Listen: %s", err)
	}
	t.Cleanup(func() { ln.Close() })

	accepted := make(chan net.Conn, 1)
	go func() {
		conn, _ := ln.Accept()
		accepted <- conn
	}()

	client, err = net.Dial("tcp", ln.Addr().String())
	if err != nil {
		t.Fatalf("Dial: %s", err)
	}
	t.Cleanup(func() { client.Close() })

	server = <-accepted
	if server == nil {
		t.Fatal("Accept returned no connection")
	}
	t.Cleanup(func() { server.Close() })

	return client, server
}
```

### Test a subprocess with the real binary or a helper process

Never mock a command's output in the code under test. Use one of two methods.

1. Run the real binary. When `exec.LookPath` fails, call `t.Skip` with the
   name of the missing binary.
2. Use the helper process pattern from the tests of `os/exec`. The test runs
   its own test binary again, with `-test.run=TestHelperProcess`, an
   environment variable, and `--`. `TestHelperProcess` then acts as the fake
   command.

The code under test needs a seam that creates the command, such as a field of
type `func(name string, args ...string) *exec.Cmd`. Production code sets it
to `exec.Command`. The test sets a fake, such as `fakeCommand` below.

```go
func fakeCommand(name string, args ...string) *exec.Cmd {
	cmdArgs := append([]string{"-test.run=TestHelperProcess", "--", name}, args...)
	cmd := exec.Command(os.Args[0], cmdArgs...)
	cmd.Env = append(os.Environ(), "GO_WANT_HELPER_PROCESS=1")
	return cmd
}

func TestHelperProcess(t *testing.T) {
	if os.Getenv("GO_WANT_HELPER_PROCESS") != "1" {
		return
	}

	args := os.Args[slices.Index(os.Args, "--")+1:]
	switch args[0] {
	case "git":
		fmt.Println("4b825dc642cb6eb9a060e54bf8d69288fbee4904")
		os.Exit(0)
	default:
		fmt.Fprintf(os.Stderr, "unknown command %q\n", args[0])
		os.Exit(2)
	}
}
```

The helper process runs the real `exec` path: arguments, the environment,
stdout, stderr, and the exit code.

### Compare complex values with a diff

- Do not compare structs with `reflect.DeepEqual`. It says only that the
  values differ. Use go-cmp, as `legible-code` shows.
- To skip the fields a test does not care about, use the comparison
  library's ignore option, such as `cmpopts.IgnoreFields`. Do not add a
  `testString()` method or another helper that renders only some fields.

## Testable code

### Avoid global state

- Keep a default as a constant. Put the value the code uses in a field that a
  test can set.
- A package-level variable that a test changes makes tests depend on their
  order, and stops them from running with `t.Parallel`.

```go
const defaultTimeout = 30 * time.Second

type Client struct {
	Timeout time.Duration
}

func (c *Client) timeout() time.Duration {
	if c.Timeout == 0 {
		return defaultTimeout
	}
	return c.Timeout
}
```

### Make the type configurable

- Make the type configurable for each value a test must control: a path, a
  port, a timeout, or a clock. Zero means the default.
- Do not add an unexported field that only a test sets. The `legible-code`
  skill calls that a test-only door.
- When a test cannot run a dependency, such as an OAuth login, put the
  dependency behind a field that the test fills with a fake. Do not add a
  test-only switch that skips the dependency.

### Test the exported API

- Test the package through its exported functions. The unexported code is
  an implementation detail, and a refactor of it then breaks no test.
- A test may call an unexported function directly when the function is pure
  and complex. Test other unexported code through the exported API.
- Use `internal` packages to split code into small packages without making
  them public API.

### Accept the smallest interface

- A function takes the smallest interface it uses. A function that reads and
  writes a connection takes `io.ReadWriteCloser`, not `net.Conn`. A test then
  passes a `bytes.Buffer` wrapper or one end of a pipe.
- Do not add an interface only so that a test can mock a type. Use the real
  type, or a smaller interface the standard library already has.

### Export test helpers from a library

Export a test helper from a library only when another package's tests need
it. Put it where the codebase keeps its exported test helpers. Users then
test their code against the library without writing fakes. Examples:

- A valid configuration, such as `TestConfig(t)`, that users change for
  their case.
- An in-memory server, such as `TestServer(t)`, that users connect to.
- A conformance test, such as `TestBackend(t, b)`, that every implementation
  of an interface must pass.

These helpers are public API. Keep them stable like any other exported name.

## Review checklist

1. Does a table hold a rule with many cases, and does each row run under
   `t.Run` with its name?
2. Do fixtures and golden files live under `testdata`?
3. Does a golden file hold only large or binary output, with a flag that
   rewrites it and a diff on failure?
4. Does each helper only set up, call `t.Helper()`, fail the test itself,
   and clean up with `t.Cleanup`?
5. Does each test spell out every value its check depends on, with no
   default hidden in a helper?
6. Does a network test use a real connection on `127.0.0.1:0`?
7. Does a subprocess test run the real binary or a helper process, and skip
   when the binary is missing?
8. Can a test set every path, port, timeout, and clock through the type's
   configuration, without a global or a test-only door?
9. Does each function take the smallest interface it uses?
10. Is each exported test helper used by another package's tests?
