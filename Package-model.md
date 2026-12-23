Status: design, 2026-12-05. Describes the package contract of PRs #542, #527 and #547 and derives it from the semantics of the languages a package is written in. §9 says what is built and checked; §10 what is left open.

Provenance: §2–§8 were written after reading those PRs, so they are a rational reconstruction of the contract and no independent test of it. §12 reports a second derivation made without sight of the PRs, the code or this page, and where it differs. Both were first written from recollection of the specifications. §13 lists each claim they rest on against the text of the specification it comes from, read afterwards, and what that reading changed: chiefly §6, which had attributed to Web-Algebra a semantics its specification does not have.

## 1. Purpose

A package is an RDF ontology and an XSLT stylesheet that a dataspace imports with one triple, `<app> ldh:import <package>`. Packages are written by different authors, published at URIs, and imported in any combination. This page answers one question: which rules must a package keep so that any set of them composes into a working application, and can those rules be derived instead of chosen?

They can, for the most part. RDF and XSLT each define what composing two documents means, the two definitions disagree, and the import declaration is itself RDF. The package model is what is left when the three are made consistent.

[LinkedDataHub Packages](LinkedDataHub-Packages) describes how to write and publish a package. This page is the reasoning behind its rules.

## 2. Three facts

**RDF composes by union.** The ontology of an application is the union of its own graph and the graphs it imports (`owl:imports`). Union is commutative, associative and idempotent, and entailment is monotone: `G ⊆ G'` implies `Cn(G) ⊆ Cn(G')`. A graph cannot take back what another asserts. Two ontologies conflict only by entailing something unwanted about a shared term, or by being inconsistent together.

**XSLT composes by precedence.** A stylesheet is a tree of modules, and `xsl:import` gives each a rank. For a node in a mode, the rule in the highest-ranking module wins, and `@priority` decides only among rules of equal rank (XSLT 3.0 §6.4). Composition is ordered and silent: the losing rule is not reported, since differing precedence is how a stylesheet is meant to override another.

**The import set is a set.** `ldh:import` triples have no order. Whatever an application becomes must be a function of the set of packages it names.

The first and third agree. The second needs an order, and the platform supplies one (packages are imported in the order of their URIs). That order is deterministic and means nothing: no author chose it, and adding a package can change which of two existing packages wins. So the stylesheet side has to be confined to the part of XSLT where the order has no effect.

## 3. Definitions

- A **platform** `K` is an ontology `O_K` and a stylesheet `S_K` whose modes are partitioned into **sealed** and **open** modes, each open mode marked **replacing** (one rule wins) or **collecting** (every rule contributes).
- A **package** `P` is a pair `(O_P, S_P)`.
- The **signature** `Σ_P` is the set of terms `P` renders or defines: the properties and classes its rules match by, and the terms its ontology defines. `Σ_P` is read off the package, never declared beside it.
- An **application** over a finite set of packages `𝒫` has the ontology `O_K ∪ ⋃ O_P` and the stylesheet `S_K` with each `S_P` imported directly above the open modes' fallbacks and below everything else.
- `render(𝒫, G, n, m)` is what the application's stylesheet returns for node `n` of graph `G` in mode `m`.
- `P` **owns** a node in a mode when a rule of `S_P` in that mode matches it.

## 4. Conditions

| | Condition | Why it is forced |
|---|---|---|
| C1 | **Purity.** A rule of `S_P` is a function from its node and parameters to markup or data. It reads nothing else, writes nothing, and runs no code chosen at run time. | Without it a rule has channels the composition cannot see, and nothing below can be stated about `render` alone. |
| C2 | **Sealing.** `S_P` declares names only in its own namespace and rules only in open modes. An open mode is a leaf: it renders one node and carries no control flow. | Precedence protects the platform's rules from a package only where the platform has a rule. Sealing covers the rest. |
| C3 | **Locality.** In a replacing mode, a rule of `S_P` matches by a term of `Σ_P`, and no two packages of `𝒫` match by the same term in the same mode. | The order of packages then cannot matter: at most one of them has a rule for the node. |
| C4 | **Join.** A mode applied to something no package owns alone is collecting: every rule contributes and passes on (`xsl:next-match`). | Where C3 cannot hold, the only order-free composition is the one RDF uses: union. |
| C5 | **Ontology locality.** `O_P` defines its own terms and attaches to others'. It asserts no axiom that says what a term outside `Σ_P` means. | The union takes nothing back, so such an axiom holds for every other package's data. |
| C6 | **Effects as data.** What a package wants done is a value in `O_P` that describes an operation. The platform interprets it, under the reader's authority, after showing what it would write. | C1 leaves a package no way to act, and RDF has no operational meaning. A description interpreted by the platform is the remaining place for behaviour. |

