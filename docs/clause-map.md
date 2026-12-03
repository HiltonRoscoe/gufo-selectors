# Clause map

Selectors Level 3, W3C Recommendation 6 November 2018. Pinned in `references/rec-selectors-3-20181106.html`. This is the edition the ontology models.

Selectors Level 4, W3C Working Draft 22 January 2026, is pinned in `references/wd-selectors-4-20260122.html`. It is a member of this repository. It is recorded. It is not axiomatized. No Level 4 class is declared. The errata page for the 6 November 2018 Recommendation lists no erratum, so it is not pinned and there is no `markup:amends` triple.

The queue edge is gufo-dom. That repository is not on main. The spine imports gUFO and markup only.

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | The spine |
| markup | Import | The spine. Publication, formal language, constraint, violation, and alignsWith stay there |
| CSS 2.1, 7 June 2011 | Citation. gufo-css-core is not on main | `ontology/references.ttl`. No import of `https://hiltonroscoe.com/ns/gufo/css#` |
| CSS Namespaces | Citation. No repository | `ontology/references.ttl` |
| CSS1, 11 April 2008 | Citation | `ontology/references.ttl` |
| XML 1.0 Fifth Edition, 26 November 2008 | Same document and date. Alignment, not a subclass | `ontology/alignment.ttl` and `ontology/references.ttl` |
| Namespaces in XML 1.0 Third Edition, 8 December 2009 | Same document and date. Citation. A selector prefix is not an xmlns declaration | `ontology/references.ttl` |
| DOM Level 3 Core, 7 April 2004 | Citation. gufo-dom is not on main | `ontology/references.ttl`. No import of `https://hiltonroscoe.com/ns/gufo/dom#` |
| BCP 47, or its successor | Different edition. Citation. The :lang() argument is not a language tag | `ontology/references.ttl`. No import of `https://hiltonroscoe.com/ns/gufo/bcp47#` |
| HTML 4.01 and HTML5 | Citation | `ontology/references.ttl` |
| MathML 3.0 2nd Edition, 10 April 2014 | Different edition. Citation | `ontology/references.ttl` |
| SVG 1.1 Second Edition, 16 August 2011 | Different edition. Citation | `ontology/references.ttl` |
| STTS3, Unicode 6.2, UAX #29, Flex, Yacc | Citation | `ontology/references.ttl` |
| Selectors Level 3, 11 September 2018 and 29 September 2011 | Different edition. Citation | `ontology/references.ttl` |
| Selectors Level 4 Working Draft, 22 January 2026 | Recorded. Not axiomatized. No modeledBy | `ontology/references.ttl` and the Level 4 leaves |

A class names the gUFO particular, then the stereotype. A selector, a simple selector, a combinator, a specificity triple, and a grammar production are abstract individuals. An element tree and a subject element are functional complexes. A subject attribute is an intrinsic mode. Matching is an event. An invalid selector and nonconformance are situations. A device limitation is a situation and is disjoint from nonconformance. No class is a direct `gufo:Kind` of `gufo:Object`. No class is named `selectors:Document`.

| Phase | Module | What it holds |
|---|---|---|
| P1 | `ontology/foundational.ttl` | Spine. No domain class |
| P2 | `ontology/selectors.ttl` | Recommendation of 6 November 2018 |
| P3 | Level 4 leaves in `ontology/clauses.ttl` | Recorded Working Draft of 22 January 2026 |

Leaf ids are the extractor ids. A Level 3 parent is a leaf when its opening states the construct its children divide. The Level 4 abstract uses the clause number `l4-abstract`.

