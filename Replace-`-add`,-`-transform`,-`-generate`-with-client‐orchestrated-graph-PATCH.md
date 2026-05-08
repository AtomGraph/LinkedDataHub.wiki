## Context

Three custom JAX-RS endpoints in LDH — `/add`, `/transform`, `/generate` — are server-side **orchestration shortcuts** that wrap multi-step operations (fetch external RDF, optionally apply CONSTRUCT, write to a named graph) as single endpoints. Each is a stable URL that hides a fetch-then-write pattern behind a small RDF/POST argument resource.

Functionally, every operation they perform reduces to a single graph-scoped PATCH against the target graph if the orchestration moves to the client. LDH's existing `DocumentHierarchyGraphStoreImpl.patch()` (`src/main/java/com/atomgraph/linkeddatahub/server/model/impl/DocumentHierarchyGraphStoreImpl.java:363-418`) accepts `INSERT/WHERE` and `DELETE WHERE` Updates against the request URI's graph, with the `GRAPH` keyword forbidden (`PatchUpdateVisitor.containsNamedGraph`). That's all we need.

This refactor is a follow-on to the proxy-mode `ldh:href()` work (Patterns B, C, E now complete). The Pattern E wraps for `add`/`generate`/`transform` actions stay valid while these endpoints exist; they become deletable code along with the endpoints.

PR #263 ("Limited SPARQL update support") is **not** required for this plan — it's an orthogonal optimisation for batched cross-graph patches. The graph-scoped reformulation here uses only the existing per-graph PATCH and existing client-side proxy fetches.

## Mapping endpoints → graph-scoped PATCH

| Java class (`src/main/java/com/atomgraph/linkeddatahub/resource/`) | Current behaviour | Equivalent client flow → single PATCH against target graph |
|---|---|---|
| `Add.java` (`@Path("add")`, `Dispatcher.java:142-146`) | POST RDF with `dct:source` (URL to fetch) and `sd:name` (target graph). Server fetches source via `GraphStoreClient`, forwards to graph URI with WebID delegation. | 1. Client `GET <source-URI>` via `ldh:href` proxy with `Accept: application/rdf+xml` (proxy converts foreign serialisations server-side). 2. Client serialises the parsed triples as an INSERT body. 3. `PATCH <target-graph>` body: `INSERT { …all source triples literally… } WHERE {}`. |
| `Transform.java` (`@Path("transform")`, `Dispatcher.java:153-157`) | Like `/add` but applies a SPARQL `CONSTRUCT` query (loaded from a query URI such as `queries/construct-constructors/#this`) before writing. | 1. Client GET source via proxy (RDF/XML). 2. Client GET CONSTRUCT template via proxy. 3. Client runs CONSTRUCT — short term: round-trip through any `/sparql` CONSTRUCT-with-default-graph endpoint that has the source loaded; longer term: a JS SPARQL engine (graphy.js / Comunica). 4. `PATCH <target-graph>` body: `INSERT { …transformed triples literally… } WHERE {}`. |
| `Generate.java` (`@Path("generate")`, `Dispatcher.java:164-168`) | Generates `dh:Container` instances from a class definition. | 1. Client fetches class definitions from `/ns` (already done elsewhere in the UI). 2. Client computes the container-instance triples in code. 3. `PATCH <target-graph>` body: `INSERT { …generated triples literally… } WHERE {}`. Spec-needs-confirmation as before. |

What this avoids that the LOAD/SERVICE alternative required:

- No need for `LOAD` support in `/sparql` — the server never fetches the source itself.
- No need for `SERVICE` federation in PATCH bodies.
- No need for the `GRAPH` keyword (PATCH already targets one graph by URL).
- No new SSRF surface — fetches go through the existing proxy + `URLValidator` chain, same as today.
- No PR #263 dependency — the existing per-graph PATCH endpoint suffices.

## SaxonJS / format constraint

SaxonJS's `document()` and `ixsl:http-request` parse XML only; the client can't natively decode Turtle / N-Triples / JSON-LD / N-Quads. This bounds the immediate scope:

