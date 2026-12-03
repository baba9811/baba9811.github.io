---
layout: post
title: "[Paper Review] Spider 2.0: Evaluating Language Models on Real-World Enterprise Text-to-SQL Workflows"
date: 2026-12-03 18:52:02 +0900
description: "Spider 2.0 measures how language models explore schemas, use SQL execution feedback, and deliver the requested data artifact."
tags: [text-to-sql, sql, llm, agents, evaluation, benchmark]
categories: paper-review
giscus_comments: false
thumbnail: assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/fig1-enterprise-workflow.png
bibliography: papers.bib
toc:
  beginning: true
lang: en
permalink: /en/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/
ko_url: /papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/
---

{% include lang_toggle.html %}

## Metadata

| Field | Value |
|-------|-------|
| Authors | Fangyu Lei et al. (16 authors, HKU · Google · Salesforce Research and others) |
| Venue | ICLR · 2025 |
| arXiv | [2411.07763](https://arxiv.org/abs/2411.07763) |
| Code | [xlang-ai/Spider2](https://github.com/xlang-ai/Spider2) |
| Data | 632 enterprise data workflow tasks in the Spider 2.0 conference edition |
| <span style="white-space: nowrap">Review date</span> | 2026-12-03 |

## TL;DR

- Spider 2.0 evaluates 632 enterprise text-to-SQL tasks in which an agent can inspect databases and project files, execute queries, and revise its work. The final deliverable can be a text answer, a table, or a transformed database.
- Spider 2.0-lite and Spider 2.0-snow retain a SQL-only output contract. Both contain 547 tasks in the conference paper, with snow using Snowflake throughout.
- On full Spider 2.0, o1-preview with Spider-Agent reaches 21.36% success. DAIL-SQL with GPT-4o reaches 5.68% execution accuracy on lite, while an agent allowed to explore and execute reaches 23.40% on lite with o3-mini.
- The error analysis points to schema linking and analytical planning as separate bottlenecks. Providing the relevant SQL function documentation yields a small gain for GPT-4o and a decline for o1-preview in the tested DAIL-SQL setup.

## Introduction

A request for a daily sales activity report can fit in one sentence. Completing it may require reading a project’s definitions for leads and opportunities, locating the tables that track events, deciding which date to group each record by, and combining the results with a date spine. In the Salesforce example in Spider 2.0, those decisions are distributed across a repository and a database. The agent has to recover them before the report can be built. [Lei et al., Figure 1](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=2), [Appendix B.2](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=17)

{% include figure.liquid loading="eager"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/fig1-enterprise-workflow.png"
   class="img-fluid"
   alt="A sales report request, enterprise database schema, dialect documentation, and project files feed a model that runs SQL or Python and receives execution feedback."
   caption="Figure 1. Database schemas, documentation, project code, and SQL and Python execution feedback for a sales activity report"
   zoomable=true %}

The unit of evaluation is the completed task. A model can have the right API call or a query that the database accepts and still miss the requested deliverable. For a retention question, ranking cohorts by the number of people who returned can select a different cohort from ranking them by the share who returned. For a dbt project, a standalone result can look plausible while the dependent models still produce the wrong tables. These examples explain why the paper keeps both a workflow track and SQL-generation tracks. [Lei et al., §2.1](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=3), [Figure 5](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=9)

## Key Contributions

- **An interactive benchmark for data workflows.** Tasks cover cleaning, transformation, and analysis, with database interfaces, project context, and typed deliverables.
- **Two SQL-output settings.** Lite preserves multiple database systems and snow standardizes on Snowflake. These settings support comparisons with schema-conditioned text-to-SQL parsers.
- **Execution-based evaluation tied to each task.** Tests can select the fields that matter, preserve row order where it matters, and check destination tables for database outputs.
- **A baseline and diagnostic analyses.** Spider-Agent exercises exploration, execution, and repair. Subset comparisons, annotated errors, and prompt interventions help explain why a successful tool call rarely settles the task by itself.

## Related Work / Background

### Schema linking and execution feedback

Text-to-SQL systems traditionally take a question and a schema and produce an executable query. [Spider 1.0](https://arxiv.org/abs/1809.08887) emphasizes generalization to unseen database schemas and compositional queries. [BIRD](https://arxiv.org/abs/2305.03111) adds larger, noisier databases and emphasizes database values and external knowledge. [KaggleDBQA](https://aclanthology.org/2021.acl-long.176/) studies realistic questions over public databases with associated documentation. Spider 2.0 extends this line of work to large warehouse schemas, multiple SQL dialects, and work in existing codebases.

Schema linking means connecting words in the request to concrete database objects. A phrase such as “closed opportunities” may refer to one status column, a combination of flags, or a derived project model. A table with a suggestive name is a clue. Its columns, example rows, and documented definitions provide evidence about whether it actually represents the requested concept. A nested array adds another decision, since expanding it can change the number of rows before a join or aggregation.

An execution error can reveal a wrong type or an unavailable function. A successful run only establishes that the engine accepted a query and returned a result. The query can still apply the wrong denominator, join on an invalid key, or use a calendar different from the one in the request. Interactive coding benchmarks such as InterCode provide a precedent for closing the loop between code and observations. Spider 2.0 applies that loop to data tasks in which the model must also establish what a correct answer means. [InterCode](https://arxiv.org/abs/2306.14898)

## Method / Architecture

### 1. Interactive workflows and SQL-only outputs

In the full benchmark, the starting point is a question, a database interface, and a codebase with relevant configuration and documentation. The agent can look up schemas, sample rows, inspect files, run SQL or Python, and use the returned observations to choose its next action. It finishes by delivering the required artifact. Depending on the task, that can be a text or numeric answer, a table, or an updated database. The score is attached to that outcome.

Lite and snow supply a question, a database schema, and auxiliary documentation where applicable. The formal task asks for SQL. The evaluator runs the prediction and checks its result. Lite spans BigQuery, Snowflake, and SQLite. Snow uses Snowflake throughout. The paper also runs Spider-Agent in these settings, using an interactive solver while reporting EX on the lite and snow tasks. Distinguishing the solver’s access to tools from the scorer’s output contract makes the comparisons easier to read. [Lei et al., §2.1](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=3), [Table 4](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=7)

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/fig2-task-settings.png"
   class="img-fluid"
   alt="The parser at the top produces SQL from a question and schema. The agent below accesses a codebase, database, and documents, receives intermediate execution results, and delivers a final artifact."
   caption="Figure 2. SQL output in Spider 2.0-lite and snow, with execution feedback and final artifacts in the full Spider 2.0 setting"
   zoomable=true %}

### 2. Schema exploration and query repair

Spider-Agent implements a loop inspired by ReAct and InterCode. Its actions include shell commands, file creation and editing, cloud SQL execution, schema discovery, and row sampling. It can save a query result to a file or inspect it directly. An action returns an observation that can change the next step. The harness also defines terminal actions for completion or infeasibility. Appendix C.1 describes a 30-step heuristic and automatic stopping on three consecutive identical results or an action taking over 120 seconds. [Lei et al., Appendix C.1](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=35)

The patents trace makes the value of this loop concrete. The agent treats an integer-encoded date as a typed date and BigQuery rejects its function call. The feedback gives it a testable hypothesis about the representation. It eventually saves the CSV and submits it. That kind of repair has a clear signal. A query that calculates the wrong percentage can return ordinary-looking rows, leaving the agent to verify the intended numerator and denominator itself. [Lei et al., Appendix C.6, Figure 25](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=40)

### 3. Missing dbt models and dependency recovery

A dbt model is a transformation that can depend on source tables and other models. The Salesforce project ties together configuration, SQL, and dependencies for opportunities, contacts, accounts, and events. To build a benchmark task, the authors first run the project successfully, then remove SQL files along a selected data flow. They preserve contextual files such as YAML descriptions and ask for a user-facing report or transformation. The dependency diagrams help the annotators design the task. The agent works from the repository and database, without those diagrams.

Completing this exercise calls for locating the missing models, inspecting source data, writing files in the right place, running dbt, and checking the output relations. A successful case in the appendix writes two scripts, debugs them, and delivers a database. A failure trace for monthly recurring revenue misses the project’s documented classification rules. The latter is a grounding problem even if the model can produce a working SQL program. [Lei et al., Appendix B.2](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=17), [Appendix C.6](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=39)

## Evaluation Objectives / Metrics

### Task success and focused execution accuracy

The workflow score, **success rate (SR)**, averages binary verdicts from task-specific tests. The tests accept strings and numbers, tables, or databases depending on the expected artifact. String checks can look for required and excluded text, and numeric checks can specify precision. A database check can select the relevant destination tables and columns. This lets the score follow the requested operation, such as writing a derived table into a database.

For lite and snow, **execution accuracy (EX)** measures the proportion of predicted queries with a matching execution result under the task’s comparison rules. Appendix A describes a column-based containment check. Think of each reference column as a vector of cell values. Let $V\_i$ be the set of required reference column vectors for example $i$, and let $\widehat V\_i$ be the predicted column vectors. Over $N$ examples, a prediction contributes one if each required vector is present.

$$
\operatorname{EX}
= \frac{1}{N}\sum_{i=1}^{N} \mathbf{1}[V_i \subseteq \widehat V_i].
$$

The table grader can use `condition_cols` to select the columns of interest and `ignore_order` to determine whether row order matters. In the stock-report example, the test checks ticker and year-to-date change because those fields carry the requested information. The prediction can provide additional columns.

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/fig6-focused-evaluation.png"
   class="img-fluid"
   alt="The grader compares the ticker and year-to-date change values in the predicted and reference tables. Correct values in the two columns earn a score of one even when the prediction contains extra columns."
   caption="Figure 6. Focused comparison of ticker and year-to-date change columns with row order ignored"
   zoomable=true %}

This scoring design accepts syntactically different queries that deliver the same required values and saves some valid answers from overly rigid formatting checks. It also defines the scope of what is verified. A result can pass with incidental output columns, and matching one database snapshot leaves open whether the underlying query generalizes to other dates or distributions. [Lei et al., Appendix A](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=15)

## Evaluation Data and Pipeline

### Source selection, rewrites, and validation

Eight SQL-proficient authors annotated the benchmark. They selected databases with more than 200 columns or nested schemas, collected complex queries from tutorials and forums, and collected transformation projects from Fivetran and dbt resources. Candidate queries had to exceed 50 whitespace-delimited tokens. The pipeline then rewrote SQL, assembled context, wrote questions, built execution judges, and validated the annotations. For rewrites, the conference paper reports 84.2% surface changes and 42% semantic changes. These categories can overlap.

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/tab1-sql-rewrites.png"
   class="img-fluid"
   alt="The three surface categories are answer format, condition parameters, and advanced calculation. The three semantic categories are advanced requirements, merging related SQL queries, and modifying codebase files."
   caption="Table 1. Surface and semantic rewrite categories with SQL and project examples"
   zoomable=true %}

Surface rewrites modify conditions or the shape of the output. One example replaces an answer giving a single channel with a channel ranking. Table 1 also lists advanced calculations under surface rewrites. The semantic examples change the requirements, combine related queries, or modify project files. In the bike-trip example, estimating rides on rainy days requires identifying a relevant weather station and combining its observations with the trip data. These changes reduce the usefulness of directly retrieving a tutorial solution. The authors also ensure that rewritten SQL runs, finishes in an acceptable time, and produces a nonempty result.

The writers balance natural wording against output clarity. A workflow task can leave details to the repository, including YAML model descriptions or a predefined result file. The SQL-only version can expose more of those requirements in the question, since a parser does not get the project. At least three annotators reviewed the instruction, reference SQL, and evaluator for each task. The first validation round found errors in 45% of examples, and the second found errors in 5% after revisions. The authors also tested the automated scorers with incorrect outputs and valid outputs in alternative formats. [Lei et al., §2.2](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=4)

### Benchmark scale and SQL-length groups

Table 2 reports 632 tasks across 213 databases for full Spider 2.0. Its mean is 743.5 columns per database and 148.3 tokens per reference SQL, compared with 54.2 columns and 30.9 tokens for BIRD in that table. Lite has 547 tasks and 158 databases. Snow has 547 tasks and 152 databases. The paper splits difficulty by reference SQL length in whitespace tokens. Easy is below 80, medium is 80–159, and hard is 160 or more. The bins provide a reproducible grouping. Repository navigation, field semantics, or documentation can make an individual short query difficult. [Lei et al., Tables 2–3](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=5), [§3.1](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=6)

## Experimental Results

### Full-workflow success with Spider-Agent

On the 632-task benchmark, Table 6 reports 21.36% SR for Spider-Agent with o1-preview, 14.87% with Claude-3.5-Sonnet, and 12.34% with GPT-4o. Holding GPT-4o fixed across frameworks, CodeR reaches 7.91%, Reflexion 7.28%, and AutoEval 5.70%. The 4.43 percentage-point difference between Spider-Agent and CodeR suggests that the harness matters in this environment. The comparison changes the entire framework, so the gain cannot be assigned to any one action or prompt. [Lei et al., Table 6](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=7)

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/tab6-agent-results.png"
   class="img-fluid"
   alt="Spider-Agent scores 21.36% with o1-preview, 14.87% with Claude-3.5-Sonnet, and 12.34% with GPT-4o. With GPT-4o, CodeR, Reflexion, and AutoEval score 7.91%, 7.28%, and 5.70%."
   caption="Table 6. Full Spider 2.0 task success rate (SR, %) by model and agent framework"
   zoomable=true %}

