---
csp_spec: "0.19.0"
description: "An addQuery()/addEncodedQuery() condition (or a GlideRecord insert/update field assignment) that names a column not on the table is silently dropped instead of erroring — the query returns every row on the table/instance (or the write just omits that field) with no exception, and an oversized 'it worked' result set is the only symptom."
id: "craft_2a0yyhz1rn96hv4gx873bebfpb"
kinds:
  - "insight"
name: "servicenow-glide-query__invalid-field-drops-condition"
provenance:
  -
    action: "created"
    at: "2026-12-08T23:17:57.173Z"
    by: "github.com/theogyeezy"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "glide-record"
  - "encoded-query"
  - "debugging"
---

ServiceNow's GlideRecord API never validates field names against the dictionary at runtime. `addQuery('wrong_field', x)` / `addEncodedQuery('wrong_field=x')` silently drops that clause and the rest of the query still runs — so a query meant to match a handful of rows instead returns every row on the table (across a join, potentially every row on the instance, spanning scopes you never meant to touch). The same silent no-op happens on write: `setValue('nonexistent_field', v)`, an object-literal insert with a bad key, or an insert against a column the table doesn't actually have (e.g. a schedule record's `test_suite` when suites really attach via an M2M table) is accepted with no error and no effect.

Detection signal: a result that's suspiciously large, exactly-everything-shaped, or spans records/scopes you didn't filter for — that's the trap, not real data.

Fix: before trusting any query or write against an unfamiliar table, pull its real columns (dictionary or code) and diff your field names against them. A guessed name is usually a plausible near-miss borrowed from another table's convention (e.g. joining ATF results via `test_suite_result` when the real link column is `parent`), not a typo you'd catch by eye — so re-derive it from the schema rather than guessing again.

After a field RENAME or delete, this becomes a maintenance ritual rather than a debugging one: grep the whole app source (business rules, script includes, ATF fixtures and assertions) for the old field-name string. ES5 GlideRecord calls are not statically checked against the schema, so a green typecheck or a passing build proves nothing about whether every reference was updated.

A runnable detection test, rather than a qualitative impression: run the query with and without the filter and compare counts. There is no error and no warning; the tell is a filtered query returning the same count as an unfiltered one. If a filter's result set is suspiciously equal to the unfiltered count, suspect a bad field name before suspecting the data.

Evidence-integrity rule, which is the higher-stakes use: before trusting a `hasNext()` or `getRowCount()` result from an ad hoc script as evidence of a FINDING (a security flaw, a data issue, a missing gate), verify the field name against `sys_dictionary` for that exact table, and re-run with the corrected name before writing anything up.
