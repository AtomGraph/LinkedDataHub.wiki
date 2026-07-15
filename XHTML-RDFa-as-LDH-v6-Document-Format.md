## Context

The [Ontology-Driven UI wiki](https://github.com/AtomGraph/LinkedDataHub/wiki/Ontology%E2%80%90Driven-UI:-A-Framework%E2%80%90Agnostic-Approach-to-Semantic-HTML-Generation) describes generating XHTML from RDF via SPARQL CONSTRUCT templates. The direction is:

```
Triplestore → SPARQL CONSTRUCT → XSLT → XHTML output
```

LDH v6 inverts this. XHTML+RDFa is the canonical representation of `dh:Container`/`dh:Item` documents. RDF triples are extracted from the XHTML+RDFa and synced to the triplestore as a queryable index. The direction becomes:

```
XHTML+RDFa (canonical document body) → RDFa extraction → SPARQL UPDATE → Triplestore
```

LDH v6 assumes that `dh:Container` and `dh:Item` documents contain XHTML+RDFa instead of `ldh:XHTML`/`ldh:Object` blocks enumerated via `rdf:_1`/`rdf:_2`.

The goal from the wiki article is preserved: **semantic structure separated from CSS framework**. But instead of SPARQL CONSTRUCT queries defining HTML structure, the XHTML+RDFa document itself IS the structure. XSLT derives CSS classes from `@typeof` at render time — no `@class` is ever stored in the document.

---

## Document Model

A `dh:Item` or `dh:Container` document resource has a single optional `ldh:content` property whose value is an `rdf:XMLLiteral` — a `<div>` containing the XHTML+RDFa content. There are no separate block resources; the document carries its content inline as one literal.

```turtle
<https://example.org/doc/>
    a dh:Item ;
    dct:title "My Document" ;
    ldh:content """<div xmlns="http://www.w3.org/1999/xhtml"
                       prefix="ldh: https://w3id.org/atomgraph/linkeddatahub# ...">
  ...blocks...
</div>"""^^rdf:XMLLiteral .
```

The `<div>` contains HTML block-level elements (`div`, `article`, `section`, `aside`, etc.) carrying RDFa attributes. Blocks can be **arbitrarily nested** — to the extent that HTML block-level elements can be nested — which replaces the current flat `rdf:_1`/`rdf:_2` sequence model. **Block `@about` values use fragment URIs** (`#id`) since blocks are parts of the document — with one deliberate exception, the *reference block* (see below), whose `@about` is the referenced external resource's own absolute URI.

```xml
<div xmlns="http://www.w3.org/1999/xhtml"
     prefix="foaf: http://xmlns.com/foaf/0.1/ schema: https://schema.org/
             dct: http://purl.org/dc/terms/">

  <article about="#report"
           typeof="schema:Report">
    <h1 property="schema:name">Annual Report</h1>

    <section about="#intro"
             typeof="schema:SectionOrPage"
             property="schema:hasPart">
      <h2 property="schema:name">Introduction</h2>

      <div about="#alice"
           typeof="foaf:Person"
           property="schema:author">
        <span property="foaf:name">Alice Smith</span>
      </div>
    </section>
  </article>

</div>
```

**Block `@about` values are fragment URIs** (`#fragment`) — blocks are parts of the document, not standalone resources. LDH-specific typed objects (`ldh:View`, `ldh:ResultSetChart`, etc.) appear exactly like any other block, with their properties as `@property` children. No `ldh:Object` wrapper, no `rdf:value` indirection:

```xml
<div xmlns="http://www.w3.org/1999/xhtml"
     prefix="ldh: https://w3id.org/atomgraph/linkeddatahub#
             spin: http://spinrdf.org/spin#
             ac: https://w3id.org/atomgraph/client#">

  <!-- A view block — renders a SPARQL-driven widget -->
  <div about="#view-1" typeof="ldh:View">
    <span property="spin:query" resource="ldh:SelectChildren"/>
    <span property="ac:mode" resource="ac:ListMode"/>
  </div>

  <!-- A SPARQL query defined inline as a fragment resource -->
  <div about="#sales-query" typeof="sp:Select">
    <span property="sp:text">SELECT ?month ?revenue WHERE { ... }</span>
  </div>

  <!-- A chart block — references the inline query by fragment URI -->
  <div about="#chart-1" typeof="ldh:ResultSetChart">
    <span property="spin:query" resource="#sales-query"/>
    <span property="ldh:categoryVarName">month</span>
    <span property="ldh:seriesVarName">revenue</span>
    <span property="ldh:chartType" resource="ac:BarChart"/>
  </div>

</div>
```

The `ldh:Block` XSLT mode matches `@typeof="ldh:View"` and renders the SPARQL widget; matches `@typeof="ldh:ResultSetChart"` and renders the chart. The semantic type drives rendering directly. Note that `ldh:Block` names only the **rendering mode** — there is no `ldh:Block` RDF class and blocks are never typed as such: the v5 block resources (`ldh:XHTML`, `ldh:Object`) are exactly what v6 retires in favor of plain nested XHTML+RDFa elements.

### Reference blocks — embedding an existing resource

The v5 `ldh:Object` had one remaining use case the typed-block idiom doesn't cover: embedding a resource that is **not defined in this document** — another LDH document's resource, a DBpedia entity, anything with a dereferenceable URI. In v6 this needs no node at all. A **reference block** is an *empty* block element whose `@about` is the referenced resource's own absolute URI:

```xml
<ul>
  <li>Author of the analytical engine notes:
    <div about="http://dbpedia.org/resource/Ada_Lovelace"></div>
  </li>
</ul>
```

Naming the resource IS the reference; placement is carried by the XHTML structure (v5 needed a wrapper node because a reference had to occupy an `rdf:_N` sequence position — with structural placement that reason is gone). The fragment rule disambiguates for free:

- **fragment `@about`** (`#id`) — the block is a *document part*: a defined block or annotated content;
- **absolute non-document `@about` on an empty element** — a *reference block*: dereference the URI (content negotiation; DBpedia, for example, 303-redirects to RDF/XML and allows CORS) and render the resource's description in place.

The RDFa extraction of an empty `div[@about]` is **zero triples** — like an `<img src>`, the reference is structural, so no scaffolding statements (`a ldh:Object`, `rdf:value`) enter the content graph. An element with content and an external `@about` is *not* a reference block — it is ordinary annotated content making claims about that resource.

One trade-off is deliberate: the v5 `ldh:Object` node could carry per-embedding metadata such as `ac:mode` (render this embed as list/map/read view). A bare reference has no subject to hang a mode on — hanging it on the referenced resource would assert rendering preferences as facts about, say, Ada Lovelace. Embeds that need a per-embedding rendering mode remain typed blocks (e.g. `ldh:View` with `ac:mode`); plain references render in the default mode for the resource.

**No `@class` is stored.** The author declares `@typeof` — XSLT derives all CSS classes from it at render time. Framework classes are never persisted.

RDFa subject inheritance means inner elements without `@about` inherit the nearest ancestor's subject. Extracted triples form a proper RDF graph:

```turtle
<doc#view-1>   a ldh:View ; spin:query ldh:SelectChildren ; ac:mode ac:ListMode .
<doc#sales-query>  a sp:Select ; sp:text "SELECT ?month ?revenue WHERE { ... }" .
<doc#chart-1>  a ldh:ResultSetChart ; spin:query <doc#sales-query> ;
               ldh:categoryVarName "month" ; ldh:seriesVarName "revenue" ;
               ldh:chartType ac:BarChart .
<doc#intro>    a schema:SectionOrPage ; schema:name "Introduction" ; schema:author <doc#alice> .
<doc#alice>    a foaf:Person ; foaf:name "Alice Smith" .
```

---

## Data Flow

**Save (author edits in RDFa-Editor, saves to LDH):**
```
RDFa-Editor browser
  └─ SaxonJS runs RDFa2RDFXML-v3.xsl on document DOM
  ├─ PUT <doc-uri>  Content-Type: application/xhtml+xml   → stores XHTML+RDFa
  └─ PATCH <doc-uri>  Content-Type: application/sparql-update
       DELETE { ?s ?p ?o } WHERE { ?s ?p ?o FILTER(?s IN (<about1>, <about2>, ...)) }
       INSERT DATA { <about1> a schema:Report ; ... . <alice/> foaf:name "Alice" . ... }
```

**Load (browser requests document):**
```
GET <doc-uri>  Accept: application/xhtml+xml
  └─ LDH returns stored XHTML+RDFa
  └─ ldh:FrameworkClass XSLT mode injects @class from @typeof
  └─ Browser renders styled page
```

**SPARQL query:**
```
SELECT ?name WHERE { <alice/> foaf:name ?name }
  └─ Answered from Fuseki (the synced triple index, not the source of truth)
```

---

## What Becomes Obsolete

| Current (LDH v5) | LDH v6 |
|---|---|
| `ldh:XHTML` block type + `rdf:value rdf:XMLLiteral` | `ldh:content rdf:XMLLiteral` on the document resource (a `<div>` with XHTML+RDFa) |
| `ldh:Object` wrapper + `rdf:value` indirection to typed resource | `@about` + `@typeof` directly on the XHTML element — no wrapper |
| `[ a ldh:Object ; rdf:value <v> ]` (where `<v>` is defined in this document) | `<div about="#v" typeof="ldh:View">` — a defined block, definition triples as `@property` children |
| `[ a ldh:Object ; rdf:value <r> ]` (embed an existing external resource `<r>`) | `<div about="<r>"></div>` — an empty **reference block**; naming the resource is the reference, dereference-and-render |
| `rdf:_1`, `rdf:_2`, ... flat sequence | DOM order + arbitrary nesting |
| SPARQL CONSTRUCT templates (wiki approach) | XHTML+RDFa document IS the structure |
| SPARQL UPDATE to reorder blocks | DOM manipulation + re-sync |

---

## Specialized Block Rendering from XHTML+RDFa

In v5, specialized block rendering (views, charts) works by navigating the input RDF/XML document via XPath — e.g. `key('resources', $uri)/spin:query/@rdf:resource` to look up a property on a resource. In v6, the XSLT navigates the XHTML+RDFa DOM instead, reading properties from `@property` child elements.

The `ldh:Block` mode dispatches to type-specific templates by matching on `@typeof`. Each template reads its required properties from `@property` children using XPath:

```xml
<!-- View: executes a SPARQL SELECT and renders results -->
<xsl:template match="*[@typeof[tokenize(., '\s+') = 'ldh:View']]" mode="ldh:Block">
    <xsl:variable name="query-uri"
        select="*[@property = 'spin:query']/@resource"/>
    <xsl:variable name="mode-uri"
        select="*[@property = 'ac:mode']/@resource"/>
    <!-- fetch query text, execute via SPARQL endpoint, render results -->
    <!-- logic migrated from client/block/view.xsl -->
</xsl:template>

<!-- ResultSetChart: executes SPARQL SELECT and renders a chart widget -->
<xsl:template match="*[@typeof[tokenize(., '\s+') = 'ldh:ResultSetChart']]" mode="ldh:Block">
    <xsl:variable name="query-uri"
        select="*[@property = 'spin:query']/@resource"/>
    <xsl:variable name="category-var"
        select="*[@property = 'ldh:categoryVarName']/text()"/>
    <xsl:variable name="series-var"
        select="*[@property = 'ldh:seriesVarName']/text()"/>
    <xsl:variable name="chart-type"
        select="*[@property = 'ldh:chartType']/@resource"/>
    <!-- logic migrated from client/block/chart.xsl -->
</xsl:template>
```

A reference block has no `@typeof` to match on — it is matched structurally (an effectively-empty element whose `@about` names a different document than the page) and rendered by dereferencing:

```xml
<!-- Reference block: dereference @about, render the resource's description -->
<xsl:template match="*[@about][empty(node())]
        [substring-before(@about || '#', '#') ne $ldt:base]" mode="ldh:Block">
    <!-- conneg GET on @about (Accept: application/rdf+xml), then render the
         description - the resource-rendering logic from client/block/object.xsl,
         minus the wrapper/rdf:value plumbing -->
</xsl:template>
```

The SPARQL query execution and result rendering logic is **migrated from the existing `client/block/view.xsl` and `client/block/chart.xsl`** — the same IXSL async fetch pattern is reused. The only change is the input: v5 navigates the RDF/XML document via `key('resources', ...)` XPath lookups; v6 navigates `@property` child elements in the XHTML+RDFa DOM.

The existing `client/block/` subdirectory templates (`view.xsl`, `chart.xsl`, `query.xsl`, `object.xsl`) are refactored into `ldh:Block` mode templates in `xsl/ldh/`, with their property-reading XPath updated accordingly.

---

## CSS Layout: LDH-Native Flex System (No Framework Dependency)

Rather than mapping to Bootstrap or Tailwind, LDH v6 defines its own minimal CSS layout system based on CSS flexbox. This eliminates the Bootstrap 2.3.2 dependency and makes the layout system owned by LDH.

**`ldh.css`** — a new LDH-native stylesheet:

```css
/* Document structure */
.ldh-doc          { display: flex; flex-direction: column; gap: 1rem; }
.ldh-section      { display: flex; flex-direction: column; gap: 0.75rem; }

/* Content blocks */
.ldh-block        { display: flex; flex-direction: column; padding: 1rem; }
.ldh-block--row   { flex-direction: row; gap: 1rem; }

/* Common type-derived classes — grown organically as types are used */
.ldh-person       { border: 1px solid #ddd; border-radius: 4px; padding: 1rem; }
.ldh-report       { max-width: 60ch; }
```

CSS classes are **never authored** by users. XSLT derives them from `@typeof` at render time via the `ldh:FrameworkClass` mode — the same pattern as the existing `ldh:logo` mode in `resource.xsl`:

```xml
<!-- LDH native flex profile (default) -->
<xsl:template match="*[@typeof[tokenize(., '\s+') = 'foaf:Person']]"
              mode="ldh:FrameworkClass">
    <xsl:attribute name="class" select="'ldh-block ldh-person'"/>
</xsl:template>

<xsl:template match="*[@typeof[tokenize(., '\s+') = 'schema:Report']]"
              mode="ldh:FrameworkClass">
    <xsl:attribute name="class" select="'ldh-block ldh-report'"/>
</xsl:template>

<!-- Default: structural block with no type-specific styling -->
<xsl:template match="*[@about or @typeof]" mode="ldh:FrameworkClass" priority="-1">
    <xsl:attribute name="class" select="'ldh-block'"/>
</xsl:template>
```

A third-party theme (Bootstrap 5, Tailwind, etc.) overrides these templates in its own XSLT layer — same mode, different `@class` values. Switching themes = importing a different XSLT layer. No external data files, no runtime lookups, no Bootstrap dependency in the core.

---

## XSLT Component Modes

The `ldh:` XSLT modes are **semantic UI components**, not CSS concepts. Each mode describes what a piece of UI *is*:

| Old `bs2:` mode | New `ldh:` mode | Semantic meaning |
|---|---|---|
| `bs2:Row` | `ldh:Block` | Content block wrapper |
| `bs2:Header` | `ldh:Header` | Block header section |
| `bs2:PropertyList` | `ldh:PropertyList` | Property list display |
| `bs2:Left` / `bs2:Right` | `ldh:Navigation` | Sidebar sections |
| `bs2:ContentBody` | `ldh:ContentBody` | Main content area |
| `bs2:Form` | `ldh:Form` | Edit form |
| `bs2:TypeList` | `ldh:TypeList` | Type badge/label list |

These live in a new `xsl/ldh/` directory. The Bootstrap 2 XSLT directory (`xsl/bootstrap/2.3.2/`) and its CSS are removed.

---

## Implementation Phases

### Phase A — Full RDFa output from existing XSLT (non-breaking)

**Files:** `xsl/bootstrap/2.3.2/resource.xsl`, `imports/default.xsl`, `layout.xsl`

1. **Uncomment `@typeof`** on block wrapper `<div>` in `resource.xsl` — three locations (~lines 486-488, 547-549, 634-636). Already computed in `$typeof`; blocked were intentionally commented pending this work.

2. **Add `@property`/`@resource`/`@datatype`/`@lang`** to the default property `<span>` template in `default.xsl` line ~469. The `xhtml:DefinitionDescription` `<dd>` path already emits these; extend to the `<span>` fallback.

3. **Add `@prefix`** to the `#content-body` div in `layout.xsl` `bs2:ContentBody` template. Needed for CURIE resolution in `RDFa2RDFXML-v3.xsl`.

Result: existing pages output complete, valid RDFa that round-trips through the extractor.

### Phase B — Accept XHTML+RDFa as document body (server-side)

**Files:** new `XHTMLRDFaReader.java`, `XHTMLRDFaReaderFactory.java`, `Application.java`

Model `XHTMLRDFaReader` after `HtmlJsonLDReader.java`. Uses Saxon HE (already a dependency) to run `RDFa2RDFXML-v3.xsl` on the incoming `application/xhtml+xml` body, producing a Jena `Model`. Register with Jena's `RDFParserRegistry` for `application/xhtml+xml`.

When `PUT application/xhtml+xml` to a `dh:Item`/`dh:Container` URI:
- Store the XHTML+RDFa as the document body (`rdf:value rdf:XMLLiteral` — same pattern as existing `ldh:XHTML` blocks)
- Populate the named graph with extracted triples

The existing `DocumentHierarchyGraphStoreImpl.put(Model)` receives the extracted model via JAX-RS content negotiation — no new Java method needed, only the reader registration.

### Phase C — `ldh:FrameworkClass` XSLT mode

**Files:** new `xsl/ldh/css-mapping.xsl`, updated `client/block.xsl`

Add `ldh:FrameworkClass` mode as described above. Apply it when rendering XHTML+RDFa document bodies. In `client/block.xsl`, apply the mode client-side via IXSL after document insertion into the DOM.

### Phase D — RDFa-Editor integration

**Files:** `RDFa-Editor/src/index.xsl`, `RDFa-Editor/src/RDFa2RDFXML-v3.xsl`

1. Add LDH namespace prefixes (`ldh:`, `dh:`, `dct:`) to `$default-prefixes` in `RDFa2RDFXML-v3.xsl`.
2. Add "Save to LDH" action: serialize document body → PUT XHTML+RDFa → run extraction → PATCH SPARQL UPDATE.
3. Add "Load from LDH" action: GET `application/xhtml+xml` from document URI → populate editor contenteditable area.
4. Accept `ldhEndpoint` and `documentUri` as XSLT parameters (via URL query params).

### Phase E — v6 rewrite (breaking)

- Create `xsl/ldh/` with framework-agnostic `ldh:*` templates replacing all `bs2:*` templates
- Replace Bootstrap 2 class strings with LDH-native flex classes from `ldh.css`
- Remove `rdf:_1`/`rdf:_2` sequence handling from `document.xsl` and `client/block.xsl`
- Remove `ldh:XHTML`/`ldh:Object` block type rendering; documents are pure XHTML+RDFa
- Remove Bootstrap 2 CSS and JS from the build
- Provide migration XSLT to convert v5 documents to XHTML+RDFa format

---

## Critical Files

| File | Change |
|---|---|
| `xsl/bootstrap/2.3.2/resource.xsl` | Phase A: uncomment `@typeof` (3 locations) |
| `xsl/bootstrap/2.3.2/imports/default.xsl` | Phase A: add `@property`/`@resource`/`@datatype`/`@lang` to `<span>` template |
| `xsl/bootstrap/2.3.2/layout.xsl` | Phase A: add `@prefix` to `#content-body` |
| `io/XHTMLRDFaReader.java` *(new)* | Phase B: Saxon HE + `RDFa2RDFXML-v3.xsl` reader |
| `io/XHTMLRDFaReaderFactory.java` *(new)* | Phase B: registers `application/xhtml+xml` |
| `Application.java` | Phase B: register `XHTMLRDFaReaderFactory` |
| `xsl/ldh/css-mapping.xsl` *(new)* | Phase C: `ldh:FrameworkClass` mode |
| `xsl/bootstrap/2.3.2/client/block.xsl` | Phase C: apply `ldh:FrameworkClass` client-side |
| `RDFa-Editor/src/index.xsl` | Phase D: LDH save/load actions |
| `RDFa-Editor/src/RDFa2RDFXML-v3.xsl` | Phase D: LDH namespace prefixes |
| `src/main/webapp/static/com/atomgraph/linkeddatahub/css/ldh.css` *(new)* | Phase E: LDH-native flex layout |
| `xsl/ldh/` *(new directory)* | Phase E: `ldh:Block`, `ldh:Header`, etc. replacing all `bs2:*` modes |

---

## Verification

1. **Phase A**: Load an existing LDH page, inspect DOM — `div[@about]` has `@typeof`, property elements have `@property`. Run `RDFa2RDFXML-v3.xsl` on page source and verify round-trip fidelity.
2. **Phase B**: `curl -X PUT -H "Content-Type: application/xhtml+xml" <doc-uri>` with a test document. Query Fuseki to verify extracted triples appear in the named graph.
3. **Phase C**: Verify that changing the imported XSLT profile changes rendered `@class` values without any change to stored XHTML+RDFa.
4. **Phase D**: Open a document in RDFa-Editor, add a nested block with `@about`/`@typeof`, save. Verify XHTML+RDFa updated on server and extracted triples present in Fuseki.
5. **Phase E**: Load a v6 page — no Bootstrap CSS loaded, layout driven entirely by `ldh.css` + flex, `@class` values derived from `@typeof`.