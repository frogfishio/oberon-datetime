# DateTime for Oberon

`DateTime` validates Gregorian civil dates, parses and formats fixed-offset timestamps, and converts known offsets to Unix time without consulting a host clock or time zone. The module needs no heap.

## Getting started

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new demo
cd demo
gritpack add @oberon/datetime '=0.1.0'
gritpack add @oberon/stdlib '=1.0.0'
```

Put this in `src/main.ob`:

```oberon
(* SPDX-FileCopyrightText: Copyright (C) Alexander R. Croft *)
(* SPDX-License-Identifier: MIT *)
MODULE Main;
IMPORT D := DateTime, Bytes, IO, Console := IO.Console;

PROCEDURE main(): INTEGER;
VAR text: ARRAY 32 OF CHAR; input, output: ARRAY 40 OF BYTE;
    part: Bytes.Range; value: D.OffsetDateTime; i, n, at, sent: INTEGER;
BEGIN
  text := "2024-03-01T00:15:00+01:00";
  i := 0; WHILE text[i] # 0X DO input[i] := ORD(text[i]); INC(i) END;
  part.start := 0; part.count := i;
  ASSERT(D.Parse(input, part, value, at) = D.Ok);
  n := D.Format(value, output); ASSERT(n = 25);
  output[n] := 10; part.count := n + 1;
  ASSERT((Console.WriteAllRange(Console.Stdout, output, part, sent) = IO.Ok) & (sent = part.count))
RETURN 0 END main;
END Main.
```

`oberon run` prints the formatted result:

```text
2024-03-01T00:15:00+01:00
```

The display example uses `IO.Console` and a heap-enabled profile; DateTime and the assertion-only demo in `examples/Main.ob` work without a heap.

## Reference

`CivilDate` and `OffsetDateTime` are copyable values with private fields; uninitialized values are invalid. `Date(year, month, day, result)` accepts Gregorian dates from 0001-01-01 through 9999-12-31 and returns FALSE without changing result for invalid dates. This calendar deliberately excludes year 0000.

`Parse(src, part, result, errorAt)` takes a `Bytes.Range` of caller-owned bytes. It accepts exactly `YYYY-MM-DDTHH:MM:SS`, an optional fraction of one to nine digits, and an explicit uppercase `Z` or signed `HH:MM` offset through 23:59. It accepts uppercase `T` and `Z` only, not spaces, lowercase letters, omitted seconds or trailing bytes. Second 60 returns `Unsupported` because leap seconds are not modeled; more than nine fraction digits returns `PrecisionLoss`, even when the excess digits are zero. Negative zero offset `-00:00` represents an unknown local offset, distinct from known UTC. This is a selected profile, not every timestamp permitted by RFC 3339.

`Parse` returns `Ok`, `InvalidRange`, `Syntax`, `InvalidDate`, `Unsupported`, or `PrecisionLoss`; it preserves result on failure. `errorAt` is an absolute zero-based source position, the end of the range when input ends early, or -1 when no source position applies. `Format(value, dst)` returns the byte count or -1 without writing on failure. It trims fractional trailing zeros, renders a known zero offset as `Z`, and retains `-00:00`. Its largest output is 35 bytes. `ToUnix(value, seconds, nanos)` returns `Ok`, `InvalidDate`, or `UnknownOffset`, and leaves both outputs unchanged on failure. Seconds are floor seconds relative to the epoch and nanos are nonnegative; for example -1 and 500000000 represent half a second before 1970. `Overflow` is a reserved status; the supported range fits the language's 64-bit INTEGER. All storage belongs to the caller and no input or output references are retained. See [LIMITS.md](LIMITS.md).

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-datetime
cd oberon-datetime
gritpack sync
oberon run --member tests
```

The test client returns zero on success and covers a complete Gregorian cycle, offsets, error positions and atomic output.

## Learn more

See [oberonlang.org](https://oberonlang.org) and [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339).

## Licence

[MIT](LICENSE). Copyright Alexander R. Croft. Published by Frogfish LLC.
