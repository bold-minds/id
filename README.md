# id

[![tests](https://github.com/bold-minds/id/actions/workflows/test.yaml/badge.svg?branch=main)](https://github.com/bold-minds/id/actions/workflows/test.yaml)
[![Coverage](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/clairevnext/a6c8269104c945d868f07b9c03946733/raw/coverage.json)](https://github.com/bold-minds/id/actions/workflows/test.yaml)
[![Go Reference](https://pkg.go.dev/badge/github.com/bold-minds/id.svg)](https://pkg.go.dev/github.com/bold-minds/id)
[![License: MIT](https://img.shields.io/github/license/bold-minds/id)](LICENSE)

A thin convenience layer over [oklog/ulid](https://github.com/oklog/ulid) v1.3.1 adding batch generation, timestamp helpers, sorting and stats.

## Why

A [ULID](https://github.com/ulid/spec) is a 26-character ID that sorts by
creation time. oklog/ulid generates and parses them; `id` wraps it for the
string-in, string-out jobs that come up around stored IDs:

- **Batch generation under a single lock**: `GenerateBatch(n)` takes the
  entropy lock once for all n IDs.
- **Timestamp helpers**: creation time, age, expiry.
- **Ordering**: compare, before/after, sort oldest or newest first.
- **Stats and filtering**: count, first/last and time span of a set of IDs;
  keep the IDs created in a time range.
- **Conversions**: to and from the 16-byte binary form, and UUID-formatted
  output.

## Install

```bash
go get github.com/bold-minds/id
```

Requires Go 1.24 or later (see `go.mod`).

## Quick start

```go
package main

import (
	"fmt"
	"time"

	"github.com/bold-minds/id"
)

func main() {
	gen := id.NewGenerator()

	// A new ID: 26 characters, sortable by creation time.
	fresh := gen.Generate()
	fmt.Println(len(fresh), gen.IsIdValid(fresh))

	// IDs with a given timestamp; the time round-trips at millisecond precision.
	jan := gen.GenerateWithTime(time.Date(2024, 1, 1, 12, 0, 0, 0, time.UTC))
	mar := gen.GenerateWithTime(time.Date(2024, 3, 1, 12, 0, 0, 0, time.UTC))
	ts, _ := gen.ExtractTimestamp(jan)
	fmt.Println(ts.UTC())

	// Order and stats.
	sorted := id.SortChronologically([]string{mar, jan})
	fmt.Println(sorted[0] == jan)
	stats, _ := id.AnalyzeIDs([]string{mar, jan})
	fmt.Println(stats.Count, stats.TimeSpan)

	// Normalizing and reformatting an existing ULID.
	norm, _ := gen.ValidateAndNormalize("01arz3ndektsv4rrffq69g5fav")
	uuid, _ := gen.ToUUID(norm)
	fmt.Println(norm)
	fmt.Println(uuid)
}
```

Output:

```text
26 true
2024-01-01 12:00:00 +0000 UTC
true
2 1440h0m0s
01ARZ3NDEKTSV4RRFFQ69G5FAV
01563e3a-b5d3-d676-4c61-efb99302bd5b
```

More runnable examples are in [examples/example_test.go](examples/example_test.go)
and on [pkg.go.dev](https://pkg.go.dev/github.com/bold-minds/id#pkg-examples).

## API

### Constructors

```go
func NewGenerator() *generator                                  // math/rand entropy, monotonic within a millisecond
func NewSecureGenerator() *generator                            // crypto/rand entropy
func NewGeneratorWithEntropy(entropySource io.Reader) *generator // your entropy source
```

The returned type is unexported; it implements `Provider`, so store it as
`id.Provider` or as one of the smaller interfaces below.

### Interfaces

`Provider` is the full method set. It embeds the smaller interfaces, so a
function can ask for only what it uses (a `Timestamper`, say):

```go
type Provider interface {
	Generator
	Batcher
	Validator
	Timestamper
	Comparator
	Converter
}

type Generator interface {
	Generate() string
	IsIdValid(string) bool
}

type Batcher interface {
	Generator
	GenerateWithTime(t time.Time) string
	GenerateBatch(count int) []string
	GenerateRange(start, end time.Time, count int) []string
}

type Validator interface {
	IsIdValid(string) bool
	ValidateAndNormalize(id string) (string, error)
}

type Timestamper interface {
	ExtractTimestamp(id string) (time.Time, error)
	Age(id string) (time.Duration, error)
	IsExpired(id string, maxAge time.Duration) (bool, error)
}

type Comparator interface {
	Compare(id1, id2 string) (int, error)
	IsBefore(id1, id2 string) (bool, error)
	IsAfter(id1, id2 string) (bool, error)
}

type Converter interface {
	ToBytes(id string) ([16]byte, error)
	FromBytes(data [16]byte) string
	ToUUID(id string) (string, error)
}
```

What the methods do:

| Method | Behaviour |
|--------|-----------|
| `Generate`, `GenerateWithTime` | A new ULID for now, or for `t` (millisecond precision). |
| `GenerateBatch(count)` | `count` IDs for the current time, generated under one lock. Returns an empty slice for `count <= 0`. |
| `GenerateRange(start, end, count)` | `count` IDs with timestamps spread evenly from `start` (inclusive) towards `end`. Empty if `count <= 0` or `end` is before `start`. |
| `IsIdValid` | Whether `ulid.Parse` accepts the string. Lowercase is accepted. |
| `ValidateAndNormalize` | Uppercases the string, checks it with `ulid.Parse`, and returns the canonical form or an error. |
| `ExtractTimestamp`, `Age`, `IsExpired` | The embedded creation time; `time.Since` it; whether that age is over `maxAge`. |
| `Compare`, `IsBefore`, `IsAfter` | Byte-wise ULID order (time first, then the random part): -1, 0 or 1. Errors name which argument failed to parse. |
| `ToBytes`, `FromBytes` | The 16-byte binary form and back. |
| `ToUUID` | The 16 bytes as lowercase hex in the 8-4-4-4-12 UUID layout. No UUID version or variant bits are set, and nothing parses it back. |

### Functions on slices of IDs

```go
type Stats struct {
	Count     int
	TimeSpan  time.Duration
	FirstID   string
	LastID    string
	FirstTime time.Time
	LastTime  time.Time
}

func AnalyzeIDs(ids []string) (Stats, error)
func FilterByTimeRange(ids []string, start, end time.Time) []string
func SortChronologically(ids []string) []string
func SortChronologicallyReverse(ids []string) []string
```

`AnalyzeIDs` skips IDs that do not parse and returns an error only if none
do (an empty slice gives zero `Stats` and no error). `FilterByTimeRange`
keeps IDs whose timestamp is within `[start, end]`, both ends included.
`SortChronologically` returns a sorted copy (a slice of length 0 or 1 is
returned as is); `SortChronologicallyReverse` returns it newest first.

## Performance

Measured with `go test -bench . -benchmem -run '^$' -count 1` on an Intel
Core Ultra 9 275HX, Go 1.26.0, linux/amd64:

| Benchmark | ns/op | B/op | allocs/op |
|-----------|------:|-----:|----------:|
| `Generate` | 85.6 | 48 | 2 |
| `Generate` (secure generator) | 103.8 | 48 | 2 |
| `GenerateBatch(100)` | 7,755 | 6,592 | 201 |
| `IsIdValid` | 6.9 | 0 | 0 |
| `ExtractTimestamp` | 11.6 | 0 | 0 |
| `Age` | 38.9 | 0 | 0 |
| `Compare` | 18.4 | 0 | 0 |
| `ToBytes` | 10.5 | 0 | 0 |
| `FromBytes` | 31.9 | 32 | 1 |
| `ToUUID` | 226.1 | 184 | 7 |
| `SortChronologically` (1,000 IDs) | 21,743 | 16,440 | 3 |
| `AnalyzeIDs` (100 IDs) | 2,972 | 4,216 | 4 |
| `FilterByTimeRange` (1,000 IDs) | 19,007 | 16,384 | 1 |

## Testing

Run the test suite:

```bash
go test -race ./...
```

## Non-goals and limitations

- **One lock for every generator.** All generators, including secure and
  custom-entropy ones, read entropy under one package-level mutex. That
  makes them safe for concurrent use, but generation does not scale
  across goroutines.
- **Monotonic ordering only for `NewGenerator`.** Its IDs share one
  `ulid.Monotonic` source, so IDs from the same millisecond still sort in
  generation order. IDs from `NewSecureGenerator` and
  `NewGeneratorWithEntropy` within one millisecond sort randomly.
- **Not UUIDs.** `ToUUID` reformats the bytes; the result is not an RFC
  9562 UUID of any version.
- **oklog/ulid v1.** The package uses `github.com/oklog/ulid` v1.3.1, not
  the `/v2` module.

## License

MIT. See [LICENSE](LICENSE).

The ULID format is defined by the [ULID specification](https://github.com/ulid/spec);
generation and parsing come from [oklog/ulid](https://github.com/oklog/ulid).
