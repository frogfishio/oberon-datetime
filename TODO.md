# DateTime

Time zones, leap-second tables and locale remain separate scopes.

## Oberon Patterns review

The parser follows the live prefix and trial cursor in the bytes handbook: it validates the caller range before parsing into a local value, committing only on success. Format builds its complete result before copying to caller storage, allowing a short-buffer retry without partial output. The client checks both preservation and retry. No new pattern is proposed.
