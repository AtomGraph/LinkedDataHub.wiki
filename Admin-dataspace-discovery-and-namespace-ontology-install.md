Proposal: the end-user app advertises its admin app, and the `ldh` CLI installs a namespace ontology
from a file in one command.

## Problem

### 1. Installing a namespace ontology takes three generic requests

Every installable app keeps its model in a local `ns.ttl` and installs it into the admin document
`ontologies/namespace/`. No command does this, so each app scripts the same three requests:

```bash
{ echo "BASE <${ontology_doc}>"; cat patch-ontology.ru; } | ldh patch "$ontology_doc"           # reset
{ echo "@base <${LDH_BASE}ns> ."; cat ns.ttl; } | ldh post -t text/turtle "$ontology_doc"       # append
ldh admin clear ontology --ontology "${LDH_BASE}ns#" "$admin_base"                             # evict
```

Each line covers a trap:

- `post` appends, so without a reset a reinstall keeps every removed or renamed term.
- The reset cannot simply empty the document. The seeded header
  (`platform/namespace-ontology.trig.template`) carries `owl:imports <https://w3id.org/atomgraph/linkeddatahub/default#>`,
  which brings in the platform's `Root`/`Container`/`Item` classes, and an app's `ns.ttl` does not
  repeat it. `patch-ontology.ru` therefore keeps the document's own triples and its primary topic's.
- `ns.ttl` uses `@prefix : <#>`. Posted to `https://admin.<host>/ontologies/namespace/`, its terms
  would resolve under the admin document, so the base has to be forced to the end-user `${LDH_BASE}ns`.

The script is copied in `LinkedDataHub-Apps/lib/ldh-app.sh` (`ldh_app_import_ns`), `LTLOD/app/import-ns.sh`,
`Rebrickable/app/import-ns.sh`, `Homepage/install.sh`, `LinkedDataHub-Apps/demo/unesco-thesaurus/install.sh`
and the `ldh` Claude Code plugin's skills. The existing ontology commands do not cover it:
`admin import ontology` takes an external `--source` URI, `admin create ontology` makes an empty
document, and `admin add class|constructor|…` add one term each.

### 2. Clients find the admin app by rewriting a URI

The admin commands need the admin base (`${admin}clear`, the `?uri=` proxy, the constructor query
document), and every client derives it from the end-user base by string replacement:

- scripts and the plugin skills: `admin_base=$(echo "$LDH_BASE" | sed 's|://|://admin.|')`
- `rdf/`: `URIs.adminBase()`, used by `ldh admin make-public`
- the platform itself: `EndUserDataspaceImpl.getAdminDataspace()` prepends `admin.` to the host

The CLI is also inconsistent: `make-public` takes the end-user base and rewrites it, while every other
`ldh admin` command takes the admin base, so a script exporting `LDH_BASE` for the dataspace has to
pass `"$admin_base"` to all of them.

The end-user app's responses already advertise `lds:dataspace`, `lds:ontology`, `sd:endpoint` and
`ac:stylesheet` (`ResponseHeadersFilter`), but nothing points at the admin app. The `admin.` convention
is hardcoded wherever the admin app is needed.

## Proposal

### A. The end-user app links its admin app (platform)

`ResponseHeadersFilter` adds, on end-user responses whose dataspace has an admin dataspace:

```
Link: <https://admin.<host>/>; rel="https://w3id.org/atomgraph/linkeddatahub/dataspaces#admin"
```

The target is the admin app's base URI, which is what clients need: the admin dataspace's
`lds:origin` from `getAdminDataspace()`, plus `/`. The `admin.` derivation then stays in one place,
the server, which already does it. Admin responses carry no such link.

`lds:admin` is a **link relation, not configuration**. The `admin.` subdomain stays the single source
of truth for the pairing, and `system.trig` and `dataspaces.trig` do not change. The term is defined in
`lds.ttl` and added to `LDS.java` in the platform and in `rdf/`:

```turtle
:admin a owl:ObjectProperty, owl:FunctionalProperty ;
    rdfs:domain :EndUserDataspace ;
    rdfs:label "Admin" ;
    rdfs:comment "Base URI of the dataspace's administration application" ;
    rdfs:isDefinedBy : .
```