C5 in detail: placing an own term under another vocabulary's (`:Inbox rdfs:subClassOf as:OrderedCollection`) changes nothing for resources that are not `:Inbox`. Attaching to a foreign class what the platform reads off classes (`skos:Concept ldh:action :DeleteConcept`, a constructor, a view) entails nothing about which resources are concepts. An axiom with a foreign subject (`rdfs:subClassOf`, `rdfs:domain`, `rdfs:range`, a characteristic), or an equivalence, inverse or disjointness with a foreign end, changes the extension of the foreign term for everyone. The literature calls the last case ontology hijacking, and the requirement as a whole is that `O_K ∪ O_P` be a conservative extension of `O_K` over the terms outside `Σ_P`.

## 5. The theorem

**Theorem (conservative extension).** Let `𝒫` satisfy C1–C5 and let `Q ∉ 𝒫` be a package such that `𝒫 ∪ {Q}` satisfies them too. Then for every graph `G`, node `n` and mode `m`:

1. if `m` is sealed, `render(𝒫 ∪ {Q}, G, n, m) = render(𝒫, G, n, m)`;
2. if `m` is replacing and `Q` does not own `n` in `m`, `render(𝒫 ∪ {Q}, G, n, m) = render(𝒫, G, n, m)`;
3. if `m` is collecting, `render(𝒫 ∪ {Q}, G, n, m)` is `render(𝒫, G, n, m)` with `Q`'s contribution for `n` added;
4. every entailment of the application's ontology over terms outside `Σ_Q` is unchanged.

**Proof.** (1) By C2, `S_Q` has no rule and no declaration in a sealed mode, and its position in the import tree is below every sealed module. The rule selected for `n` in `m`, and every function, variable and key it uses, is the one selected without `Q`. (2) Rule selection considers only rules that match `n`. `Q` has none in `m`, so the candidates are those of `𝒫` and `K`, with the relative precedence they had before, and by C1 the selected rule computes the same value. C3 adds that at most one package of `𝒫` is a candidate, so the result does not depend on the order of `𝒫` either. (3) By C4 every matching rule in `m` ends with `xsl:next-match`, so the rules for `n` run as a chain through all packages that have one and end in the platform's fallback. Adding `Q` adds one link, and by C1 each link's contribution is independent of the others. (4) By C5 the axioms of `O_Q` have subjects in `Σ_Q` or are attachments, and neither kind entails a statement whose terms are all outside `Σ_Q`; union and monotonicity give the rest. ∎

**Corollary 1 (order-freedom).** Under C1–C5 the application is a function of the set `𝒫`, up to the order of contributions in collecting modes.

**Corollary 2 (uninstall).** Removing a package restores the application without it. This is the theorem read backwards.

**Corollary 3 (which modes may replace).** A replacing mode is sound exactly where RDF/XML gives a node one discriminating term. A property element has one name, and a literal has one datatype, so the value leaves (property row, value cell, form control, label) may replace. A resource has any number of `rdf:type` values, and a document is about whatever its topic is, so C3 cannot be guaranteed there by any rule on patterns: a resource typed with a class of each of two packages is owned by both. Extension at the resource and document level therefore collects (C4), or dispatches through the ontology, where `class → thing` over `rdfs:subClassOf*` is a union already. Constructors, views and actions are found that way, and each is a set.

**Corollary 4 (graceful degradation).** Data described in a vocabulary whose package is absent renders through the platform's fallbacks. This is the theorem with `𝒫 = ∅`.