### SQL-only baselines and agent-assisted execution

DAIL-SQL with GPT-4o scores 86.6% EX on Spider 1.0 and 57.4% on BIRD in Table 5. On Spider 2.0-lite it reaches 5.68%, and on snow it reaches 2.20%. CHESS with GPT-4o scores 3.84% on lite and 1.28% on snow. SFT CodeS-15B scores 0.73% on lite. The abstract’s 91.2% on Spider 1.0 and 73.0% on BIRD are earlier benchmark results cited for context.

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/tab5-parser-results.png"
   class="img-fluid"
   alt="Results for DIN-SQL, DAIL-SQL, CHESS, and SFT CodeS-15B. DAIL-SQL with GPT-4o scores 86.6% on Spider 1.0, 57.4% on BIRD, 5.68% on lite, and 2.20% on snow."
   caption="Table 5. Parser execution accuracy (EX, %) on Spider 1.0, BIRD, Spider 2.0-lite, and Spider 2.0-snow"
   zoomable=true avoid_scaling=true %}

With Spider-Agent, the leading lite result in Table 4 is o3-mini at 23.40% EX, a little above o1-preview at 23.22%. On snow, o1-preview leads at 23.77%. Within the snow run, its score falls from 39.84% on easy tasks to 15.61% on hard ones. This result illustrates how headroom persists after the solver gains an execution loop. The lite/snow numbers are EX, while Table 6 reports SR over full workflow artifacts. [Lei et al., Tables 4–6](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=7)

