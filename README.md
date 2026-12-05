Evidence media for opensearch-project/OpenSearch-Dashboards#13293 (not part of the PR diff).

- 01-transform-disabled-with-reason.png: Transformations for a dataset type that doesn't support them, before and after.
- 02-reason-on-keyboard-focus.png: the reason on keyboard focus, before and after.
- 03-before-flow.gif / 04-after-flow.gif: load, run the query, hover Transform, click it, Tab to it.

Captured on local loopback dev servers: main (c2aef5fc28) and the PR head, with the same data, time range and viewport. The made-up `acme-logs` dataset type comes from a local test plugin that isn't part of the PR.
