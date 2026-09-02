# Exploring And Querying

Explorer presents datastore-owned objects and action availability. Large branches use explicit **Load more** rather than silently stopping at a UI limit. Menus remain viewport-safe and show disabled reasons when identity, permissions, runtime support, or safety policy is missing.

Open queries from a connection for a blank editor or from an object for an initialized target. Query tabs retain connection, environment, database/schema, target, builder state, text drafts, and results independently.

Choose the surface that matches the engine:

- SQL editor, visual SELECT builder, plan/profile, and relationship diagrams;
- MongoDB find/aggregation/raw JSON/script workflows;
- Redis/Valkey key browser and console;
- Search DSL, CQL, PartiQL, graph traversal, time-series, metrics, or analytical SQL as supported.

Invalid builder drafts remain editable but cannot run, count, or replace the last valid generated query.

Complete guides: [Explore A Datastore](https://datapad-plus-plus.org/docs/explorer), [Query In The Right Mode](https://datapad-plus-plus.org/docs/querying), and [Datastore-Specific Docs](https://datapad-plus-plus.org/docs/datastores)
