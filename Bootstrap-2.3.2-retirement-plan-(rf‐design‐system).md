# De-Bootstrap the LDH UI layer: cut the bs2 imports, own the modes, retire the bridge

## Context

The rf-design-system branch has ported LDH's visible chrome to the design system
(`~/WebRoot/LinkedDataHub Design System`), but the templating layer still speaks
Bootstrap 2: the `bs2:` template-mode namespace (63 distinct modes across 32 files,
URI `http://graphity.org/xsl/bootstrap/2.3.2` — Graphity-era), the
`xsl/bootstrap/2.3.2/` directory tree, Bootstrap-era class tokens the CSR handlers
anchor on, and `ldh-bridge.css` styling those tokens transitionally. Goal: a
clean-slate, idiomatic XHTML+CSS (flex/grid) solution with LDH-owned template modes.

**Decisions:**
- Web-Client keeps shipping its `xsl/bootstrap/2.3.2/` layer untouched for its
  other users. LDH cuts the imports — **hard cut, up front**: absorb the reused
  templates verbatim on day one, redesign in place afterwards. Reusable modes may
  be backported to Web-Client later (optional epilogue, out of scope here).
- Interaction wiring: **as little JS code as possible; all interaction in IXSL**
  event templates. Declarative platform features are preferred exactly because
  they need no wiring (Popover API: zero handlers; `<dialog>`: one `ixsl:call` to
  `showModal`/`close`). No new `.js` files; existing bespoke JS shrinks.

## Measured scope (current tree)

- `bs2:` modes: 63 distinct, 32 LDH files declare the prefix. Heaviest:
  `resource.xsl` (68 refs), `document.xsl` (62), `client/block/view.xsl` (45),
  `imports/default.xsl` (37), `client/form.xsl` (37), `layout.xsl` (33),
  `client/admin/signup.xsl` (24).
- Import edges to cut (5): `client.xsl:88-92` (Web-Client's bootstrap
  `imports/default.xsl`, `resource.xsl`, `document.xsl`, `container.xsl`) and
  `bootstrap/2.3.2/layout.xsl:83` (`internal-layout.xsl`, the SSR page scaffold).
- Reuse surface: measured exhaustively (see "Absorption inventory" below) —
  ~16 template clusters plus two SSR-only global declarations. Critically, LDH's
  SSR stylesheet reaches Web-Client's **generic** layer (`functions.xsl`,
  `imports/*.xsl`, `group-sort-triples.xsl`, `converters/RDFXML2SVG.xsl`) only
  *through* `internal-layout.xsl` — cutting the bootstrap import severs the
  generic layer from SSR unless those imports are re-added explicitly.
- Bootstrap class tokens still emitted in LDH XSL: `control-group`/`control-label`/
  `controls` ~79, `btn-group` 20, `typeahead` 18, `modal-header` 17, `caret` 14,
  `dropdown-menu` 11, `navbar-inner` 2 (one is the editor bar), `nav-tabs` 3,
  `breadcrumb` 2, `span[0-9]` 2, `pager` 1, `hero-unit` 1.
- Path coupling outside XSL: `XSLTWriterBase.java:78` (`TRANSLATIONS_PATH`),
  `SignUp.java:115` (`COUNTRY_DATASET_PATH`) hardcode `xsl/bootstrap/2.3.2/`;
  many in-stylesheet `resolve-uri(...translations.rdf)` calls carry the path.
- CSS layers: vendored design files (`colors_and_type.css`, `core.css`, `app.css`),
  `ldh.css` (LDH chrome + legacy tail), `ldh-bridge.css` (~540 lines; this plan
  deletes it), `rdfa-editor.css`.
- Precondition: land/commit the in-flight working-tree changes (`app.css`,
  `ldh.css`, `client/block/view.xsl`, map-canvas rule in `ldh-bridge.css`) first.

## Phases

### Phase 0 — Contract inventory + baseline
Three-way inventory: for every legacy token, (XSL emitters, CSR handler anchors,
`ldh-bridge.css` section). Include the untracked rdfa-editor files' anchors.
Merge in the Web-Client absorption inventory. Re-run the Playwright full-DOM
crawl as visual baseline; http-tests green. A bridge rule may only be deleted
when its row is empty in the other two columns.

### Phase 1 — Hard cut: absorb, sever, rename, flatten (each step gated)

0. **Re-plumb the SSR generic layer**: add explicit `xsl:import`s to LDH
   `layout.xsl` for Web-Client's generic layer (`functions.xsl`,
   `imports/*.xsl`, `group-sort-triples.xsl`, `converters/RDFXML2SVG.xsl` for
   `ac:SVG`), currently reachable only via `internal-layout.xsl`. Declare in LDH
   the two SSR-only globals that live in WC's bootstrap `layout.xsl`:
   `xsl:param name="ldt:base"` (49 uses in LDH `layout.xsl`) and
   `xsl:key name="resources"` (374 uses; CSR already declares it at
   `client.xsl:271`, and `group-sort-triples.xsl:28` carries a copy).