## Analysis / Ablation

### Nested schemas, documentation, and project context

Among non-dbt tasks, the reported success rate is 10.34% for examples with nested columns and 27.38% without them. The corresponding comparison for external documentation is 11.54% versus 26.64%. DBT project tasks reach 12.82% compared with 23.22% for non-dbt tasks, with 10 dbt successes reported. These groups differ in what they ask the model to do and can overlap in their sources of complexity. The gaps describe difficulty in the respective subsets. They leave open how much of each difference is caused by any individual property. [Lei et al., Tables 7–9](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=8)

The paper also compares the same 180 questions hosted on two engines. Appendix C.4 reports 12.78% on BigQuery and 6.6% on Snowflake. Matching the questions makes this a more informative dialect comparison than reading differences between unrelated leaderboard subsets. The estimate still belongs to the authors’ particular engine and evaluation setup. [Lei et al., Appendix C.4](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=37)

### Analytical planning and incorrect schema links

The authors sample 300 examples for error analysis. They report erroneous data analysis at 35.5%, wrong schema linking at 27.6%, and join errors at 8.3%. The data-analysis group includes intricate query planning (17.7% of all categorized errors), dialect-function usage (10.3%), and advanced calculation (7.5%). These are proportions from the error analysis and use a different denominator from the benchmark scores. [Lei et al., §4.2](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=8)

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/fig4-error-distribution.png"
   class="img-fluid"
   alt="Reported error shares are 35.5% data analysis, 27.6% schema linking, 11.5% condition filtering, 8.3% joins, 7.4% syntax, 5.1% excessive prompt length, and 4.7% misunderstanding external knowledge."
   caption="Figure 4. Shares of SQL generation errors (%) by category, including query planning, schema linking, and joins"
   zoomable=true %}

