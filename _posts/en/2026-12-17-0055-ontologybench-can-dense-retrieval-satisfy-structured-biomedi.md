---
layout: post
title: "[Paper Review] OntologyBench: Can Dense Retrieval Satisfy Structured Biomedical Constraints?"
date: 2026-12-17 08:39:06 +0900
description: "What OntologyBench reveals about text embeddings, biomedical ontology relations, and evidence aggregation across phenotype sets."
tags: [information-retrieval, biomedical-nlp, ontology, embeddings, reranking]
categories: paper-review
giscus_comments: false
thumbnail: assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/fig1-overview.png
bibliography: papers.bib
toc:
  beginning: true
lang: en
permalink: /en/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/
ko_url: /papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/
---

{% include lang_toggle.html %}

## Metadata

| Field | Value |
|-------|-------|
| Authors | Xiao Yu Cindy Zhang, Wyeth W. Wasserman, and Jian Zhu (University of British Columbia · BC Children’s Hospital Research Institute · Canada) |
| Venue | EMNLP · 2026 (open access, CC BY 4.0) |
| DOI | [10.18653/2026.emnlp-main.595](https://aclanthology.org/2026.emnlp-main.595/) |
| Code | [cindyzhangxy/OntologyBench](https://github.com/cindyzhangxy/OntologyBench) |
| Data | [OntologyBench](https://huggingface.co/datasets/cxyzhang/OntologyBench), with eight tasks, 471,854 training relevance pairs, and 125,744 evaluation relevance pairs |
| <span style="white-space: nowrap">Review date</span> | 2026-12-17 |

## TL;DR

- OntologyBench uses curated biomedical knowledge to test three retrieval scenarios. A model can map an alias to a definition, recover a directional relation, or return diseases compatible with a set of three phenotypes.
- On the triplet task, Qwen3-Embed-0.6B improves from 0.109 to 0.313 nDCG@10 after training across all three tiers. The Phenomizer-style reference, with direct access to ontology structure, reaches 0.739.
- The first retriever includes a relevant disease in its top 50 for 2,083 of 2,537 queries. For the 454 remaining queries, a reranker can only rearrange irrelevant documents. The best LLM score by end-to-end nDCG@10 is 0.315.
- Within the paper's rule-based analysis of top-rank failures, 58.5% are classified as aggregation failures. The benchmark's information access, candidate coverage, and relevance labels govern how far that result generalizes.

## Introduction

A search for a canonical concept can succeed even if the query and the right document use different words. “Heart attack” and “myocardial infarction” can point to the same concept. Now suppose the query contains three observable features, and every relevant disease is linked to all three in a curated knowledge base. A candidate can sound like a good match for one feature and still be missing the rest of the evidence. A model that recognizes aliases well has another problem to solve.

OntologyBench gives this distinction a concrete test. The benchmark starts with biomedical concepts and relations that domain experts have organized into ontologies. Instead of asking a human annotator whether any candidate sounds relevant, the task construction defines relevance from canonical identities, typed associations, or phenotype combinations. Each definition rewards a different kind of retrieval behavior. The benchmark can therefore reveal when a retrieval model that performs well on terminology normalisation loses ground on a relationship or a conjunction of clues. [Zhang et al., §§1–3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=1)

{% include figure.liquid loading="eager"
   path="assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/fig1-overview.png"
   class="img-fluid"
   alt="Three panels showing clinical terms mapped to concepts, relations among diseases, phenotypes and genes, and an illustrative ranking from a phenotype set"
   caption="Figure 1. Concept grounding, four directional relation tasks, and disease ranking from a phenotype set"
   zoomable=true %}

The tiers come with different document collections, amounts of ambiguity, and numbers of relevant answers. A score difference between two tiers reflects all of those changes. One of the clearest comparisons in the EMNLP paper holds Tier 3 fixed and asks what changes with training, with direct access to ontology structure, or with a second scoring stage. This review uses the EMNLP proceedings version for the experimental results. [Zhang et al., §3.2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=3), [§5](https://aclanthology.org/2026.emnlp-main.595.pdf#page=6)

## Key Contributions

- **Eight ontology-grounded tasks.** The three tiers give different targets to alias normalization, directional relation retrieval, and joint phenotype matching.
- **Task-level supervision comparisons.** The pretrained, grounding-only, and unified configurations show where extra supervision pays off and where it can trade away grounding quality.
- **A fixed-pool reranking experiment.** Reporting candidate availability alongside final ranks shows how much of the query set the second stage can help.
- **A structured account of top-rank mistakes.** Phenotype annotations and an ontology-aware ranking provide a way to distinguish near misses from cases with little overlap.

## Related Work / Background

### Text similarity and ontology-defined relevance

Lexical retrieval scores token overlap. Dense bi-encoders encode the query and each document independently and compare their vectors. Precomputing the document representations makes corpus-wide retrieval practical, while the embeddings can recover paraphrases and aliases with little surface overlap. Biomedical representation learning methods such as SapBERT explicitly bring names for the same concept closer together. That is a natural fit for concept grounding. A relation query asks an additional question about how the concept is connected to other entities. [Liu et al., 2021](https://aclanthology.org/2021.naacl-main.334/), [Zhang et al., §2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=2)

Ontology-aware similarity gets a different signal. In the Human Phenotype Ontology (HPO), two terms can be related through a shared ancestor even if their labels look quite different. Resnik similarity scores a pair by the information content of its most informative shared ancestor. Sharing a specific ancestor can count for more than sharing a broad one. Phenomizer-style retrieval extends ontology similarity to collections of phenotypes and can use curated annotations whose evidence may be absent from a short disease description. [Köhler et al., 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2756558/)

### Token-level interaction and aggregation

ColBERT-style late interaction keeps a representation for each token. In MaxSim, each query token finds its strongest match among the candidate's tokens, and the resulting similarities are summed. This can preserve local matches that a single vector would blur. A high score from one portion of a query can still compensate for weaker evidence elsewhere. The distinction matters when relevance requires several phenotype annotations together. OntologyBench tests whether those token-level comparisons help in a fixed disease pool. [Khattab and Zaharia, 2020](https://arxiv.org/abs/2004.12832), [Zhang et al., §§4.2–4.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=5)

## Method / Architecture

### Canonical grounding in Tier 1

Gene→Def, Phen→Def, and Dis→Def map aliases for genes, phenotypes, and diseases to descriptions of their canonical concepts. Each test query has a single relevant document. The disease resource contains 6,611 MONDO concepts and 48,854 alias queries in the analysis in Appendix B. Only 1.0% of surface forms there map to multiple concepts. That makes the task a test of recognition across names, with a comparatively small role for disambiguating identical surface forms. A higher grounding score says something concrete about matching names to definitions, even when there is no exact token match. [Zhang et al., §3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=2), [Appendix B](https://aclanthology.org/2026.emnlp-main.595.pdf#page=12)

### Directional relations in Tier 2

Dis→Phen retrieves characteristics linked to a disease, and Phen→Dis searches the same curated association in reverse. A disease can have many phenotypes and a phenotype can appear across many diseases. The reverse direction thus poses a different information retrieval problem even when the links come from the same underlying relation. Candidate documents have a different type, and the number and specificity of relevant items can change.

The middle panel of Figure 1 illustrates the asymmetry. One arrow starts at Marfan syndrome and leads to several phenotypes. Another starts at nocturia and points toward a disease candidate. Even with the concept identities supplied, the retriever must still select documents of the appropriate type and account for the direction of the link. [Zhang et al., Figure 1, §3.2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=3)

Dis→Gene retrieves genes associated with a disease. Phen→Gene asks for genes associated with diseases that exhibit a phenotype. The latter relationship has a natural two-edge interpretation through an intermediate disease. Table 1 lists one relevant document per test query for Phen→Gene, but the graph reference can still traverse paths to form its prediction. In this setting a small relevance set can coexist with a structured route to the answer. [Zhang et al., §3.2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=3), [§4.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=5)

### Joint phenotype matching in Tier 3

Each PhenTriplet→Dis query consists of three phenotypes drawn from a single disease's annotated set. This guarantees that the chosen combination has a source disease. Other diseases can support the same combination. The task retains broad features that individually have little discriminative power, so a strong local match can be a poor ranking signal when the other features are considered. The text retriever sees the description of a disease, while the benchmark can label it from the annotations. Those two sources need not provide identical evidence. [Zhang et al., §§3.1–3.2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=2), [§6](https://aclanthology.org/2026.emnlp-main.595.pdf#page=8)

The ontology statistics in Appendix B explain the choice of triplets. The average number of compatible diseases is 328.9 for single phenotypes, 26.7 for pairs, 5.0 for triplets, 1.95 for quadruplets, and 1.31 for quintuplets. Triplets narrow the space considerably while leaving room for several answers. Those figures describe the ontology association analysis used to pick the query size. The actual held-out Tier 3 queries have 2.26 labeled positives on average, as reported separately in Table 1. [Zhang et al., Table 1](https://aclanthology.org/2026.emnlp-main.595.pdf#page=4), [Appendix B](https://aclanthology.org/2026.emnlp-main.595.pdf#page=12)

### Grounding-only and unified supervision

The paper fine-tunes models with two types of supervision. The † rows use only alias–definition pairs from Tier 1. Success on higher tiers then reflects transfer from grounding supervision and the pretrained model. The ‡ rows use examples from all three tiers, including entity relations and phenotype combinations, so the model gets positive and competing documents on tasks closer to the target evaluation. The pretrained rows provide a third comparison for the same backbone.

The models share the following contrastive form in Equation (1), with architecture-specific choices of scoring and batching. The numerator gives the score of a positive document $d^+$ for query $q$. The denominator normalizes over the candidate set $B$ used in the loss.

$$
\mathcal{L}(q,d^+)
= -\log\frac{\exp(\operatorname{sim}(q,d^+))}
{\sum_{d\in B}\exp(\operatorname{sim}(q,d))}
$$

BioLORD and Qwen3-Embed use cosine similarity. ModernColBERT uses MaxSim. Unified supervision can change which disease scores above another by exposing the model to complete triplet–disease pairs. The objective does not separately assign points for each phenotype or require a model to expose its reasoning about them. Improved retrieval alone leaves the learned representation of the conjunction open. [Zhang et al., §4.1, §4.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=5), [Appendix D](https://aclanthology.org/2026.emnlp-main.595.pdf#page=13)

### Fixed-pool retrieval and reranking

For each Tier 3 query, a dense retriever first ranks the task corpus and returns 50 diseases. ModernColBERT reranks those documents with token interactions. The LLM alternative reads the phenotype list and one retrieved description at a time and produces an integer compatibility score from 0 to 100. Appendix F specifies a shared semantic prompt, supplied through the models' native chat templates. It directs the scorer to judge support from the given description and phenotype list. Each candidate receives its score independently of other candidates.

An appropriate disease that missed the shortlist cannot appear in the reranked result. The authors measure that kind of failure with first-stage Hit@50. They also keep those failed queries in the denominator when reporting the reranked system's scores. That setup makes it possible to distinguish coverage of the shortlist from the behavior of the entire pipeline, including queries where rank changes cannot help. [Zhang et al., §§4.2–4.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=5), [Table 4](https://aclanthology.org/2026.emnlp-main.595.pdf#page=8), [Appendix F](https://aclanthology.org/2026.emnlp-main.595.pdf#page=15)

## Evaluation Objectives / Metrics

### Binary relevance and rank-sensitive scores

The evaluator ranks the documents in each task's own corpus. Relevance is binary and duplicate document IDs are removed for scoring. The paper reports cutoffs at 1, 5, and 10, averaging per-query scores over the complete test set for each task. In particular, a query with more positives receives the same weight in the task mean as a query with one positive. [Zhang et al., Appendix E](https://aclanthology.org/2026.emnlp-main.595.pdf#page=13)

- **Hit@k** counts a query as a hit if any relevant item appears in its first $k$ results.
- **MRR@k** averages the inverse rank of the first relevant item, with zero credit if that rank lies beyond $k$.
- **nDCG@k** gives discounted credit to every relevant item in the top $k$ and divides by the best available discounted score for that query.

$$
\begin{aligned}
\mathrm{DCG}_q@k &=
\sum_{i=1}^{k}\frac{\mathrm{rel}_{q,i}}{\log_2(i+1)},\\
\mathrm{nDCG}_q@k &=
\frac{\mathrm{DCG}_q@k}{\mathrm{IDCG}_q@k}.
\end{aligned}
$$

The ideal DCG puts as many relevant documents at the front as the cutoff allows. A ranking that moves one relevant disease from second to first improves MRR without changing Hit. With several positives, returning additional relevant diseases can also improve nDCG even though MRR stays fixed. That distinction matters when comparing rerankers with similar Hit@10. These metrics measure ranking quality against ontology-derived labels. Studying geometric alignment with the ontology would require a separate measurement. [Zhang et al., §4.4](https://aclanthology.org/2026.emnlp-main.595.pdf#page=6), [Appendix E](https://aclanthology.org/2026.emnlp-main.595.pdf#page=13)

## Evaluation Data and Pipeline

### Source vocabularies and relevance pairs

The benchmark draws on 6,611 MONDO disease concepts, 8,253 HPO phenotype concepts, and 2,345 gene entries built from HGNC names and NCBI Gene metadata. Across tasks the paper reports 471,854 training and 125,744 evaluation relevance pairs. A single query contributes several pairs when it has several labeled relevant documents. Table 1 gives both the query count and the mean positive count, including 2,537 queries with an average of 2.26 positive documents for the Tier 3 test split. [Zhang et al., §3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=2), [Table 1](https://aclanthology.org/2026.emnlp-main.595.pdf#page=4)

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/tab1-dataset.png"
   class="img-fluid"
   alt="Train and test query counts and AvgPos by task. The Tier 3 test set contains 2,537 queries with 2.26 positives per query"
   caption="Table 1. Training and test query counts and mean positives per query across the eight tasks"
   zoomable=true %}

### Held-out pairs and reciprocal supervision

The split audit finds zero within-task overlap in canonical directed query–target pairs. The two disease–phenotype directions are partitioned as separate tasks, so a test association in one direction can be present in training in the other. This is useful for studying transfer across query formulations within an ontology. A split that tests discovery of completely unfamiliar relationships would have to hold out the underlying association in both directions.

Tier 3 separates exact triplet–disease pairs and same-task positive disease targets. Of 2,537 evaluation triplets, 146 (5.8%) appear in training with different disease targets. Constituent phenotype–disease associations can appear in the relational training tasks even when the complete held-out pair is absent. The evidence thus concerns recombination and transfer within a shared ontology vocabulary. [Zhang et al., §3.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=4)

### Fine-tuning and sequence lengths

The fine-tuned runs use two epochs on one NVIDIA H100 MIG device, gradient accumulation of 1, and seed 42. BioLORD uses Cached Multiple Negatives Ranking Loss, Qwen3-Embed-0.6B uses InfoNCE, and ModernColBERT uses PyLate CachedContrastive. Bi-encoder inputs are capped at 256 tokens. ModernColBERT uses caps of 48 query tokens and 300 document tokens. Appendix C shows a distribution with short averages and much longer maximum lengths. Appendix D reports individual runs, so the results give no estimate of variation across training seeds. [Zhang et al., Appendices C–D](https://aclanthology.org/2026.emnlp-main.595.pdf#page=13)

## Experimental Results

### Grounding and relational retrieval

In Table 2, OpenAI text-embedding-3-large is the strongest evaluated model on Gene→Def at 0.747 nDCG@10. Grounding-only BioLORD-0.1B is best on Phen→Def at 0.869 and Dis→Def at 0.562. Unified Qwen3-Embed-0.6B leads across the four Tier 2 tasks. For that backbone, nDCG@10 rises from 0.063 to 0.110 on Dis→Gene and from 0.106 to 0.269 on Phen→Gene. Specializing that same backbone for grounding gives 0.864 on Phen→Def, compared with 0.572 under unified supervision. Reporting a single average would hide that practical tradeoff. [Zhang et al., Table 2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=7)

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/tab2-retrieval.png"
   class="img-fluid"
   alt="nDCG at 10 by retriever and task. The rightmost column is phenotype-triplet-to-disease retrieval"
   caption="Table 2. nDCG@10 across eight tasks with grounding-only (†) and unified (‡) supervision"
   zoomable=true %}

### Triplet retrieval and the ontology-aware reference

On the same Tier 3 test set, pretrained BioLORD-0.1B reaches 0.151 nDCG@10, ahead of the pretrained 0.6B and 4B Qwen3 variants at 0.109 and 0.080. OpenAI text-embedding-3-large is the strongest reported pretrained model at 0.169. For Qwen3-Embed-0.6B, grounding-only supervision reaches 0.158, while unified supervision reaches 0.313, a gain of 0.204 over the pretrained checkpoint. Unified BioLORD reaches 0.244. Task-aligned supervision matters more in this comparison than moving from the smaller to the larger pretrained Qwen3 model. [Zhang et al., Table 2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=7), [Table 12](https://aclanthology.org/2026.emnlp-main.595.pdf#page=18)

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/tab12-tier3.png"
   class="img-fluid"
   alt="Three metrics at three cutoffs. Qwen3-Embed-0.6B Hit at 10 is 0.234 with pretraining and 0.572 with unified supervision"
   caption="Table 12. Tier 3 nDCG, MRR, and Hit at cutoffs of 1, 5, and 10"
   zoomable=true %}

The Phenomizer-style reference scores 0.739 on Tier 3, a gap of 0.426 relative to the strongest text embedding configuration. It uses explicit HPO hierarchy, information-content similarity, and set aggregation over phenotype annotations. The size of the gap shows what is available to a system that can use curated structure directly. It includes differences in information access as well as how systems turn available evidence into ranking scores. A text result alone cannot tell whether an association was absent from the supplied description or was present but given too little weight. [Zhang et al., §4.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=5), [§5.1](https://aclanthology.org/2026.emnlp-main.595.pdf#page=6), [Table 3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=7)

The train-only graph traversal reference reaches 0.694 for Phen→Gene. Its graph contains 350 of the 447 distinct evaluation target genes, and 1,484 of 1,507 queries can reach at least one gene candidate. Reachability is a coverage statistic, independent of whether the reached candidate is relevant and placed high. The corresponding Dis→Gene reference is unreported because none of its evaluation target genes are present in that graph. Using a graph with the held-out target edges would turn that task into direct lookup. Tier 1 also lacks an ontology reference because resolving an alias through the ontology's lookup table directly reveals the target identity. [Zhang et al., §4.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=5), [Table 3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=7)

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/tab3-ontology.png"
   class="img-fluid"
   alt="Phenomizer scores for three phenotype-based tasks and a graph traversal score for Phen→Gene. The Tier 3 score is 0.739"
   caption="Table 3. Task-level nDCG@10 for Phenomizer-style similarity and phenotype–disease–gene graph traversal"
   zoomable=true %}

### End-to-end reranking on the top 50

The dense first stage retrieves at least one relevant document for 2,083 of 2,537 queries (82.1%). The remaining 454 queries account for 17.9% of the test set and receive zero credit under every fixed-pool method. Even a perfect ordering of the retrieved candidates would cap Hit@10 at 82.1%. The corresponding upper bound for nDCG depends on the number of positives actually present for each query.

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/tab4-reranking.png"
   class="img-fluid"
   alt="Three metrics for the first-stage retriever, three ModernColBERT variants, and five LLM scorers, including 454 queries without a relevant candidate"
   caption="Table 4. MRR, Hit, and nDCG at 10 for the first-stage retriever and rerankers over all 2,537 Tier 3 queries"
   zoomable=true %}

At cutoff 10, first-stage MRR, Hit, and nDCG are 0.297, 0.572, and 0.313. ModernColBERT's pretrained, grounding-only, and unified variants reach 0.180, 0.183, and 0.163 nDCG, respectively. Qwen3.6-27B improves MRR from 0.297 to 0.306 and nDCG from 0.313 to 0.315, while Hit moves down to 0.571. GPT-5.4-mini has the highest Hit in the table at 0.574 and reaches 0.312 nDCG. The results favor different models depending on which metric matters. The authors provide no paired uncertainty estimates for these small differences. [Zhang et al., §5.4](https://aclanthology.org/2026.emnlp-main.595.pdf#page=7), [Table 4](https://aclanthology.org/2026.emnlp-main.595.pdf#page=8)

## Analysis / Ablation

### Candidate coverage and metric sensitivity

Suppose the sole relevant disease for one query moves from rank 11 to rank 10. That query becomes a hit. Moving a relevant disease from second to first on a different query improves reciprocal rank while preserving the hit. These examples explain how the reported aggregate MRR can rise while Hit falls slightly for Qwen3.6-27B. The aggregates do not identify the individual queries that improved or how many positives the candidate generator supplied for each query. [Zhang et al., Table 4](https://aclanthology.org/2026.emnlp-main.595.pdf#page=8), [Appendix E](https://aclanthology.org/2026.emnlp-main.595.pdf#page=13)

### Phenotype overlap in top-rank errors

Appendix H classifies failures to rank the reference disease first using three observations. It computes mean query information content, counts phenotype overlap with the model's predicted disease, and records the Phenomizer-style rank of the reference disease. Queries with mean information content at or below 5.949, the 25th percentile among failures, are assigned generic-phenotype bias first (25.0%). Among the remainder, if the ontology reference recovered the target in its top ten, overlap of two features counts as related-disease confusion (11.8%) and overlap of at most one as aggregation failure (58.5%). Remaining cases are semantic drift (4.7%). All four percentages have the analyzed failures as their denominator. [Zhang et al., §5.5](https://aclanthology.org/2026.emnlp-main.595.pdf#page=8), [Appendix H](https://aclanthology.org/2026.emnlp-main.595.pdf#page=19)

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/tab13-failures.png"
   class="img-fluid"
   alt="Cases across four error types with query IDs and phenotypes, predicted and reference diseases, Phenomizer ranks, and overlap counts"
   caption="Table 13. Tier 3 error examples with predicted and reference diseases, Phenomizer ranks, and phenotype overlap counts"
   zoomable=true %}

For Q4636, the predicted disease shares one of the three query phenotypes and the reference disease shares all three. The ontology-aware reference ranks the latter first. Q4072 illustrates a different category with two overlapping features at the predicted disease. These examples describe patterns in annotations and rankings. The order of the rules also matters: a low-information triplet with two overlaps is classified by the information-content threshold first. Claiming that a particular feature caused the score would require an additional intervention on the query or the evidence. [Zhang et al., Table 13, Appendix H](https://aclanthology.org/2026.emnlp-main.595.pdf#page=19)

### Published scores and saved aggregates

Section 5.5 gives 0.170 as pretrained Tier 3 Hit@10, while the pretrained Qwen3-Embed-0.6B row in Appendix Table 12 gives 0.234. The repository's saved pretrained aggregate rounds to 0.234 as well. This review uses the published table's 0.234 to 0.572 comparison. The saved unified-model aggregate instead rounds to 0.570, and the release documents that the exact saved aggregate for the first-stage result in Table 4 was unavailable. The reported comparison and the available artifacts therefore support different degrees of reproducibility. The archived unified-model nDCG value still rounds to the published 0.313. [Zhang et al., §5.5](https://aclanthology.org/2026.emnlp-main.595.pdf#page=8), [Table 12](https://aclanthology.org/2026.emnlp-main.595.pdf#page=18), [Released result artifacts](https://github.com/cindyzhangxy/OntologyBench/tree/28b5b8330ae6eab7f8099b00a5aa2d4b0b515eff/results/paper)

## Limitations and Critical Assessment

### Ontology coverage and the scope of transfer

The triplet task abstracts away longitudinal evidence, prevalence, demographics, and the distinction between unobserved and explicitly absent findings. Positive labels inherit the coverage of the curated resource. Performance here describes retrieval under those annotations. Establishing performance with patient-level context would require different inputs and a separate reference standard. [Zhang et al., §3.2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=3), [Limitations](https://aclanthology.org/2026.emnlp-main.595.pdf#page=9)

Across tiers, the candidate collections, answer multiplicity, and query ambiguity vary at the same time. A controlled comparison could vary phenotype count and information content for the same underlying disease corpus. The released split also shares its vocabulary across tasks. Testing entirely unseen entities or relations would require removing their occurrences across the training tiers, including reciprocal associations. [Zhang et al., §3.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=4), [Limitations](https://aclanthology.org/2026.emnlp-main.595.pdf#page=9)

### Supervision and reranking controls

Unified supervision changes both the amount and the composition of training data. A size-matched study that adds relation and triplet examples separately could identify which signal drives the Tier 3 gain. The reranking comparison also uses one candidate generator and independent candidate scores. Reporting conditional ranking on queries with viable candidates alongside full-query metrics would help distinguish second-stage discrimination from gaps in candidate supply. The current evaluation shows how the tested combinations behave end to end. [Zhang et al., §4.2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=5), [§5.4](https://aclanthology.org/2026.emnlp-main.595.pdf#page=7), [Limitations](https://aclanthology.org/2026.emnlp-main.595.pdf#page=9)

## Takeaways

- **Information access belongs in a retrieval comparison.** Ontology annotations may contain evidence absent from a document. Direct access to those annotations changes the task the scorer can solve.
- **Grounding and relation retrieval reward different supervision.** Gains on three-way phenotype matching can coexist with lower scores on definition retrieval. The choice of checkpoint depends on the task.
- **Candidate coverage sets a reranker's reach.** Measuring it separately explains when a better score function can help and when the system needs different retrieval candidates.
- **Failure categories depend on their rules and denominator.** The error analysis diagnoses annotated overlap and reference ranks within top-rank mistakes. The split audit determines what can be inferred about transfer.

## Installation and Usage

### The released BM25 evaluation

The Python CLI includes the eight evaluation tasks and a BM25 backend. The example below pins the release checkout used for the review. On Python 3.11, the task checksums passed and the BM25 run returned an nDCG@10 of 0.087108 on Gene→Def, matching Table 2's 0.087 after rounding. This local example requires neither a GPU nor an API key. [Released code and instructions](https://github.com/cindyzhangxy/OntologyBench/tree/28b5b8330ae6eab7f8099b00a5aa2d4b0b515eff)

~~~bash
git clone https://github.com/cindyzhangxy/OntologyBench.git
cd OntologyBench
git checkout 28b5b8330ae6eab7f8099b00a5aa2d4b0b515eff
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
ontologybench-verify
ontologybench-evaluate --list-tasks
ontologybench-evaluate --backend bm25 --tasks 1A-R_gene_document_retrieval \
  --no-wandb --no-save
~~~

The GitHub package bundles candidate documents, queries, and relevance labels for evaluation. The Hugging Face release distributes positive pairs in train and test splits. The current software README also clarifies that the release excludes checkpoints and trainer states, although the proceedings appendix refers to saved trainer states. The verified run here covers the released dataset and lexical evaluator. [Hugging Face dataset](https://huggingface.co/datasets/cxyzhang/OntologyBench), [Release contents](https://github.com/cindyzhangxy/OntologyBench/tree/28b5b8330ae6eab7f8099b00a5aa2d4b0b515eff#what-is-released)

## References

- Xiao Yu Cindy Zhang, Wyeth W. Wasserman, and Jian Zhu. *OntologyBench: Can Dense Retrieval Satisfy Structured Biomedical Constraints?* EMNLP 2026. [ACL Anthology](https://aclanthology.org/2026.emnlp-main.595/), [arXiv:2609.08174](https://arxiv.org/abs/2609.08174)
- Figure 1 and Tables 1, 2, 3, 4, 12, and 13 are cropped from the EMNLP proceedings version. © 2026 Association for Computational Linguistics, CC BY 4.0. [Proceedings PDF](https://aclanthology.org/2026.emnlp-main.595.pdf), [ACL copyright policy](https://aclanthology.org/faq/copyright/), [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/)
- Software, released metric aggregates, and relevance data. [Pinned evaluation release](https://github.com/cindyzhangxy/OntologyBench/tree/28b5b8330ae6eab7f8099b00a5aa2d4b0b515eff), [Result provenance](https://github.com/cindyzhangxy/OntologyBench/tree/28b5b8330ae6eab7f8099b00a5aa2d4b0b515eff/results/paper), [OntologyBench dataset](https://huggingface.co/datasets/cxyzhang/OntologyBench)

## Further Reading

- **[Clinical Diagnostics in Human Genetics with Semantic Similarity Searches in Ontologies](https://pmc.ncbi.nlm.nih.gov/articles/PMC2756558/)** (Köhler et al., 2009): The methods behind Phenomizer and the use of HPO similarity to rank disease candidates.
- **[Self-Alignment Pretraining for Biomedical Entity Representations](https://arxiv.org/abs/2010.11784)** (Liu et al., NAACL 2021): SapBERT's approach to representing synonyms for biomedical entity linking.
- **[ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT](https://arxiv.org/abs/2004.12832)** (Khattab and Zaharia, SIGIR 2020): The MaxSim approach to preserving token-level comparisons in retrieval.