1. **Absorb**: copy every REUSED template from the inventory below verbatim into
   the corresponding LDH file, still as `bs2:` — behavior identical. Precedence
   care: in `client.xsl` the WC bootstrap `resource/document/container.xsl`
   currently sit at *higher* import precedence (lines 90–92) than LDH's
   bootstrap `imports/default.xsl` (line 89), so partial-override modes (the
   `FormControlTypeLabel` family) must land where LDH's specific templates still
   win; verify with the crawl diff, not by inspection alone.
2. **Sever**: delete the five import edges. LDH's `layout.xsl` now owns the SSR
   page scaffold end-to-end. `use-when="…= 'SAXON'"` templates never existed in
   the CSR SEF (compiled with `xslt3-he`), so SSR-only absorptions go to the
   layout-side files. Gate: `make sef` + http-tests + crawl diff.
3. **Rename**: wholesale `bs2:*` → `ldh:*` across LDH XSL (mechanical sed; the
   `ldh` namespace already exists — no invented prefixes); drop all 32
   `xmlns:bs2` declarations. Collision check against existing `ldh:` modes first.
4. **Flatten**: `xsl/bootstrap/2.3.2/` → `xsl/` (`document.xsl`, `resource.xsl`,
   `layout.xsl`, `imports/`, `client/`, `admin/` beside the top-level
   `client.xsl`); fix `xsl:import` hrefs, `resolve-uri` paths, the two Java
   constants, Maven entity-inlining/SEF paths, the `cors-static` http-test.
Zero visual change across the whole phase.

### Phase 2 — Interaction contracts: minimal wiring, IXSL-driven
Component by component; each swap changes emitter + IXSL handler together and
deletes its bridge CSS section:
- **Modals → `<dialog>`**: open/close via `ixsl:call` in the existing IXSL
  templates; kills `.modal.fade.in`, the `body:has()` dim (native `::backdrop`),
  the z-index stack, and the close-wiring per modal.
- **Dropdowns → Popover API** (`popovertarget`, `:popover-open`): fully
  declarative — the `.btn-group.open` toggle handlers are deleted, not ported.
  Light-dismiss replaces the document-click closer. Spike first: confirm
  SaxonJS-rendered attributes trigger popover semantics and IXSL can read state
  via `matches(':popover-open')` where needed.
- **Tabs**: design Tabs anatomy; active state derived from the URL (source of
  truth), IXSL toggles only what CSS cannot derive.
- **Typeahead** → design listbox pattern; **carets** emit glyph content directly
  (retire the `:empty::before` shim); pager/badge/alert/progress/table adopt
  `ldhc-`/core recipes.

### Phase 3 — Forms (long pole)
Replace the `control-group`/`control-label`/`controls` grammar (~79 emissions +
densest IXSL anchors: add/remove statement, typeahead wiring, constructor
transplant) with the design's PropertyEditor anatomy (statement rows + subject
bar) as the single form grammar for SSR and CSR. The absorbed FormControl family
changes its output markup here (stays domain-agnostic). Bridge sections for
forms, fieldset/legend, `.tb` scoping die. Exhaustive grep per token before each
section deletion.

**Vocab-specific field recipes.** The per-vocabulary presentation layer is part
of this phase and keeps its `imports/<prefix>.xsl` placement (generic widgets
stay domain-agnostic; vocab files specialize them):
- Port LDH's live vocab-specific `bs2:` overrides to the new anatomy — the
  complete `bootstrap/2.3.2/imports/` layer minus `default.xsl` (which is the
  generic FormControl core handled by the main Phase 3 body):
  `imports/{ac,acl,cert,dct,ldh,memento,nfo,rdf,rdfs,sh,sioc,sp,services/youtube}.xsl`
  (e.g. `sp:text` → query textarea, `nfo:fileName` datatype handling).
- Resurrect the *intent* of Web-Client's shadowed-and-inert
  `bootstrap/2.3.2/imports/{dh,foaf}.xsl` as design-native recipes:
  `foaf:mbox` → `input type="email"`, `foaf:phone` → `input type="tel"`,
  `dh:slug` → hidden datatype. (These render nowhere today — SSR-shadowed by
  LDH's generic `@rdf:resource`/`@rdf:datatype` templates, absent from the CSR
  SEF — so this is a reintroduction, not a preservation; drop any that are no
  longer wanted.)

### Phase 4 — Layout scaffold to explicit grid
Replace residual chrome markup (`navbar-inner` editor bar, `breadcrumb`,
`span*`, `hero-unit`); re-express the `#visible-body`/`#tab-body` flex stack and
its `:has()` special cases (create dock, graph/map canvases) as an AppShell grid
with named rows: header, tab strip, action bar, editor bar, content column,
dock, footer. Sticky height tokens (`--ldh-header-height`,
`--ldh-actionbar-height`) stay.