- **In scope (works today):** any source URL reachable via the LDH proxy. The proxy already does server-side format conversion via Jena (parse foreign format, serialise as the requested type) when the client asks `Accept: application/rdf+xml`. Most importantly this covers **LDH-to-LDH federation**, which is the priority.
- **Out of scope until we add a JS RDF library:** direct client-side fetch of non-RDF/XML sources from origins not reachable via a proxy. Future enhancement: add a JS RDF parser/serialiser ([graphy.js](https://github.com/blake-regalia/graphy.js) supports RDF/XML output and full multi-format input; an alternative is N3.js + a small RDF/XML serialiser). Until then, sources must either be RDF/XML-natively or reached via a proxy that converts.

Document this limitation in the user-facing form so a "this source is not RDF/XML and isn't proxied" case fails predictably with a clear message rather than silently producing nothing.

## Plan (sequenced; each step independently shippable)

### Step 1 — pilot: replace `/add` (simplest)

Client side (`bootstrap/2.3.2/client/modal.xsl` `ldh:AddDataForm` and its submit handler):

- Form's onsubmit handler:
  1. Read `dct:source` and `sd:name` (target graph URI) from the form fields.
  2. `ixsl:http-request({'method':'GET','href':ldh:href($source-uri,…)})` with `Accept: application/rdf+xml` to fetch the source through the local proxy.
  3. Walk the parsed RDF document, build an `INSERT { …triples… } WHERE {}` Update string. Use SPARQL.js (already a dependency, used in `form.xsl`) for safe construction.
  4. `PATCH <target-graph>` (which is `ldh:href($graph-uri,…)`) with `Content-Type: application/sparql-update` and the Update body. Existing `If-Match` / response-handler infrastructure (`ldh:row-form-response`, `ldh:form-submit-created`) handles success and `Location` extraction.
- Drop the `<form action>` URL — it's no longer needed; the submission goes to a graph URI computed at submit time.
- Remove the Pattern E `ldh:href` wrap on `resolve-uri('add', ldt:base())` (`modal.xsl:84`) — the param disappears.

Server side:

- Delete `Add.java`.
- Remove its `Dispatcher.java` mapping (`@Path("add")`).
- No data migration needed — endpoint had no persistent state.

Tests:

- Convert `http-tests/proxy/POST-proxied-form.sh` (currently exercises `/add`) to drive the new client flow against a proxied dataspace via curl: GET source → PATCH target.
- New `http-tests/document-hierarchy/PATCH-insert-from-source.sh`: POST `INSERT { …triples… } WHERE {}` directly to a graph URI with PATCH and verify graph contents.

### Step 2 — `/transform`

Same shape as `/add` plus a CONSTRUCT step before the PATCH:

- After fetching the source, fetch the CONSTRUCT template (`queries/construct-constructors/#this` or whatever the form selected).
- Run the CONSTRUCT. Two near-term options:
  - **(a)** POST the source RDF + CONSTRUCT query to the target dataspace's `/sparql` as a CONSTRUCT request with `default-graph-uri` set to the source. Returns transformed RDF. Round trip but uses only existing infrastructure.
  - **(b)** Embed a JS SPARQL engine. graphy.js or Comunica. Bigger initial change but moves the transformation entirely to the client. Defer.
- PATCH target graph with `INSERT { …transformed triples… } WHERE {}`.

Drop `Transform.java`. Drop the `'query'` with-param in the `btn-add-ontology` onclick (`modal.xsl:983`) — the query template is fetched explicitly in step 2 above, not passed as a hidden form field.

### Step 3 — `/generate`

Out of scope until its behaviour is pinned down. Currently `Generate.java` (`src/main/java/com/atomgraph/linkeddatahub/resource/Generate.java`) holds an `application` field but the actual generation logic needs to be re-read end to end and confirmed expressible client-side.

Likely flow once spec'd:

- Read class definition from `/ns` (typeahead path already does this).
- Compute container-instance triples in XSLT.
- PATCH target graph with INSERT.

### Step 4 — cleanup

- Remove `client/modal.xsl` Pattern E wraps now that `/add` / `/generate` / `/transform` are gone (lines 84, 212, 982 + 983 'query' param).
- Remove `Add` / `Transform` / `Generate` imports and `@Path` mappings from `Dispatcher.java`.
- Audit `bin/imports/*.sh` and `bin/` CLI scripts; update or replace any that POST to the removed endpoints.
- Audit `http-tests/` and update endpoint references.
- Update README / docs that reference these endpoints.

### Future / out of scope

- Direct client-side RDF parsing for non-RDF/XML formats — graphy.js or similar. Once added, the constraint that sources must be RDF/XML or reachable via a converting proxy disappears.
- File upload (`uploads/{sha1sum}`) stays — binary content isn't expressible as SPARQL Update.
- `/sparql` itself, `/ns`, `/access`, `/clear`, settings — different concerns, no orchestration-shortcut nature.
- PR #263 (`SPARQLUpdateEndpointImpl` for batched cross-graph patches) — orthogonal optimisation; this plan doesn't depend on it.

## Verification (overall)

- All `http-tests/proxy/` and `http-tests/document-hierarchy/` continue to pass after each step (with their endpoint targets updated where necessary).
- Browser smoke test in proxy mode: "Add data" form works end-to-end against a proxied dataspace, no 4xx, resources land in the right graph.
- Regression: same operations in non-proxy mode unchanged.
- Federation smoke: drive the new client flow from one LDH instance against another LDH's PATCH endpoint (via proxy), verifying the operation works without any LDH-specific orchestration endpoint on the target.

## Risks / open questions

- **PATCH body size.** Source RDF is now in the PATCH body instead of being fetched server-side; large imports become large request bodies. Acceptable for typical LDH-to-LDH ontology / configuration / metadata transfer; problematic for bulk data imports. For bulk, PR #263's batched updates or a server-side bulk-import endpoint may still be needed.
- **`/transform` round-trip cost in option (a).** Two HTTP calls to `/sparql` (CONSTRUCT) plus the PATCH = three round trips vs one POST today. Acceptable for occasional ontology imports; not for hot paths.
- **JSON-LD / Turtle sources.** Until a JS RDF library is added, only RDF/XML-reachable sources work directly. The proxy mitigates this for any source URL reachable through it, since Jena converts on the way back.
- **Atomicity differences.** Each PATCH is its own triplestore transaction. Old `/add` was server-side fetch-then-write — different failure-mode semantics. Document the new semantics.
- **External callers.** Anything outside the LDH UI (CLI scripts, third-party clients, demos) that POSTs to `/add` etc. will break on endpoint removal. Audit `bin/` and known external consumers; deprecate-then-delete if needed.
- **`/generate` spec.** Its current behaviour needs to be pinned down before being expressible client-side.
