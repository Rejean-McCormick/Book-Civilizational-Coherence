# 03 — Language and Multilingualism

[Contents](../README.md)

## Separating meaning from expression

Access to science and technology should not require prior mastery of a dominant language. A common semantic representation can be realized in multiple linguistic forms. Words are not the concepts themselves: several words can designate one concept, and a single word can have multiple meanings.

## Multilingual semantic dictionary

The program envisages a lexicon built from Wikidata and enriched by other sources, contributors and AI. Synonyms, local variants, specialized uses and lexical gaps must be distinguished. An English fallback can serve as a temporary solution when a local realization is missing; it must be identified as such rather than presented as an exact equivalent.

A discussion space within Konnaxion could enable speakers and specialists to propose, compare and recognize terminological choices. Communities must retain the ability to maintain their own variants. Lexical validation authority need not be the same as scientific knowledge validation authority.

## SemantiK, GF and Wordbench

Grammatical Framework (GF) separates abstract syntax from its concrete realizations in different languages. Wordbench contributes to the development and qualification of grammatical resources; SemantiK Architect and its runtime environment handle linguistic realization.

The target chain distinguishes meaning identification, lexical selection, grammar and generation. Once resources have been compiled and distributed, their deterministic use can reduce the need to repeatedly call a remote AI service. Actual coverage depends on the languages and resources available.

## Uses and safeguards

- A school can use the same corpus in multiple languages.
- A community can enrich the technical vocabulary of its language.
- A technical document can be realized in different languages from a common source.
- A multilingual medical report is a high-value scenario, but requires specialist validation, data protection and human fidelity checks.

Success is measured not against theoretical perfection but against existing language barriers. Missing exact equivalents, ambiguity, irony and cultural variation remain real challenges. Speaker testing, visible fallbacks and domain-specific evaluations can measure progress.

## Non-equivalence as information

The language layer should preserve alternative mappings and unresolved meanings rather than forcing a single lexical realization. SenTient's intended ambiguity-preservation role is distinct from SemantiK Architect's deterministic realization. A fallback can help access but should be marked, reviewable and replaceable by local speakers. The relevant comparison is access, accuracy and comprehension in the actual target language, not a claim of flawless universal translation.

See the [multilingual school scenario](../../../scenarios/education/SCN-EDU-001-nain-remote-multilingual-school.md) and [healthcare scenario](../../../scenarios/healthcare/SCN-HEALTH-001-multilingual-hospital.md).

[Next: education](04-education.md)
