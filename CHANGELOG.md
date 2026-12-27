# Changelog

## 1.0.1

- Works with every later 1.x of the standard library. 1.0.0 asked for exactly 1.0.0 of it, so a project could not take a newer
  one. The code has not changed.
- README: a sentence about the tests that this repository does not show is gone.

## 1.0.0

- The first version.
- Dates and moments with a fixed offset, as plain records with public fields.
- Read and write the form of RFC 3339, as STRING in `DateTime.Strings` and as bytes without a heap in `DateTime`.
- Read and write a time without an offset, `LocalDateTime`, such as `2026-03-29T02:30`.
- Unix time and back, weekdays, day numbers, and dates some days or months away.
- MIT licence.