| File | Clause id | Title | Phase | Status | Class |
|---|---|---|---|---|---|
| rec | `w3c-recommendation-06-november-2018` | W3C Recommendation 06 November 2018 | P2 | recorded |  |
| rec | `abstract` | Abstract | P2 | recorded |  |
| rec | `status-of-this-document` | Status of this document | P2 | recorded |  |
| rec | `w3c_process_revision` | Table of contents | P2 | recorded |  |
| rec | `1-1-dependencies` | 1.1. Dependencies | P2 | recorded |  |
| rec | `1-2-terminology` | 1.2. Terminology | P2 | recorded |  |
| rec | `1-3-changes-from-css2` | 1.3. Changes from CSS2 | P2 | recorded |  |
| rec | `2-selectors` | 2. Selectors | P2 | recorded |  |
| rec | `3-case-sensitivity` | 3. Case sensitivity | P2 | encoded | NameCase, HostLanguage |
| rec | `4-selector-syntax` | 4. Selector syntax | P2 | encoded | Selector, SimpleSelectorSequence, SimpleSelector, Combinator, ElementTree, SubjectElement, SelectorLanguage, EmptyPattern, WhitespaceCharacter, Matching |
| rec | `5-groups-of-selectors` | 5. Groups of selectors | P2 | encoded | SelectorGroup |
| rec | `6-simple-selectors` | 6. Simple selectors | P2 | recorded |  |
| rec | `6-1-type-selector` | 6.1. Type selector | P2 | encoded | TypeSelector |
| rec | `6-1-1-type-selectors-and-namespaces` | 6.1.1. Type selectors and namespaces | P2 | encoded | NamespaceForm, DeclaredPrefix |
| rec | `6-2-universal-selector` | 6.2. Universal selector | P2 | encoded | UniversalSelector |
| rec | `6-2-1-universal-selector-and-namespaces` | 6.2.1. Universal selector and namespaces | P2 | encoded | NamespaceForm |
| rec | `6-3-attribute-selectors` | 6.3. Attribute selectors | P2 | encoded | AttributeSelector, SubjectAttribute |
| rec | `6-3-1-attribute-presence-and-value-selectors` | 6.3.1. Attribute presence and value selectors | P2 | encoded | AttributeMatcher |
| rec | `6-3-2-substring-matching-attribute-selectors` | 6.3.2. Substring matching attribute selectors | P2 | encoded | AttributeMatcher |
| rec | `6-3-3-attribute-selectors-and-namespaces` | 6.3.3. Attribute selectors and namespaces | P2 | encoded | NamespaceForm |
| rec | `6-3-4-default-attribute-values-in-dtds` | 6.3.4. Default attribute values in DTDs | P2 | recorded |  |
| rec | `6-4-class-selectors` | 6.4. Class selectors | P2 | encoded | ClassSelector |
| rec | `6-5-id-selectors` | 6.5. ID selectors | P2 | encoded | IdSelector |
| rec | `6-6-pseudo-classes` | 6.6. Pseudo-classes | P2 | encoded | PseudoClass |
| rec | `6-6-1-dynamic-pseudo-classes` | 6.6.1. Dynamic pseudo-classes | P2 | encoded | DynamicPseudoClass |
| rec | `6-6-1-1-the-link-pseudo-classes-link-and-visited` | 6.6.1.1. The link pseudo-classes: :link and :visited | P2 | encoded | LinkPseudoClass |
| rec | `6-6-1-2-the-user-action-pseudo-classes-hover-active-and-focus` | 6.6.1.2. The user action pseudo-classes :hover, :active, and :focus | P2 | encoded | UserActionPseudoClass |
| rec | `6-6-2-the-target-pseudo-class-target` | 6.6.2. The target pseudo-class :target | P2 | encoded | TargetPseudoClass |
| rec | `6-6-3-the-language-pseudo-class-lang` | 6.6.3. The language pseudo-class :lang | P2 | encoded | LangPseudoClass, SelectorIdentifier |
| rec | `6-6-4-the-ui-element-states-pseudo-classes` | 6.6.4. The UI element states pseudo-classes | P2 | encoded | UiStatePseudoClass |
| rec | `6-6-4-1-the-enabled-and-disabled-pseudo-classes` | 6.6.4.1. The :enabled and :disabled pseudo-classes | P2 | encoded | EnabledState |
| rec | `6-6-4-2-the-checked-pseudo-class` | 6.6.4.2. The :checked pseudo-class | P2 | encoded | CheckedState |
| rec | `6-6-4-3-the-indeterminate-pseudo-class` | 6.6.4.3. The :indeterminate pseudo-class | P2 | encoded | IndeterminateState |
| rec | `6-6-5-structural-pseudo-classes` | 6.6.5. Structural pseudo-classes | P2 | encoded | StructuralPseudoClass |
| rec | `6-6-5-1-root-pseudo-class` | 6.6.5.1. :root pseudo-class | P2 | encoded | RootPseudoClass |
| rec | `6-6-5-2-nth-child-pseudo-class` | 6.6.5.2. :nth-child() pseudo-class | P2 | encoded | NthChild, AnPlusB |
| rec | `6-6-5-3-nth-last-child-pseudo-class` | 6.6.5.3. :nth-last-child() pseudo-class | P2 | encoded | NthLastChild |
| rec | `6-6-5-4-nth-of-type-pseudo-class` | 6.6.5.4. :nth-of-type() pseudo-class | P2 | encoded | NthOfType |
| rec | `6-6-5-5-nth-last-of-type-pseudo-class` | 6.6.5.5. :nth-last-of-type() pseudo-class | P2 | encoded | NthLastOfType |
| rec | `6-6-5-6-first-child-pseudo-class` | 6.6.5.6. :first-child pseudo-class | P2 | encoded | FirstChild |
| rec | `6-6-5-7-last-child-pseudo-class` | 6.6.5.7. :last-child pseudo-class | P2 | encoded | LastChild |
| rec | `6-6-5-8-first-of-type-pseudo-class` | 6.6.5.8. :first-of-type pseudo-class | P2 | encoded | FirstOfType |
| rec | `6-6-5-9-last-of-type-pseudo-class` | 6.6.5.9. :last-of-type pseudo-class | P2 | encoded | LastOfType |
| rec | `6-6-5-10-only-child-pseudo-class` | 6.6.5.10. :only-child pseudo-class | P2 | encoded | OnlyChild |
| rec | `6-6-5-11-only-of-type-pseudo-class` | 6.6.5.11. :only-of-type pseudo-class | P2 | encoded | OnlyOfType |
| rec | `6-6-5-12-empty-pseudo-class` | 6.6.5.12. :empty pseudo-class | P2 | encoded | EmptyPseudoClass |
| rec | `6-6-6-blank` | 6.6.6. Blank | P2 | recorded |  |
| rec | `6-6-7-the-negation-pseudo-class` | 6.6.7. The negation pseudo-class | P2 | encoded | Negation |
| rec | `7-pseudo-elements` | 7. Pseudo-elements | P2 | encoded | PseudoElement |
| rec | `7-1-the-first-line-pseudo-element` | 7.1. The ::first-line pseudo-element | P2 | encoded | PseudoElement |
| rec | `7-1-1-first-formatted-line-definition-in-css` | 7.1.1. First formatted line definition in CSS | P2 | recorded |  |
| rec | `7-2-the-first-letter-pseudo-element` | 7.2. The ::first-letter pseudo-element | P2 | encoded | PseudoElement |
| rec | `7-2-1-application-in-css` | 7.2.1. Application in CSS | P2 | recorded |  |
| rec | `7-3-blank` | 7.3. Blank | P2 | recorded |  |
| rec | `7-4-the-before-and-after-pseudo-elements` | 7.4. The ::before and ::after pseudo-elements | P2 | encoded | PseudoElement |
| rec | `8-combinators` | 8. Combinators | P2 | encoded | Combinator |
| rec | `8-1-descendant-combinator` | 8.1. Descendant combinator | P2 | encoded | Combinator |
| rec | `8-2-child-combinators` | 8.2. Child combinators | P2 | encoded | Combinator |
| rec | `8-3-sibling-combinators` | 8.3. Sibling combinators | P2 | recorded |  |
| rec | `8-3-1-next-sibling-combinator` | 8.3.1. Next-sibling combinator | P2 | encoded | Combinator |
| rec | `8-3-2-subsequent-sibling-combinator` | 8.3.2. Subsequent-sibling combinator | P2 | encoded | Combinator |
| rec | `9-calculating-a-selector-s-specificity` | 9. Calculating a selector's specificity | P2 | encoded | Specificity, CountsTowardA, CountsTowardB, CountsTowardC |
| rec | `10-the-grammar-of-selectors` | 10. The grammar of Selectors | P2 | recorded |  |
| rec | `10-1-grammar` | 10.1. Grammar | P2 | encoded | Production |
| rec | `10-2-lexical-scanner` | 10.2. Lexical scanner | P2 | recorded |  |
| rec | `11-profiles` | 11. Profiles | P2 | encoded | SelectorProfile |
| rec | `12-conformance-and-requirements` | 12. Conformance and requirements | P2 | encoded | UserAgent, InvalidSelector, UndeclaredPrefix, DeviceLimitation, Nonconformance, ProfileRequirement, Matching |
| rec | `13-tests` | 13. Tests | P2 | recorded |  |
| rec | `14-acknowledgements` | 14. Acknowledgements | P2 | recorded |  |
| rec | `15-1-normative-references` | 15.1. Normative References | P2 | recorded |  |
| rec | `15-2-informative-references` | 15.2. Informative References | P2 | recorded |  |
| rec | `15-3-changes` | 15.3. Changes | P2 | recorded |  |
| wd | `l4-abstract` | Abstract | P3 | recorded |  |
| wd | `sotd` | Status of this document | P3 | recorded |  |
| wd | `contents` | Table of Contents | P3 | recorded |  |
| wd | `placement` | 1.1. Module Interactions | P3 | recorded |  |
| wd | `overview` | 2. Selectors Overview | P3 | recorded |  |
| wd | `structure` | 3.1. Structure and Terminology | P3 | recorded |  |
| wd | `featureless-elements` | 3.2.1. Featureless Elements | P3 | recorded |  |
| wd | `scoping` | 3.3. Scoped Selectors | P3 | recorded |  |
| wd | `relative` | 3.4. Relative Selectors | P3 | recorded |  |
| wd | `pseudo-classes` | 3.5. Pseudo-classes | P3 | recorded |  |
| wd | `pseudo-element-syntax` | 3.6.1. Syntax | P3 | recorded |  |
| wd | `pseudo-element-attachment` | 3.6.2. Binding to the Document Tree | P3 | recorded |  |
| wd | `pseudo-element-states` | 3.6.3. Pseudo-classing Pseudo-elements | P3 | recorded |  |
| wd | `sub-pseudo-elements` | 3.6.4. Sub-pseudo-elements | P3 | recorded |  |
| wd | `pseudo-element-structure` | 3.6.5. Internal Structure | P3 | recorded |  |
| wd | `case-sensitive` | 3.7. Characters and case sensitivity | P3 | recorded |  |
| wd | `namespaces` | 3.8. Declaring Namespace Prefixes | P3 | recorded |  |
| wd | `invalid` | 3.9. Invalid Selectors and Error Handling | P3 | recorded |  |
| wd | `legacy-aliasing` | 3.10. Legacy Aliases | P3 | recorded |  |
| wd | `grouping` | 4.1. Selector Lists | P3 | recorded |  |
| wd | `matches` | 4.2. The Matches-Any Pseudo-class: :is() | P3 | recorded |  |
| wd | `negation` | 4.3. The Negation (Matches-None) Pseudo-class: :not() | P3 | recorded |  |
| wd | `zero-matches` | 4.4. The Specificity-adjustment Pseudo-class: :where() | P3 | recorded |  |
| wd | `relational` | 4.5. The Relational Pseudo-class: :has() | P3 | recorded |  |
| wd | `type-selectors` | 5.1. Type (tag name) selector | P3 | recorded |  |
| wd | `the-universal-selector` | 5.2. Universal selector | P3 | recorded |  |
| wd | `type-nmsp` | 5.3. Namespaces in Elemental Selectors | P3 | recorded |  |
| wd | `the-defined-pseudo` | 5.4. The Defined Pseudo-class: :defined | P3 | recorded |  |
| wd | `attribute-representation` | 6.1. Attribute presence and value selectors | P3 | recorded |  |
| wd | `attribute-substrings` | 6.2. Substring matching attribute selectors | P3 | recorded |  |
| wd | `attribute-case` | 6.3. Case-sensitivity | P3 | recorded |  |
| wd | `attrnmsp` | 6.4. Attribute selectors and namespaces | P3 | recorded |  |
| wd | `def-values` | 6.5. Default attribute values in DTDs | P3 | recorded |  |
| wd | `class-html` | 6.6. Class selectors | P3 | recorded |  |
| wd | `id-selectors` | 6.7. ID selectors | P3 | recorded |  |
| wd | `the-dir-pseudo` | 7.1. The Directionality Pseudo-class: :dir() | P3 | recorded |  |
| wd | `the-lang-pseudo` | 7.2. The Language Pseudo-class: :lang() | P3 | recorded |  |
| wd | `the-any-link-pseudo` | 8.1. The Hyperlink Pseudo-class: :any-link | P3 | recorded |  |
| wd | `link` | 8.2. The Link History Pseudo-classes: :link and :visited | P3 | recorded |  |
| wd | `the-target-pseudo` | 8.3. The Target Pseudo-class: :target | P3 | recorded |  |
| wd | `the-scope-pseudo` | 8.4. The Reference Element Pseudo-class: :scope | P3 | recorded |  |
| wd | `the-hover-pseudo` | 9.1. The Pointer Hover Pseudo-class: :hover | P3 | recorded |  |
| wd | `the-active-pseudo` | 9.2. The Activation Pseudo-class: :active | P3 | recorded |  |
| wd | `the-focus-pseudo` | 9.3. The Input Focus Pseudo-class: :focus | P3 | recorded |  |
| wd | `the-focus-visible-pseudo` | 9.4. The Focus-Indicated Pseudo-class: :focus-visible | P3 | recorded |  |
| wd | `the-focus-within-pseudo` | 9.5. The Focus Container Pseudo-class: :focus-within | P3 | recorded |  |
| wd | `video-state` | 10.1. Media Playback State: the :playing , :paused , and :seeking pseudo-classes | P3 | recorded |  |
| wd | `media-loading-state` | 10.2. Media Loading State: the :buffering and :stalled pseudo-classes | P3 | recorded |  |
| wd | `sound-state` | 10.3. Sound State: the :muted and :volume-locked pseudo-classes | P3 | recorded |  |
| wd | `open-state` | 11.1. Collapse State: the :open pseudo-class | P3 | recorded |  |
| wd | `popover-open-state` | 11.2. Popover State: the :popover-open pseudo-class | P3 | recorded |  |
| wd | `modal-state` | 11.3. Modal (Exclusive Interaction) State: the :modal pseudo-class | P3 | recorded |  |
| wd | `fullscreen-state` | 11.4. Fullscreen Presentation State: the :fullscreen pseudo-class | P3 | recorded |  |
| wd | `pip-state` | 11.5. Picture-in-Picture Presentation State: the :picture-in-picture pseudo-class | P3 | recorded |  |
| wd | `enableddisabled` | 12.1.1. The :enabled and :disabled Pseudo-classes | P3 | recorded |  |
| wd | `rw-pseudos` | 12.1.2. The Mutability Pseudo-classes: :read-only and :read-write | P3 | recorded |  |
| wd | `placeholder` | 12.1.3. The Placeholder-shown Pseudo-class: :placeholder-shown | P3 | recorded |  |
| wd | `autofill` | 12.1.4. The Automatic Input Pseudo-class: :autofill | P3 | recorded |  |
| wd | `the-default-pseudo` | 12.1.5. The Default-option Pseudo-class: :default | P3 | recorded |  |
| wd | `checked` | 12.2.1. The Selected-option Pseudo-classes: :checked , :unchecked , and :indeterminate | P3 | recorded |  |
| wd | `validity-pseudos` | 12.3.1. The Validity Pseudo-classes: :valid and :invalid | P3 | recorded |  |
| wd | `range-pseudos` | 12.3.2. The Range Pseudo-classes: :in-range and :out-of-range | P3 | recorded |  |
| wd | `opt-pseudos` | 12.3.3. The Optionality Pseudo-classes: :required and :optional | P3 | recorded |  |
| wd | `user-pseudos` | 12.3.4. The User-interaction Pseudo-classes: :user-valid and :user-invalid | P3 | recorded |  |
| wd | `the-root-pseudo` | 13.1. :root pseudo-class | P3 | recorded |  |
| wd | `the-empty-pseudo` | 13.2. :empty pseudo-class | P3 | recorded |  |
| wd | `the-nth-child-pseudo` | 13.3.1. :nth-child() pseudo-class | P3 | recorded |  |
| wd | `the-nth-last-child-pseudo` | 13.3.2. :nth-last-child() pseudo-class | P3 | recorded |  |
| wd | `the-first-child-pseudo` | 13.3.3. :first-child pseudo-class | P3 | recorded |  |
| wd | `the-last-child-pseudo` | 13.3.4. :last-child pseudo-class | P3 | recorded |  |
| wd | `the-only-child-pseudo` | 13.3.5. :only-child pseudo-class | P3 | recorded |  |
| wd | `the-nth-of-type-pseudo` | 13.4.1. :nth-of-type() pseudo-class | P3 | recorded |  |
| wd | `the-nth-last-of-type-pseudo` | 13.4.2. :nth-last-of-type() pseudo-class | P3 | recorded |  |
| wd | `the-first-of-type-pseudo` | 13.4.3. :first-of-type pseudo-class | P3 | recorded |  |
| wd | `the-last-of-type-pseudo` | 13.4.4. :last-of-type pseudo-class | P3 | recorded |  |
| wd | `the-only-of-type-pseudo` | 13.4.5. :only-of-type pseudo-class | P3 | recorded |  |
| wd | `descendant-combinators` | 14.1. Descendant combinator ( ) | P3 | recorded |  |
| wd | `child-combinators` | 14.2. Child combinator ( > ) | P3 | recorded |  |
| wd | `adjacent-sibling-combinators` | 14.3. Next-sibling combinator ( + ) | P3 | recorded |  |
| wd | `general-sibling-combinators` | 14.4. Subsequent-sibling combinator ( ~ ) | P3 | recorded |  |
| wd | `specificity-rules` | 15. Calculating a selector’s specificity | P3 | recorded |  |
| wd | `forgiving-selector` | 16.1. <forgiving-selector-list> and <forgiving-relative-selector-list> | P3 | recorded |  |
| wd | `parse-selector` | 17.1. Parse A Selector | P3 | recorded |  |
| wd | `parse-relative-selector` | 17.2. Parse A Relative Selector | P3 | recorded |  |
| wd | `match-against-element` | 17.3. Match a Selector Against an Element | P3 | recorded |  |
| wd | `match-against-pseudo-element` | 17.4. Match a Selector Against a Pseudo-element | P3 | recorded |  |
| wd | `match-against-tree` | 17.5. Match a Selector Against a Tree | P3 | recorded |  |
| wd | `dom-mapping` | Appendix A: Guidance on Mapping Source Documents & Data to an Element Tree | P3 | recorded |  |
| wd | `compat` | Appendix B: Obsolete but Required -webkit- Parsing Quirks for Web Compat | P3 | recorded |  |
| wd | `visited-privacy` | Appendix C: Example Privacy-Preserving :visited Restrictions | P3 | recorded |  |
| wd | `changes-2022-11` | 18.1. Changes since the 11 November 2022 Working Draft | P3 | recorded |  |
| wd | `changes-2022-05` | 18.2. Changes since the 7 May 2022 Working Draft | P3 | recorded |  |
| wd | `changes-2018-11` | 18.3. Changes since the 21 November 2018 Working Draft | P3 | recorded |  |
| wd | `changes-2018-02` | 18.4. Changes since the 2 February 2018 Working Draft | P3 | recorded |  |
| wd | `changes-2013` | 18.5. Changes since the 2 May 2013 Working Draft | P3 | recorded |  |
| wd | `changes-2012` | 18.6. Changes since the 23 August 2012 Working Draft | P3 | recorded |  |
| wd | `changes-2011` | 18.7. Changes since the 29 September 2011 Working Draft | P3 | recorded |  |
| wd | `changes-level-3` | 18.8. Changes Since Level 3 | P3 | recorded |  |
| wd | `acknowledgements` | 19. Acknowledgements | P3 | recorded |  |
| wd | `privacy` | Privacy Considerations | P3 | recorded |  |
| wd | `security` | Security Considerations | P3 | recorded |  |
| wd | `w3c-conventions` | Document conventions | P3 | recorded |  |
| wd | `w3c-conformance-classes` | Conformance classes | P3 | recorded |  |
| wd | `w3c-conform-future-proofing` | Implementations of Unstable and Proprietary Features | P3 | recorded |  |
| wd | `w3c-testing` | Non-experimental implementations | P3 | recorded |  |
| wd | `index-defined-here` | Terms defined by this specification | P3 | recorded |  |
| wd | `index-defined-elsewhere` | Terms defined by reference | P3 | recorded |  |
| wd | `normative` | Normative References | P3 | recorded |  |
| wd | `informative` | Informative References | P3 | recorded |  |
| wd | `issues-index` | Issues Index | P3 | recorded |  |
