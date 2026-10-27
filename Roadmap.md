Here are the features we're planning for LinkedDataHub, in a decreasing priority order. Feedback is welcome.
- [x]  OpenID Connect-based login (with GitHub/Twitter/Google etc.)

    Google and ORCID (6.1.0) are the supported providers

    - [x]  API-level support with [refresh tokens](https://auth0.com/docs/tokens/refresh-tokens)

        An expired ID token is refreshed server-side against the provider's token endpoint (`grant_type=refresh_token`) and the new token is set back on the cookie

- [x]  Decentralized use cases
    - [x]  Saving a local copy of a remote document 
    - [x]  Editing documents in a remote LDH app

        Shipped in 5.10.0. Edit affordances track the active pane's forwarded `acl:mode` links, and the write leg is a graph-scoped SPARQL Update `PATCH` through the proxy under an `If-Match` precondition evaluated at the origin (`http-tests/federation/`)

- [x]  Inline RDF editing

- [x]  Multi-language UI

- [ ]  Full-text search
    
    Instead of the SPARQL `regex()` based implementation, search and autocomplete widgets should be able to use triplestore's full-text search API, if such [is provided](Full-text-search-support-in-triplestores)

- [x]  Support for [SHACL](https://www.w3.org/TR/shacl/) constraints in addition to [SPIN](https://spinrdf.org/spin.html#spin-constraints)

    This will require adding a new validating request filter
  
- [ ]  Better SEO
    
    JSON-LD with [schema.org](http://schema.org) metadata embedded in HTML (requires some kind of mapping if data is not using schema.org)

    The document's RDF is already embedded as a JSON-LD `<script>` in the HTML head (structured data); what remains open is the mapping to schema.org terms for data that does not use them

- [x]  Ontology import that generates constructors for classes

    Currently exists in experimental form

- [x]  New UI for constructors: template with fields (as in Podio, PowerApps etc) instead of SPARQL query string

    It could possibly be reused for CSV mapping queries

- [x]  Date/time picker widget

- [ ] Get rid of the server-side Linked Data proxy

    Rendering of proxied resources has moved client-side: browser (`Accept: text/html`) requests bypass the proxy and get the application shell, and Saxon-JS renders from a second RDF-typed request. The proxy remains as the same-origin fetch channel because most sources do not send CORS headers

    - [ ]  Load RDF data from remote sources client-side (this will make sources that do not send CORS headers inaccessible)
    - [ ]  Re-serialize RDF to RDF/XML (accepted by the XSLT stylesheets) client-side

- [x]  New HTML+RDFa editor that allows:

    Shipped in 5.7.0 (#336), replacing WYMEditor as the `rdf:XMLLiteral` editing surface. Declarative XHTML+RDFa authoring in client-side XSLT 3.0 ([RDFa-Editor](https://github.com/AtomGraph/RDFa-Editor)), with W3C-conformant RDFa 1.1 extraction and Exclusive XML Canonicalization on save

    - [x]  Semantic annotations (e.g. selecting text, choosing property from typeahead and entering a value to create a triple)
    - [x]  Embedding objects, similar to notebooks

        Object blocks are defined purely in RDF and embedded as self-describing RDFa placeholders, edited as atomic islands and hydrated client-side from content-negotiated Linked Data URIs — only the RDFa description is stored

        - [x]  Resources
        - [x]  Files
        - [x]  Charts
        - [x]  SPARQL queries/results
        - [x]  HTML content
- [x]  Improved map layout
    - [x] Support for WKT literals (including polygons)
- [ ]  Improved graph layout
    - [x]  Selecting/moving nodes
    - [ ]  Editing RDF in graph mode
- [x]  Support for [packages](https://github.com/AtomGraph/LinkedDataHub-Apps/pull/29) that combine RDF ontology and XSLT stylesheet

    Shipped in 5.10.0 (#361) as a declarative mechanism: an application imports a package with a single `<app> ldh:import <package-uri>` triple in its dataspace settings, and the package's `ldt:ontology` joins the ontology imports closure while its `ac:stylesheet` is composed into the application stylesheet in memory at compile time. Nothing is copied into the webapp. See [LinkedDataHub Packages](LinkedDataHub-Packages)

    - [ ]  Package integrity: pin package content at import time with a hash, so it cannot change after review

        Partly done in 6.0.0: an imported package's stylesheet is copied once under `PACKAGE_ROOT` and served from the instance's own origin, and its ontology is materialized under `admin/ontologies/`, so what a running instance compiles cannot change under it. A redeploy or a deleted ontology document still re-resolves the published package
    - [ ]  Contain package stylesheet execution: restrict URI schemes and result documents in the XSLT configuration

        Partly done in 6.3.0: package stylesheet URLs are validated, a refused one is left out instead of fetched, and every redirect hop of a package or import fetch passes the SSRF check
    - [x]  Apply package stylesheets client-side

        Shipped in 6.0.0: `sef-compiler` compiles a wrapper importing `client.xsl` and the imported packages, published under `/static/xsl/sef/<key>` and announced to the page with a `Link` header
    - [ ]  Resolve transitive `ldh:import` between packages (modeled but not composed)
    - [ ]  Make the package registry at `https://packages.linkeddatahub.com/` live (a bundled one-entry catalog stands in for it), with curation and eventually signing
- [x]  Command line interface for the HTTP API

    Shipped in 5.10.0 as `ldh` (`cli/`) — a picocli/Jena port of the `bin/` shell scripts, one command per script with the same option names, grouped by verb since 6.0.0 (`create`, `add`, `remove`, `import`, plus the `admin` scope and the `packages` family). Authenticates with the agent's WebID credential as a PKCS12 keystore or a PEM file; a created document's URL is the only thing on stdout, so commands compose in pipelines. Each release attaches an `ldh-<version>.tar.gz` of the launcher and jar. The http-tests suite builds its fixtures with it (260 invocations of 19 commands per CI run), which is also its end-to-end coverage. 6.0.0 added `ldh push` and the Memento options of `ldh get` (`--timemap`, `--version`, `--timegate`). The `bin/` HTTP scripts were removed in 6.2.3 (#457); the certificate and WebID tooling stays in `bin/`

- [ ]  Vocabulary editor modes
    - [ ]  OWL ontology editor
    - [x]  SKOS taxonomy editor

        Shipped in 6.0.0 as the taxonomy editor package (`https://packages.linkeddatahub.com/editor/taxonomy/#this`): a concept tree in the content column, rooted at the scheme and opened down to the concept being read, with SKOS views, an orphan-concepts view and a missing-`inScheme` constraint
- [ ]  Graceful degradation
    - [ ]  Make sure the UI is still functional with JavaScript disabled

        In progress since 6.0.0: the shell carries its landmark roles, the address bar is a `role=search` form that works without client-side rendering, and constructor forms (sign-up) render on a direct page load
- [x]  Document versioning (possibly support for the [Memento protocol](https://mementoweb.org/guide/rfc/))

    GitHub-backed: writes mirror each document into a repository as a sorted N-Triples commit authored with the agent's WebID. RFC 7089 conformance shipped in 5.10.0 — `?version=` mementos, `?timemap` (PROV-O description plus an `application/link-format` serialization), `?timegate` for `Accept-Datetime` negotiation, and the IANA-registered relation types. See [Graph Versioning Implementation Plan](Graph-Versioning-Implementation-Plan)

    - [x]  See a list of revisions

        History modal with agent attribution, opened from the document's action-bar timestamp (5.9.0)

    - [x]  See changes between revisions

        From/To selection renders the diff on the document page itself — added/removed/changed block borders, marked property values, stacked old/new XHTML content (5.10.0)

    - [x]  Restore a document to an earlier version

        Per-row action in the history modal; the restore rolls forward as a new commit, so mementos stay immutable as RFC 7089 requires (5.10.0)
- [ ]  Comments on documents? Social media style
- [x]  New design theme (for example using [Material design](https://material.io/))

    Shipped in 6.0.0: Bootstrap 2.3.2 is gone and the design system is the product look — app shell, content blocks, action bar, breadcrumbs, mode lists, type badges, property lists, pager, modals and forms all render its class vocabulary, with `ldh.css` the one app layer LDH loads over the vendored design kits. The `bs2:` template-mode namespace is retired along with it, which is what makes this a major version: an override of a `bs2:` mode still compiles and never fires, and the Bootstrap classes are backed by no stylesheet
- [ ]  Mobile client app
- [ ]  Refactor the stylesheets using [XSLT 3.0 packages](https://www.w3.org/TR/xslt-30/#packages)
- [ ]  Migrate the browser's SPARQL parser and generator from the deprecated SPARQL.js 2.x to Traqula. See [Traqula migration plan](Traqula-migration)