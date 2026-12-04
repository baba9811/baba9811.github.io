---
layout: post
title: "[논문 리뷰] Think-on-Graph 2.0: Deep and Faithful Large Language Model Reasoning with Knowledge-guided Retrieval Augmented Generation"
date: 2026-12-04 10:32:12 +0900
description: "지식 그래프로 읽을 문서를 찾고, 문서의 단서로 다음 그래프 경로를 고르는 ToG-2의 검색 루프와 실험을 살펴본다."
tags: [knowledge-graph, rag, multi-hop-reasoning, question-answering, llm]
categories: paper-review
giscus_comments: false
bibliography: papers.bib
toc:
  beginning: true
lang: ko
permalink: /papers/0054-think-on-graph-2-0-deep-and-faithful-large-language-model-re/
en_url: /en/papers/0054-think-on-graph-2-0-deep-and-faithful-large-language-model-re/
---

{% include lang_toggle.html %}

## 메타정보

| 항목 | 내용 |
|------|------|
| 저자 | Shengjie Ma et al. (저자 8명, IDEA Research · Renmin University of China · CUHK · HKUST) |
| 학회 | ICLR · 2025 |
| arXiv | [2407.10805v7](https://arxiv.org/abs/2407.10805v7) |
| Code | [DataArcTech/ToG-2](https://github.com/DataArcTech/ToG-2) |
| 데이터 | 공개 지식 중심 벤치마크 6개와 중국 기업 공시 기반 ToG-FinQA |
| <span style="white-space: nowrap">리뷰 일자</span> | 2026-12-04 |

## TL;DR

- Think-on-Graph 2.0(ToG-2)은 지식 그래프에서 문서 후보를 찾고, 그 문서에서 얻은 단서로 다음 그래프 탐색의 출발점을 고른다. 검색 결과가 다음 검색의 범위를 두 방향에서 바꾼다.
- GPT-3.5-turbo에서 AdvHotpotQA EM은 42.9%다. 같은 표의 Chain-of-Knowledge 6-shot 35.4%와 기존 Think-on-Graph 26.3%보다 각각 7.5%p, 16.6%p 높다.
- 중국 기업 공시에서 만든 97문항의 ToG-FinQA에서는 34.0%를 기록한다. Creak에서는 기존 ToG가 93.8%, ToG-2가 93.5%로 비슷하다.
- 그래프 탐색을 시작할 위치, 경로마다 읽을 문서, 답변을 확정할 시점을 잘 고르는 일이 중요하다. 검색 흔적은 근거를 검토할 수 있게 해 주며, 원문의 정답 점수와 소규모 수작업 분석은 서로 다른 증거를 제공한다.

## 소개 (Introduction)

Craig Virgin이 세운 일리노이주 고교 크로스컨트리 기록에 근접했던 선수의 출생지를 찾는다고 해 보자. 질문에는 Virgin과 일리노이가 나오지만 확인해야 할 선수의 이름은 없다. Virgin의 약력에서는 그의 출생지를 쉽게 찾을 수 있다. 대회나 기록 관련 페이지에서는 당시 기록에 근접한 선수를 알아낼 수도 있다. 그 선수의 출생지는 다시 다른 약력에 있을 가능성이 높다. 질의와 각 문서 사이의 유사도만으로 순위를 매기면 첫 문서에 담긴 이름이 둘째 문서의 검색어가 되는 과정을 놓치기 쉽다.

원문 그림 1은 이 질문을 네 가지 검색 방식으로 풀어 본다. 텍스트 기반 검색은 Virgin과 기록에 관한 페이지를 찾는다. 지식 그래프 검색은 그가 출전한 대회나 다닌 학교처럼 구조화된 관계를 따라갈 수 있다. 두 방식의 결과를 따로 수집해서 합쳐도, 일리노이에서 Carl Sandburg High School을 거쳐 Lukas Verzbicas로 이어지는 경로가 문서 검색에 쓰이지 않으면 선수의 약력까지 닿기 어렵다. ToG-2의 예시에서는 해당 경로로 찾은 문서가 기록과 선수의 연결을 뒷받침하고 출생지인 Kaunas를 제공한다. [Ma et al., Figure 1](https://arxiv.org/html/2407.10805v7#S1.F1)

{% include figure.liquid loading="eager"
   url="https://arxiv.org/html/2407.10805v7/fig_1.png"
   avoid_scaling=true
   class="img-fluid"
   alt="크로스컨트리 선수의 출생지 질문을 텍스트 검색, 지식 그래프 검색, 독립 결합, ToG-2로 각각 푸는 네 패널"
   caption="그림 1. 크로스컨트리 선수 출생지 질문에 대한 텍스트 검색, 그래프 검색, 독립 결합, ToG-2의 탐색 경로"
   zoomable=true %}

이 논문의 설계는 답변 직전에 어떤 정보를 한꺼번에 넘길지보다 검색 도중에 무엇을 읽을지에 초점을 둔다. 그래프 관계는 문서 컬렉션을 지나는 경로가 되고, 각 후보의 문서에는 그 경로를 한 홉 더 따라갈지를 판단할 신호가 들어 있다. 한 후보의 문서에서 찾은 증거는 당장 답을 완성하지 못해도 다음 검색 범위를 좁혀 준다. 반대로 시작 엔티티나 관계를 잘못 고르면 이후 단계에서 볼 수 있는 문서 자체가 달라진다. 같은 구성 요소가 성능 향상과 실패의 원인이 될 수 있다는 점에서 탐색 과정과 최종 정답을 함께 살펴볼 필요가 있다. [Ma et al., §§1, 3](https://arxiv.org/html/2407.10805v7#S3)

## 핵심 기여 (Key Contributions)

- **그래프와 문서 검색의 양방향 결합.** 선택한 그래프 관계로 후보 문서를 모으고, 문서 청크가 질문을 얼마나 뒷받침하는지로 다음 그래프 탐색의 후보를 줄인다.
- **관계 경로와 함께 평가하는 문서 청크.** 같은 엔티티 문서도 그 엔티티에 도달한 관계에 따라 질문에서 맡는 역할이 달라진다. ToG-2는 청크를 평가할 때 경로의 현재 관계를 짧은 문장으로 붙이고, 상위 청크의 점수를 엔티티로 되돌려 보낸다.
- **충분성 판단과 단서의 전달.** 라운드마다 LLM이 현재 얻은 자료로 답할 수 있는지 판단한다. 근거가 더 필요할 때는 이미 찾은 단서를 요약하고 추가로 찾을 정보를 질의에 반영한다.
- **공개 벤치마크와 금융 도메인의 교차 평가.** 위키 기반 과제, 중국 기업 공시 기반 다중 홉 QA, 네 가지 LLM 백본으로 검색의 효과가 달라지는 조건을 살펴본다.

## 관련 연구 / 배경 지식

### 문서 유사도와 지식 그래프 관계

텍스트 RAG는 질문과 관련된 문서 조각을 찾고, 그 조각을 생성 모델의 입력에 넣는다. 질문에 답을 담은 문서의 제목이나 개체 이름이 드러나면 유사도 검색이 유용하다. 질문에 이름이 없는 중간 엔티티를 알아내야 할 때는 한 단계가 더 필요하다. 최초 질의에서 낮은 순위를 받은 문서가 중간 엔티티를 알고 나면 가장 중요한 자료가 될 수 있다. 검색과 생성을 반복하는 ITER-RETGEN은 앞 단계에서 생성한 내용을 다음 검색에 반영하고, IRCoT는 추론의 중간 단계를 다음 검색과 번갈아 실행한다. 이런 계열에서는 추론 중 생성한 내용이 어디서 나온 단서인지도 다음 검색의 품질에 영향을 준다. [Shao et al.](https://aclanthology.org/2023.findings-emnlp.620/), [Trivedi et al.](https://arxiv.org/abs/2212.10509)

지식 그래프(knowledge graph, KG)는 사실을 주어, 관계, 목적어로 이루어진 트리플로 표현한다. 예를 들어 한 엔티티에서 `educated at` 관계를 따라가면 학교를 찾을 수 있다. 관계의 역방향을 탐색하면 해당 학교와 연결된 다른 인물도 후보가 된다. 단어가 얼마나 비슷한지와 별개로, 누구와 무엇이 어떤 관계로 이어지는지 검색할 수 있다는 점이 장점이다. 하지만 경기 기록을 불과 몇 초 차이로 놓쳤다는 문장이 위키백과에 있어도, 그 사실이 Wikidata의 트리플로 인코딩되어 있다는 보장은 없다. ToG-2에서는 그래프가 이런 문장이 들어 있을 법한 페이지를 찾는 데에도 쓰인다. [Ma et al., §§1–2](https://arxiv.org/html/2407.10805v7#S2)

### ToG, Chain-of-Knowledge, GraphRAG

원래 Think-on-Graph(ToG)는 질문에서 시작 엔티티를 고른 뒤 LLM으로 관계와 엔티티를 가지치기하면서 그래프 안의 트리플 경로를 이어 간다. 빔 폭을 제한하면 모든 경로를 펼치는 비용을 피할 수 있지만, 경로 선택이나 최종 답변에 사용할 수 있는 정보가 그래프의 표현 범위에 묶인다. Chain-of-Knowledge(CoK)는 Wikipedia, Wikidata, Wikitable 같은 이기종 소스의 증거로 추론 근거를 갱신한다. GraphRAG는 문서에서 그래프를 만들고 커뮤니티별 요약을 활용해 코퍼스 수준의 질문에도 답하도록 설계됐다. [Sun et al.](https://arxiv.org/abs/2307.07697), [Li et al.](https://arxiv.org/abs/2305.13269), [Edge et al.](https://arxiv.org/abs/2404.16130)

ToG-2에서 직접 비교할 지점은 이기종 자료를 쓰는가보다 <strong>개별 텍스트가 다음 그래프 경로를 결정하는가</strong>에 있다. ToG-2는 각 홉의 이웃 엔티티에 연결된 문서를 채점하고, 상위 청크가 나온 엔티티만 다음 홉의 출발점으로 남긴다. 질문 중심의 국소 탐색과 문서 전체 구조를 요약하는 검색은 겨냥하는 문제가 다르다. 논문에서 GraphRAG의 직접 비교는 금융 데이터셋 한 곳에 한정되므로, 코퍼스 전체 요약이나 다른 유형의 QA로 결과를 확장하기는 어렵다. [Ma et al., §§2, 4.2](https://arxiv.org/html/2407.10805v7#S4.SS2)

## 방법 / 아키텍처 상세

### 엔티티 링킹과 초기 충분성 판단

입력은 질문 $q$다. 먼저 질문 속 표현을 지식 그래프의 엔티티 ID에 연결한다. 같은 이름을 가진 엔티티를 구분하고, 서로 다른 표기가 같은 개체를 가리킬 때도 하나의 ID로 모을 수 있어야 한다. 논문의 위키 실험에서 사용한 도구는 Azure의 엔티티 링킹 API다. 그 뒤 Topic Prune(TP) 프롬프트로 연결된 후보 가운데 어느 엔티티를 탐색 시작점으로 쓸지 고른다. 초기 후보 수는 LLM이 정한다. 예컨대 인도네시아 수도가 어느 섬에 있는지 묻는 예시 프롬프트에서는 Indonesia가 구체적인 시작점이고, 일반 개념인 island는 가지치기 대상이다. [Ma et al., §3.1 및 Table 14](https://arxiv.org/html/2407.10805v7#S3.SS1), [Appendix E](https://arxiv.org/pdf/2407.10805v7#page=21)

첫 홉을 열기 전에 시작 엔티티에 연결된 문서에서 관련 청크를 뽑는다. LLM이 원래 갖고 있던 지식과 초기 문서로 답할 수 있다고 판단하면 여기서 반환한다. LLM이 정보가 더 필요하다고 판단한 질문으로 그래프 탐색 비용을 제한하는 구조다. 초기 판단이 틀리면 답에 필요한 관계를 열어 보기 전에 탐색이 끝날 수 있다. 이 단계의 충분성은 검색기의 점수에 걸어 둔 고정 임계값이 아니라 프롬프트에 대한 모델의 판단으로 결정된다.

{% include figure.liquid loading="lazy"
   url="https://arxiv.org/html/2407.10805v7/fig2.png"
   avoid_scaling=true
   class="img-fluid"
   alt="Illinois와 Craig Virgin에서 도달한 학교와 인물의 문서를 평가해 다음 후보를 남기고, 충분성 판단에 따라 답변하거나 다음 라운드를 여는 흐름"
   caption="그림 2. 시작 엔티티 선정, 관계 가지치기, 문서 기반 엔티티 가지치기와 라운드별 종료 판단"
   zoomable=true %}

### 관계 가지치기와 이웃 엔티티 확장

시작 엔티티에서 한 홉씩 확장할 때, 우선 각 엔티티에 연결된 관계 유형과 방향을 읽는다. 식 (1)의 방향 플래그 덕분에 현재 엔티티가 트리플의 주어인 경우와 목적어인 경우를 모두 다룬다. 식 (2)는 각 시작 엔티티의 관계 목록을 LLM에 따로 보내고, 식 (3)은 모든 시작 엔티티의 목록을 한 프롬프트에 담는다. 전자는 한 번에 판단할 후보가 적고, 후자는 호출 수를 줄이면서 여러 분기를 한꺼번에 고려할 수 있다. 목록이 길면 작은 모델이 각 관계의 의미를 놓칠 수 있으므로 두 방식의 성능 차이는 입력과 모델에 따라 달라진다.

관계 가지치기(Relation Prune, RP)가 끝난 뒤에는 선택한 관계와 방향으로 실제 이웃을 조회한다. LLM이 이름을 그럴듯하게 만들어 내는 대신, 그래프에 연결된 엔티티를 후보로 쓴다. 한 관계에 학교나 인물처럼 수많은 이웃이 달려 있을 수 있어 관계 수를 제한해도 엔티티 후보가 크게 늘어날 수 있다. 이때 선택지가 넓다는 점은 근거를 발견할 기회를 주고, 뒤 단계에서 읽거나 평가해야 할 문서 수도 늘린다. [Ma et al., §3.2.1, 식 (1)–(4)](https://arxiv.org/html/2407.10805v7#S3.SS2)

### 관계 문장을 붙인 청크 점수

후보 엔티티에 연결된 문서들을 청크로 나눈다. 해당 후보와 만난 관계를 짧은 문장으로 바꿔 청크에 붙인 뒤, dense retrieval model(DRM)로 질문과의 관련성을 매긴다. 식 (5)의 동작을 아래처럼 적을 수 있다. $c$는 후보, $x$는 후보 문서의 청크, $P^c$는 그 후보로 이어진 현재 관계의 정보다. 논문은 이 연결 정보를 트리플을 문장화하는 함수로 표현한다.

$$
\begin{aligned}
s(c,x) &= \operatorname{DRM}\bigl(q,[T(c):x]\bigr), \\
T(c) &= \operatorname{tripleSentence}(P^c).
\end{aligned}
$$

예를 들어 같은 학교 문서를 읽어도 “이 학교는 일리노이에 있다”는 연결과 “Craig Virgin이 이 학교에 다녔다”는 연결은 질문의 다른 부분을 뒷받침한다. 이 연결을 청크에 붙이면 문서 조각의 내용과 해당 문서를 열게 된 이유를 함께 채점할 수 있다. 그래프는 어떤 문서를 평가할지 먼저 제한하고, 검색 모델은 제한된 후보군에서 질문에 맞는 부분을 찾아낸다. 본 실험에서 청크를 검색할 때 사용한 BGE-Embedding은 별도로 미세조정하지 않았다. [Ma et al., §§3.2.2, 4.3](https://arxiv.org/html/2407.10805v7#S3.SS2), [구현 설정](https://arxiv.org/pdf/2407.10805v7#page=7)

### 청크 순위 기반 다음 프런티어

문서에서 얻은 점수를 다음 탐색에 돌려주는 부분이 식 (6)이다. 현재 라운드의 후보 청크를 점수로 정렬하고 상위 $K$개를 답변에 쓸 문맥으로 고른다. $s\_k$는 전체 순위에서 $k$번째 청크 점수, $c\_k$는 그 청크가 속한 엔티티다. 같은 엔티티에서 나온 청크들의 점수에 순위 감쇠를 적용한 뒤 합산한다.

$$
\operatorname{score}(c)
  = \sum_{k=1}^{K} s_k\,e^{-\alpha k}\,
    \mathbf{1}\{c_k=c\}.
$$

$\alpha$가 양수면 상위 청크일수록 가중치가 크다. 상위권에 관련 문장이 여러 개 남은 엔티티는 점수를 더 받을 수 있다. 여러 문장이 사실상 같은 단서를 반복하면 점수에 중복 신호가 들어갈 여지도 있다. 이 식 자체에는 문서 길이나 후보별 중복을 보정하는 항이 없다. 후보를 합산 점수로 정렬하고 상위 $W$개를 다음 라운드의 시작점으로 남긴다. 문서 기반 엔티티 가지치기(Entity Prune, EP) 때문에 어느 문서가 상위에 올랐는지가 다음 그래프 경로를 바꾼다.

리뷰에서 만든 간단한 예를 들어 보자. 같은 라운드에서 학교 A의 문장들이 1위와 3위, 선수 B의 문장이 2위에 올랐다고 하자. A는 두 문장의 감쇠 점수를 합하고 B는 한 문장의 감쇠 점수를 받는다. 폭이 1이면 이 합계의 승자에서만 다음 홉을 확장한다. 문장 1위가 나온 엔티티가 유리하지만, 여러 문장이 모인 다른 엔티티가 이길 수도 있다. 반대로 유용한 문장이 전체 상위 $K$ 밖으로 밀리면 그 문장은 순위 합산에 기여하지 못한다. $W$가 그래프 분기 수를 정한다면 $K$는 그 분기를 평가하는 데 반영되는 문맥의 범위를 정한다. [Ma et al., 식 (6)](https://arxiv.org/pdf/2407.10805v7#page=6)

그림 2에서는 Illinois와 Craig Virgin에서 시작한다. 후보인 Carl Sandburg High School, Lebanon High School, 1984 Summer Olympics의 문맥이 남는 동안 Evan Jager는 가지치기된다. 다음 라운드에서 학교와 연결된 Lukas Verzbicas, 그리고 다른 경로의 IHSA가 등장한다. 문서가 직접 답을 주기 전에도 경로를 고르는 데에 기여함을 보여 주는 대목이다. [Ma et al., Figure 2](https://arxiv.org/html/2407.10805v7#S2.F2)

### 답변 생성과 다음 질의의 단서

식 (7)에서 답변 모델에 들어가는 정보는 질문, 현재까지의 트리플 경로, 선정한 청크, 이전 라운드의 단서 요약이다. LLM은 이 자료와 자체 지식을 사용해 충분성을 판단하고, 답할 수 있으면 답을 출력한다. 정보가 부족하면 현재까지 확인한 유용한 내용을 단서로 남긴다. Appendix E의 두 번째 예에서는 구단 소유주가 David Beckham이라는 점을 바탕으로 Inter Miami CF라는 팀을 확인했지만, 제시된 문서만으로 감독이 누구인지 확인할 수 없어 팀 이름을 다음 라운드 단서로 돌려준다.

저자들은 별도 프롬프트로 어떤 자료가 더 필요한지 추정하고 다음 검색 질의를 다시 쓰는 방식도 제시한다. 식 (7)과 Algorithm 1에서 직접 반환하는 값은 답 또는 단서이고, 질의 재작성 프롬프트는 Appendix E Table 19에 있다. 모든 라운드가 막히면 Algorithm 1은 최대 깊이에서 실패를 반환하거나 최선의 답을 내는 두 경우를 남겨 둔다. 이 구조는 검색 기록을 남기지만 충분성 판단의 사후 검증과는 별개다. 앞선 요약에 생긴 오류가 다음 질의에 포함될 수 있고, 정답이 나와도 어떤 문장이 주장을 뒷받침하는지는 따로 확인해야 한다. [Ma et al., §3.3](https://arxiv.org/html/2407.10805v7#S3.SS3), [Algorithm 1](https://arxiv.org/pdf/2407.10805v7#page=13), [프롬프트 원문](https://arxiv.org/pdf/2407.10805v7#page=25)

## 평가 목표 / 지표 정의

### 응답의 정답 일치와 검색 근거

실험이 먼저 묻는 것은 동일한 언어 모델이 외부 지식에 접근할 때 정답을 더 많이 맞히는가다. 저자들은 지식 기반 QA, 문서 QA, 슬롯 채우기에 Exact Match(EM)를 쓰고, 진위 판단 과제인 FEVER와 Creak에는 정확도(Accuracy)를 쓴다. 둘 다 문항 단위로 답을 평가한다. 여러 표현이 가능한 개방형 답에서는 별칭이나 지명 범위 때문에 올바른 내용이 오답으로 집계될 수 있다. 공개 평가 코드의 `exact_match`는 정규화한 문자열의 포함 관계도 허용하므로, 코드의 모든 판정을 문자 단위의 완전 일치로 해석할 수는 없다. [Ma et al., §4.1 및 Appendix B.1](https://arxiv.org/html/2407.10805v7#S4.SS1), [공개 평가 코드](https://github.com/DataArcTech/ToG-2/blob/1906be62b8f234612b8f1d18d652b9280a056353/eval/utils.py#L144-L150)

저자들은 정답 점수와 함께, 정답을 낸 경우에 어떤 트리플이나 문장이 답변에 기여했는지도 소규모로 분류한다. 문서까지 도달했는지는 검색 과정의 결과이고, 도달한 문서가 실제 결론을 뒷받침하는지는 근거 검토의 결과다. 이 구분을 두고 보면 문서 없이도 맞히는 문제, 문서 속 세부 사실을 찾아야 하는 문제, 둘 이상의 소스에서 부분 답을 얻어 합쳐야 하는 문제 사이의 차이가 드러난다. [Ma et al., §4.7](https://arxiv.org/html/2407.10805v7#S4.SS7)

## 평가 데이터와 파이프라인

### Wikipedia·Wikidata와 중국 기업 공시

공개 벤치마크는 WebQSP와 QALD-10-en(지식 기반 QA), AdvHotpotQA(HotpotQA의 어려운 부분집합), Zero-Shot RE(슬롯 채우기), FEVER와 Creak(사실 검증)이다. 검색에 Wikipedia와 Wikidata 전체를 쓰기 때문에 소수의 후보 문단을 미리 정해 준 평가보다 탐색 범위가 넓다. 비교에는 직접 답변, CoT, self-consistency를 결합한 CoT, Vanilla RAG, 기존 ToG, CoK가 포함된다. 논문의 Vanilla RAG도 엔티티 문서에서 텍스트를 검색하므로 성능 차이에는 홉을 확장하면서 검색 대상을 바꾸는 효과가 포함된다. [Ma et al., §§4.1–4.2](https://arxiv.org/html/2407.10805v7#S4.SS1)

금융 평가용 ToG-FinQA는 2023년 중국 기업 공시 문서 17,013건에 조직 엔티티를 연결한 코퍼스다. 그래프는 엔티티 671,806개, 엣지 565,994개를 포함한다. 저자들은 공급자나 고객, 자회사, 대량 거래 등 일곱 유형의 관계를 정의하고, 공급자–고객–공급자처럼 미리 정한 관계 유형의 조합으로 경로 후보를 뽑았다. 이어서 경로와 연결 문서를 사람이 검토해 객관적 답을 정할 수 있는 다중 홉 문항 97개를 만들었다. 동일한 고객을 둔 기업을 그래프에서 찾고 제품이나 사업 영역이 일치하는지 공시 문서에서 확인하는 식이다. 이 구성은 그래프와 문서가 모두 쓰이는 문제를 살펴보기에 적합하며, 실제 서비스에서는 먼저 이런 연결이 충분히 갖춰져 있는지도 확인해야 한다. [Ma et al., Appendix C 및 Figure 7](https://arxiv.org/html/2407.10805v7#A3), [금융 사례](https://arxiv.org/html/2407.10805v7#A4.F7)

### 탐색 예산과 프롬프트 조건

논문 4.3절의 기본 보고값은 폭 $W=3$, 최대 깊이 $D=3$, relation score cutoff 0.2, 문맥 수 $K=10$, 생성 temperature 0이다. 관계는 점수 임계값으로 먼저 거른 뒤 폭에 맞춰 상위를 취한다. 대부분의 데이터셋은 답변 추론에 예시 두 개를 넣고, FEVER는 CoK를 따라 3-shot과 6-shot을 별도로 실험하며 먼저 self-consistency를 적용한다. 여기서 shot은 프롬프트에 보여 주는 예시의 개수이고, 실제로 열어 보는 그래프 경로의 폭과는 별개다.

4.3절은 10개 상위 문장을 엔티티 점수 계산에 유지한다고 설명한다. 어느 범위에서 순위를 매기는지는 3.2.2절과 식 (6)이 명시한다. 동일 라운드의 상위 청크에 순위를 매긴 다음, 각 청크의 점수를 원래 엔티티에 더한다. 공개 코드의 기본 설정은 구현 세부를 살펴보는 자료이며, 아래 벤치마크 수치는 arXiv v7에서 보고된 실험 조건을 기준으로 삼았다. [Ma et al., §§3.2.2, 4.3](https://arxiv.org/html/2407.10805v7#S3.SS2.SSS2), [실험 설정](https://arxiv.org/html/2407.10805v7#S4.SS3)

## 실험 결과

### GPT-3.5-turbo의 벤치마크별 성능

<div class="table-responsive" markdown="1">

| 데이터셋 | 지표 | ToG-2 | 표에서 가장 높은 비교 결과 |
| --- | --- | ---: | ---: |
| WebQSP | EM | **81.1%** | CoK 77.6% |
| AdvHotpotQA | EM | **42.9%** | CoK 35.4% |
| QALD-10-en | EM | **54.1%** | ToG 50.2% |
| Zero-Shot RE | EM | **91.0%** | ToG 88.0% |
| FEVER, 3-shot | 정확도 | 63.1% | CoK **63.5%** |
| FEVER, 6-shot | 정확도 | **59.7%** | CoK 58.5% |
| Creak | 정확도 | 93.5% | ToG **93.8%** |
| ToG-FinQA | EM | **34.0%** | ToG 14.0% |

</div>

가장 큰 공개 벤치마크 차이는 AdvHotpotQA에서 보인다. 42.9%는 CoK 6-shot의 35.4%보다 7.5%p, 기존 ToG의 26.3%보다 16.6%p 높다. WebQSP는 가장 높은 비교 결과보다 3.5%p, QALD-10-en은 표에 표시된 값을 기준으로 3.9%p, Zero-Shot RE는 3.0%p 높다. 여러 사실을 이어야 하는 문서 QA에서 기존 트리플 탐색과의 차이가 특히 크다. 한편 AdvHotpotQA와 FEVER의 CoK 값은 이 논문 저자들이 똑같은 실험을 다시 수행한 값이 아니라 CoK 논문에서 인용한 결과다. [Ma et al., Table 1](https://arxiv.org/html/2407.10805v7#S4.T1)

FEVER의 6-shot 조건과 ToG-FinQA를 포함해 세면 초록의 “7개 중 6개”와 일치한다. FEVER에서 6-shot은 ToG-2가 1.2%p 높고, 3-shot은 CoK가 0.4%p 높다. Creak에서는 ToG가 0.3%p 앞선다. Appendix B.2의 수작업 분류에서 Creak은 트리플이 주된 근거인 사례가 42%였다. 트리플을 통해 필요한 사실을 곧장 판단할 수 있는 문제에서는 추가 텍스트를 읽는 비용이 들어가도 더 맞힐 여지가 작다. 형식은 틀렸지만 같은 뜻의 답이나, 문서에 표현된 내용과 벤치마크 라벨이 미묘하게 다른 경우도 있다. [Ma et al., Table 1 및 Appendix B.2](https://arxiv.org/html/2407.10805v7#S4.T1), [Creak 사례](https://arxiv.org/html/2407.10805v7#A2.SS2)

ToG-FinQA에서는 GraphRAG가 6.2%, ToG가 14.0%, ToG-2가 34.0%를 기록한다. Vanilla RAG와 CoT는 0%다. 이 평가에서 그래프에 저장된 고수준 관계와 문서 속 세부 사실을 결합하는 방법이 강했다. 절대 점수로 보면 ToG-2도 문항의 과반을 해결하지 못한다. GraphRAG는 저자들이 대규모 코퍼스의 인덱싱 비용을 이유로 ToG-FinQA에서만 실행했다. 따라서 비교 범위도 이 97문항과 해당 인덱스 설정으로 좁혀 해석해야 한다. [Ma et al., Table 2](https://arxiv.org/html/2407.10805v7#S4.T2)

### 백본별 직접 답변과 ToG-2

<div class="table-responsive" markdown="1">

| 백본 | AdvHotpotQA EM | FEVER 정확도 | ToG-FinQA EM |
| --- | ---: | ---: | ---: |
| Llama-3-8B | 20.8% → 34.7% | 35.5% → 52.9% | 0% → 8.2% |
| Qwen2-7B | 17.9% → 30.8% | 38.6% → 53.1% | 0% → 10.3% |
| GPT-3.5-turbo | 23.1% → 42.9% | 51.8% → 63.1% | 0% → 34.0% |
| GPT-4o | 47.7% → 53.3% | 66.2% → 70.1% | 0% → 36.1% |

</div>

화살표 왼쪽은 직접 답변, 오른쪽은 같은 백본에 ToG-2를 적용한 결과다. AdvHotpotQA와 FEVER에서는 두 소형 모델이 검색을 붙였을 때 GPT-3.5-turbo의 직접 답변 점수를 넘어선다. 표에서 사용한 모델은 Llama-3-8B와 Qwen2-7B다. GPT-4o도 두 공개 과제에서 점수가 오른다. 다만 AdvHotpotQA에서 GPT-4o의 +5.6%p와 GPT-3.5-turbo의 +19.8%p는 각자의 출발점이 달라, 향상 폭만으로 최종 성능을 비교하기 어렵다. [Ma et al., Table 3](https://arxiv.org/html/2407.10805v7#S4.T3)

금융 문항에서는 네 백본의 직접 답변이 모두 0%다. 같은 프레임워크를 적용해도 소형 모델은 8.2%와 10.3%에 머물고, GPT-3.5-turbo와 GPT-4o는 34.0%와 36.1%에 도달한다. 외부 지식에 접근하더라도 어떤 관계를 열고 긴 문서에서 필요한 사실을 골라 연결하는지에 따라 격차가 남는다. 백본은 답변 생성뿐 아니라 관계와 단서의 판단에도 관여하므로, 이 표는 모델 크기나 생성 능력 한 가지 요소만 바꾼 결과로 해석하기 어렵다. [Ma et al., §4.5.1](https://arxiv.org/html/2407.10805v7#S4.SS5.SSS1)

## 결과 분석 / Ablation

### 엔티티 가지치기와 문맥 수

표본 AdvHotpotQA에서 문맥 수를 10으로 고정한 그림 3의 왼쪽 패널은 BGE-Reranker 38, MiniLM 36, LLM 34, BGE-Embedding 33, BM25 30의 EM 점수를 보여 준다. 오른쪽 패널에서 문맥 수가 3일 때는 LLM 38, BGE-Reranker 34다. 문맥 수가 10으로 늘면 BGE-Reranker 37, LLM 34로 순서가 바뀐다. 왼쪽의 모델 비교와 오른쪽의 문맥 수 비교는 각 패널의 점수를 그대로 읽어야 한다. 이 비교는 엔티티를 고르는 데 쓸 채점기의 변경이며, 최종 답변 모델을 BGE로 바꾸는 실험은 아니다.

{% include figure.liquid loading="lazy"
   url="https://arxiv.org/html/2407.10805v7/f3ab.png"
   avoid_scaling=true
   class="img-fluid"
   alt="왼쪽은 다섯 엔티티 가지치기 도구의 EM, 오른쪽은 문맥 수 3, 5, 10에서 LLM과 BGE-Reranker의 EM을 비교한 막대 그래프"
   caption="그림 3. AdvHotpotQA EM의 엔티티 가지치기 도구별 비교(왼쪽)와 문맥 수별 LLM·BGE-Reranker 비교(오른쪽)"
   zoomable=true %}

LLM에 청크를 모아서 판단하게 하면 문맥 사이의 관계까지 고려할 여지가 있다. 반면 관련성이 낮은 문단도 프롬프트에 들어오면 짧은 단서를 구분하기 어려워질 수 있다. reranker는 후보를 점수화하는 일을 생성 모델과 나눠 맡길 수 있다. 그림 3에서는 후보 문맥 수를 늘렸을 때 도움이 되는 판단 방식과 오히려 점수가 내려가는 판단 방식이 갈렸다. 어떤 방식이 좋은지 결정하려면 문서 한 건의 품질과 한 번에 읽는 문맥 수를 함께 바꿔 보는 편이 이 실험의 취지에 가깝다. [Ma et al., Figure 3](https://arxiv.org/html/2407.10805v7#S4.F3)

### 탐색 폭·깊이와 단서 요약

그림 4의 깊이 3에서 폭을 2, 3, 4로 바꾸면 EM은 37.7, 40.9, 42.9다. 폭 3에서 깊이 4로 늘려도 40.9에 머물고, 폭 4에서는 42.9에서 42.5로 낮아진다. 이 그리드의 최고점은 폭 4에 해당하며, 4.3절의 기본값은 폭 3이다. 관계 임계값을 0.2, 0.5, 0.8로 바꾼 별도 실험은 각각 42.9%, 43.2%, 40.0%를 기록했다. 높은 점수를 받은 관계만 남기면 정답에 닿는 데 필요한 중간 관계도 함께 버릴 수 있다. 방향의 후보를 넓히는 것과 한 방향을 더 오래 파는 것이 서로 같은 효과를 내지 않는 이유다. [Ma et al., Figure 4](https://arxiv.org/html/2407.10805v7#S4.F4), [관계 임계값 비교](https://arxiv.org/html/2407.10805v7#A2.T10)

Table 7에서 시작 엔티티 가지치기를 끄면 WebQSP는 81.1%에서 77.6%로 내려간다. 이 상태에서 단서 요약도 제거하면 AdvHotpotQA는 41.9%에서 40.2%, QALD-10-en은 52.9%에서 49.9%로 내려가지만 WebQSP는 77.6%에서 78.0%로 소폭 오른다. 단서 요약은 이미 시작점 가지치기가 빠진 설정에서 비교됐으므로, 전체 시스템에서 요약만 뺐을 때의 효과로 읽기 어렵다. 초기 엔티티를 먼저 잘 추리는 이점과 여러 단계에 걸쳐 정보를 보존하는 이점도 과제별로 크기가 다르다. [Ma et al., Table 7](https://arxiv.org/html/2407.10805v7#A2.T7)

### 평균 실행 시간과 LLM 호출

HotpotQA의 Table 9에서 ToG-2는 문항당 평균 27.3초와 API 호출 5.4회, ToG는 69.3초와 16.3회, CoK는 30.1초와 11회를 기록했다. NaiveRAG는 10.2초와 1회이며, 이 시간 비교에서는 ToG-2가 마주친 엔티티 문서들을 모아 검색 코퍼스를 구성했다. 전체 Wikipedia 검색 환경의 지연 시간으로 일반화하기 어려운 이유다. 보고된 실측 평균에는 그래프 탐색을 짧게 마치는 질문도 포함된다. [Ma et al., Table 9](https://arxiv.org/html/2407.10805v7#A2.T9)

저자가 제시한 결합 관계 프롬프트의 탐색 상한은 $2D+(D-1)+1$회, 깊이 3에서 9회다. 각 홉의 관계 선택과 충분성 판단, 홉 사이 질의 재작성, 시작 엔티티 가지치기를 세었다. 이 수치는 논문이 정의한 탐색 호출의 상한으로, 별도 self-consistency 실행이나 외부 데이터 조회 횟수까지 합한 수치는 아니다. Table 8에서는 AdvHotpotQA의 평균 탐색 깊이가 1.71에서 2.17로 늘어났는데도 관계 가지치기가 반복당 13.8초에서 6.1초, 엔티티 가지치기가 6.3초에서 4.3초로 줄었다. 여러 경로를 한 프롬프트에 넣고 엔티티 점수 계산을 검색기로 옮긴 효과를 볼 수 있다. [Ma et al., §4.6 및 Table 8](https://arxiv.org/html/2407.10805v7#S4.SS6), [실행 시간 비교](https://arxiv.org/html/2407.10805v7#A2.T8)

### 트리플과 문서의 기여 유형

저자들은 AdvHotpotQA 추론 결과 50개를 뽑고, 정답으로 분류한 사례에서 답에 어떤 근거가 기여했는지 살폈다. Table 4의 비율은 직접 답변 16.13%, 트리플 중심 9.68%, 문서 중심 41.94%, 둘 다 사용 32.26%다. 이 비율을 추출한 50문항 전체의 분포나 전체 데이터셋의 결과로 확대할 수는 없다. 문서 중심 사례도 관련 문서에 도달하는 동안 그래프의 도움을 받을 수 있다. [Ma et al., Table 4](https://arxiv.org/html/2407.10805v7#S4.T4)

{% include figure.liquid loading="lazy"
   url="https://arxiv.org/html/2407.10805v7/fig_case.png"
   avoid_scaling=true
   class="img-fluid"
   alt="왼쪽은 밴드 멤버 문서에서 사진작가의 국적을 찾는 사례, 오른쪽은 트리플로 Black Seminoles를 식별하고 문서에서 정착지를 찾는 사례"
   caption="그림 5. Crestfallen 사진작가 국적의 문서 근거(왼쪽)와 Black Seminoles 정착지의 트리플·문서 근거(오른쪽)"
   zoomable=true %}

그림 5의 왼쪽은 Crestfallen에서 The Smashing Pumpkins를 거쳐 멤버 Billy Corgan의 문서를 읽는 경우다. 문서에 사진작가 Yelena Yemchuk의 국적과 밴드의 앨범 작업에 참여했다는 내용이 있다. 그래프는 페이지까지 가는 역할을 하고, 국적 자체는 문서에서 나온다. 오른쪽은 Seminole에 연결된 Black Seminoles를 트리플로 식별하고 정착 지역은 문서에서 확인한다. 두 사례의 차이는 그래프를 몇 번 열었는지가 아니라, 최종 답을 구성하는 사실이 그래프에서 직접 나왔는가에 있다. 왼쪽에 보이는 문장만으로는 특정 작품의 아트워크까지 명시적으로 연결되는지 재확인이 필요하다는 점도 이 그림에서 읽을 수 있다. [Ma et al., §4.7 및 Figure 5](https://arxiv.org/html/2407.10805v7#S4.F5)

## 한계와 비판적 평가

### 누락된 관계와 새로운 도메인

HotpotQA 100문항에서 발견된 관계와 후보 엔티티를 무작위로 일부 제거한 실험은 원래 그래프에서 43%, 80% 유지 시 41%, 50% 유지 시 35%, 30% 유지 시 23% EM을 기록했다. 30% 유지 조건에서 폭을 8, 깊이를 2로 바꾸면 29%로 회복한다. 이 경우 더 넓게 살피면 우회로를 발견할 수 있는 문항이 늘지만, 어떤 도메인에서 관계 유형 자체가 빠지거나 ID와 문서 연결이 틀리면 폭을 늘려도 필요한 문서를 열지 못할 수 있다. ToG-FinQA 문항은 이미 찾은 경로를 사람이 검토해 구성했다. 임의로 들어오는 금융 질의에도 같은 밀도로 유용한 경로가 있을지는 이 실험만으로 판단하기 어렵다. [Ma et al., Table 11과 Appendix C](https://arxiv.org/html/2407.10805v7#A2.T11), [금융 데이터 구축](https://arxiv.org/html/2407.10805v7#A3)

### 채점 방식과 근거 충실성

Table 5에서 자동 채점으로 오답 처리된 표본 가운데, 환각으로 분류된 비율은 ToG-2 without self-consistency 9.7%, GPT-3.5-SC 72.7%다. ToG-2의 오답 중 48.3%는 필요한 정보가 소스에 없거나 검색되지 않은 경우였고, 38.7%는 사람이 정답 취지에 부합한다고 판단했지만 자동 판정에서는 오답인 경우였다. 따라서 9.7%는 전체 출력의 환각 발생률이 아니다. 비교 설정에서 self-consistency 사용도 다르다. 관찰된 차이는 틀린 답이 생기는 경로를 설명하며, 같은 백본과 프롬프트 budget에서 실험을 짝지어야 검색이 각 오류를 얼마나 줄였는지 더 정밀하게 말할 수 있다. [Ma et al., Table 5](https://arxiv.org/html/2407.10805v7#A2.T5)

검색 과정을 기록하면 답변의 근거를 추적하기 쉽다. 그러나 질문 의도를 잘못 읽고도 관련 문서는 찾을 수 있다. Appendix B.1의 예에서는 대통령이 몇 대였는지를 물었는데 인물 이름을 답했다. 또 같은 장소도 도시명과 행정구역을 모두 수용해야 할 문항이 있다. 단계별로 “관계를 따라갈 근거가 있는가”, “근거가 답변의 구체적인 주장을 지지하는가”, “응답이 질문에서 지정한 단위와 형식을 맞췄는가”를 나누어 점검하면 최종 EM만으로 섞여 있던 실패가 드러난다. 논문이 보여 준 소규모 분류는 이 분석의 출발점을 제공한다. [Ma et al., Appendix B.1–B.2](https://arxiv.org/html/2407.10805v7#A2)

## 시사점 / Takeaways

- **엔티티–문서 연결은 검색 인프라의 일부다.** 그래프 경로가 정답을 직접 담지 않아도, 지금 필요한 정보를 어느 문서에서 찾을지 좁힐 수 있다. 엔티티 ID와 문서 매핑의 품질이 경로 검색의 효용을 좌우한다.
- **검색기는 다음 탐색의 입력도 만든다.** 질문과의 관련성을 기준으로 고른 문장이 프롬프트에 들어가고, 같은 점수가 이후에 살아남는 그래프 분기를 정한다. 후보 문서 하나를 잘못 평가하면 다음 단계의 후보군도 바뀐다.
- **폭, 깊이, 문맥 수는 다른 비용을 만든다.** 폭은 유지할 엔티티를, 깊이는 추가로 탐색하고 판단할 횟수를, 문맥 수는 판단에 쓰는 청크를 제어한다. 업무 질문의 홉 수와 문서·그래프 품질에 따라 이 셋의 적정 수준이 달라진다.
- **정답과 근거를 함께 확인할 필요가 있다.** 정답 점수와 함께 실제로 사용한 트리플, 문서 문장, 답변 형식을 검토해야 검색 실패, 추론 오류, 채점 불일치를 구분할 수 있다.

## 설치 및 사용법

### 공개 코드의 HotpotQA 실행 경로

공개 저장소의 `ToG-2/main_tog2.py`가 Wikidata 기반 진입점이다. 배포 스냅샷의 `requirements.txt`에는 Linux CUDA 환경용 패키지가 포함돼 있다. Python 3.10 환경으로 해석해 보면 `datasets==3.0.1`이 `requests>=2.32.2`를 요구하지만 같은 파일이 `requests==2.31.0`을 고정해 의존성이 충돌한다. 환경을 구성할 때 이 호환 조건을 먼저 맞춰야 한다. 실행에는 `ToG-2/server_urls.txt`에 도달 가능한 Wikidata 서비스 주소와 `ToG-2/utils.py`에 사용할 모델 API의 base URL이 필요하다. `hotpot_e`는 저장소의 주제 엔티티 ID가 들어 있는 데이터를 읽는다. [설치 안내](https://github.com/DataArcTech/ToG-2/blob/1906be62b8f234612b8f1d18d652b9280a056353/README.md), [고정 의존성](https://github.com/DataArcTech/ToG-2/blob/1906be62b8f234612b8f1d18d652b9280a056353/requirements.txt)

```bash
# 저장소의 ToG-2/에서 실행
python main_tog2.py --dataset hotpot_e --samples 1 --max_length 256 \
  --width 3 --depth 3 --opeani_api_keys "$OPENAI_API_KEY"
```

`--opeani_api_keys`는 공개 스크립트의 실제 옵션 이름이다. 위 옵션은 파서에서 확인했다. API 호출과 평가 재실행은 하지 않았다. 공개 진입점은 엔티티에 연결된 원래 문단을 채점하고, 검색 라운드에서 초기 질문을 유지한다. 본문의 관계 문장 보강과 질의 재작성은 논문 설계에 해당한다. ToG-FinQA 데이터도 제공 업체의 자료가 포함되어 공개 저장소에서 내려받을 수 없다. [Wikidata 진입점](https://github.com/DataArcTech/ToG-2/blob/1906be62b8f234612b8f1d18d652b9280a056353/ToG-2/main_tog2.py#L111-L122), [문단 채점](https://github.com/DataArcTech/ToG-2/blob/1906be62b8f234612b8f1d18d652b9280a056353/ToG-2/wiki_func.py#L611-L641), [ToG-FinQA 접근 조건](https://github.com/DataArcTech/ToG-2#other-issues)

## 참고 자료

- Ma et al., *Think-on-Graph 2.0*. [ICLR 2025 Proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/830b1abc6d2da85f23d41169fa44d185-Abstract-Conference.html), [arXiv v7 PDF](https://arxiv.org/pdf/2407.10805v7), [HTML 원문](https://arxiv.org/html/2407.10805v7)
- 본문의 그림은 Ma et al.의 arXiv v7 원본 이미지다. [그림 1](https://arxiv.org/html/2407.10805v7#S1.F1), [그림 2](https://arxiv.org/html/2407.10805v7#S2.F2), [그림 3](https://arxiv.org/html/2407.10805v7#S4.F3), [그림 5](https://arxiv.org/html/2407.10805v7#S4.F5), [arXiv 배포 라이선스](https://arxiv.org/licenses/nonexclusive-distrib/1.0/license.html)
- 설치 안내와 동작 대조에 사용한 공개 코드. [DataArcTech/ToG-2](https://github.com/DataArcTech/ToG-2/tree/1906be62b8f234612b8f1d18d652b9280a056353), [코드 라이선스](https://github.com/DataArcTech/ToG-2/blob/1906be62b8f234612b8f1d18d652b9280a056353/LICENSE)

## 더 읽어보기

- **[Think-on-Graph: Deep and Responsible Reasoning of Large Language Model on Knowledge Graph](https://arxiv.org/abs/2307.07697)** (Sun et al., ICLR 2024): 질의 엔티티에서 시작해 LLM이 트리플 경로를 선택하는 ToG의 원형.
- **[Chain-of-Knowledge: Grounding Large Language Models via Dynamic Knowledge Adapting over Heterogeneous Sources](https://arxiv.org/abs/2305.13269)** (Li et al., ICLR 2024): 여러 외부 지식 소스를 활용해 추론 근거를 갱신하는 하이브리드 검색.
- **[From Local to Global: A Graph RAG Approach to Query-Focused Summarization](https://arxiv.org/abs/2404.16130)** (Edge et al., 2024): 문서에서 그래프와 커뮤니티 요약을 구축해 코퍼스 수준 질문에 답하는 GraphRAG.
- **[Interleaving Retrieval with Chain-of-Thought Reasoning for Knowledge-Intensive Multi-Step Questions](https://arxiv.org/abs/2212.10509)** (Trivedi et al., 2023): 추론의 중간 단계와 문서 검색을 번갈아 실행하는 IRCoT.