### Phase 5 — Dissolve `ldh-bridge.css`
Each section died with its phase or graduates: LDH-specific chrome (tab bar,
editor bar, create dock, sticky tokens) → `ldh.css` on design tokens; generic
recipes → candidates for upstreaming into the design kit. Settle the `ldh.css`
legacy tail (hero unit, first-time modal, constructor-template columns,
`container-results`). End state: vendored design CSS untouched + `ldh.css` +
`rdfa-editor.css`; no bridge file.

### Epilogue (optional, separate effort)
Backport the modes that proved genuinely domain-agnostic to Web-Client as its
modernized UI layer; `bs2` stays there as the deprecated skin.

## Absorption inventory (Phase 1 checklist)

Every Web-Client bootstrap template LDH reuses (invokes with no overriding
template). Source: exhaustive per-definition classification of the WC bootstrap
closure, 2026-08-27.

| WC source | What LDH loses without it | Side |
|---|---|---|
| `resource.xsl:73`, `:92`, `:108` | default-mode resource renderer (`div` → `bs2:Header` → `bs2:PropertyList`) + blank-node inlining + inlined-bnode suppressor | both |
| `imports/default.xsl:59` | `bs2:PropertyList` per-property `dt`/`dd` emitter — the only one | both |
| `resource.xsl:248`, `:254` | `bs2:PropertyListIdentity` copy + duplicate-`dt` collapse | both |
| `container.xsl:131`, `:170` | `xhtml:Table` `rdf:RDF` shell + `tr` row renderer (LDH `document.xsl:792` `next-match` bottoms out here) | both |
| `imports/default.xsl:130`, `:151`, `:166` | `bs2:FormControl`/`TypeLabel` for `text()`, incl. the >50-chars `textarea` branch | both |
| `imports/default.xsl:264`, `:285` | `bs2:FormControl`/`TypeLabel` for `@xml:lang` | both |
| `imports/default.xsl:315` | `bs2:FormControlTypeLabel` for `@rdf:datatype` | both |
| `imports/default.xsl:225`, `:255`, `:366` | `bs2:FormControlTypeLabel` fallbacks for `@rdf:resource`/`@rdf:nodeID` (partial overlaps with LDH) | both |
| `resource.xsl:148` | `xhtml:ListItem` (notifications dropdown, CSR navigation) | both |
| `resource.xsl:229`, `:323` | empty guards: `bs2:TypeList` catch-all, `bs2:Violation` catch-all (prevent built-in text dump) | both |
| `document.xsl:51` | `bs2:Graph` → `ac:SVG` document graph (LDH overrides in CSR only) | SSR |
| `container.xsl:38` | `bs2:List` for `rdf:RDF` (dispatched from `bs2:ContainerBlockList`) | CSR |
| `layout.xsl:107`, `:119`, `:125` | SSR page scaffold: default-mode `rdf:RDF`/`srx:sparql` dispatch + `xhtml:Head` (LDH has zero `xhtml:Head` templates) | SSR |
| `layout.xsl:226`, `:293`, `:301`, `:400`, `:435`, `:455` | `srx:sparql` variants and catch-all guards for `bs2:ActionBarLeft`, `xhtml:Title`, `bs2:NavBarActions`, `bs2:ModeList` | SSR |
| `layout.xsl:522`, `:539` | `xhtml:Input` plain `text()`; default-mode `@rdf:nodeID` bnode expansion with loop guard | SSR |
| `layout.xsl:61`, `:73` | `$ldt:base` param, `xsl:key name="resources"` — hard dependencies (Phase 1 step 0) | SSR |

Fully dead weight (no absorption needed): WC bootstrap `imports/{dh,foaf,sp}.xsl`,
`sparql.xsl`, `external-layout.xsl`, `bs2:Main`, `ac:ModeChoice`,
`bs2:BreadCrumbList`, `bs2:Legend`, `bs2:FormActions`, the inline
`document('')` data in WC `layout.xsl:81-99`. Note: `imports/{dh,foaf}.xsl`
carry vocab-specific *intent* (email/tel inputs, slug datatype) that Phase 3
reintroduces as design-native recipes — see the Phase 3 vocab section.

## Latent issues surfaced by the analysis (report only — fix separately)

- `LDH document.xsl:313`: the `srx:sparql` `bs2:NavBarActions` `next-match`
  bottoms out in an empty WC template in SSR, but in CSR (where WC `layout.xsl`
  is absent) it falls to the built-in text-only-copy rule; the
  `save-as-disabled` param passed at `:314` is received by nothing.
- WC `sparql.xsl:195` dispatches `bs2:EditForm`, a mode no template in either
  repo defines (dead WC code; irrelevant after the cut).
- `$ac:googleMapsKey` is declared at LDH `client.xsl:142` only for WC
  `container.xsl:215`'s benefit — deletable after the cut.

## Verification (every phase)
- `make sef` (compiles the client SEF; catches template/mode breakage)
- `http-tests/run.sh ssl/owner/cert.pem [pw] ssl/secretary/cert.pem [pw]`
- Playwright full-DOM crawl diff against the Phase 0 baseline
- Hard-reload caveat: `/static/` served immutable (7d)