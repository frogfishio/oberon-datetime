# @oberon/datetime

`@oberon/datetime` provides proleptic Gregorian civil dates and fixed-offset
timestamps without reading the host clock or machine timezone. It is MIT
licensed and depends on exact `@oberon/stdlib =1.0.0`.

## Consumer example

For a package available on the public registry, create `gritpack.toml` in an
empty directory:

```toml
[package]
name = "@oberon/datetime-demo"
version = "0.1.0"
dialect = "oberon/07z"
encoding = "source/utf8"
files = ["src/**"]

[dependencies]
"@oberon/stdlib" = "=1.0.0"
```

The client imports stdlib `Bytes` directly, so its manifest pins stdlib. Run
`gritpack add @oberon/datetime '=0.1.0'` and `gritpack verify`. Save this as
`src/Main.ob`:

```oberon
MODULE Main;
IMPORT D := DateTime, Bytes;

PROCEDURE Put(VAR dst: ARRAY OF BYTE; text: ARRAY OF CHAR): INTEGER;
VAR i: INTEGER;
BEGIN
  i := 0; WHILE text[i] # 0X DO dst[i] := ORD(text[i]); INC(i) END
RETURN i END Put;

PROCEDURE main(): INTEGER;
VAR stamp, saved: D.OffsetDateTime; part: Bytes.Range; text: ARRAY 32 OF CHAR;
    input, output: ARRAY 40 OF BYTE; small: ARRAY 19 OF BYTE;
    n, at, seconds, nanos, savedSeconds, savedNanos, i: INTEGER;
BEGIN
  text := "2024-03-01T00:15:00+01:00"; n := Put(input, text);
  part.start := 0; part.count := n;
  ASSERT(D.Parse(input, part, stamp, at) = D.Ok);
  ASSERT((at = -1) & (D.ToUnix(stamp, savedSeconds, savedNanos) = D.Ok));
  saved := stamp;
  FOR i := 0 TO LEN(small)-1 DO small[i] := 77 END;
  ASSERT(D.Format(saved, small) = -1);
  FOR i := 0 TO LEN(small)-1 DO ASSERT(small[i] = 77) END;
  n := D.Format(saved, output); ASSERT(n = 25);
  text := "2024-02-29T23:15:00Z"; n := Put(input, text); part.count := n;
  ASSERT(D.Parse(input, part, stamp, at) = D.Ok);
  ASSERT(D.ToUnix(stamp, seconds, nanos) = D.Ok);
  ASSERT((seconds = savedSeconds) & (nanos = savedNanos));
  text := "2024-03-01T00:15:00+01:00";
  ASSERT(D.Format(saved, output) = 25);
  FOR i := 0 TO 24 DO ASSERT(output[i] = ORD(text[i])) END;
  text := "1969-12-31T23:59:59.5Z"; n := Put(input, text); part.count := n;
  ASSERT(D.Parse(input, part, stamp, at) = D.Ok);
  ASSERT(D.ToUnix(stamp, seconds, nanos) = D.Ok);
  ASSERT((seconds = -1) & (nanos = 500000000))
RETURN 0 END main;
END Main.
```

Build with `oberon build . -O --heap none -o demo` and run `./demo`; success
is silent with exit zero. The example compares two representations of an
instant across an offset day boundary, retries a short format, and checks a
pre-epoch fraction. Keep the lock; restore with `gritpack sync --frozen` and
run `gritpack verify`.

For a separately staged local hub, append `--hub "$hub" --ca "$ca"` to
both `gritpack add` and `gritpack sync --frozen`. The hub must serve DateTime
and its pinned stdlib. A local fixture does not establish public availability.

## Contract

`Date` validates years 1–9999 and Gregorian month/day combinations before
publishing a copyable `CivilDate`. `Parse` accepts one `Bytes.Range` of a byte
array and produces an independent `OffsetDateTime`. It requires a four-digit
year, uppercase `T` and `Z`, seconds 00–59, explicit `Z` or signed offset
through ±23:59, and an optional one-to-nine-digit fraction. It does not consult
host time. Leap seconds are `Unsupported`; an unknown `-00:00` offset remains
unknown and `ToUnix` returns `UnknownOffset`.

`Parse` checks ranges and syntax before publishing a result, preserving the
previous value on failure. `errorAt` is a zero-based absolute source offset,
the exclusive end when bytes are missing, or -1 for non-source outcomes.
`Format` emits 20–35 ASCII bytes, trims trailing fractional zeros, normalizes
known zero offset to `Z`, and preserves unknown offset. It returns the count or
-1 without writing when the value or destination is invalid. `ToUnix` returns
seconds and a nonnegative nanosecond part; failure preserves outputs. Default
uninitialized values are invalid. Callers own all input and output storage;
use disjoint input/output and retain no references.

## Checking a source checkout

Use Bosun and Captain 1.0.1+build-1029, Gritpack 1.2.91+build-1356,
Oberon 1.0.0+build-371 and verified published stdlib 1.0.0 on Linux x86-64.
The compiler SHA-256 is
`1ad0fb64d32d69ad56d1055f87935aae6462aa99c4d7b04912b751e0f1f65c1f`.
Set `compiler` and `stdlib` to absolute paths; use a fresh absolute scratch
and one Victus gate unit per command.

```sh
bosun list --json
bosun check
bosun test compiler="$compiler" stdlib="$stdlib" scratch="$(mktemp -d)" suite=self profile=heap-free
bosun test compiler="$compiler" stdlib="$stdlib" scratch="$(mktemp -d)" suite=demo profile=heap-free
bosun mutate compiler="$compiler" stdlib="$stdlib" scratch="$(mktemp -d)" profile=heap-free fault=leap
```

Run `debug`, `optimized` and `heap-free`. Mutations `leap`, `offset` and
`unknown` must reach intended self-client assertions. `wrong` changes an
expectation and is a runner control, not a product mutation. Run clean and
restored tests around each fault; a build error is not detection.

### Staged installation check

Run `bosun check` to produce `.bosun/datetime.capsule`. With a read-only
loopback hub serving DateTime and pinned stdlib, absolute compiler and CA
paths, and an existing fresh absolute scratch directory, run each as a separate
Victus gate unit with the same arguments:

```sh
bosun install compiler="$compiler" scratch="$scratch" hub="$hub" ca="$ca" path="$PATH"
bosun restore compiler="$compiler" scratch="$scratch" hub="$hub" ca="$ca" path="$PATH"
```

Install creates a consumer; restore copies its lock into a separate fresh
consumer with empty caches. Both compare the capsule with the lock and
installed files, then run the README example under `--heap none`. The local hub
is prepared separately; neither task publishes.
