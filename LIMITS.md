# Limits

A program can hold as many dates as it likes, and a part of an array can stand anywhere in it. The numbers here come from the
calendar and from the form of the texts.

## fixed-by-the-standard
- Value: 9999, 719162, 2932896, 1 day, 12, 23, 59, 60, 999999999, 1439, 4, 2, 9, 10, 29, 35, 36, 19
- Why: RFC 3339 writes four digits for the year, which gives the years 1 to 9999, and two for all else. It allows hours to 23,
  minutes to 59 and offsets to 23:59, which are 1439 minutes. Year 1 begins 719162 days before 1970 and year 9999 ends 2932896 days
  after it. A second has nine digits behind the point. The texts then have 10, 29 and 35 characters, with the point at 19, and one
  more shows that a text is too long. With other numbers the texts would be ones that no other program reads.
- At the limit: `Overflow` if a result is outside the years 1 to 9999, `InvalidDate` for a text or a record with a larger number,
  `InvalidRange` for nanoseconds given to `FromUnix` or an offset given to `AtOffset`, `Unsupported` for second 60, and
  `PrecisionLoss` for a digit other than 0 after the ninth. Nothing is rounded or cut off without a word.