#### Prior art

The vocabulary used to state the pairing. `lapp:adminApplication` and its inverse
`lapp:endUserApplication` ("Links end-user application to its administration application") were
defined in the first open-source commit and stated per application in `system.trig`. Their values were
the application resources (URNs).
`106d69565` (Feb 2026) removed them from the config and derived the partner from the `admin.` origin
instead (`EndUserDataspaceImpl.getAdminDataspace()`, `AdminDataspaceImpl.getEndUserDataspace()`),
leaving both properties commented out in `LAPP.java`. The `lapp:` → `lds:` rename (#394) then dropped
them. Once each dataspace has its own subdomain and nginx routes `admin.*` by wildcard, a stated
pairing is redundant config that can disagree with the routing.

`lds:admin` does not bring that config back. Reviving the old term as `lds:adminDataspace` would also
fit badly: its value was the dataspace URN, the kind of target `lds:dataspace` links to, which a
client cannot dereference. The relation the CLI needs names the admin base URL.

### B. `ldh admin` commands take the end-user base (CLI)

Every `ldh admin` command resolves its target the same way:

1. Fetch the given base (default `LDH_BASE`) and read its `Link` headers.
2. If they carry `lds:admin`, that is the admin base.
3. Otherwise the given base is used as is, so existing calls that pass the admin base keep working.

`URIs.adminBase()` and its test are removed, and `make-public` uses the same resolution. Scripts drop
the `sed` line and the trailing `"$admin_base"` argument.

### C. `ldh admin import ontology --file` (CLI)

`--file` is an alternative to `--source`, for a local ontology:

```bash
ldh admin import ontology --file admin/model/ns.ttl
```

- **Ontology IRI:** from the end-user response's `lds:ontology` link (`${LDH_BASE}ns#`). The file is
  parsed with that IRI, without its fragment, as the base, so `:` resolves to the ontology.
- **Document:** `--graph`, defaulting to `ontologies/namespace/` resolved against the admin base, the
  slug the seeded template uses.
- **Write:** read the current document, keep the document's own triples and its ontology header (what
  `patch-ontology.ru` keeps today), add the file's triples, and `PUT` the result. A reinstall then
  converges, and removed terms disappear.
- **Cache:** clear and reload the ontology, as `admin clear ontology --ontology` does.
- **Constructors:** none are derived. `ns.ttl` declares its own.

The three-step script above becomes this one line.

### C2. Import commands print the import's URI (CLI)

`ldh import csv|rdf` print the target document's URL, so a script cannot tell which import to wait
for. `ldh-app.sh` (`ldh_app_track_import`) lists the document's imports before and after each command
and diffs them. The plugin skills instead wait until no import in the document lacks
`prov:endedAtTime`. The import commands should print the URI of the `ldh:CSVImport`/`ldh:RDFImport`
they create. That breaks callers that use the printed URL as the document, so the change should go
in with a release note, or the import URI should go on a second line. An
`ldh import wait <import>` command could then replace both workarounds.

### D. Downstream sweep

- `ldh` plugin skills (`dataset`, `app`, `package`; added in #414)
- `cli/README.md`
- the CLI reference and ontology pages in LinkedDataHub-Apps `docs/`
- `LinkedDataHub-Apps/lib/ldh-app.sh` (and `patch-ontology.ru` in each demo)
- `LTLOD/app/import-ns.sh`, `Rebrickable/app/import-ns.sh`
- `Homepage/install.sh`, `demo/unesco-thesaurus/install.sh`
- `tests/http/run.sh` keeps `ADMIN_BASE_URL` for its own requests

## Tests

- **HTTP:** an end-user response carries `lds:admin` pointing at the admin base. An admin response does not.
- **HTTP/CLI:**
  - `import ontology --file` twice converges.
  - A term removed from the file is gone after the second run.
  - `owl:imports <…/default#>` survives.
  - A new class's constructor is used by the next form without a manual clear.
- **CLI:**
  - every `ldh admin` command works when given the end-user base
  - and when given the admin base, as today

## Open questions

- Whether to send the link to anonymous agents. The admin origin is predictable from the convention,
  so it reveals nothing new.
- How long `ldh admin` keeps accepting the admin base before it becomes end-user only.
