# Results And Editing

Results select a renderer that matches the payload: table/grid, document tree, key-value structure, search hits, graph, metrics, plan, text, status, or raw data.

## Safe Edits

- SQL rows require table and complete primary-key identity.
- Documents require collection/container identity plus immutable partition/shard and concurrency context where applicable.
- Cache edits require a concrete key and supported native type.
- Failed or ambiguous execution does not change the result locally as if it succeeded.

MongoDB, Cosmos DB NoSQL, LiteDB, and ArangoDB share guarded document editing. Add Field cannot overwrite an existing field; Remove Field applies to object properties; arrays use raw JSON. Typed values preserve native wrappers.

**View Raw JSON** formats a value. **Edit Raw JSON** invalidates validation after every change and keeps Save disabled until the current text, protected fields, identity, concurrency, and size rules pass. Authoritative before/after evidence refreshes the UI after success.

Confirmed secret evidence may be redacted, but ordinary returned values are not replaced merely because a field name looks sensitive.

Complete guides: [Inspect Results And Edit Safely](https://datapad-plus-plus.org/docs/results-and-editing) and [Edit Document Results Safely](https://datapad-plus-plus.org/docs/document-results-editing)
