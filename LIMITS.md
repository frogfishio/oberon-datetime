# Limits

## calendar-and-timestamp-profile

- Value: 9999, 12, 4, 2, 23, 59, 9, 35
- Why: This API selects the four-digit Gregorian timestamp profile of RFC 3339, with calendar years 0001 through 9999. A year has 12 months; the year uses 4 decimal digits and each other date and time field uses 2. Hours range through 23 and minutes and ordinary seconds through 59. Leap seconds are deliberately unsupported. RFC 3339 permits arbitrary fractional precision; this implementation stores integer nanoseconds and accepts at most 9 digits rather than losing precision. The complete supported representation occupies at most 35 bytes: 19 for date and time, 10 for the decimal point and nine fraction digits, and 6 for the offset. The temporary arrays of 35 and 9 are derived from that profile and enable atomic output.
- At the limit: Year 0000 and excess fields are rejected; a tenth fractional digit yields PrecisionLoss. A 35-byte caller buffer fits every supported timestamp. Wider years or more precision require a new representation and API. RFC 3339: https://www.rfc-editor.org/rfc/rfc3339