One example exposes a subtle error in the data grain before computing quantiles. The requested intervals are based on rounded trip durations, while the prediction applies `NTILE` to individual trips ordered by raw durations. Another example asks for the first-use cohort with the best fourth-week retention rate. The prediction ranks active-user counts. To calculate the requested rate, the query needs the start cohort, its initial size, and the number of those users active in the target week. A larger cohort can produce more returning users even with a smaller retained share. Query execution alone supplies no feedback about that discrepancy. [Lei et al., Figure 5](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=9)

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/fig5-sql-failure-cases.png"
   class="img-fluid"
   alt="Panel (a) compares grouping by rounded trip durations with grouping individual trips. Panel (b) compares ranking cohorts by fourth-week retention with ranking them by active-user counts."
   caption="Figure 5. Reference and predicted SQL and results for taxi trip duration quantiles (a) and fourth-week app retention (b)"
   zoomable=true avoid_scaling=true %}

### Oracle function documentation and few-shot examples

With oracle function documentation, the annotators choose relevant syntax and function descriptions for a task. That removes the need to retrieve those particular references. In Table 10, DAIL-SQL with GPT-4o goes from 5.68% to 5.85% EX on lite, while the o1-preview configuration goes from 12.60% to 9.51%. In Table 11, manually selected same-dialect demonstrations take DAIL-SQL with GPT-4o from 5.68% at zero-shot to 6.40% at one-shot and 6.76% at three-shot. The additional material yields small or mixed changes in these setups. The experiment does not isolate whether prompt length, example selection, or interpretation of the task explains the size of the changes. [Lei et al., Tables 10–11](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=9)

