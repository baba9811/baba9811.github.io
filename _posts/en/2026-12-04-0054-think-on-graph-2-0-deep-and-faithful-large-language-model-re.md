---
layout: post
title: "[Paper Review] Think-on-Graph 2.0: Deep and Faithful Large Language Model Reasoning with Knowledge-guided Retrieval Augmented Generation"
date: 2026-12-04 10:32:12 +0900
description: "How Think-on-Graph 2.0 follows graph links to documents and uses the retrieved text to choose its next graph hop."
tags: [knowledge-graph, rag, multi-hop-reasoning, question-answering, llm]
categories: paper-review
giscus_comments: false
bibliography: papers.bib
toc:
  beginning: true
lang: en
permalink: /en/papers/0054-think-on-graph-2-0-deep-and-faithful-large-language-model-re/
ko_url: /papers/0054-think-on-graph-2-0-deep-and-faithful-large-language-model-re/
---

{% include lang_toggle.html %}

## Metadata

| Field | Value |
|-------|-------|
| Authors | Shengjie Ma et al. (8 authors, IDEA Research · Renmin University of China · CUHK · HKUST) |
| Venue | ICLR · 2025 |
| arXiv | [2407.10805v7](https://arxiv.org/abs/2407.10805v7) |
| Code | [DataArcTech/ToG-2](https://github.com/DataArcTech/ToG-2) |
| Data | Six public knowledge-intensive benchmarks and ToG-FinQA, a Chinese financial QA dataset |
| <span style="white-space: nowrap">Review date</span> | 2026-12-04 |

## TL;DR

- Think-on-Graph 2.0 (ToG-2) uses graph edges to decide which documents to read, then ranks those documents to decide where to look in the graph next.
- With GPT-3.5-turbo, ToG-2 reaches 42.9% exact match on AdvHotpotQA. The original ToG reaches 26.3% and the published six-shot CoK result is 35.4%.
- ToG-2 reaches 34.0% on 97 questions over Chinese financial statements. The gain is less uniform for fact verification. The original ToG scores 93.8% on Creak, compared with 93.5% for ToG-2.
- The experiments report answer accuracy separately from a small audit of retrieval traces. The traces show where evidence came from and can expose gaps between the evidence and the answer.

## Introduction

A question about Craig Virgin's Illinois high-school cross-country record asks for the birthplace of a runner who came close to breaking it. The question identifies the record holder, and the answer concerns someone else. Searching for the words in the question can quickly turn up Virgin's biography. A fuller search has to identify a second runner, establish that the runner came close to the record, and find a source for the birthplace.

In the paper's example, a graph search routes from Illinois through Carl Sandburg High School to Lukas Verzbicas. The linked text supplies the detail about his time and gives his birthplace as Kaunas, Lithuania. The search changes shape once the runner's name is available. A passage that was peripheral to the original wording becomes essential to the answer. [Figure 1](https://arxiv.org/html/2407.10805v7#S1.F1)

{% include figure.liquid loading="eager"
   url="https://arxiv.org/html/2407.10805v7/fig_1.png"
   avoid_scaling=true
   class="img-fluid"
   alt="Four retrieval strategies for a question about a cross-country runner's birthplace, contrasting separate text and graph searches with the alternating ToG-2 search."
   caption="Figure 1. Text retrieval, graph retrieval, independent hybrid retrieval, and ToG-2 on a cross-country birthplace question"
   zoomable=true %}

This is a problem of deciding what to read along the way. A graph gives the system explicit relations to follow. Documents give it facts that may be too granular for the graph schema, plus hints about whether an entity is worth exploring. ToG-2 combines the two inside a bounded search loop. The choice of graph path determines the next set of documents, and those documents influence where the path can go after that. [Paper §§1, 3](https://arxiv.org/html/2407.10805v7#S3)

## Key Contributions

- **Bidirectional retrieval.** Graph neighbors supply the candidate documents for each hop. The relevance of their text determines which neighbors can seed the next hop.
- **Relation-aware chunk scoring.** A short verbal description of the graph relation used to reach the candidate accompanies each candidate chunk during retrieval. Highly ranked chunks contribute scores back to their source entities.
- **Evidence-based stopping and clues.** The language model can answer when it judges the available evidence sufficient, or carry a summary of useful clues into the next round.
- **Evaluation across different evidence demands.** Public QA and verification tasks test access to Wikipedia and Wikidata. ToG-FinQA tests reasoning over financial statements and a domain graph.

## Related Work / Background

### Text retrieval and graph traversal

Text retrieval starts with a query and returns passages chosen by lexical or semantic relevance. When clues are spread across documents, intermediate facts can make a different query useful. ITER-RETGEN loops retrieval and generation so the output of the model can inform the next search. IRCoT interleaves retrieval with individual reasoning steps. ToG-2 also iterates, but uses explicit graph relations to select the documents in which to look for new context. [Shao et al.](https://aclanthology.org/2023.findings-emnlp.620/), [Trivedi et al.](https://arxiv.org/abs/2212.10509)

A knowledge graph represents facts as triples consisting of a subject, a relation, and an object. Edges can be followed from either endpoint. A school can be reached from a person who attended it, and the same relation can lead back out to other people who attended. This structure is useful for finding related entities whose names never appeared in the question. Many details, such as a race result mentioned in an article, may remain available only in text. ToG-2 takes advantage of the fact that both representations can be connected by entity IDs. [Paper §§1–2](https://arxiv.org/html/2407.10805v7#S2)

### ToG, Chain-of-Knowledge, and GraphRAG

The original Think-on-Graph maintains a beam of triple paths while an LLM selects relations and entities. Chain-of-Knowledge grounds and revises intermediate rationales using heterogeneous sources. GraphRAG extracts a graph from documents, then uses communities and their summaries to support queries spanning a collection. ToG-2's close comparison is with ToG's question-specific expansion. The significant change is that the next set of eligible neighbors depends on the search for their associated passages. The finance experiment compares with GraphRAG on one targeted QA task, while GraphRAG's corpus-level summarization serves a different purpose. [Sun et al.](https://arxiv.org/abs/2307.07697), [Li et al.](https://arxiv.org/abs/2305.13269), [Edge et al.](https://arxiv.org/abs/2404.16130)

## Method / Architecture

### Entity linking and the initial stopping decision

The input is a question $q$. An entity linker resolves mentions to graph IDs. The paper uses Azure's entity linking API for Wikipedia, then asks the LLM to prune the linked nodes to a set of useful starting points. In an appendix example about the island containing Indonesia's capital, Indonesia is a useful starting node and the generic concept of an island is filtered out. The model determines the initial number of topic entities. [Paper §3.1](https://arxiv.org/html/2407.10805v7#S3.SS1), [Topic-pruning prompt](https://arxiv.org/pdf/2407.10805v7#page=21)

The system searches documents associated with the starting entities before it traverses an edge. The LLM can stop when those chunks, combined with its own knowledge, are enough for an answer. Figure 2 shows how a negative decision leads into the first iteration, already with whatever clues the model found on that pass. A premature positive decision can cut the search short. [Figure 2](https://arxiv.org/html/2407.10805v7#S2.F2)

{% include figure.liquid loading="lazy"
   url="https://arxiv.org/html/2407.10805v7/fig2.png"
   avoid_scaling=true
   class="img-fluid"
   alt="Illinois and Craig Virgin seed the search. The system selects relations, scores documents for neighboring entities, and decides whether to answer or follow another hop."
   caption="Figure 2. Topic selection, relation pruning, document-based entity pruning, and the stopping decision across search rounds"
   zoomable=true %}

### Relation pruning and neighbor expansion

At each hop, the graph returns incident relation types and their direction relative to each active entity. The LLM scores which relations are likely to lead to helpful candidates. Equation (2) calls it separately for each active entity. Equation (3) packs the relation lists into one prompt. The combined call lowers the number of requests and gives the model a view of several paths at once. The separate calls keep each input smaller when nodes have a long list of relations.

The selected edges are then followed to concrete neighbors using the graph. A single relation can lead to many entities, so limiting the number of relation types still leaves a separate ranking problem at the entity level. An athlete's school can lead back to many athletes. The text stages decide which of those neighbors merit more search. [Equations (1)–(4)](https://arxiv.org/html/2407.10805v7#S3.SS2)

### Relation-aware chunk scoring

ToG-2 gathers documents for the candidate entities and splits them into chunks. It attaches a short verbal rendering of the current graph connection before scoring each chunk against the question. The review's notation writes Equation (5) with a candidate $c$, one of its chunks $x$, and information about the current relation $P^c$.

$$
\begin{aligned}
s(c,x) &= \operatorname{DRM}\bigl(q,[T(c):x]\bigr), \\
T(c) &= \operatorname{tripleSentence}(P^c).
\end{aligned}
$$

The same school article would be read for different reasons if it had been reached from an Illinois location edge or from an athlete's education edge. The relation cue gives the scorer a way to account for that difference. The article supplies the details, and the relation supplies the reason this article entered the candidate pool. The main experiment uses BGE-Embedding without additional fine-tuning. [Equation (5)](https://arxiv.org/html/2407.10805v7#S3.SS2.SSS2), [Paper §4.3](https://arxiv.org/html/2407.10805v7#S4.SS3)

### Chunk ranks and the next frontier

The algorithm ranks the current hop's chunks together and keeps the top $K$. Let $s\_k$ be the score of the chunk at rank $k$ and $c\_k$ its source entity. The entity score sums contributions from that entity's retained chunks, with exponentially lower weight for lower ranks.

$$
\operatorname{score}(c)
  = \sum_{k=1}^{K} s_k\,e^{-\alpha k}\,
    \mathbf{1}\{c_k=c\}.
$$

This score determines the top $W$ entities for the next hop. Suppose the first- and third-ranked chunks belong to one entity and the second-ranked chunk belongs to a different one. The first entity gets two discounted terms and the second gets one. Multiple useful passages can make an entity a good lead, although the formula can also reward overlapping passages. Chunks outside the top $K$ contribute nothing to the sum. The width and the context budget thus affect different decisions. One controls how many graph paths can continue, while the other controls how much text can vote on those paths. [Equation (6)](https://arxiv.org/pdf/2407.10805v7#page=6)

In the paper's running example, the context associated with Carl Sandburg High School keeps it in the beam. The search reaches Lukas Verzbicas from that branch on a subsequent hop. Evan Jager is pruned after context scoring. The contents of the first set of pages change which next pages are reachable within the budget. [Figure 2](https://arxiv.org/html/2407.10805v7#S2.F2)

### Answer sufficiency and query refinement

The reasoning prompt receives the question, accumulated triple paths, the current chunks, and a clue summary from the previous round. If the model judges those inputs sufficient, it outputs an answer. Otherwise it summarizes useful clues from the round. One prompt example leaves the model with a confirmed club name but no evidence for who coached it. That intermediate result can help it formulate the next search.

The method description and Appendix E provide a separate query-reformulation prompt for evidence that is still missing. Algorithm 1 presents the main loop as answer-or-clue and allows a failure or best-effort output when it reaches the depth limit. The stopping decision uses the model's judgment, including its pre-existing knowledge. A recorded path makes the retrieved evidence inspectable, and checking whether the answer follows from that evidence is a separate evaluation. [Paper §3.3](https://arxiv.org/html/2407.10805v7#S3.SS3), [Algorithm 1](https://arxiv.org/pdf/2407.10805v7#page=13), [Tables 18–19](https://arxiv.org/pdf/2407.10805v7#page=25)

## Evaluation Objectives / Metrics

### Answer accuracy and evidence provenance

The experiments ask whether ToG-2 helps a fixed backbone answer questions that require external knowledge, and where the evidence for those answers comes from. The paper reports Exact Match (EM) for question answering and slot filling, and classification accuracy for the FEVER and Creak fact-verification tasks. It also audits a sample of retrieval traces by hand. The outcome metric measures agreement with a reference answer. The released evaluator accepts normalized substring matches under its exact-match label. The trace analysis can show which retrieved material supports the answer and how the system reached it. [Paper §4.1](https://arxiv.org/html/2407.10805v7#S4.SS1) · [Paper §4.7](https://arxiv.org/html/2407.10805v7#S4.SS7)

## Evaluation Data and Pipeline

### Wikipedia, Wikidata, and financial statements

WebQSP and QALD-10-en are knowledge-base QA tasks, AdvHotpotQA is a challenging subset of HotpotQA, and Zero-Shot RE is a slot-filling task. The six public benchmarks use full Wikipedia and Wikidata as their text and graph sources. This gives the retriever a larger search space than settings that supply a small set of candidate passages. The GPT-3.5-turbo comparison covers direct answering, Chain-of-Thought with and without self-consistency, text-only RAG, the original ToG, and Chain-of-Knowledge (CoK). [Paper §§4.1–4.2](https://arxiv.org/html/2407.10805v7#S4.SS1)

ToG-FinQA uses a graph built alongside a corpus of 17,013 Chinese financial statements from 2023. Companies and other organizations form the entities, with 671,806 entities and 565,994 edges reported in total. The authors sampled graph paths from patterns such as supplier–customer–supplier, then reviewed the paths and linked documents to write 97 questions with objective answers. The questions cover topics such as suppliers, competitors, and bulk transactions. Their construction deliberately favors questions whose answers can be assembled along graph paths with supporting documents. [ToG-FinQA dataset overview](https://arxiv.org/html/2407.10805v7#A3)

### Search budgets and prompting

The paper specifies generation temperature 0, a search width of 3, a maximum depth of 3, and a relation-score cutoff of 0.2. Section 3.2.2 defines the context budget globally across the current hop's candidates. Its top 10 chunks contribute to entity scoring according to their source entity and rank. The protocol uses two reasoning demonstrations for most benchmarks, with separate 3-shot and 6-shot settings for FEVER. The released Wikidata entry point defaults to width 3, depth 3, 10 reasoning sentences, the BGE bi-encoder option, and a self-consistency threshold of 0.8. These are code defaults, while the benchmark settings come from the paper. [Paper §§3.2.2 and 4.3](https://arxiv.org/html/2407.10805v7#S3.SS2.SSS2) · [Released arguments](https://github.com/DataArcTech/ToG-2/blob/1906be62b8f234612b8f1d18d652b9280a056353/ToG-2/main_tog2.py#L20-L49)

## Experimental Results

### GPT-3.5-turbo results by dataset and shot setting

<div class="table-responsive" markdown="1">

| Dataset | Metric | ToG-2 | Strongest listed baseline |
| --- | --- | ---: | ---: |
| WebQSP | EM | **81.1%** | CoK 77.6% |
| AdvHotpotQA | EM | **42.9%** | CoK 35.4% |
| QALD-10-en | EM | **54.1%** | ToG 50.2% |
| Zero-Shot RE | EM | **91.0%** | ToG 88.0% |
| FEVER, 3-shot | Accuracy | 63.1% | CoK **63.5%** |
| FEVER, 6-shot | Accuracy | **59.7%** | CoK 58.5% |
| Creak | Accuracy | 93.5% | ToG **93.8%** |
| ToG-FinQA | EM | **34.0%** | ToG 14.0% |

</div>

AdvHotpotQA shows the clearest multi-hop gain. ToG-2 improves on the six-shot CoK result by 7.5 percentage points and on the original ToG by 16.6 points. The abstract's six-out-of-seven claim is consistent with counting the matched 6-shot FEVER comparison. CoK has the higher 3-shot FEVER score, and the original ToG leads narrowly on Creak, where many claims can be resolved from graph triples. For AdvHotpotQA and FEVER the comparison uses CoK results reported in its original paper. [Main results in Table 1](https://arxiv.org/html/2407.10805v7#S4.T1) · [Creak analysis](https://arxiv.org/html/2407.10805v7#A2.SS2)

On ToG-FinQA the gap to ToG is 20.0 points, while GraphRAG reaches 6.2% and vanilla RAG and CoT score zero. The absolute score, 34.0%, leaves most questions unsolved. GraphRAG was tested only on the finance set because of the cost of building its index on a larger corpus, so the comparison with that baseline is specific to this dataset. [Finance results in Table 2](https://arxiv.org/html/2407.10805v7#S4.T2)

### Backbone comparisons with direct answering

<div class="table-responsive" markdown="1">

| Backbone | AdvHotpotQA EM | FEVER accuracy | ToG-FinQA EM |
| --- | ---: | ---: | ---: |
| Llama-3-8B | 20.8% → 34.7% | 35.5% → 52.9% | 0% → 8.2% |
| Qwen2-7B | 17.9% → 30.8% | 38.6% → 53.1% | 0% → 10.3% |
| GPT-3.5-turbo | 23.1% → 42.9% | 51.8% → 63.1% | 0% → 34.0% |
| GPT-4o | 47.7% → 53.3% | 66.2% → 70.1% | 0% → 36.1% |

</div>

Each cell shows direct answering followed by ToG-2 for the same backbone. Both smaller models with retrieval exceed direct GPT-3.5-turbo on AdvHotpotQA and FEVER. On the finance set, all four direct-answering scores start at zero and the larger models make more effective use of the retrieved evidence. These differences suggest that retrieval can narrow the gap when access to evidence is the bottleneck, while using that evidence can still depend on the backbone. [Backbone results in Table 3](https://arxiv.org/html/2407.10805v7#S4.T3)

## Analysis / Ablation

### Entity pruning and search width

In the sampled AdvHotpotQA experiment, BGE-Reranker leads the five-way comparison at 38 EM, with MiniLM at 36, LLM-based pruning at 34, BGE-Embedding at 33, and BM25 at 30. When the context budget increases from 3 to 10 in the second comparison, the reranker rises from 34 to 37 while the LLM falls from 38 to 34. The reranker advantage depends on how much evidence each step can read. The context-scoring tool is a separate choice from the model that writes the final answer. [Entity-pruning study](https://arxiv.org/html/2407.10805v7#S4.F3)

{% include figure.liquid loading="lazy"
   url="https://arxiv.org/html/2407.10805v7/f3ab.png"
   avoid_scaling=true
   class="img-fluid"
   alt="Two bar charts of exact match on sampled AdvHotpotQA questions, comparing five entity-pruning tools and then the LLM and BGE reranker at context budgets of 3, 5, and 10."
   caption="Figure 3. AdvHotpotQA exact match by entity-pruning tool (left) and by context budget for LLM and BGE-Reranker pruning (right)"
   zoomable=true %}

At depth 3, width 2, 3, and 4 give 37.7, 40.9, and 42.9 EM in the width-depth grid. Raising depth to 4 produces no gain at width 3 and a slight decline at width 4. The best cell in that grid uses width 4, whereas Section 4.3 reports a default width of 3. The appendix also finds that an aggressive relation cutoff of 0.8 yields 40.0 EM, compared with 42.9 at 0.2. Together these tests show the trade-off between keeping plausible paths and spending the search budget on weak ones. [Width and depth grid](https://arxiv.org/html/2407.10805v7#S4.F4) · [Relation cutoff study](https://arxiv.org/html/2407.10805v7#A2.T10)

### Topic pruning and retrieval feedback

Removing topic pruning lowers WebQSP EM from 81.1% to 77.6%. In the configuration with topic pruning already disabled, removing clues also lowers AdvHotpotQA EM from 41.9% to 40.2% and QALD-10-en from 52.9% to 49.9%, while WebQSP inches up from 77.6% to 78.0%. These comparisons suggest that the relative value of filtering initial entities and rewriting later queries depends on the questions. [Component ablation in Table 7](https://arxiv.org/html/2407.10805v7#A2.T7)

### API calls and wall-clock time

On HotpotQA, ToG-2 averages 5.4 API calls and 27.3 seconds per question, compared with 16.3 calls and 69.3 seconds for ToG and 11 calls and 30.1 seconds for CoK. NaiveRAG is faster at one call and 10.2 seconds. Its timing uses a corpus assembled from entity documents encountered by ToG-2, so it describes a different retrieval workload from indexing all of Wikipedia. Within graph search, joint relation pruning scores all active entities in one LLM call per hop and a relevance model performs entity pruning. The paper's search-call bound for this path is 9 at depth 3, counting topic pruning and inter-hop rewrites. [Runtime analysis in Tables 8–9](https://arxiv.org/html/2407.10805v7#A2.SS4)

### Contribution of triples and documents

The authors sampled 50 AdvHotpotQA traces and categorized the evidence behind correct answers. The breakdown is 16.13% direct, 9.68% triple-enhanced, 41.94% document-enhanced, and 32.26% using both. A document-enhanced answer may still depend on the graph to find the relevant page. In Figure 5, the path from Crestfallen through the Smashing Pumpkins and Billy Corgan leads to text about a Ukrainian photographer. In the other panel, a triple identifies the Black Seminoles and the linked evidence gives their settlement locations. The left panel's displayed excerpt connects the photographer to the band's album artwork in general. The specific Crestfallen credit would require a more direct source. [Manual analysis in Table 4](https://arxiv.org/html/2407.10805v7#S4.T4) · [Examples in Figure 5](https://arxiv.org/html/2407.10805v7#S4.F5)

{% include figure.liquid loading="lazy"
   url="https://arxiv.org/html/2407.10805v7/fig_case.png"
   avoid_scaling=true
   class="img-fluid"
   alt="Two question and answer traces. The left follows a band member to a passage about a photographer's nationality. The right links the Seminole to the Black Seminoles and uses text to identify settlements."
   caption="Figure 5. Document evidence for the Crestfallen photographer's nationality (left) and combined triple and document evidence for Black Seminole settlement locations (right)"
   zoomable=true %}

## Limitations and Critical Assessment

### Missing graph links and domain transfer

In a 100-question HotpotQA sample, randomly retaining 80%, 50%, and 30% of discoverable relations and entities reduces EM from 43% without simulated deletion to 41%, 35%, and 23%, respectively. Increasing width to 8 and reducing depth to 2 recovers 6 points at 30% retention. Random deletion tests sensitivity to missing links. Systems with systematic coverage gaps, such as a missing relation type, can lose every path to a class of answers. The finance set additionally relies on questions selected around available graph paths, leaving open how often those paths exist in uncurated requests. [Graph completeness study](https://arxiv.org/html/2407.10805v7#A2.T11) · [ToG-FinQA construction](https://arxiv.org/html/2407.10805v7#A3)

### Answer matching and reasoning faithfulness

Among cases marked incorrect by the automatic score, hallucinations accounted for 9.7% of ToG-2 errors without self-consistency and 72.7% of GPT-3.5-SC errors. For ToG-2, a further 48.3% of errors were attributed to missing information and 38.7% were judged to be false negatives under automatic scoring. Those rates are conditional on automatic errors in the sample. Alias handling, answer specificity, and annotation ambiguity can all change the observed score. The trace audit helps explain the errors, while systematic claims about faithfulness would require checking evidence support for each intermediate inference and the final answer. [Manual audit in Table 5](https://arxiv.org/html/2407.10805v7#A2.T5) · [Released matching logic](https://github.com/DataArcTech/ToG-2/blob/1906be62b8f234612b8f1d18d652b9280a056353/eval/utils.py#L144-L150)

## Takeaways

- **Entity-to-document links are retrieval infrastructure.** A useful graph can point to the source of a detail even when it has no edge that states the detail itself.
- **A ranking decision also controls what can be found later.** The selected passages both inform the current answer and choose the graph entities available for the next hop.
- **Width, depth, and context count control different resources.** Width keeps more paths alive, depth buys more rounds, and the context budget controls how much text can influence a choice.
- **Answer scores and trace audits diagnose different failures.** Inspecting the triples, the supporting passage, and the answer format helps distinguish missing evidence, inference errors, and scoring disagreements.

## Installation and Usage

### The released HotpotQA entry point

The pinned code snapshot uses `ToG-2/main_tog2.py` for Wikidata experiments. Its requirements include Linux CUDA packages. Resolution for Python 3.10 exposes a dependency conflict: `datasets==3.0.1` requires `requests>=2.32.2`, while the file pins `requests==2.31.0`. Resolve the environment before running the script. It also needs a reachable Wikidata service listed in `ToG-2/server_urls.txt` and a model API base URL in `ToG-2/utils.py`. The bundled `hotpot_e` data already supplies linked topic IDs. [Setup instructions](https://github.com/DataArcTech/ToG-2/blob/1906be62b8f234612b8f1d18d652b9280a056353/README.md), [Pinned dependencies](https://github.com/DataArcTech/ToG-2/blob/1906be62b8f234612b8f1d18d652b9280a056353/requirements.txt)

```bash
# Run from ToG-2/ within the repository
python main_tog2.py --dataset hotpot_e --samples 1 --max_length 256 \
  --width 3 --depth 3 --opeani_api_keys "$OPENAI_API_KEY"
```

`--opeani_api_keys` is the argument spelling in the release. The flags were checked against the parser. Model API execution and benchmark replication remain unverified. The public Wikidata entry point scores the raw linked paragraphs and keeps the original retrieval query across hops. The relation-text prefix and clue-driven query refinement described above refer to the paper's design. The README says third-party data prevents release of ToG-FinQA. [Wikidata entry point](https://github.com/DataArcTech/ToG-2/blob/1906be62b8f234612b8f1d18d652b9280a056353/ToG-2/main_tog2.py#L111-L122), [Paragraph scoring](https://github.com/DataArcTech/ToG-2/blob/1906be62b8f234612b8f1d18d652b9280a056353/ToG-2/wiki_func.py#L611-L641), [ToG-FinQA access](https://github.com/DataArcTech/ToG-2#other-issues)

## References

- Ma et al., *Think-on-Graph 2.0*. [ICLR 2025 Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/830b1abc6d2da85f23d41169fa44d185-Abstract-Conference.html), [arXiv v7 PDF](https://arxiv.org/pdf/2407.10805v7), [HTML paper](https://arxiv.org/html/2407.10805v7)
- Figures by Ma et al., hosted by arXiv with v7 of the paper. [Figure 1](https://arxiv.org/html/2407.10805v7#S1.F1), [Figure 2](https://arxiv.org/html/2407.10805v7#S2.F2), [Figure 3](https://arxiv.org/html/2407.10805v7#S4.F3), [Figure 5](https://arxiv.org/html/2407.10805v7#S4.F5), [arXiv distribution license](https://arxiv.org/licenses/nonexclusive-distrib/1.0/license.html)
- Released code used to verify setup and implementation details. [DataArcTech/ToG-2](https://github.com/DataArcTech/ToG-2/tree/1906be62b8f234612b8f1d18d652b9280a056353), [Code license](https://github.com/DataArcTech/ToG-2/blob/1906be62b8f234612b8f1d18d652b9280a056353/LICENSE)

## Further Reading

- **[Think-on-Graph: Deep and Responsible Reasoning of Large Language Model on Knowledge Graph](https://arxiv.org/abs/2307.07697)** (Sun et al., ICLR 2024): The original LLM-guided beam search over triple paths from question entities.
- **[Chain-of-Knowledge: Grounding Large Language Models via Dynamic Knowledge Adapting over Heterogeneous Sources](https://arxiv.org/abs/2305.13269)** (Li et al., ICLR 2024): Hybrid retrieval to update rationales with evidence from heterogeneous knowledge sources.
- **[From Local to Global: A Graph RAG Approach to Query-Focused Summarization](https://arxiv.org/abs/2404.16130)** (Edge et al., 2024): Graph construction and community summaries for corpus-level questions.
- **[Interleaving Retrieval with Chain-of-Thought Reasoning for Knowledge-Intensive Multi-Step Questions](https://arxiv.org/abs/2212.10509)** (Trivedi et al., 2023): IRCoT's alternating loop of intermediate reasoning and passage retrieval.
