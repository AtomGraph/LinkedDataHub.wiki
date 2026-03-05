## Overview

Extend the LinkedDataHub SPARQL endpoint to require clients to supply a `template` parameter
alongside the standard SPARQL Protocol `query` parameter. The template URI must resolve to a
`sp:Query` resource hosted on a whitelisted origin (e.g. `localhost`). The endpoint
dereferences the template, extracts its BGP algebra, and checks whether the client query
θ-subsumes the template before allowing execution.

The goal is DDoS prevention via capability-based access control: only queries that are
instances of pre-approved, system-managed query templates are executed.

---

## Concepts

### θ-subsumption (pattern subsumption)

A query pattern P is an **instance** of a template pattern T under substitution σ if:

    σ(T) ⊆ P

That is, there exists a mapping from template variables to nodes (URIs, literals, or
pattern-side variables) such that every triple in the substituted template appears in the
client query pattern.

This is **asymmetric**: the template is more general, the client query more specific.
It is **not** graph isomorphism (which is symmetric and used for RDF blank node equivalence).

### Template as a Linked Data resource

Templates are `sp:Query` resources hosted within LinkedDataHub itself (whitelisted origin).
They are first-class LDH resources with:
- Dereferenceable URIs
- RDF metadata (`dcterms:description`, `dcterms:created`, etc.)
- ACL-controlled write access
- Standard HTTP cache headers for invalidation

---

## Architecture

### New components

1. **`TemplateSubsumptionFilter`** – JAX-RS `ContainerRequestFilter` that intercepts SPARQL
   Protocol requests before they reach the existing endpoint handler.

2. **`TemplateResolver`** – Resolves a template URI to a `sp:Query` RDF resource, with an
   in-process cache keyed by URI + ETag/Last-Modified.

3. **`PatternSubsumptionChecker`** – Pure Jena algebra logic implementing θ-subsumption over
   `BasicPattern` (BGP) pairs.

4. **`OriginWhitelist`** – Configurable set of allowed URI prefixes/hosts for template URIs.

### Modified components

- **SPARQL endpoint JAX-RS resource** – Accept and forward the additional `template` query
  parameter.
- **LDH application configuration** – Add whitelist config and toggle for the filter.

---

## Implementation Steps

### Step 1 – `OriginWhitelist`

Create a simple configuration bean:

```java
public class OriginWhitelist {
    private final Set<String> allowedOrigins; // e.g. {"http://localhost", "https://localhost"}

    public boolean isAllowed(URI templateUri) {
        String origin = templateUri.getScheme() + "://" + templateUri.getHost()
            + (templateUri.getPort() != -1 ? ":" + templateUri.getPort() : "");
        return allowedOrigins.contains(origin);
    }
}
```

Bind via Guice/HK2 from `web.xml` or application config. Default: `http://localhost`.

---

### Step 2 – `TemplateResolver`

Dereference the template URI via an internal LDH request (not an external HTTP call, since
templates are localhost resources). Return the `sp:text` query string or pre-parsed algebra.

```java
public interface TemplateResolver {
    /**
     * Resolve a sp:Query URI to its SPARQL query string (the sp:text literal).
     * Throws TemplateResolutionException if the URI cannot be dereferenced or
     * does not contain a sp:text.
     */
    String resolve(URI templateUri) throws TemplateResolutionException;
}
```

**Cache behaviour:**
- Cache key: template URI string
- Cache invalidation: respect `Cache-Control: no-cache` / `ETag` / `Last-Modified` from the
  internal response
- Use Guava `LoadingCache` with a configurable TTL (default: 60 seconds) as a fallback

**Internal dispatch:**
- Use Jersey's internal request dispatcher (same pattern already used elsewhere in LDH) to
  dereference localhost URIs without a real HTTP round-trip.

---

### Step 3 – `PatternSubsumptionChecker`

Implement θ-subsumption over Jena `BasicPattern`.

```java
public class PatternSubsumptionChecker {

    /**
     * Returns true if clientPattern is an instance of templatePattern under some
     * substitution of template variables to arbitrary nodes.
     */
    public boolean isInstance(BasicPattern templatePattern, BasicPattern clientPattern);
}
```

**Algorithm:**
1. If triple counts differ → false immediately
2. Recursively attempt to match each template triple to a distinct client triple
3. For each position (subject, predicate, object):
   - If template node is a `Var`: bind it to the client node, or check consistency if
     already bound
   - If template node is a concrete term (URI/literal): client node must be equal
4. Backtrack on failure, try next permutation

**Variable consistency rule:** if the same template variable appears in multiple positions,
all positions must map to the same client-side node (URI, literal, or variable — treated
opaquely).

**Notes:**
- Client-side variables are treated as opaque terms (they are valid substitution targets,
  not free slots)
- Blank nodes in templates: treat as variables (per RDF graph isomorphism convention)
- Blank nodes in client queries: treat as opaque terms

**Extension to full SPARQL algebra (later phase):**
The initial implementation targets BGP-only matching. A subsequent phase should walk the
full `Op` algebra tree (handling `OpJoin`, `OpLeftJoin`, `OpFilter`, etc.) and require that
for each `OpBGP` node in the template, a corresponding subsumed `OpBGP` exists in the client
query. The structural shape of the algebra (JOIN tree, OPTIONAL placement) can be matched
strictly or leniently depending on policy.

---

### Step 4 – `TemplateSubsumptionFilter`

