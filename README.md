# @oberon/datetime

Dates, times and offsets from UTC: read them, write them, count with them. For Oberon-07z.

```oberon
MODULE Main;
(* Read a moment, put a week on it, and find the last day of next month. *)
IMPORT DateTime, DateTime.Strings, IO, IO.Console, Text;

PROCEDURE Print(line: STRING);
BEGIN ASSERT(Console.PrintLine(line) = IO.Ok)
END Print;

PROCEDURE Read(text: STRING);
VAR t: DateTime.OffsetDateTime; seconds, nanos, status, at: INTEGER;
BEGIN
  status := Strings.Parse(text, t, at);
  IF status = DateTime.Ok THEN
    ASSERT(DateTime.ToUnix(t, seconds, nanos) = DateTime.Ok);
    Print(text + " is " + Text.FromInt(seconds) + ", day " + Text.FromInt(DateTime.Weekday(t.date)) + " of the week");
    ASSERT(DateTime.AddDays(t.date, 7, t.date) = DateTime.Ok);
    Print("A week later it is " + Strings.Format(t))
  ELSE Print(text + ", character " + Text.FromInt(at) + ": " + Strings.Describe(status)) END
END Read;

PROCEDURE main(): INTEGER;
VAR day: DateTime.CivilDate;
BEGIN
  Read("2024-03-01T00:15:00+01:00"); Read("2023-02-29T12:00:00Z");
  ASSERT(DateTime.Date(2024, 1, 31, day) & (DateTime.AddMonths(day, 1, day) = DateTime.Ok));
  Print("One month after 31 January 2024 is " + Strings.FormatDate(day))
RETURN 0
END main;
END Main.
```

It prints this:

```text
2024-03-01T00:15:00+01:00 is 1709248500, day 5 of the week
A week later it is 2024-03-08T00:15:00+01:00
2023-02-29T12:00:00Z, character 8: there is no such day or time
One month after 31 January 2024 is 2024-02-29
```

**It does not know time zones.** An offset such as `+01:00` is a fixed number of minutes, and you say which. The offset that a city
has on a given day, and when summer time starts, is in `@oberon/timezones`.

## Getting started