## Limitations and Critical Assessment

### Curated workflows and production conditions

The databases and projects are grounded in real resources, and the annotation deliberately selects complex, runnable tasks with checkable answers. The resulting distribution measures this curated part of enterprise work. An ambiguous request may come with conflicting metric definitions or require clarification. An organization may also judge the answer by who can access the underlying data, which warehouse resources a run consumes, or whether the result can be maintained over time. The benchmark’s artifact scores give limited evidence about these operational requirements.

### Snapshot-based correctness and intervention strength

A focused grader reduces false negatives when a valid result contains extra fields or uses a different layout. In return, it checks a defined set of outputs on the benchmark data. Two queries with different logic can agree on one snapshot. Counterexample datasets or additional fixtures would help distinguish coincidental matches from sound transformations. Similarly, the lower success rates for nested or documented tasks suggest where to investigate. Matched tasks in which one source of difficulty is changed would give stronger causal evidence.

### Agent budgets and reproducibility

More steps can make schema discovery and repairs possible while increasing model calls and database work. Appendix C.5 reports a mean API cost of 0.75 USD per instance for o1-preview with Spider-Agent and 0.32 USD for GPT-4o with Spider-Agent. The reported amounts are API-call costs in the paper’s experiments. Latency, warehouse usage, and behavior under a common cost budget would clarify trade-offs between frameworks. Reproducing the paper also requires tracking the benchmark version because the public project later changed its task organization. [Lei et al., Table 21](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=39)

