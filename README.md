# gUFO-Selectors

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/selectors#`. Turtle prefix `selectors`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.

Tracked edition: Selectors Level 3, W3C Recommendation 6 November 2018 (`references/rec-selectors-3-20181106.html`). Selectors Level 4, W3C Working Draft 22 January 2026, is pinned in `references/wd-selectors-4-20260122.html` and recorded. It is not axiomatized. The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `gufo-harness-html` is already a test dependency. A PDF edition adds `com.hiltonroscoe.gufo:gufo-harness-pdf` and is not part of that comparison.

```powershell
.\ci\gate.ps1
```

`sh ./mvnw test` runs the same gate.

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted disjointness. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `selectors:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Event-B

Behavioral sentences are Camille text under `eventb/`. The registry is `eventb/behavior-coverage.ttl`. It imports the Event-B coverage vocabulary and does not import the language module. The reasoned Turtle does not name that vocabulary.

The closure of `https://hiltonroscoe.com/ns/gufo/selectors#language` is that module, the spine, gUFO, and markup. Markup has no Event-B model. These developments do not import one. A class from another ontology is used only when this ontology imports it. Phase constants such as `pending` and `subject` are machine state.

`eventb/matching` is `selectors:Matching`. The event is enabled when the pattern is a selector and the element satisfies it, and afterwards that element is a subject. An empty or otherwise invalid pattern is not a selector, so the same guard covers section 12. Visit, hover, active, focus, and checked are further before-and-after sentences. Each after-state is its own development. A sentence the edition leaves to the user agent, the host language, or another specification is recorded and has no machine.

Rodin runs on pull requests as `eventb / rodin`. That job is not a required check. The ontology gate is unchanged. The reading procedure is `skills/eventb-spec-reading/`.

```
references/                    pinned editions
ontology/foundational.ttl      spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl spine examples, no domain individual
ontology/selectors.ttl         Recommendation classes
ontology/selectors-abox.ttl    examples
ontology/alignment.ttl         alignsWith the XML element, attribute, and document
ontology/references.ttl        citation record, not loaded by the reasoner
ontology/clauses.ttl           clause manifest
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of references/
ontology/provisions.tsv        requirement rows from that extraction
eventb/                        Camille developments and the coverage registry
cq/                            competency-question catalogs the gate executes
docs/clause-map.md             clause to phase map, written before any class
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

Write the clause map before adding a class. The spine declares no domain class. Do not fill the empty spine with a `gufo:Kind` of `gufo:Object`. For each construct that also exists in another ontology, record import, subclass, alignment, citation, or a shared third ontology in the module comment before the axiom. Modules of this specification import the spine. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, one catalog, and one gate test. A normative production is encoded, or recorded with a rationale that names the section.
