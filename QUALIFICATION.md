# DateTime 0.1.0 qualification

**Technically accepted by Astra · 2026-12-20 UTC.** I verified the fixed-offset and unknown-offset rules, Gregorian arithmetic and the independent 146,097-day counter. Both the heap-free integrated run and the installed examples passed. The nine implementation mutations and three wrong-answer controls reached their intended assertions. [Accepted capsule and integration checks](evidence/stream/accepted/). Publication requires separate authorization.

The candidate implements
bounded proleptic Gregorian dates and explicit fixed-offset timestamps. It uses
approved first-party MIT and exact `@oberon/stdlib =1.0.0`. Publication
requires separate authorization. The original [plan](evidence/archive/TODO.md)
and [baseline inventory](evidence/archive/inputs.sha256) are retained. A text
scan of source and tests found no third-party notices; this is not a complete
provenance audit.

Terra runner authored implementation and the self client. Terra dist authored
the independent consumer, automation and distribution. Astra independently
reviewed and ran the observations below on Victus Linux x86-64 with published
Oberon 1.0.0+build-371 executable SHA-256
`1ad0fb64d32d69ad56d1055f87935aae6462aa99c4d7b04912b751e0f1f65c1f`,
Bosun and Captain 1.0.1+build-1029 and Gritpack 1.2.91+build-1356. Three
profiles are flags on one compiler. Local evidence is unsigned.

## Caller and behavior

The [installed consumer](examples/Main.ob) compares two timestamps across an
offset day boundary, preserves a copied value across input reuse, verifies a
short output leaves guard bytes intact and checks the pre-epoch fraction
`(-1, 500000000)`. The [self client](tests/src/Main.ob) traverses all 146,097
days in the Gregorian 400-year cycle using an independent day-by-day counter;
it also checks leap centuries, signed Unix boundaries, nonzero source ranges,
full-width fractions, trailing-zero trim, explicit/unknown zero offsets,
end-of-year carry, invalid defaults and short/exact outputs. Results are
copyable values; parsing does not read host clock or timezone.

## Mutation and replay

Astra ran clean self, independent demo, three isolated product mutations,
wrong expectation and restored self under debug, optimized and heap-free.
All nine implementation defects reached their intended assertions. Wrong
reached line 27 and is a runner control, not a product mutation. Clean and
restored passed. [Results](evidence/stream/results.json),
[wrong patch](evidence/wrong-oracle.diff), per-profile source diffs, logs and
gate JSON retain each executable and observation. A build error is not
detection.

| Fault | Self-client line | Protected behavior |
|---|---:|---|
| leap | 40 | A 400-year leap day is valid |
| offset | 145 | Fixed offset is subtracted when converting to UTC |
| unknown | 116 | `-00:00` cannot be silently treated as known UTC |

Use the README's self/demo and mutate commands with fresh scratch, one Victus
gate unit per run, and passing self tests around each mutation.

## Local installation

The capsule SHA-256 is
`42440fc2ef6a82e40ac77b423b1de7fb2ea67ba538d726680bc8f766ed91fcf2`.
Astra ran clean install and cold frozen restore with the exact stdlib through
a read-only local hub: 19 and 16 steps passed, fetching each capsule once per
run. Installed files, locks and executables matched. Both installed heap-free
examples returned zero, with executable SHA-256
`f68bb22c5f9a80f19ace842d019ab914844cbf3260c19e813c7dc7c4167889c6`.
The [consumer lock](evidence/stream/consumer.lock) SHA-256 is
`122c18d9525f2359764d85d5142eed763182c7c8c335a9d1733c245a44573fd4`.
The [input inventory](evidence/stream/inputs.sha256) covers source, tests,
examples, Bosun, manifest, README and license; evidence and this record are
excluded. A local fixture does not establish public registry availability.

## Pattern disposition

Reuses [preflight and commit](../oberon-ecosystem/patterns/bytes.md#3-preflight-and-commit)
for Parse and Format refusal. The [self client](tests/src/Main.ob) verifies
unchanged values on invalid input and untouched short-output guards. No new
handbook entry is proposed.
