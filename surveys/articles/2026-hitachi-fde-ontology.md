**English** | [日本語](2026-hitachi-fde-ontology.ja.md)

# How Hitachi FDEs use prototypes to decide what an AI agent’s ontology should capture

## Overview

[Kazuhito Go’s talk](https://speakerdeck.com/kazuhitogo/hitachi-it-yuzakai-to-fde-no-genzaichi-upcjpaa00050899) at the Hitachi IT users meeting on November 19, 2026 was posted on November 29. Go recommends starting with source material and an LLM prototype to discover which inferences users repeatedly need. Those findings guide the choice of concepts and relationships to formalize.

### Is katsuo a category or an example?

For a dish finder, the example treats katsuo as an instance of the mackerel family and that family as a subclass of fish. A reasoner can infer that katsuo is a fish. With a separate ingredient link from tataki to katsuo, a search for dishes containing fish can retrieve tataki.

For a seasonal guide, the colloquial term katsuo might instead group several kinds of fish, each with its own fishing season. A taxonomy alone leaves out seasonal differences and local fishing practices in Tosa. Keeping the source material available lets users ask questions beyond the chosen relationships.

### What the prototype tests

In Go’s account of Hitachi’s approach, a forward deployed engineer shows users working prototypes to narrow requirements. The systems integration team then builds for safe operation. One practical connection to the [Google Cloud Japan FDE account](2026-google-cloud-japan-fde.md) is to turn questions and expected answers from prototyping into an evaluation set for handover.

## Six practical steps

1. Collect questions users faced in real decisions.
2. Prototype with source material and an LLM, then ask users how they judged the answers.
3. Separate recurring relationships from details best retrieved from source documents.
4. Decide whether a term denotes an instance or a class for each use case.
5. Pair an expected inference with a case where the evidence is insufficient.
6. Hand over evaluation questions, sources and responsibility for maintaining relationships.

## Sources and scope

Added 2026-12-31 JST. Consulted slides numbered 7–19, 23–28 and 33–39 and [W3C RDF Schema 1.1](https://www.w3.org/TR/rdf-schema/#ch_subclassof). The live demonstration was not verified. The deck does not quantify effects on accuracy or development effort.

[Topic index](README.md)
