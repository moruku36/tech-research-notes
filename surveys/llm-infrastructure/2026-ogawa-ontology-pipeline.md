**English** | [日本語](2026-ogawa-ontology-pipeline.ja.md)

# Where to start with the Ontology Pipeline

## Overview

- **Agree on meaning first.** Kohei Ogawa’s reading guide traces Jessica Talisman’s method to library and information science. The book and its companion Studio organize the work into six stages. Controlled vocabulary establishes terms and definitions, metadata schema specifies how to describe resources, taxonomy adds hierarchy, and a thesaurus adds associative links and vocabulary mappings. The ontology adds classes, properties, and formal axioms. The knowledge graph brings those artifacts together with data that can be queried. [Deck, slides 2, 7–8 and 47](https://speakerdeck.com/shisyu_gaku/ha-doko-kara-tsukuri-hajimeru-no-ka-2) · [Author’s Studio guide](https://www.ontologypipeline.com/studio)
- **Define the questions the graph must answer.** Ogawa’s illustrative customer example gives distinct meanings and identifiers to the sales and accounting uses of the same word. That distinction matters before deciding whether a query needs synonyms, a hierarchy, or reasoning over contracts and roles. The author recommends using AI to propose terms and flag inconsistencies, with people accountable for definitions and modeling decisions. [Deck, slides 16 and 49](https://speakerdeck.com/shisyu_gaku/ha-doko-kara-tsukuri-hajimeru-no-ka-2) · [Talisman’s discussion of governance](https://jessicatalisman.substack.com/p/the-ontology-pipeline-refreshed)
- **The walkthrough.** Ogawa adds one term to an existing Studio example and retrieves its parent concept and scheme with SPARQL. Slide 74 reports one result row from 968 triples after the addition, compared with 961 triples before it. This illustrates how an authored term becomes queryable in that example. The deck also reports that some incomplete entries did not block access to the final stage, so stage completion alone gives limited assurance about data quality. [Deck, slides 68–74](https://speakerdeck.com/shisyu_gaku/ha-doko-kara-tsukuri-hajimeru-no-ka-2) · [Ontology Pipeline Studio](https://jesstalisman-ia.github.io/ontology-pipeline/)

## Six practical points

- Pick a business question with a definite answer and identify the systems that supply the evidence.
- Record the preferred label, alternative labels, identifier, definition, and owner for each concept in scope.
- Map source fields to a shared metadata schema and review apparently equivalent terms with their owners.
- Use SKOS for vocabulary navigation and define explicit class axioms when the application needs class-based inference.
- Test expected query answers and SHACL validation separately. Record which failures each test catches.
- Version definitions and record when facts such as role assignments were valid so an agent can distinguish current from historical context.

## What the demonstrations establish

The deck’s six stages are a design method, and the Studio illustrates its dependencies. For an application that only needs consistent labels and navigation, evaluate whether a controlled vocabulary and taxonomy meet the requirement before adding more formal modeling. W3C defines `skos:broader` as a link between concepts. Class inheritance needs an explicit axiom, and SHACL validates data against specified shapes. The slide on agent memory applies the design to facts with a source, owner, and validity period. Encoding an approval requirement describes a policy that the execution system still has to enforce. [SKOS Reference](https://www.w3.org/TR/skos-reference/) · [OWL 2 Primer](https://www.w3.org/TR/owl2-primer/) · [SHACL](https://www.w3.org/TR/shacl/) · [Deck, slide 54](https://speakerdeck.com/shisyu_gaku/ha-doko-kara-tsukuri-hajimeru-no-ka-2)

## Sources and verification scope

- Kohei Ogawa, [Speaker Deck reading guide](https://speakerdeck.com/shisyu_gaku/ha-doko-kara-tsukuri-hajimeru-no-ka-2), published 2026-12-14. Reviewed the public transcript for all 80 slides and cross-checked the examples with [Ogawa’s Zenn review](https://zenn.dev/shisyu_gaku/articles/1a0b070ac5cd00) and the [Studio’s public interface text](https://jesstalisman-ia.github.io/ontology-pipeline/) on 2026-12-14 JST.
- Jessica Talisman, [*Ontology Pipeline: A Framework for Knowledge Engineering*](https://technicspub.com/ontology-pipeline/), Technics Publications, 2026. Checked the publisher’s overview, the author’s public material, and the W3C specifications above. The full book was outside the reading scope. The Studio steps were not replayed, and the deck does not establish production gains in retrieval quality, answer accuracy, or operating cost.

## Related notes

- [AWS re:Invent 2026 on data foundations for agents](2026-aws-reinvent-agent-data-foundation.md)
- [Hatchery on event logs for agent memory](2026-hatchery-agent-memory-event-logs.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
