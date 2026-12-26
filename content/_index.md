---
title: testable
---

**`testable` runs a [gloo](https://github.com/gloo-foo/framework) command in a test.** A text goes in, and the output comes back. The test needs no files.

- **Source:** [gloo-foo/testable](https://github.com/gloo-foo/testable)
- **API reference:** [pkg.go.dev/github.com/gloo-foo/testable](https://pkg.go.dev/github.com/gloo-foo/testable)

## Install

```sh
go get github.com/gloo-foo/testable
```

## Usage

`Test` returns the output as one text, with a newline after each line. `TestLines` returns the lines without their newlines. If the command fails, both return only the error.

```go
import (
	gloo "github.com/gloo-foo/framework"
	"github.com/gloo-foo/framework/patterns"

	"github.com/gloo-foo/testable"
)

// upper makes each line upper case.
func upper() gloo.Command[[]byte, []byte] {
	return patterns.Map(func(line []byte) ([]byte, error) {
		return bytes.ToUpper(line), nil
	})
}

lines, err := testable.TestLines(upper(), "hello\nworld\n")
// err   == nil
// lines == []string{"HELLO", "WORLD"}

out, err := testable.Test(upper(), "hello\nworld\n")
// out == "HELLO\nWORLD\n"
```

`testable` uses [`gloo-foo/fn`](https://github.com/gloo-foo/fn), so a command runs in a test as it runs in a program. For a reader or a context, use `fn` itself.

## Assertions

The package `assertion` compares a result with the expected one, and reports each difference as an error of the test.

| Function | Reports an error if |
|---|---|
| `Lines(t, got, want)` | the lines differ |
| `Empty(t, got)` | there is a line |
| `Equal(t, got, want, label)` | the values differ |
| `NoError(t, err)` | there is an error |
