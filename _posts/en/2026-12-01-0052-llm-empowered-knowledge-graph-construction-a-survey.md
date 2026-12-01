---
layout: post
title: "[Paper Review] LLM-empowered knowledge graph construction: A survey"
date: 2026-12-01 10:04:35 +0900
description: "A survey of how LLMs design schemas, extract facts, and reconcile knowledge graphs, with a closer look at where each approach needs evidence and validation."
tags: [knowledge-graph, llm, ontology, information-extraction, entity-alignment]
categories: paper-review
giscus_comments: false
bibliography: papers.bib
toc:
  beginning: true
lang: en
permalink: /en/papers/0052-llm-empowered-knowledge-graph-construction-a-survey/
ko_url: /papers/0052-llm-empowered-knowledge-graph-construction-a-survey/
---

{% include lang_toggle.html %}

## Metadata

| Field | Value |
|-------|-------|
| Authors | Haonan Bian (Xidian University) |
| Venue | ICAIS 2025 |
| arXiv | [2510.20345v1](https://arxiv.org/abs/2510.20345v1) |
| <span style="white-space: nowrap">Review date</span> | 2026-12-01 |

## TL;DR

- Bian groups LLM-assisted graph construction by task. Ontology engineering defines what can be represented, extraction proposes claims, and fusion reconciles the resulting graphs.
- An extraction schema can stay fixed, provide document-specific subsets, or change at runtime. Open extraction can also defer relation naming until after claims have been collected.
- Fusion resolves whether two predicates mean the same thing and whether two names point to the same entity. A wrong merge can make affected queries return coherent-looking but false answers.
- This is a narrative survey of representative systems. It connects graph construction to reasoning, temporal agent memory, multimodal data, and applications beyond retrieval. Reported results belong to the individual papers and their evaluation settings.

## Introduction

Suppose a research profile says that Mina Park is affiliated with Northbridge University. A program from the same year lists her under “Northbridge Univ.” A third document mentions Northbridge University Press. A graph builder has to decide what the affiliation means, which words in each document support it, and whether the organizations named in those documents refer to the same thing. A well-formed triple answers only part of that problem.

This fictional example runs throughout the review. We will represent the first record with a `Researcher` node for Mina Park, an `Organization` node for Northbridge University, and an `affiliatedWith` edge. A source record and a time qualifier make the claim auditable later. The two university names are plausible aliases, while Northbridge University Press is a distinct publisher. An affiliation can describe several kinds of connection, so the source sentence supports the broader relation and leaves employment undetermined.

Bian’s survey uses the longstanding division between ontology engineering, knowledge extraction, and knowledge fusion to explain where LLMs can help. The different jobs often use the same model. An LLM can propose a vocabulary, read documents against it, and compare candidate matches. Its fluency can make all three outputs look equally credible even when only one has been checked. Following the boundaries between the jobs helps locate the evidence each output needs. [Bian, arXiv v1](https://arxiv.org/abs/2510.20345v1)

{% include figure.liquid loading="eager"
   path="assets/img/papers/0052-llm-empowered-knowledge-graph-construction-a-survey/construction-flow-en.png"
   class="img-fluid d-block mx-auto"
   max-width="620px"
   alt="A defined affiliation relation guides extraction of Mina Park’s affiliation. Fusion merges the university alias and keeps the press separate."
   caption="Figure 1. Ontology design, knowledge extraction, and entity fusion in the fictional affiliation example"
   zoomable=true %}

## Key Contributions

- **A three-stage taxonomy.** The survey traces how LLM-based methods build on expert ontology design, rule-based and learned extraction, and lexical or embedding-based alignment.
- **Two perspectives on schema construction.** One starts from requirements or domain descriptions and aims at a formal model. The other starts from instance-rich data and builds structure that can support applications such as LLM grounding.
- **A comparison of extraction and fusion designs.** The extraction discussion distinguishes fixed, adaptive, and open settings. The fusion discussion separates schema, instance, and integrated approaches.
- **Four directions for downstream use.** The survey connects the quality of the constructed graph to LLM reasoning, evolving memory, multimodal knowledge, and applications that use the graph during decisions.

## Related Work / Background

### Ontology constraints and instance assertions

A knowledge graph represents entities and their relationships. An ontology describes the types and properties that give those relationships a common meaning. A terminology layer, often called the TBox, might define `Researcher`, `Organization`, and `affiliatedWith`. An assertion layer, often called the ABox, then records that Mina Park is a researcher and supplies her particular affiliation. A formal ontology can express axioms about these concepts, while a simpler application schema may supply a type vocabulary and an output contract.

Before LLMs, expert-driven ontology engineering drew on formal tools such as Protégé and methodologies such as METHONTOLOGY. Ontology learning sought to derive part of the conceptual model from a corpus. Extraction evolved from pattern matching toward supervised sequence models and contextual encoders. Fusion likewise moved from labels and graph neighborhoods toward learned representations. LLMs add a natural language interface to each task, allowing a pipeline to consult a description of an affiliation or explain why two names appear to match. An ontology must still express the application’s intended distinctions, and the graph still needs evidence for its assertions. [Bian, §2](https://arxiv.org/pdf/2510.20345v1)

## Method / Architecture

### 1. Competency questions and corpus-driven ontology design

In the survey’s top-down family, the main objective is a formal domain model. A competency question (CQ) specifies a question the resulting ontology should support. “Which university was Mina Park affiliated with during a particular year?” calls for a person type, an institution type, an affiliation property, and some way to qualify time. The team can check whether the ontology can express a query for the CQ and whether representative records allow it to return the intended answers. CQbyCQ explores building ontologies from such questions. Ontogenia adds metacognitive prompting and ontology design patterns. The generated vocabulary and axioms are candidates for expert review. [CQbyCQ](https://2025.eswc-conferences.org/wp-content/uploads/2024/04/146640137.pdf), [Ontogenia](https://link.springer.com/chapter/10.1007/978-3-031-78952-6_38)

The survey also places corpus-driven approaches under top-down ontology construction when they aim to produce a formal model. An LLM can start from prose about a domain and propose classes, relations, or axioms. NeOn-GPT, for example, incorporates ontology reuse into a prompting pipeline. A corpus supplies terms and recurring relationships, while a modeler decides what the ontology needs to distinguish. Frequent mentions of publication affiliations may justify an affiliation property. They leave questions such as whether its target can include a research consortium, and whether it needs a start and an end date. [Bian, §3.1.2](https://arxiv.org/pdf/2510.20345v1), [NeOn-GPT](https://link.springer.com/chapter/10.1007/978-3-031-78952-6_4)

### 2. Instance graphs and bottom-up schema induction

The bottom-up discussion starts from documents and the instance-level structure that can be extracted from them. EDC separates open extraction from a definition step that gives predicates explicit meanings and a canonicalization step that maps them to a common schema. It can use a target schema or canonicalize within the extracted inventory. AutoSchemaKG extracts entity and event relations and assigns types as part of corpus-scale graph construction. In this setting, recurring evidence can suggest that “lists an affiliation with” and “is affiliated with” belong to a common category. A narrower phrase such as “holds a faculty appointment at” still warrants its own definition. [EDC](https://aclanthology.org/2024.emnlp-main.548/), [AutoSchemaKG](https://arxiv.org/abs/2505.23628)

The survey places both GraphRAG and OntoRAG in this family. Edge et al.’s GraphRAG extracts a graph from source text, detects communities, and prepares prose summaries for query-focused generation. OntoRAG builds a graph from documents about electrical protection relays and uses clustering and community detection to derive an ontology of that domain. The resulting concepts and relationships are used to organize retrieval. The two examples show how similar graph operations can produce prose summaries or an explicit domain structure. [GraphRAG](https://arxiv.org/abs/2404.16130), [OntoRAG](https://arxiv.org/abs/2506.00664)

### 3. Fixed, selected, and adaptive extraction schemas

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0052-llm-empowered-knowledge-graph-construction-a-survey/schema-routes-en.png"
   class="img-fluid"
   alt="Fixed, selected, and runtime schemas guide extraction. Open extraction starts without a relation inventory and can add canonicalization or schema induction later."
   caption="Figure 2. Schema timing in fixed, selected, adaptive, and open extraction"
   zoomable=true %}

In a fixed-schema pipeline, extraction sees a predefined inventory of types and predicates. The inventory can be hand-built or generated at an earlier stage. Kommineni et al., for example, generate a TBox and then use it to guide instance population. A selected-schema pipeline chooses a relevant slice of a larger inventory for each input. ODKE+ uses ontology snippets to help guide extraction for particular entities. Selecting a useful set of predicates keeps the prompt focused, while omissions in that selection can hide valid facts from the model. [Kommineni et al.](https://ceur-ws.org/Vol-3874/paper2.pdf), [ODKE+](https://arxiv.org/abs/2509.04696)

AdaKGC allows the extraction schema supplied at evaluation to change. Its schema-enriched prefix instructor encodes the supplied structure. Schema-conditioned dynamic decoding restricts which type labels the model can generate. A pipeline can introduce a newly specified relation for a later extraction pass without retraining the extractor for that schema. The upstream source of the new relation is a separate decision. The term *adaptive schema* can therefore refer to adapting an extractor to a provided schema or, in work such as AutoSchemaKG, inducing schema elements from the data. [AdaKGC](https://arxiv.org/abs/2305.08703), [AutoSchemaKG](https://arxiv.org/abs/2505.23628)

### 4. Open extraction and structured generation

Open information extraction (OIE) collects relationships without requiring a predefined relation inventory. In EDC’s first stage, a model produces natural-language triples from the input. It could express Mina Park’s affiliation with a predicate such as “lists as an affiliation.” Defining the relation and canonicalizing it become explicit later steps. Keeping the supporting passage at extraction time is especially valuable, since a later normalization decision can otherwise erase the wording that limited the original claim. [EDC](https://aclanthology.org/2024.emnlp-main.548/)

A generative extractor can still have a structured procedure or output format. KGGen prompts separately for entities and their relationships, then aggregates and clusters the resulting graphs. These instructions give the model a predictable shape for results while leaving relation discovery open. The survey groups other prompted methods under schema-free extraction, although their original setups vary. Nie et al. inject a predefined ontology in their construction workflow, and ChatIE’s zero-shot evaluations receive target entity or relation types. Whether target labels are available to the model gives a clearer comparison than the prompting format alone. [KGGen](https://arxiv.org/abs/2502.09956v1), [Nie et al.](https://vldb.org/workshops/2024/proceedings/LLM%2BKG/LLM%2BKG-4.pdf), [ChatIE](https://arxiv.org/html/2302.10205v2)

### 5. Schema, entity, and hybrid fusion

Schema-level fusion reconciles concepts and predicates. Two datasets may use different labels for affiliation or the same label with different meanings. EDC’s definition and canonicalization steps give a matcher access to semantic descriptions in addition to labels. Bian also discusses LKD-KGC, a domain-specific approach that consolidates candidate entity types. A useful check is whether the mapped predicates support the same queries and preserve distinctions such as affiliation versus employment. [Bian, §5.1](https://arxiv.org/pdf/2510.20345v1), [LKD-KGC](https://arxiv.org/abs/2505.24163)

Instance-level fusion answers a question about identity. Evidence for merging “Northbridge Univ.” with “Northbridge University” could include a shared website or an institutional identifier. The name “Northbridge University Press” also scores highly on string similarity, so descriptions, types, and identifiers matter for keeping the publisher distinct. LLM-Align reasons over candidate entities from different graphs. Bian also discusses EntGPT here. EntGPT’s original task is entity linking, mapping a mention in context to a knowledge-base entity. Both tasks use contextual disambiguation, but they start from different inputs and require different evaluation labels. [LLM-Align](https://arxiv.org/abs/2412.04690), [EntGPT](https://arxiv.org/abs/2402.06738)

Hybrid workflows integrate multiple reconciliation steps. KARMA distributes graph enrichment and checking among specialized LLM agents. ODKE+ uses ontology guidance, checks that assertions are supported by their source passages, and ranks competing candidates using corroboration signals. Graphusion generates a fused graph from text and locally extracted knowledge and can propose additional links. A proposed link requires its own evidentiary status. A downstream query about documented affiliations should be able to retrieve asserted edges with supporting passages, while a discovery interface could also surface plausible inferred edges for inspection. [KARMA](https://arxiv.org/abs/2502.06472), [ODKE+](https://arxiv.org/abs/2509.04696), [Graphusion](https://arxiv.org/abs/2407.10794)

## Evaluation Objectives / Metrics

### Semantic validity, evidence coverage, and identity accuracy

The surveyed tasks call for different tests. A generated ontology can be tested against CQs and checked for logical consistency. Extraction can be evaluated for precision and recall against annotated relations, with a declared policy for equivalent paraphrases. Fusion can be evaluated against known matches, ideally with near-duplicate names that point to distinct entities. If the graph supports a downstream system, an additional evaluation can measure whether retrieving and reasoning over it improves answers. A correct downstream answer can coexist with an invalid edge in the retrieval trace, and high triple-level precision says little about corpus coverage.

EDC’s evaluation illustrates how the choice changes within a single workflow. Zhang and Soh compare triplets against reference data when a target schema is supplied. In the open setting, the authors examine whether the resulting triplets remain correct, how many relation types the graph uses, and how semantically redundant those types are. The latter setup measures the quality of the induced vocabulary alongside the extracted assertions. [EDC, §4](https://arxiv.org/html/2404.03868v2)

## Evaluation Data and Pipeline

### Individual datasets and comparison boundaries

Bian organizes the discussion around representative studies and their methods. The survey presents no common training run, benchmark cohort, or ablation. Its examples cover different domains and access conditions, from formal ontology requirements to unstructured open text. A relation extractor operating with a schema and an extractor asked to discover predicates have access to different information at inference time. Each result is therefore interpretable within its source paper’s inputs, output contract, and evaluation setup.

KGGen v1 introduces MINE (Measure of Information in Nodes and Edges), an evaluation built from 100 LLM-generated articles with 15 vetted source facts per article. The evaluator retrieves a subgraph for a source fact and asks an LLM judge whether that fact can be inferred from the retrieved evidence. This setup makes graph construction and evidence retrieval jointly relevant to the score. Wrong or missing edges can cause failure, and facts represented far from the retrieved entities can also be missed. [KGGen v1, §4](https://arxiv.org/html/2502.09956v1)

## Survey Findings

### Reusable stages and retrieval-conditioned coverage

One survey finding is that the three stages increasingly share information. An extraction pass can reveal missing schema types, a predicate definition can improve canonicalization, and instance evidence can resolve ambiguous names. Systems such as EDC show how open extraction and schema alignment can coexist in one workflow. Sharing work between stages also creates a feedback path for errors. If an early extractor assigns Northbridge University Press the wrong type, that assignment can later encourage an apparently consistent merge with the university.

In KGGen’s v1 MINE evaluation, Figure 3 reports 66.07% for KGGen, 47.80% for GraphRAG, and 29.84% for OpenIE. Those figures measure the proportion of reference facts recoverable from the retrieved material under that paper’s setup and judge. The reported comparison covers synthetic articles and one retrieval workflow. Precision of all graph edges and performance on other question-answering tasks require separate evidence. [KGGen v1, Figure 3](https://arxiv.org/html/2502.09956v1#S5.F3)

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0052-llm-empowered-knowledge-graph-construction-a-survey/mine-scores-en.png"
   class="img-fluid"
   alt="Mean MINE fact recovery, KGGen 66.07%, GraphRAG 47.80%, and OpenIE 29.84%. The horizontal scale runs from 0% to 100%."
   caption="Figure 3. Mean fact recovery (%) across 100 articles in KGGen v1’s MINE evaluation"
   zoomable=true %}

### Graph-based reasoning and dynamic agent memory

The survey first looks toward graph-guided LLM reasoning. Retrieving connected evidence gives a model a path to inspect and revise as the question develops. GraphRAG illustrates graph-based retrieval and synthesis, and the survey cites step-by-step graph retrieval as a direction for more explicit reasoning. A path in the graph records relationships that can support a derivation. Its validity depends on the provenance and meaning of each edge, especially when a system includes inferred links. [GraphRAG](https://arxiv.org/abs/2404.16130), [Graph-Augmented Reasoning](https://arxiv.org/abs/2503.01642)

The second direction is durable agent memory. Zep distinguishes when a fact was valid in the world from when its record was created or expired in the system. A-MEM uses linked notes with contextual metadata that can be refined as new information arrives. If Mina Park joins a second institution, a memory system must be able to distinguish a new current affiliation, an ended affiliation, and two affiliations that overlap. Preserving the two timelines helps keep previous answers interpretable after updates. [Zep, §2.2.3](https://arxiv.org/html/2501.13956v1), [A-MEM](https://arxiv.org/abs/2502.12110)

### Multimodal construction and applications beyond retrieval

The third direction integrates evidence from modalities such as text and images. Bian highlights VaLiK’s visual-to-language pipeline and cross-modal verification. An image can supply context for identifying an organization, while a caption or nearby document can help determine what that organization is. A university logo on a publisher’s page might indicate association. Entity identity still calls for stronger evidence. [VaLiK](https://arxiv.org/abs/2503.12972)

The fourth direction uses the graph as structured state during querying, planning, or decision-making. Bian discusses explainable recommendation and domain-specific predictive modeling as examples. In these settings, the graph can make the evidence behind a candidate action inspectable. The more downstream decisions depend on it, the more important it becomes to distinguish a documented claim from an inferred link or an uncertain identity match. [Bian, §6.4](https://arxiv.org/pdf/2510.20345v1)

## Analysis / Tradeoffs

### Schema control and deferred normalization

The four routes in Figure 2 differ in when they commit to a vocabulary. That choice determines where to check for missed facts and inconsistent labels.

A stable vocabulary makes recurring queries and audits easier. An open pass is valuable when a corpus contains relationships the team has yet to name. Combining them can preserve both uses. A pipeline can hold new relations as candidates, keep the source spans, and promote a proposed relation once its definition and query behavior have been reviewed. Changes to fact validity or entity identity deserve the same care, since merging records can make a correction expensive later.

## Limitations and Critical Assessment

### Literature selection and strength of comparisons

The survey leaves its search queries, inclusion criteria, and screening procedure unspecified. Its taxonomy is a guide to representative methods, with limited evidence for how completely those categories cover the literature or how much performance has improved across them. Several cited systems also span more than one stage. EDC combines open extraction and canonicalization within a single workflow. For implementation decisions, the papers are most informative when read in terms of precise inputs, outputs, and evidence checks.

### Provenance, reversibility, and graph updates

An integrated pipeline can make it difficult to identify the step responsible for a false answer. A useful diagnostic keeps the source passages and extraction outputs available alongside the canonical relation and entity identifiers. After a mistaken merge, this makes it possible to split the publisher and university and reassign claims to their supporting records. It also lets a later reviewer inspect whether an affiliation date came from an explicit interval, a document timestamp, or an inference. These distinctions matter more as an application moves from building a static graph to relying on a maintained one.

## Takeaways

- Ontology engineering defines the intended model, extraction gathers candidate assertions, and fusion resolves meaning and identity across records.
- A schema can be available up front, selected for each input, supplied at runtime, or induced later. The decision changes what the extractor can express and what the pipeline must verify downstream.
- Relation normalization and entity alignment need different evidence. Keeping the original passages and dates makes both decisions auditable.
- Graph reasoning and agent memory depend on the status of each edge, including whether it was observed, inferred, revised, or valid only during a particular period.

## References

- Haonan Bian, *LLM-empowered knowledge graph construction: A survey*. [arXiv v1](https://arxiv.org/abs/2510.20345v1), [source PDF and taxonomy figure](https://arxiv.org/pdf/2510.20345v1), [arXiv DOI](https://doi.org/10.48550/arXiv.2510.20345)
- Figure 1 illustrates the fictional affiliation example. Figure 2 compares extraction approaches from Bian’s Section 4 and the cited papers.
- Data for Figure 3. [KGGen v1, Figure 3](https://arxiv.org/html/2502.09956v1#S5.F3).
- [ICAIS 2025 acceptance record](https://airaxiv.com/papers/view/2510.0014/).

## Further Reading

- **[Navigating Ontology Development with Large Language Models](https://2025.eswc-conferences.org/wp-content/uploads/2024/04/146640137.pdf)** (Saeedizade & Blomqvist, 2024). A requirements-driven study of constructing ontologies from competency questions.
- **[Extract, Define, Canonicalize: An LLM-based Framework for Knowledge Graph Construction](https://aclanthology.org/2024.emnlp-main.548/)** (Zhang & Soh, EMNLP 2024). Open extraction followed by explicit predicate definitions and canonicalization.
- **[AutoSchemaKG: Autonomous Knowledge Graph Construction through Dynamic Schema Induction from Web-Scale Corpora](https://arxiv.org/abs/2505.23628)** (Bai et al., 2025). Entity and event extraction with corpus-driven schema induction.
- **[KGGen: Extracting Knowledge Graphs from Plain Text with Language Models](https://arxiv.org/abs/2502.09956v1)** (Mo et al., 2025). Staged extraction, graph aggregation, and clustering, with the MINE coverage evaluation.
- **[Zep: A Temporal Knowledge Graph Architecture for Agent Memory](https://arxiv.org/abs/2501.13956)** (Rasmussen et al., 2025). Time-aware graph updates and retrieval for long-running agent interactions.