JAX-RS `ContainerRequestFilter` with `@PreMatching` so it fires before resource method
dispatch.

```java
@Provider
@PreMatching
public class TemplateSubsumptionFilter implements ContainerRequestFilter {

    @Override
    public void filter(ContainerRequestContext ctx) {
        String templateUriStr = ctx.getUriInfo().getQueryParameters().getFirst("template");

        // Pass through if no template parameter (backwards compat, or make mandatory via config)
        if (templateUriStr == null) {
            if (templateRequired) ctx.abortWith(Response.status(400).entity("template parameter required").build());
            return;
        }

        URI templateUri = URI.create(templateUriStr);

        if (!originWhitelist.isAllowed(templateUri)) {
            ctx.abortWith(Response.status(403).entity("Template origin not whitelisted").build());
            return;
        }

        String templateQueryStr = templateResolver.resolve(templateUri); // may throw → 502
        String clientQueryStr   = ctx.getUriInfo().getQueryParameters().getFirst("query");

        BasicPattern templateBGP = extractBGP(templateQueryStr);
        BasicPattern clientBGP   = extractBGP(clientQueryStr);

        if (!subsumptionChecker.isInstance(templateBGP, clientBGP)) {
            ctx.abortWith(Response.status(403).entity("Query does not subsume template").build());
        }
    }
}
```

**Error responses:**

| Condition | HTTP status |
|---|---|
| `template` param missing (if mandatory) | 400 |
| Template URI origin not whitelisted | 403 |
| Template URI cannot be dereferenced | 502 |
| Template has no `sp:text` | 502 |
| Client query does not subsume template | 403 |
| Client query parse error | 400 |

---

### Step 5 – SPARQL Protocol parameter

The `template` parameter is passed as a standard query string parameter alongside `query`:

```
POST /sparql HTTP/1.1
Content-Type: application/x-www-form-urlencoded

query=SELECT+...&template=http%3A%2F%2Flocalhost%2Ftemplates%2Fread-person-by-id
```

No changes to the SPARQL Protocol wire format beyond this additional parameter. The filter
strips or ignores the `template` param before forwarding to the underlying SPARQL handler so
existing endpoint logic is unaffected.

---

### Step 6 – Template resources in LDH

Templates are created and managed as normal LDH resources:

```turtle
@prefix sp: <http://spinrdf.org/sp#> .
@prefix dcterms: <http://purl.org/dc/terms/> .

<http://localhost/templates/read-person-by-id>
    a sp:Query ;
    dcterms:description "Read person resources by ID" ;
    sp:text """
        SELECT ?name ?email WHERE {
            ?person a <http://schema.org/Person> ;
                    <http://schema.org/name> ?name ;
                    <http://schema.org/email> ?email .
        }
    """ .
```

ACL: write access to templates restricted to administrators. Read access public (so the
filter can dereference them).

---

## Configuration

```xml
<!-- web.xml or LDH application config -->
<init-param>
    <param-name>templateSubsumption.enabled</param-name>
    <param-value>true</param-value>
</init-param>
<init-param>
    <param-name>templateSubsumption.required</param-name>
    <param-value>true</param-value> <!-- false = optional, for migration period -->
</init-param>
<init-param>
    <param-name>templateSubsumption.allowedOrigins</param-name>
    <param-value>http://localhost,https://localhost</param-value>
</init-param>
<init-param>
    <param-name>templateSubsumption.cacheTtlSeconds</param-name>
    <param-value>60</param-value>
</init-param>
```

---

## Test Cases

### Unit tests – `PatternSubsumptionChecker`

| Template | Client query | Expected |
|---|---|---|
| `{ ?s rdf:type ?type }` | `{ <http://localhost/> rdf:type ?x }` | `true` |
| `{ ?s rdf:type ?type }` | `{ <http://localhost/> another:prop ?x }` | `false` |
| `{ ?s rdf:type ?type }` | `{ ?s rdf:type ?type }` | `true` (identity) |
| `{ ?s ?p ?o }` | `{ <http://localhost/> rdf:type <http://schema.org/Person> }` | `true` |
| `{ ?s rdf:type ?s }` | `{ <http://x/> rdf:type <http://x/> }` | `true` (consistent binding) |
| `{ ?s rdf:type ?s }` | `{ <http://x/> rdf:type <http://y/> }` | `false` (inconsistent) |
| `{ ?s ?p ?o . ?s ?p2 ?o2 }` | `{ <http://x/> rdf:type <http://y/> }` | `false` (size mismatch) |

### Integration tests – `TemplateSubsumptionFilter`

- Request with no `template` param: 400 (if required) or passes through (if optional)
- Request with non-whitelisted template URI: 403
- Request with valid template URI, matching query: 200
- Request with valid template URI, non-matching query: 403
- Request with valid template URI, template resource deleted mid-test: 502

---

## Limitations and Future Work

- **BGP-only in v1**: full algebra matching (`OPTIONAL`, `FILTER`, `UNION`, subqueries) deferred
- **No query cost analysis**: subsumption does not bound execution cost; consider pairing with
  a static complexity scorer (variable connectivity, join depth) as a complementary measure
- **Template versioning**: if a template is updated, cached subsumption results may be stale
  until TTL expires; consider event-driven cache invalidation via LDH resource lifecycle hooks
- **SPARQL Update**: extend to cover `INSERT`/`DELETE` template patterns if write access
  control via subsumption is desired
