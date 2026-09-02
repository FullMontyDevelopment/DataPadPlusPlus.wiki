# Query Builders

Query builders validate selected types instead of guessing or silently converting invalid values.

- numbers must be finite;
- dates accept timezone-bearing ISO-8601 text or a local picker converted to UTC;
- UUID/GUID and MongoDB ObjectId values use canonical validation;
- booleans use explicit choices;
- JSON opens in a larger editor and must pass **Validate** before applying;
- every `In`/`Not In` value is validated;
- nested groups compile with their own explicit `AND` or `OR` boundary.

Unary operators such as Exists, Is Null, Has Items, and Has No Items hide value/type controls. Has Length accepts a non-negative integer. Array predicates appear only for builders with reliable native server-side expressions, and may include scan/computation guidance.

SQL database/schema selectors keep supported session scope out of generated query text. Unsupported engines retain connection-level or qualified-name behavior.

Complete guide: [Build Valid Typed Queries](https://datapad-plus-plus.org/docs/typed-query-builders)