## 6. Behaviour: Web-Algebra

C6 says behaviour is a value the platform interprets. The value is a [Web-Algebra](https://github.com/AtomGraph/Web-Algebra) plan. What the model needs of the plan language, and where each need is met, has to be stated carefully, because the language has a normative specification and an executor that departs from it on exactly the point the model depends on.

**A plan is a term.** It is one operation whose arguments are forms and whose nested operations are evaluated depth-first in document order (`formal-semantics.md` §3.2, §3.8). Operations are marked pure, query or update (§3.6). The package stores the term as an `rdf:XMLLiteral` on an `ldh:Action`, in the XML serialization of the same abstract algebra (§5), so it is data in the ontology and joins the application by union like every other statement.

**What the specification says of effects.** An update operation writes the world when it is evaluated: the judgment threads the world through evaluation, `ρ, φ ⊢ ⟨e, σ⟩ ⇓ ⟨v, ρ′, σ′⟩` (§3.8). Sequence elements take effect in order. "There are no transactions: if evaluation fails midway, effects already performed are not rolled back" (§3.6). A conditional write reads its entity tag "immediately before the write, not when the program last read the resource, so this satisfies the server's precondition but does not protect against lost updates" (§4.4). `StrUUID` is non-deterministic, and `Now` "is fixed within one evaluation of a document and differs between evaluations" (§3.6). The specification has no snapshot, no pending update list and no evaluation without application.

**What the model needs.** C6 needs the effect of a plan to be known before it happens: an evaluation that returns the writes without making them. Under the specification's semantics there is none, since to evaluate is to write.

**Where the need is met.** The Java executor (REST-VKG) implements a different effect model, written up as a proposal for the specification and not yet part of it: a plan is evaluated against a snapshot and evaluates to a value and a pending update list, applied afterwards; each write carries a precondition from the snapshot; a dry run evaluates and applies nothing. This is the model of `xsl:result-document` and of the XQuery Update Facility, and the executor has a Lean model of it. The package contract is written against this executor.

So the behaviour channel rests on an effect model one implementation has and the language's specification does not. Until the specification adopts it, "the platform shows what a plan would write" is a property of a deployment's executor, and a conforming Web-Algebra implementation need not have it.

**Given that executor,** write `eval(p, σ) = (v, W)` for plan `p` on snapshot `σ`. A dry run computes `W` and applies nothing. The platform's policy is a predicate on `W`:

- a write outside the dataspace and its admin dataspace refuses the plan;
- a write into the admin dataspace or to `/settings` is flagged;
- a write through the dataspace's own proxy is listed as sent to its target, on the reader's behalf.

The reader confirms `W`, and the plan is applied. The executor presents its own certificate with `On-Behalf-Of` naming the reader, and the dataspace authorises every request as the reader's; `formal/auth` proves that the requests it can make for a reader are those the reader could make alone (`delegation_noninterference`).

An action composes the way §2 requires. The actions of a resource are found by a query over the ontology (`?type rdfs:subClassOf* ?class . ?class ldh:action ?action`), so they are a set, monotone in the import set, and a resource of two packages' classes is offered both. Arguments are declared as a SPIN template declares them and reach the plan as columns of its one row of bindings.

**What this does not give, even with that executor.** The write set is a function of the data, so the dry run is an evaluation, never a static analysis. A plan's reads go out with the reader's authority and are not shown. And confirmation and application are two evaluations, which by §3.6 of the specification differ whenever the plan uses `StrUUID` or `Now` (§10).

## 7. Federation and the open web

**A package is Linked Data.** Its description, ontology and stylesheet are documents at URIs, the ontology enters by `owl:imports`, and the application keeps its own copy of both. Nothing in the model depends on where a package is published.

**Importing is the act of trust.** The owner of a dataspace writes the `ldh:import` triple. C1–C6 bound what that act can cost: a package renders its own terms, defines its own vocabulary, and offers actions the reader sees before they run.

**Rendering is the receiver's.** A document of dataspace A read through dataspace B's proxy is rendered by B's stylesheet and B's packages. If B lacks the package for A's vocabulary, Corollary 4 applies. No package travels with the data, so a dataspace never runs a stylesheet its owner did not import.

**Behaviour stays home.** A plan writes into the dataspace it was offered in. The one way out is that dataspace's own proxy, which delivers the write on the reader's behalf under `On-Behalf-Of` delegation; the receiving dataspace authorises it as any other request and records who wrote. Messaging (#547) is built on this alone: Linked Data Notifications for discovery, ActivityStreams for content, delivery by copy.

**Terms are found, never spelled.** A plan is a literal and a package does not know where it is published, so a plan cannot write its package's own terms as URIs. It looks them up in the dataspace's ontology by what the package says of them (`?class rdfs:isDefinedBy ?ontology ; rdfs:subClassOf as:OrderedCollection`). URIs stay opaque.

## 8. Expressivity

What the conditions cost, stated plainly:

- **No interaction of a package's own.** C1 excludes `ixsl:`, so a package cannot handle an event or fetch on demand. An interaction is a platform component parameterised by data: a tree asks the package which predicates link a node to its children (`ldh:TreeChildrenLoad`) and the platform does the fetching. A new kind of interaction is a platform release.
- **No override of structure.** C2 leaves the page shell, the component modes and the library to the platform.
- **No retraction.** C5 and the union leave no way to remove another vocabulary's statement. An empty rule that hides a property row is allowed, for rows the package claims.
- **Computation is unrestricted.** The pure fragment of XSLT 3.0 is still a full functional language, so a rule can compute anything and can fail to terminate.

**Why not `xsl:package`.** XSLT 3.0 has a module system of its own with the visibilities this model needs: a mode may be `public` (a using package may add template rules to it, inside `xsl:override`), `private` or `final` (§3.5.4). It cannot carry packages of this kind, and the specification says why: "It is not possible for a package to combine the template rules from two other packages into a single mode." Rules added to a mode come from "the package where the mode is defined, or any package that uses that package and adds template rules to the mode", and "where a package is successfully used by more than one other package, its components may be overridden in different ways by different using packages" (§3.5.2). The unnamed mode, which holds the value leaves, "is local to a package" and cannot be overridden from another at all. N independent packages contributing to one dispatch is what `xsl:import` precedence does and `xsl:package` excludes. The browser side could not run it either: `xslt3-he` 3.0.0-beta2 compiles a lone `xsl:package` and stops at `xsl:use-package` ("not currently supported"; checked locally, 2026-12-05). Sealed and open modes are those visibilities, rebuilt over imports and checked from outside.

## 9. What is built

The model is checked where a package enters, by reading it. All checks report today; none refuses yet.

| Condition | Check | Where |
|---|---|---|
| C1 | Rule `failure`: no `xsl:message terminate`, no `error()`. Rules `ixsl`, `io`, `dynamic`: nothing in the `ixsl:` namespace, no function or instruction that reads a resource or the environment, no code chosen at run time. Rule `markup`: no element or attribute the page runs, no computed element or attribute name, no nodes parsed from a string or copied from the data. | `PackageContract` |
| C2 | Rules `modes`, `names`, `globals`, `imports`, `ids`. The open modes are derived from the platform's stylesheets: the modules at and below the composition marker (`hooks.xsl`). | `PackageContract`, `StylesheetComposer` |
| C3 | Rule `claims`: in a replacing mode a rule's pattern names a term; the terms the stylesheets of one import set claim are compared mode by mode. | `PackageContract.claims`, `PackageService.reportConflicts` |
| C4 | Rule `collecting`: in a mode marked `ldh:collecting="true"` a rule ends with `xsl:next-match`. `ldh:DrawerSections` (#527) and `ldh:ContentColumn` collect. | `PackageContract`, `hooks.xsl` |
| C5 | An axiom about a term the ontology does not define is read as a claim on it (§12). Rule `reserved`: no claim on a term of the platform's vocabularies or of RDF, RDFS, OWL and XSD. Rule `claims`: the claims of one import set are compared, and a term two packages claim is reported. | `PackageOntologyContract`, `PackageService.reportOntologyConflicts` |
| C6 | `ldh:action`, `ldh:Action`, `ldh:plan`; the dry run, the write-set policy and the confirmation. | `client/action.xsl`, `client/webalgebra.xsl` |

How `markup` relates to the rest of the platform: the rule uses the list of active elements and attributes that rendering an XML literal already takes out (`ldh:SafeXHTML`), which `formal/xslt` proves inert (`sanitize_inert`). A test holds the two lists together.

Open modes today:

| Mode | Applied to | Kind |
|---|---|---|
| the value leaves (`ac:PropertyListValue`, `ac:FormControl`, `ac:ValueAnnotations`, `ac:property-label`, `ac:object-label`, `ldh:TypeControl`, the unnamed mode's row and link) | a property or a value | replacing |
| `ac:PropertyEditor` | a resource or a statement | replacing |
| `ldh:TreeNode` | a resource in a tree | replacing |
| `ldh:TreeChildrenLoad`, `ldh:TreeParentsLoad` | a tree's own markup | replacing |
| `ldh:ContentColumn` | the document | collecting |
| `ldh:DrawerSections` | the drawer | collecting |

The two packages there are, the taxonomy editor and messaging, keep every stylesheet rule and claim no common term. Messaging's ontology made the one claim found, `as:inReplyTo rdfs:range as:Note`, which placed its Replies view on notes before 6.8.0. With `:Replies ldh:appliesTo as:Note` ([#657](https://github.com/AtomGraph/LinkedDataHub/pull/657)) the claim goes, and neither package claims anything.

## 10. What is not claimed

- **Enforcement.** A breaching stylesheet is still composed and a breaching ontology still imported. Refusing (`422` on `ldh:import`) is the next step.
- **Resource-level replacing modes.** `ldh:TreeNode` and `ac:PropertyEditor` are applied to resources and replace. By Corollary 3 no check on patterns closes them: two packages can claim one resource by different classes. The `claims` rule covers the same term claimed twice.
- **Markup carried by the data.** `markup` reads what the stylesheet writes. Nodes of the data returned by `xsl:sequence`, and a URL whose scheme comes from the data, are not seen. An XML literal must be rendered through `ldh:XHTMLContent`.
- **Views dispatched through `rdfs:domain` and `rdfs:range` before 6.8.0.** A view attached to a foreign property was shown on the classes that property's own vocabulary gives it. When that vocabulary was looser than the package needed, the package narrowed it, which made it a claim on the property (§12): legitimate for one package, a conflict for two. Since 6.8.0 a view names its classes with `ldh:appliesTo`, a class-level attachment that needs no claim: see [Views](Views).
- **Constraints.** A `spin:constraint` attached to a foreign class is an attachment, and it is the one attachment that takes away: data another package could write before is refused after.
- **The effect model is not in Web-Algebra's specification** (§6). The dry run, the snapshot and the preconditions belong to one executor.
- **The confirmed write set is the applied one.** The reader confirms `W₁ = eval(p, σ₁)`. Applying submits the plan again, and the executor evaluates it on a new snapshot: `W₂ = eval(p, σ₂)`. Nothing compares `W₂` with `W₁` or applies the policy to `W₂`. The two differ whenever the plan mints a name or reads the time: messaging's Send and Reply plans do both, so the document the reader confirms is never the document created. Comparing the two sets cannot close this for such plans. Applying the retained dry run does: the executor keeps `W₁` with its preconditions from `σ₁` and applies exactly that, so a document changed since the reader looked refuses the write.
- **A read policy for plans.** A plan can read what the reader may read and write it where others can read it. The write shows in the set as a URI; what it carries does not.
- **What a write changes.** The dialog lists methods and documents. The bodies are not shown.
- **Termination**, in a stylesheet. A plan has the executor's deadline.
- **Versions.** A package's copies are taken once. Nothing here says what an upgrade is.

## 11. Suggesting a package

*Designed, not built.*

A dataspace holding SKOS concepts and no taxonomy package should say so: a reader who may change the settings sees that a package for this data exists and can import it in one step.

**The index is the signature.** A package suits a document when the document's types and properties meet `Σ_P`. The signature needs no declaration: the ontology already holds it, as the subjects of its attachments (`skos:Concept ldh:action …`, a constructor, a constraint) and the terms it defines, each joined to the package by `rdfs:isDefinedBy` and `lds:ontology`:

```sparql
SELECT DISTINCT ?package ?title
WHERE {
  VALUES ?type { <http://www.w3.org/2004/02/skos/core#Concept> }
  ?type ldh:action|ldh:constructor|spin:constructor|spin:constraint ?attached .
  ?attached rdfs:isDefinedBy ?ontology .
  ?package lds:ontology ?ontology ;
    dct:title ?title .
}
```

For this to speak for the stylesheet too, one more rule joins the two halves of a package: **every term the stylesheet claims is a term the ontology mentions.** Both sides are derived already (`PackageContract.claims`, the ontology's statements), so the rule is a set inclusion.

A view names its classes itself (see [Views](Views)), so the index also has to follow `?view ldh:appliesTo ?type`, where the class is the object and not the subject.

**Matching happens in the dataspace.** The registry publishes the index with its catalog, a public and cacheable document. The dataspace reads it through its proxy, as `ldh packages list` reads the catalog, and matches against the open document locally. The alternative, asking the registry which packages suit these types, would send the vocabulary of private data to a third party on every page.

**The suggestion is an affordance.** It appears to a reader who may write `/settings`, for packages not yet imported, and it names the package and what it adds. Following it writes the same `ldh:import` triple `ldh packages add` writes. The suggestion imports nothing by itself: §7's act of trust stays a decision.

**Which packages.** The registries a deployment lists. A match in a registry the deployment does not name is not offered.

## 12. A second derivation, made blind

The derivation above was written with the PRs in view. A second one was made from the problem statement and the specifications alone: what a package must do, the federation and trust requirements, the client processor's lack of `xsl:use-package`, and a plan language with snapshot semantics offered as an optional component. It was asked to separate what is forced from what is chosen.

**Reached independently.** The tiers by import precedence (open fallbacks below the packages, sealed platform above), with the argument that priority cannot substitute. Declarations whitelisted to rules in published modes and names in the package's own namespace. Purity, with the same list of excluded instructions and functions. Rendering by the viewing dataspace's packages only. Exclusive replacement only where the key is single-valued (a property, a datatype), and type-keyed extension as a contribution per `rdf:type` arc. Operations as declarative plans run by the platform after the reader has seen the pending update list. Each of these is in the PRs.

**Where it differs from §4.**

- **Ownership is a claim, and a choice.** The blind derivation has each package claim a set of terms, granted by the owner who imports it, exclusive within the dataspace, and binding on both halves: every rule matches by a claimed term and every ontology statement has a claimed subject. §4 splits this in two (C3 for the stylesheet, C5 by who defines a term). Under claims, a package for a vocabulary it did not write may narrow that vocabulary in the dataspaces that import it, as long as no other imported package claims the same term. `as:inReplyTo rdfs:range as:Note` (§9) is a breach under C5 and legitimate under claims. Which ownership function to use is not forced by the semantics. The check follows the claims reading since #601: C5 as stated in §4 is the stricter rule a package may choose to keep.
- **"Any subset" does not hold.** Two packages claiming one term are incompatible. That must be detected when the second is imported; what follows (refuse, or let the owner rank them) is a choice. The PRs import packages in the order of their URIs, which is deterministic and lets one package beat another.
- **Inert output needs a boundary, not a scan.** It places a sanitiser on what each open mode returns, since computed names and nodes carried from the data defeat any reading of the stylesheet. The `markup` rule of §9 is the static half only.
- **Resource-level modes do not replace.** It derives that the walk over document, resource, property and value is the platform's, and that a rule keyed on a type contributes. `ldh:TreeNode` and `ac:PropertyEditor` replace at the resource level.
- **Reads leak before consent.** A plan's reads run with the reader's authority during the dry run, so a read whose target depends on the data can carry it to another origin before anything is confirmed. It asks for a declared allowlist of origins a plan may read.
- **Reads of the ontology must be local to a term.** SPARQL is not monotone, so a platform query that assumes one value (one range, one constructor) changes its answer when a second package adds another, even when every package keeps to its own terms.

**Raised there and absent here.** `xsl:message terminate="yes"` lets a pure rule abort the page (checked since #601, rule `failure`). A dynamic error in one package's rule should be contained to its slot (`xsl:try`). The composed stylesheet should be compiled for both processors when a package is imported. Composing packages by `xsl:include` at one precedence, with `on-multiple-match="fail"`, would have XSLT itself report two packages matching one node. Versioning and integrity of a published package are undetermined in both.

**Not reached there.** Modes that return data for the platform to act on (the tree relations of `ldh:TreeChildrenLoad`), and finding a plan's own terms in the ontology. These are design choices of the PRs that the semantics permit and do not require.

## 13. The claims against the specifications

Read on 2026-12-05 from the published texts. A clause is quoted where the wording matters.

| Claim | Source | Result |
|---|---|---|
| Importing gives the importer higher precedence; later imports outrank earlier ones | XSLT 3.0 §3.11.3: precedence is the post-order of the import tree, children in declaration order | Holds |
| `xsl:include` keeps one precedence | XSLT 3.0 §3.11.2, §3.11.3: "two declarations within the same stylesheet level have the same import precedence" | Holds |
| Precedence is applied before priority, and a difference in precedence is never reported | XSLT 3.0 §6.4: "First, only the matching template rule or rules with the highest import precedence are considered" | Holds |
| A residual tie is an error only on request | XSLT 3.0 §6.4: `XTDE0540` only with `on-multiple-match="fail"`; otherwise the last rule in declaration order. The error "can be recovered by wrapping that instruction in an `xsl:try`" | Holds |
| `xsl:next-match` runs through every lower rule and ends in the built-in rule | XSLT 3.0 §6.8: it "considers all other template rules of lower import precedence and/or priority", and invokes the built-in template rule if none is found | Holds. It needs a current template rule, which `xsl:for-each` clears, so a collecting rule calls it at its top level |
| A higher-precedence function, variable or named template replaces a lower one silently | XSLT 3.0 §10.3 (`XTSE0770`), §9.5 (`XTSE0630`), §10.1 (`XTSE0660`): an error only at equal precedence | Holds |
| A package could re-declare a platform mode's properties | XSLT 3.0 §6.6.1: of several `xsl:mode` declarations "the one with highest import precedence is used" | Holds; the `globals` rule is needed |
| Keys of one name combine | XSLT 3.0 §20.2: "multiple `xsl:key` declarations with the same name" are allowed | Holds; the `names` rule covers keys |
| `xsl:package` cannot carry N packages extending one mode | XSLT 3.0 §3.5.4, §3.5.2 | Holds, and stated outright (§8) |
| Entailment is monotone under union | RDF 1.1 Semantics §5.3 (informative): "If S is a subgraph of S' and S simply entails E, then S' simply entails E"; §3: every entailment regime must be a monotonic extension of simple entailment | Holds for simple entailment as stated. For RDFS and OWL it is a property of their model theories, which the document does not restate as a lemma |
| An ontology's content is the union over its imports | OWL 2 Structural Specification §3.4: the axiom closure contains "all the axioms from each ontology O' in the import closure" | Holds |
| A plan's writes are a pending list applied after evaluation; a dry run evaluates without writing | Web-Algebra `formal-semantics.md` §3.6, §3.8, §4.4 | **Does not hold of the specification.** Writes take effect as evaluated and are not rolled back. It holds of the Java executor (§6) |
| A plan evaluated twice writes the same | Web-Algebra `formal-semantics.md` §3.6: `StrUUID` is non-deterministic, `Now` differs between evaluations | **Does not hold** (§10) |
| Conservative extension, ontology hijacking, non-monotone SPARQL operators | The literature (Cuenca Grau et al.; Hogan et al.; Pérez, Arenas and Gutierrez) | No W3C text; cited as literature, not as specification |
