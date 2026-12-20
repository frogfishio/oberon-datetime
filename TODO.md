# DateTime · current scope

The original [plan](evidence/archive/TODO.md) is preserved. The 0.1.0 candidate
covers proleptic Gregorian dates, explicit fixed-offset timestamps, normalized
formatting and Unix seconds plus nanoseconds.

- [x] Exercise 400-year calendar cycle, leap centuries, pre-epoch fractions,
  offset crossings, unknown offset, precision and atomic output mutations.
- [x] Verify the local capsule and installed heap-free consumer with a cold
  frozen restore against the pinned stdlib.
- [ ] Defer time-zone databases, leap-second policy, locale and timers to
  separate scopes and explicit consumers.
