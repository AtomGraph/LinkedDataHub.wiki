Here are the features we're planning for LinkedDataHub, in a decreasing priority order. Feedback is welcome.
- [x]  OpenID Connect-based login (with GitHub/Twitter/Google etc.)
    - [ ]  API-level support with [refresh tokens](https://auth0.com/docs/tokens/refresh-tokens)

- [ ]  Decentralized use cases
    - [x]  Saving a local copy of a remote document 
    - [ ]  Editing documents in a remote LDH app

- [x]  Inline RDF editing

- [x]  Multi-language UI

- [ ]  Full-text search
    
    Instead of the SPARQL `regex()` based implementation, search and autocomplete widgets should be able to use triplestore's full-text search API, if such [is provided](Full-text-search-support-in-triplestores)

- [x]  Support for [SHACL](https://www.w3.org/TR/shacl/) constraints in addition to [SPIN](https://spinrdf.org/spin.html#spin-constraints)

    This will require adding a new validating request filter
  
- [ ]  Better SEO
    
    JSON-LD with [schema.org](http://schema.org) metadata embedded in HTML (requires some kind of mapping if data is not using schema.org)

- [x]  Ontology import that generates constructors for classes

    Currently exists in experimental form

- [x]  New UI for constructors: template with fields (as in Podio, PowerApps etc) instead of SPARQL query string

    It could possibly be reused for CSV mapping queries

- [x]  Date/time picker widget

- [ ] Get rid of the server-side Linked Data proxy
    - [ ]  Load RDF data from remote sources client-side (this will make sources that do not send CORS headers inaccessible)
    - [ ]  Re-serialize RDF to RDF/XML (accepted by the XSLT stylesheets) client-side

- [ ]  New HTML+RDFa editor that allows:
    - [ ]  Semantic annotations (e.g. selecting text, choosing property from typeahead and entering a value to create a triple)
    - [ ]  Embedding objects, similar to notebooks
        - [ ]  Resources
        - [ ]  Files
        - [ ]  Charts
        - [ ]  SPARQL queries/results
        - [ ]  HTML content
- [x]  Improved map layout
    - [x] Support for WKT literals (including polygons)
- [ ]  Improved graph layout
    - [x]  Selecting/moving nodes
    - [ ]  Editing RDF in graph mode
- [ ]  Support for [packages](https://github.com/AtomGraph/LinkedDataHub-Apps/pull/29) that combine RDF ontology and XSLT stylesheet
- [ ]  Vocabulary editor modes
    - [ ]  OWL ontology editor
    - [ ]  SKOS taxonomy editor
- [ ]  Graceful degradation
    -[ ] Make sure the UI is still functional with JavaScript disabled
- [ ]  Document versioning (possibly support for the [Memento protocol](https://mementoweb.org/guide/rfc/))
    - [ ]  See a list of revisions
    - [ ]  See changes between revisions
- [ ]  Comments on documents? Social media style
- [ ]  New design theme (for example using [Material design](https://material.io/))
- [ ]  Mobile client app
- [ ]  Refactor the stylesheets using [XSLT 3.0 packages](https://www.w3.org/TR/xslt-30/#packages)