The commands below use a Unix shell. Gritpack shows you the [Oberon](https://oberonlang.org) compiler licence and asks you to
accept it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new calendar
cd calendar
gritpack add @oberon/datetime '=1.0.0'
gritpack add @oberon/stdlib '=1.0.0'
```

Then put the program above in `src/main.ob` and run it with `oberon run`. You need Oberon 1.2.0 or later.

## What time is it now?

The standard library has the clock. `FromUnix` makes a date and a time in UTC of it, and `AtOffset` shows that on another clock:

```oberon
MODULE Main;
(* What time is it now, on a clock that is one hour ahead of UTC? *)
IMPORT DateTime, DateTime.Strings, IO, IO.Console, Time;

PROCEDURE Now(offsetMinutes: INTEGER; VAR now: DateTime.OffsetDateTime);
VAR clock: Time.Clock; stamp: Time.Timestamp; ns: INTEGER;
BEGIN
  Time.System(clock); Time.Wall(clock, stamp); ns := Time.UnixNanos(stamp);
  ASSERT(DateTime.FromUnix(ns DIV 1000000000, ns MOD 1000000000, now) = DateTime.Ok);
  ASSERT(DateTime.AtOffset(now, offsetMinutes, now) = DateTime.Ok)
END Now;

PROCEDURE main(): INTEGER;
VAR now: DateTime.OffsetDateTime;
BEGIN
  Now(60, now); ASSERT(Console.PrintLine(Strings.Format(now)) = IO.Ok)
RETURN 0
END main;
END Main.
```

It prints a line such as `2026-12-26T22:33:49.463487+01:00`.

## The three values

All are plain records. Read the fields, or set them yourself.

- `CivilDate`: `year`, `month`, `day`.
- `LocalDateTime`: `date`, `hour`, `minute`, `second`, `nanos`. What a clock on the wall shows, without saying where the wall is.
  So it names no moment, and `ToUnix` does not take it. A form in a browser, an alarm clock and a timetable mean this.
- `OffsetDateTime`: `date`, `hour`, `minute`, `second`, `nanos`, `offsetMinutes`, `offsetUnknown`.

`offsetMinutes` says how many minutes the clock is **ahead of UTC**: 60 is `+01:00`, east of it, and -300 is `-05:00`, west of it.
The date and the hour are those of the local clock. `offsetUnknown` is set for a text that ends in `-00:00`: the time in UTC is
certain, and `ToUnix` gives it, but nobody knows the local time that belongs to it.

Every call checks what it gets. A record that you never set, or a 30 February, is refused.

## The calls

In the module `DateTime`, without a heap:

| Call | What it does |
| --- | --- |
| `Date(year, month, day, d)` | make a date. `FALSE` if there is no such day. |
| `IsLeapYear(year)`, `DaysInMonth(year, month)` | what they say |
| `Weekday(d)` | 1 for Monday to 7 for Sunday, 0 if there is no such day |
| `AddDays(d, n, result)`, `AddMonths(d, n, result)` | another date; `n` may be negative |
| `ToDays(d, n)`, `FromDays(n, d)` | days since 1970-01-01. Subtract two of them for the days between. |
| `ToUnix(t, seconds, nanos)` | seconds since 1970 in UTC. Use it to compare two moments. |
| `FromUnix(seconds, nanos, t)` | that moment as a date and a time in UTC |
| `AtOffset(t, offsetMinutes, result)` | the same moment on another clock, such as one with 60 for `+01:00` |
| `Parse`, `ParseLocal`, `ParseDate`, `Format`, `FormatLocal`, `FormatDate` | the same as below, for your own arrays of bytes |

In the module `DateTime.Strings`:

| Call | What it does |
| --- | --- |
| `Parse(text, t, errorAt)` | read a moment. The result is a status. |
| `ParseLocal(text, t, errorAt)` | read a time without an offset, such as `2026-03-29T02:30` |
| `ParseDate(text, d, errorAt)` | read a date alone |
| `Format(t)`, `FormatLocal(t)`, `FormatDate(d)` | the text, empty if the value names no day or time |
| `Describe(status)` | a status in words |

A month more than 31 January is the last day of February. So a month more and a month less may not be where you started.

Before 1970 the seconds are negative, and `nanos` still counts forward: half a second before 1970 is -1 and 500000000.

## The form of a text

`2024-03-01T09:30:00.25+01:00`, the form of RFC 3339 and a part of ISO 8601. Always four digits for the year, seconds, and
`Z` or an offset. Small letters `t` and `z` are read too; `Format` writes capitals. A blank instead of `T` is refused: put a `T`
there first. The point and its digits may be left out. Up to nine digits count, and any number of zeros may follow them.
`Format` writes the shortest text that says the same: no zeros at the end of the fraction, and `Z` for `+00:00`.

`ParseLocal` reads the same form without the offset, and there the seconds may be left out too. A text **with** an offset is
refused, because dropping the offset would change what it says. `FormatLocal` always writes the seconds.

`errorAt` is the place of the first thing that is wrong, counted from 0, or -1.

A leap second such as `23:59:60Z` gives `Unsupported`. If you have to read a log with one, read the text with `:59` in the
place of `:60` and add 1 to the seconds of `ToUnix`. That is the number of the second after it, as Unix time has it.

## Statuses

| Status | Meaning |
| --- | --- |
| `Ok` | done |
| `InvalidRange` | nanoseconds or an offset out of range, or a part that is not inside the array |
| `Syntax` | not the form above |
| `InvalidDate` | no such day, or no such time of the day |
| `Unsupported` | a leap second, `23:59:60` |
| `PrecisionLoss` | a digit other than 0 after the ninth behind the point |
| `Overflow` | the result is outside the years 1 to 9999 |

If the status is not `Ok`, the result is what it was before.

## Limits

`LIMITS.md` gives the reason for every number.

- The years 1 to 9999, in the calendar of today. Dates before 1582 are counted by the same rules, so they are not those that
  people wrote at the time.
- Offsets up to 23:59 in both directions.
- No leap seconds: every day has 86400 seconds, as in Unix time.
- `DateTime.Strings` needs a heap. `DateTime` works with `--heap none`.

## Speed

Moments written as text, read back and turned into Unix time, in a second of CPU time: 740,000 on an Apple M1 with macOS, and
390,000 on an Intel Core i9-9980HK with Linux, with Oberon 1.2.0 and `-O`. `benchmarks/text` is the program. The tests fail below
100,000.

## What was checked

- 461,637 dates and times against `strftime` of macOS: every day from 1800 to 2199, and a time every twelve days or less
  from year 1 to 9999. Dates, times and weekdays were all the same.
- Every day of those 400 years in both directions against a calendar that is walked day by day, in every run of the tests.
- A second reader, written from this page, on 2000 moments and 6000 damaged texts in each run, and on the same moments
  without their offset: the same values, statuses and places.
- The examples of RFC 3339, with the seconds that `date` of macOS gives.
- 27 mistakes put into the code on purpose, one at a time: the tests notice each of them.

The tests were run on macOS arm64 and Linux x86-64 with Oberon 1.2.0.

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-datetime.git
cd oberon-datetime
gritpack sync
oberon run --member tests
oberon run --member tests/oracle
```

Exit status 0 means that every test passed. A failure names the line that failed.

## Licence

MIT, see [LICENSE](LICENSE). Depends only on `@oberon/stdlib` 1.0.0.