## Takeaways

- Define the required deliverable before comparing solvers. A SQL program, a returned table, and a materialized dbt model expose different failure modes.
- Treat schema retrieval, business-rule grounding, and analytical planning as distinct evaluation targets. Good performance on one can conceal failure on another.
- Use execution feedback to repair observable errors. Validate denominators, join grain, and time boundaries independently when a query runs successfully.
- Keep the dataset snapshot, agent access, scoring mode, and budget together when recording a score. An EX result on lite and an SR result on the full suite describe different tests.

## Installation and Usage

The public release has changed since the conference snapshot. The project’s May 2025 update retired the combined Spider 2.0 workflow setting and introduced a separate 68-task Spider 2.0-DBT track. To inspect the released lite questions, use the pinned JSONL file below. The example uses the Python standard library and reads public task metadata without running SQL or calling a model. [Release notes](https://spider2-sql.github.io/)

```bash
commit=cafb867313aab4e674652054198f383cf4018943
curl -fsSL \
  "https://raw.githubusercontent.com/xlang-ai/Spider2/$commit/spider2-lite/spider2-lite.jsonl" \
  -o spider2-lite.jsonl
python3 - <<'PY'
import json
from pathlib import Path

with Path('spider2-lite.jsonl').open(encoding='utf-8') as source:
    records = [json.loads(line) for line in source if line.strip()]

example = next(item for item in records if item['instance_id'].startswith('local'))
print(len(records), example['instance_id'], example['db'])
print(example['question'])
PY
```

For scoring, the official evaluator accepts an instance-ID-named SQL file per prediction in `sql` mode, or saved execution results in `exec_result` mode. The SQL path runs queries against the target databases and requires the appropriate local data or cloud credentials. The evaluator README documents the expected directories and ships example submissions. [Spider 2.0-lite evaluation suite](https://github.com/xlang-ai/Spider2/blob/cafb867313aab4e674652054198f383cf4018943/spider2-lite/evaluation_suite/README.md)

## References

- Lei et al. (ICLR 2025). [Spider 2.0 conference paper](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf).
- Source figures and tables. [Figure 1](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=2), [Figure 2](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=3), [Table 1](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=4), [Tables 5 and 6](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=7), [Figure 4](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=8), [Figure 5](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=9), [Figure 6](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=15).
- [Spider 2.0 on arXiv](https://arxiv.org/abs/2411.07763).
- [Spider 2.0 project](https://spider2-sql.github.io/) and [released code and data](https://github.com/xlang-ai/Spider2).

## Further Reading

- **[Spider: A Large-Scale Human-Labeled Dataset for Complex and Cross-Domain Semantic Parsing and Text-to-SQL Task](https://arxiv.org/abs/1809.08887)** (Yu et al., 2018): The original cross-domain benchmark for generalizing to unseen database schemas and queries.
- **[Can LLM Already Serve as A Database Interface? A BIg Bench for Large-Scale Database Grounded Text-to-SQLs](https://arxiv.org/abs/2305.03111)** (Li et al., 2023): The BIRD benchmark and the significance of realistic data values, external evidence, and SQL efficiency.
- **[KaggleDBQA: Realistic Evaluation of Text-to-SQL Parsers](https://arxiv.org/abs/2106.11455)** (Lee et al., 2021): An evaluation of context and database documentation in realistic zero-shot parsing.
- **[InterCode: Standardizing and Benchmarking Interactive Coding with Execution Feedback](https://arxiv.org/abs/2306.14898)** (Yang et al., 2023): A framework for evaluating coding agents through actions and observed execution results.
