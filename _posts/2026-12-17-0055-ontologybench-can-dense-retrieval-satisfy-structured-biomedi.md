---
layout: post
title: "[논문 리뷰] OntologyBench: Can Dense Retrieval Satisfy Structured Biomedical Constraints?"
date: 2026-12-17 08:39:06 +0900
description: "OntologyBench의 세 가지 검색 과제로 텍스트 임베딩이 온톨로지 관계와 표현형 조합을 얼마나 복원하는지 살펴본다."
tags: [information-retrieval, biomedical-nlp, ontology, embeddings, reranking]
categories: paper-review
giscus_comments: false
thumbnail: assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/fig1-overview.png
bibliography: papers.bib
toc:
  beginning: true
lang: ko
permalink: /papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/
en_url: /en/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/
---

{% include lang_toggle.html %}

## 메타정보

| 항목 | 내용 |
|------|------|
| 저자 | Xiao Yu Cindy Zhang, Wyeth W. Wasserman, Jian Zhu (University of British Columbia · BC Children’s Hospital Research Institute · 캐나다) |
| 학회 | EMNLP · 2026 (open access, CC BY 4.0) |
| DOI | [10.18653/2026.emnlp-main.595](https://aclanthology.org/2026.emnlp-main.595/) |
| Code | [cindyzhangxy/OntologyBench](https://github.com/cindyzhangxy/OntologyBench) |
| 데이터 | [OntologyBench](https://huggingface.co/datasets/cxyzhang/OntologyBench)의 8개 과제, 학습 관련 쌍 471,854개와 평가 관련 쌍 125,744개 |
| <span style="white-space: nowrap">리뷰 일자</span> | 2026-12-17 |

## TL;DR

- OntologyBench는 별칭을 표준 개념에 연결하는 검색, 질병·표현형·유전자 사이의 방향성 관계 검색, 표현형 세 개와 함께 부합하는 질병 검색을 평가한다.
- Tier 3에서 Qwen3-Embed-0.6B의 nDCG@10은 사전학습 상태 0.109에서 세 Tier 통합 학습 뒤 0.313으로 올랐다. 온톨로지 계층과 표현형 주석을 직접 이용하는 Phenomizer 방식의 참조 점수는 0.739였다.
- 첫 검색의 상위 50개에 관련 질병이 하나 이상 있던 질의는 2,537개 중 2,083개(82.1%)였다. 나머지 454개는 후보 순서를 바꿔도 회수할 수 없었다. 전체 질의에서 가장 높은 nDCG@10을 기록한 LLM 채점기의 점수는 0.315였다.
- 부록의 규칙 기반 분류에서 표현형 조합의 집계 실패가 분석한 1위 오류의 58.5%를 차지했다. 온톨로지 관계를 입력으로 제공하는지, 관련 질병이 후보에 들어왔는지, 어떤 순위 지표를 보는지에 따라 결과의 의미가 달라진다.

## 소개 (Introduction)

검색창에 ‘heart attack’을 넣고 표준 의학 개념을 찾는 상황을 떠올려 보자. 정식 이름이나 정의에 질의와 같은 단어가 없더라도 두 표현이 같은 개념을 가리킨다는 것을 알아내면 된다. 그런데 검색창에 서로 다른 표현형 세 가지가 들어오고, 셋이 함께 주석된 질병을 찾아야 한다면 답의 조건이 달라진다. 질병 설명에 표현형 하나가 매우 뚜렷하게 나타나도 다른 두 표현형과 그 질병의 관계까지 확인해야 한다. 같은 검색기라도 두 과제에서 기대하는 동작은 다르다.

Zhang et al.의 OntologyBench는 이 차이를 검색 실험으로 옮긴다. 표현형은 관찰할 수 있는 임상적 특징이며, Human Phenotype Ontology(HPO)는 이런 특징에 표준 이름과 식별자를 부여한다. 질병과 표현형의 연결은 사람이 정리한 주석에서 얻는다. 그러면 질의와 문서가 비슷해 보이는지를 평가하는 데서 더 나아가 어떤 관계가 있어야 정답으로 인정되는지 명시할 수 있다. 입력과 출력의 유형이 달라지면 요구되는 관계도 달라진다. 질병에서 특징을 찾는 검색과 특징으로부터 질병을 찾는 검색이 그 예다. [Zhang et al., §§1–3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=1)

{% include figure.liquid loading="eager"
   path="assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/fig1-overview.png"
   class="img-fluid"
   alt="왼쪽은 임상 용어의 개념 ID 연결, 가운데는 질병·표현형·유전자 관계, 오른쪽은 표현형 조합으로 얻은 예시 질병 순위"
   caption="그림 1. 표준 개념 연결, 네 방향의 온톨로지 관계 검색, 표현형 조합에 따른 질병 랭킹"
   zoomable=true %}

Tier별 후보 문서 수, 정답 수, 질의의 애매함이 함께 달라지기 때문에 세 Tier 점수의 차이에는 여러 요인이 섞인다. 조합을 다루는 검색기의 성질을 자세히 보려면 Tier 3의 같은 평가 질의에서 어떤 검색기와 채점 구성이 실제로 나아지는지 보는 편이 정확하다. 이 리뷰의 실험 수치는 요청된 EMNLP 2026 학회판을 기준으로 한다. [Zhang et al., §3.2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=3), [§5](https://aclanthology.org/2026.emnlp-main.595.pdf#page=6)

## 핵심 기여 (Key Contributions)

- **온톨로지 관련성을 사용한 8개 검색 과제.** 별칭과 정의, 방향이 있는 개체 관계, 표현형 조합에 맞는 질병을 각각 다른 검색 목표로 구성한다.
- **감독 데이터와 모델 규모의 비교.** 동일한 백본에서 개념 연결 데이터만 학습했을 때와 세 Tier를 함께 학습했을 때를 비교한다. 향상 폭이 과제에 따라 다르고 개념 연결 성능이 일부 낮아지는 경우도 확인한다.
- **후보 회수와 최종 순위의 분리.** 첫 단계에서 관련 질병을 찾았는지 확인한 뒤 같은 상위 50개에서 토큰 기반 또는 LLM 기반 채점기를 비교한다.
- **구조적 근거를 활용한 오류 분석.** 예측 질병에 주석된 표현형의 수와 온톨로지 참조 방식의 순위를 이용해, 점수만으로 구별하기 어려운 실패 유형을 확인한다.

## 관련 연구 / 배경 지식

### 텍스트 유사도와 온톨로지 관련성

BM25는 질의의 단어가 문서에 얼마나 잘 나타나는지로 순위를 매기는 어휘 기반 검색기다. 질의와 문서가 동일한 표준 이름을 쓰면 일치가 좋은 신호가 된다. Dense retrieval의 bi-encoder는 질의와 문서를 각각 벡터로 인코딩하고, 코사인 유사도 같은 함수로 비교한다. 문서 벡터를 미리 계산할 수 있고 표면형이 달라도 의미가 가까운 표현을 찾을 수 있다. 생의학 개체 표현 모델인 SapBERT는 같은 개체의 여러 이름이 가까이 놓이도록 학습한다. 이 성질은 이름을 찾는 데 유용하며, 질의가 요구하는 관계를 얼마나 잘 찾는지는 OntologyBench에서 별도의 실험 대상이다. [Liu et al., 2021](https://aclanthology.org/2021.naacl-main.334/), [Zhang et al., §2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=2)

온톨로지에서 표현형 두 개는 이름을 공유하지 않아도 같은 상위 개념 아래에 놓일 수 있다. Resnik 유사도는 두 개념이 공유하는 조상 중 정보량이 가장 큰 개념을 사용한다. 넓은 조상 하나만 공유하는 경우와 구체적인 특징을 함께 가리키는 경우의 유사도를 구별할 수 있다. Phenomizer는 이 아이디어를 질의의 표현형 집합과 질병에 주석된 표현형 집합 사이의 비교에 활용한다. 예를 들어 구체적인 표현형 용어가 후보 문서에 직접 등장하지 않아도, 정리된 주석과 계층에 가까운 개념이 있으면 그 연결을 반영할 수 있다. [Köhler et al., 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2756558/)

### 문서 벡터와 토큰별 대응

ColBERT 계열은 문서와 질의를 각각 인코딩한 뒤에도 토큰별 벡터를 유지한다. MaxSim은 각 질의 토큰이 후보 문서에서 가장 잘 대응되는 토큰과 얼마나 가까운지 보고, 그 점수들을 모아 문서 점수를 만든다. 한 벡터로 압축할 때 사라질 수 있는 표현을 포착하기에 적합하다. 다만 여러 토큰의 최선 대응을 더하는 과정에서는 특정 표현에 대한 강한 근거가 다른 표현의 약한 근거와 같은 총점으로 합쳐질 수 있다. OntologyBench의 late-interaction 실험은 MaxSim으로 같은 후보를 다시 채점할 때 실제로 상위 검색 결과가 나아지는지 묻는다. [Khattab and Zaharia, 2020](https://arxiv.org/abs/2004.12832), [Zhang et al., §§4.2–4.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=5)

## 방법 / 아키텍처 상세

### 표준 개념 연결과 Tier 1

Tier 1의 질의는 유전자, 표현형, 질병의 표면형이고, 후보 문서는 각 표준 개념의 정의나 설명이다. Gene→Def, Phen→Def, Dis→Def의 평가 질의마다 관련 문서 한 개가 연결된다. 질병 표준화에 사용한 MONDO에서는 여러 용어 체계에서 온 이름을 하나의 표준 개념으로 묶는다. 부록 B는 MONDO의 개념 6,611개와 별칭 질의 48,854개를 설명한다. 한 표면형이 복수 개념을 가리키는 비율은 1.0%로 보고했다. 텍스트 변형을 견디는 능력이 중요하며, 동음이의어를 가리는 비중은 이 수치가 보여주는 범위에 한정된다. [Zhang et al., §3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=2), [부록 B](https://aclanthology.org/2026.emnlp-main.595.pdf#page=12)

### 방향성 관계와 Tier 2

Tier 2에서는 질의가 가리키는 개체의 유형과 돌려줄 개체의 유형이 다를 수 있다. 질병을 입력하면 연결된 표현형을 찾는 Dis→Phen, 표현형을 입력하면 그 특징과 연결된 질병을 찾는 Phen→Dis가 같은 관계를 반대 방향에서 읽는다. 한 질병에 여러 특징이 연결되고 하나의 특징이 여러 질병에 나타나므로, 관련성은 다대다 구조를 갖는다. 같은 연결을 기반으로 만들어도 질의의 정보량, 후보 문서의 종류, 관련 문서 수가 달라져 두 방향의 점수가 달라질 수 있다.

그림 1의 가운데 패널은 Marfan syndrome에서 여러 특징으로 나가는 방향과, nocturia라는 특징에서 질병으로 향하는 방향을 나란히 그린다. 이때 왼쪽 패널의 표준 개념 연결을 이미 했다고 가정해도, 어떤 질병이 그 특징과 연결되는지는 추가로 결정해야 한다. 반대로 질병에서 특징을 회수할 때는 관련 특징 하나를 찾은 뒤 다른 관련 특징을 놓치는 정도에 따라서도 성능이 달라진다. 질의와 문서를 뒤집은 형태가 독립적인 평가 과제로 들어가는 이유다. [Zhang et al., Figure 1, §3.2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=3)

나머지 두 과제의 후보는 유전자 문서다. Dis→Gene에서는 질병에 연관된 유전자를 찾고, Phen→Gene에서는 주어진 표현형을 보이는 질병에 연관된 유전자를 찾는다. 후자는 표현형에서 질병을 거쳐 유전자에 닿는 경로로 설명할 수 있다. 정답 문서의 개수와 관계를 얻는 데 필요한 경로 길이는 별개의 축이다. 예컨대 Table 1의 Phen→Gene에는 평가 질의당 관련 유전자 하나가 표시되지만, 이 과제에 쓰인 참조 방식은 표현형, 질병, 유전자 사이의 경로를 이용한다. Tier 1의 단일 정답 과제와 같은 방식으로 해결된다고 기대하기 어려운 이유다. [Zhang et al., §3.2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=3), [§4.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=5)

### 표현형 세 개의 조합과 Tier 3

PhenTriplet→Dis의 각 질의는 한 질병에 주석된 표현형 집합에서 세 개를 뽑아 만든다. 출발점으로 삼은 질병에는 세 표현형이 함께 연결되어 있지만, 다른 질병도 그 조합과 부합할 수 있다. 넓게 쓰이는 표현형도 남겨두기 때문에 세 표현형 각각이 약한 검색 신호여도 조합이 주는 정보를 활용할 여지가 있다. 이때 후보 질병 설명문에 세 표현형의 표준 이름이나 동의어가 모두 적혀 있다는 보장은 없다. 라벨은 질병 설명의 문자열 일치보다 넓은 주석 관계로 정해진다. 따라서 한 후보를 낮게 평가했을 때, 문서에 근거가 부족했는지 모델이 근거를 놓쳤는지는 점수만으로 구분하기 어렵다. [Zhang et al., §§3.1–3.2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=2), [§6](https://aclanthology.org/2026.emnlp-main.595.pdf#page=8)

논문의 부록 B는 표현형 개수를 늘렸을 때 온톨로지에서 함께 부합하는 질병의 평균을 보고한다. 표현형 한 개에서 328.9개, 두 개에서 26.7개로 떨어지고, 세 개에서 5.0개, 네 개에서 1.95개, 다섯 개에서 1.31개가 된다. 세 개를 쓰면 각각의 넓은 후보를 좁히면서도 가능한 질병이 하나로 수렴해 버리는 경우를 줄일 수 있다. 이 수치는 원천 관계에서 조합 크기를 결정할 때 살펴본 통계다. 평가 split에서 실제로 질의마다 정답으로 남은 평균 문서 수는 2.26개다. [Zhang et al., Table 1](https://aclanthology.org/2026.emnlp-main.595.pdf#page=4), [부록 B](https://aclanthology.org/2026.emnlp-main.595.pdf#page=12)

### 개념 연결 감독과 통합 온톨로지 감독

실험은 같은 사전학습 백본에 두 가지 학습 데이터 구성을 적용한다. † 구성에서는 Tier 1의 별칭과 정의만 연결한다. 개념의 이름을 잘 표준화하는 표현이 질병·표현형·유전자 관계까지 복원하는 데 도움이 되는지 살필 수 있다. ‡ 구성에서는 여기에 개체 관계와 표현형 조합 질의를 더해 세 Tier를 함께 학습한다. 사전학습 상태의 행도 같이 놓았기 때문에, 데이터가 추가됐을 때 같은 모델에서 무엇을 얻고 잃었는지 확인할 수 있다.

세 모델에 쓰인 loss 구현은 다르지만, 공통 형태에선 질의 $q$에 정답 문서 $d^+$가 다른 후보보다 높은 점수를 받도록 학습한다. 논문 식 (1)의 대조 학습 목적은 다음과 같다.

$$
\mathcal{L}(q,d^+)
= -\log\frac{\exp(\operatorname{sim}(q,d^+))}
{\sum_{d\in B}\exp(\operatorname{sim}(q,d))}
$$

$B$는 대조 학습에 쓰이는 후보 집합이다. bi-encoder인 BioLORD와 Qwen3-Embed의 점수에는 코사인 유사도가 쓰이고, ModernColBERT에는 MaxSim이 쓰인다. 표현형 세 개 중 몇 개가 맞았는지를 loss에서 따로 계산하는 항은 제시되지 않는다. 통합 감독은 전체 조합과 연결된 질병을 양성으로 제공한다. 학습이 좋아진 경우에도 모델이 표현형별 판단을 명시적으로 수행하는지는 별도로 검증해야 한다. [Zhang et al., §4.1, §4.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=5), [부록 D](https://aclanthology.org/2026.emnlp-main.595.pdf#page=13)

### 고정된 후보 집합의 2단계 검색

첫 단계에서 임베딩 검색기는 Tier 3의 전체 평가 코퍼스에서 질의마다 질병 50개를 고른다. 둘째 단계의 ModernColBERT는 이 후보들에 토큰 단위 점수를 다시 매긴다. LLM 채점기는 표현형 목록과 후보 질병 설명 하나를 읽고, 전체 조합에 대한 부합도를 0에서 100까지의 정수로 반환한다. 부록 F의 프롬프트는 주어진 설명과 표현형만 사용하도록 지시하며, 모델별 채팅 템플릿을 사용한다. 각 후보는 개별적으로 채점된다. 목록 전체를 보고 서로 다른 가설을 비교하거나 온톨로지를 조회하는 과정은 이 평가 설정에 포함되지 않는다. [Zhang et al., §§4.2–4.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=5), [부록 F](https://aclanthology.org/2026.emnlp-main.595.pdf#page=15)

이 구조에서는 관련 문서가 없던 질의와 관련 문서가 낮게 순위에 든 질의가 모두 최종 검색 실패에 기여한다. 첫 경우는 단계 1의 검색 범위를 바꿔야 회복할 수 있다. 둘째 경우에는 후보 안에서 순서를 잘 바꾸면 개선할 수 있다. 논문이 상위 50개에서의 Hit@50을 따로 보고한 까닭이다. 최종 점수는 두 유형을 모두 분모에 남긴다. [Zhang et al., §4.2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=5), [Table 4](https://aclanthology.org/2026.emnlp-main.595.pdf#page=8)

## 평가 목표 / 지표 정의

### 관련 문서의 순위와 개수

모든 과제에서 관련성은 이진이다. 정답 집합에 있는 문서는 1, 그 밖의 문서는 0을 받는다. 부록 E에 따르면 랭킹에서 동일 문서 ID를 중복 제거하고 $k$를 1, 5, 10으로 바꿔 평가한다. 질의마다 점수를 계산한 뒤 해당 과제의 전체 평가 질의에 대해 같은 가중치로 평균한다. 이 평균에서 정답 문서가 많은 질의라고 해서 더 큰 가중치를 받지는 않는다. [Zhang et al., 부록 E](https://aclanthology.org/2026.emnlp-main.595.pdf#page=13)

- <strong>Hit@k</strong>는 상위 $k$개에 관련 문서가 하나 이상 있는 질의의 비율이다. 하나를 찾은 경우와 여러 개를 찾은 경우에 같은 점수를 준다.
- <strong>MRR@k</strong>는 상위 $k$ 안에 등장한 첫 관련 문서의 역순위를 평균한다. 처음 나온 위치가 2위면 0.5를 받고, 상위 $k$ 밖이면 0을 받는다.
- <strong>nDCG@k</strong>는 상위 $k$ 안의 모든 관련 문서에 순위에 따른 가중치를 준 뒤, 같은 질의에서 가능한 이상적 순위의 점수로 나눈다. 여러 관련 문서를 앞쪽에 배치할수록 높은 값을 받는다.

$$
\begin{aligned}
\mathrm{DCG}_q@k &=
\sum_{i=1}^{k}\frac{\mathrm{rel}_{q,i}}{\log_2(i+1)},\\
\mathrm{nDCG}_q@k &=
\frac{\mathrm{DCG}_q@k}{\mathrm{IDCG}_q@k}.
\end{aligned}
$$

$\mathrm{IDCG}$는 정답 집합의 크기와 $k$ 중 작은 수만큼 관련 문서를 맨 앞에 놓았을 때의 DCG다. 관련 문서 여러 개가 있을 때 한 문서를 1위로 올리면 MRR은 바로 만점을 받지만, nDCG는 나머지 관련 문서의 위치까지 본다. 그래서 두 재순위화 모델의 Hit가 비슷하더라도 MRR이나 nDCG에 차이가 날 수 있다. 이 지표로 알 수 있는 것은 구성된 관련성 라벨을 얼마나 잘 복원했는지다. 임베딩 공간에서 온톨로지의 계층 거리까지 유지되는지는 별개의 측정이 필요하다. [Zhang et al., §4.4](https://aclanthology.org/2026.emnlp-main.595.pdf#page=6), [부록 E](https://aclanthology.org/2026.emnlp-main.595.pdf#page=13)

## 평가 데이터와 파이프라인

### 원천 온톨로지와 데이터 규모

질병 개념은 MONDO, 표현형은 HPO, 유전자 항목은 HGNC 이름과 NCBI Gene 메타데이터에서 얻었다. 논문이 보고한 원천 규모는 각각 6,611개, 8,253개, 2,345개다. 학습용 관련 쌍 471,854개와 평가용 관련 쌍 125,744개는 전체 과제를 합산한 값이다. 질의 하나에 관련 문서가 여럿이면 같은 질의가 여러 쌍에 등장한다. 예를 들어 Tier 3 평가 질의는 2,537개이고 질의당 평균 관련 문서는 2.26개다. 따라서 질의 수나 문서 수로 전체 쌍 수를 그대로 해석하면 분모가 달라진다. [Zhang et al., §3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=2), [Table 1](https://aclanthology.org/2026.emnlp-main.595.pdf#page=4)

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/tab1-dataset.png"
   class="img-fluid"
   alt="과제별 Train과 Test의 질의 수와 AvgPos. Tier 3 평가는 질의 2,537개와 평균 양성 2.26개"
   caption="표 1. 여덟 과제의 학습·평가 질의 수와 질의당 평균 양성 문서 수(AvgPos)"
   zoomable=true %}

### 분할 경계와 역방향 관계

분할 무결성 감사에 따르면 한 과제 안에서는 표준화한 방향성 질의·대상 쌍이 학습과 평가에서 겹치지 않았다. 다만 두 질병·표현형 방향은 과제별로 분리했다. 질병을 입력해 특정 표현형을 찾는 학습 예가 있고, 그 표현형을 입력해 같은 질병을 찾는 평가 예가 있을 수 있다. 이런 평가는 이미 학습에서 다룬 관계를 다른 방향으로 검색하는 능력도 함께 측정한다. 완전히 새로운 질병·표현형 관계에 대한 일반화 점수와는 구별해서 읽어야 한다. [Zhang et al., §3.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=4)

Tier 3에서는 정확히 같은 조합·질병 쌍과 해당 과제의 양성 질병 대상을 분리했다. 평가 질의 2,537개 중 146개(5.8%)는 같은 표현형 조합이 학습에도 나타났지만 연결된 질병 대상은 달랐다. 또 조합 전체가 학습에 없더라도, 구성하는 표현형과 질병 사이의 개별 관계는 다른 Tier 학습에 들어올 수 있다. 여기서 확인하는 것은 공유 온톨로지 내부에서 보지 못한 쌍과 조합으로 전이하는 능력이다. 어휘와 관계 유형을 통째로 교체한 뒤에도 성능이 유지되는지는 이 분할로 측정하지 않는다. [Zhang et al., §3.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=4)

### 학습 반복 수와 입력 길이

각 미세조정 구성은 NVIDIA H100 MIG 장치 하나에서 두 epoch를 학습했다. 부록 D는 seed 42, gradient accumulation 1의 단일 실행이라고 명시한다. BioLORD는 Cached Multiple Negatives Ranking Loss, Qwen3-Embed-0.6B는 InfoNCE, ModernColBERT는 PyLate CachedContrastive를 사용한다. bi-encoder의 최대 길이는 256토큰이고 ModernColBERT에는 질의 48토큰, 문서 300토큰의 제한을 적용했다. 부록 C의 절단 전 길이 분포를 보면 평균은 짧아도 최댓값이 훨씬 길다. 같은 epoch 수로 비교하더라도 통합 학습은 학습 예의 구성과 크기가 함께 바뀌며, 모델마다 토큰 예산도 다르다. [Zhang et al., 부록 C–D](https://aclanthology.org/2026.emnlp-main.595.pdf#page=13)

## 실험 결과

### 개념 연결과 관계 검색의 과제별 성능

사전학습 또는 미세조정한 모델의 전체 결과는 Table 2의 nDCG@10으로 볼 수 있다. 유전자 정의 검색에서는 OpenAI text-embedding-3-large가 0.747이고, 표현형과 질병 정의 검색에서는 Tier 1만 학습한 BioLORD-0.1B가 각각 0.869, 0.562였다. Tier 1의 세 과제 모두 정답 문서가 하나라는 공통점이 있어도, 표현형을 알아보는 능력과 유전자·질병의 이름을 연결하는 능력이 같은 크기로 향상되지는 않았다.

Tier 2의 네 방향에서 최고 점수를 낸 텍스트 검색기는 통합 학습한 Qwen3-Embed-0.6B였다. 같은 백본의 사전학습 점수와 비교하면 Dis→Gene은 0.063에서 0.110으로, Phen→Gene은 0.106에서 0.269로 올랐다. 후자의 절대 개선 폭이 더 크다. 반면 Tier 1의 Phen→Def에서는 같은 Qwen3 백본의 Tier 1 전용 학습 점수가 0.864이고 통합 학습 점수는 0.572다. 목적이 표준 표현형 연결이라면 어떤 감독이 추가되는지도 아키텍처 선택만큼 중요하다. [Zhang et al., Table 2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=7)

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/tab2-retrieval.png"
   class="img-fluid"
   alt="사전학습·미세조정 검색 모델의 nDCG@10. 맨 오른쪽 열은 표현형 세 개에서 질병을 찾는 Tier 3"
   caption="표 2. 여덟 과제의 모델별 nDCG@10과 Tier 1 전용(†)·통합 학습(‡) 비교"
   zoomable=true %}

### 표현형 조합의 임베딩 성능과 온톨로지 참조

Tier 3에서 사전학습 BioLORD-0.1B의 nDCG@10은 0.151이었다. 사전학습 Qwen3-Embed-0.6B와 4B의 0.109, 0.080보다 높았으며, 이 비교에서 가장 높은 사전학습 점수는 OpenAI text-embedding-3-large의 0.169였다. Qwen3-Embed-0.6B는 Tier 1 전용 학습에서 0.158, 통합 학습에서 0.313에 도달했다. 같은 Tier 3 질의에서 사전학습 대비 +0.204다. BioLORD도 사전학습 0.151에서 통합 학습 0.244로 올랐다. 이 비교에서 백본이 더 큰 Qwen3를 가져오는 것보다 각 관계를 학습하는 구성이 더 큰 차이를 냈다. 통합 학습의 효과가 모든 모델과 과제에서 같은 방향인지는 별도로 봐야 한다. [Zhang et al., Table 2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=7), [Table 12](https://aclanthology.org/2026.emnlp-main.595.pdf#page=18)

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/tab12-tier3.png"
   class="img-fluid"
   alt="Tier 3 평가의 세 지표와 세 cutoff. Qwen3-Embed-0.6B의 Hit@10은 사전학습 0.234, 통합 학습 0.572"
   caption="표 12. Tier 3 모델의 상위 1·5·10위 nDCG, MRR, Hit"
   zoomable=true %}

Phenomizer 방식의 Tier 3 nDCG@10은 0.739로, 가장 높은 텍스트 검색 점수 0.313과 0.426 차이가 난다. 이 참조 방식은 HPO의 계층과 질병별 표현형 주석에 접근하고, 표현형 집합 간에 정보량 기반의 유사도를 집계한다. 참조 점수는 관련성을 정의하는 데 쓰인 구조가 검색 때도 제공될 경우의 회수 성능을 보여 준다. 0.426을 모두 임베딩 목적 함수의 손실로 해석하면 텍스트에 드러나지 않은 주석 관계의 기여까지 한데 묶게 된다. [Zhang et al., §4.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=5), [§5.1](https://aclanthology.org/2026.emnlp-main.595.pdf#page=6), [Table 3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=7)

Phen→Gene의 그래프 참조는 학습 데이터로 만든 그래프에서 간접 경로를 탐색해 0.694를 기록했다. 평가 관련 유전자 447개 중 350개가 그래프에 있었고, 1,507개 질의 중 1,484개에서 하나 이상의 유전자 후보에 닿을 수 있었다. 도달한 유전자가 모두 정답이라는 뜻은 아니므로 그래프의 도달 범위와 랭킹 점수를 분리해 읽어야 한다. Dis→Gene의 평가 대상 유전자는 같은 그래프에 나타나지 않았으므로 참조 점수를 보고하지 않았다. 평가 간선을 포함한 그래프를 이용하면 정답 관계를 직접 조회할 수 있다. Tier 1에도 별칭 표가 정답 ID를 바로 제공하기 때문에 온톨로지 참조 행을 두지 않았다. [Zhang et al., §4.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=5), [Table 3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=7)

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/tab3-ontology.png"
   class="img-fluid"
   alt="세 표현형 기반 과제의 Phenomizer 점수와 Phen→Gene의 그래프 탐색 점수. Tier 3는 0.739"
   caption="표 3. Phenomizer 방식과 표현형·질병·유전자 그래프 탐색의 과제별 nDCG@10"
   zoomable=true %}

### 상위 50개 후보의 재순위화

첫 검색은 Tier 3 질의 2,537개 중 2,083개(82.1%)에서 관련 질병을 상위 50개 안에 하나 이상 넣었다. 454개(17.9%)에서는 고정된 목록 안에 관련 질병이 없었다. 모든 질의를 분모로 계산하는 Hit@10은 후보 목록을 완벽하게 재정렬하더라도 이 설정에서 82.1%가 상한이다. 여러 정답의 회수도 평가하는 nDCG의 개선 여지는 질의별로 몇 개의 관련 문서를 후보에 넣었는지에 따라 달라진다.

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/tab4-reranking.png"
   class="img-fluid"
   alt="첫 검색, 세 ModernColBERT 구성, 다섯 LLM 채점기의 지표 세 가지. 후보 누락 454건도 평가에 포함"
   caption="표 4. Tier 3 전체 2,537개 질의의 첫 검색과 재순위화 MRR·Hit·nDCG@10"
   zoomable=true %}

Table 4에서 첫 단계의 MRR@10, Hit@10, nDCG@10은 각각 0.297, 0.572, 0.313이다. ModernColBERT의 nDCG@10은 사전학습 0.180, Tier 1 전용 학습 0.183, 통합 학습 0.163으로 모두 첫 단계보다 낮았다. LLM 중 Qwen3.6-27B는 MRR@10을 0.306, nDCG@10을 0.315까지 올렸지만 Hit@10은 0.571로 소폭 낮았다. GPT-5.4-mini는 Hit@10이 0.574로 표에서 가장 높고, nDCG@10은 0.312다. 어떤 지표를 우선하는지에 따라 순위가 바뀐다. 논문은 같은 질의에 대한 점수 차이의 불확실성을 추정하지 않았으므로 작은 차이에서 채점기의 우열을 판정하기는 어렵다. [Zhang et al., §5.4](https://aclanthology.org/2026.emnlp-main.595.pdf#page=7), [Table 4](https://aclanthology.org/2026.emnlp-main.595.pdf#page=8)

## 결과 분석 / Ablation

### 상위 후보 회수와 지표의 민감도

한 질의에 대해 유일하게 회수한 관련 질병이 11위에서 10위로 올라오면 Hit@10은 0에서 1로 바뀐다. 다른 질의에서 관련 질병이 2위에서 1위로 올라올 때는 Hit@10이 같아도 MRR@10이 좋아진다. 이 두 상황은 지표의 차이를 설명하기 위한 예시다. Table 4에서 Qwen3.6-27B의 MRR은 개선되고 Hit가 소폭 낮아지는 것은 두 지표가 다른 변화를 반영한다는 예다. 집계 결과만으로 어느 질의에서 개선분이 생겼는지나 후보군 안에 있는 정답 중 몇 개가 유지됐는지를 알아낼 수는 없다. [Zhang et al., Table 4](https://aclanthology.org/2026.emnlp-main.595.pdf#page=8), [부록 E](https://aclanthology.org/2026.emnlp-main.595.pdf#page=13)

### 표현형 중첩과 1위 오류의 네 가지 유형

논문은 정답 질병을 1위에 두지 못한 사례에 규칙을 적용했다. 입력은 질의의 평균 정보량, 1위 예측 질병과 겹치는 표현형 수, Phenomizer 방식이 정답 질병을 놓은 순위다. 규칙은 순서대로 적용한다. 정보량이 실패 집합의 25분위 값인 5.949 이하면 일반적 표현형 편향(25.0%)으로 먼저 분류한다. 나머지에서 온톨로지 방식이 정답 질병을 10위 안에 넣었으면, 예측 질병에 두 특징이 겹치는 경우를 유사 질병 혼동(11.8%), 한 특징 이하만 겹치는 경우를 집계 실패(58.5%)로 둔다. 어느 규칙에도 들어가지 않는 사례는 의미 이탈(4.7%)로 분류한다. 이 비율의 분모는 분석한 1위 오류다. [Zhang et al., §5.5](https://aclanthology.org/2026.emnlp-main.595.pdf#page=8), [부록 H](https://aclanthology.org/2026.emnlp-main.595.pdf#page=19)

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0055-ontologybench-can-dense-retrieval-satisfy-structured-biomedi/tab13-failures.png"
   class="img-fluid"
   alt="네 유형의 예시를 질의 ID와 특징, 예측 질병과 정답 질병, Phenomizer 순위, 각각의 표현형 중첩 수로 비교"
   caption="표 13. Tier 3 오류 유형별 질의, 예측·정답 질병, 참조 순위와 표현형 중첩 수"
   zoomable=true %}

Table 13의 Q4636에서 임베딩의 예측 질병은 세 특징 중 하나가 겹쳤고, 표의 정답 질병에는 세 특징이 모두 연결됐다. Phenomizer 참조 방식은 그 질병을 1위에 놓았다. 반면 Q4072의 예측은 특징 두 개가 겹친 경우로, 같은 1위 실패여도 분류가 다르다. 두 예시는 모델이 관련성이 약한 질병을 상위에 둘 때 어떤 주석이 빠져 있는지 보여 준다. 정보량 기준이 먼저 적용되기 때문에 두 특징이 겹쳐도 저정보량 질의는 일반적 표현형 편향에 들어갈 수 있다. 이런 분류는 오류의 모양을 좁혀 주며, 개별 모델 내부에서 어떤 특징이 점수를 움직였는지는 따로 분석할 문제다. [Zhang et al., Table 13, 부록 H](https://aclanthology.org/2026.emnlp-main.595.pdf#page=19)

### 점수 불일치와 실험 기록의 범위

본문 §5.5는 사전학습 Qwen3-Embed-0.6B의 Tier 3 Hit@10을 0.170으로 적었지만 부록 Table 12의 해당 셀은 0.234다. 공개 저장소의 사전학습 집계값도 반올림하면 0.234다. 여기서는 평가 조건을 명시한 Table 12의 0.234→0.572를 인용한다. 한편 공개 CSV에서 통합 모델의 저장 집계는 약 0.570이고, 논문의 Table 4 첫 검색 행과 정확히 일치하는 저장 집계를 찾지 못했다는 설명도 있다. 학회판의 비교값과 공개 산출물로 확인할 수 있는 범위에는 차이가 있다. nDCG@10은 이 모델의 저장 집계를 반올림해도 학회판과 같은 0.313이다. [Zhang et al., §5.5](https://aclanthology.org/2026.emnlp-main.595.pdf#page=8), [Table 12](https://aclanthology.org/2026.emnlp-main.595.pdf#page=18), [공개 집계 기록](https://github.com/cindyzhangxy/OntologyBench/tree/28b5b8330ae6eab7f8099b00a5aa2d4b0b515eff/results/paper)

## 한계와 비판적 평가

### 주석 범위와 일반화

Tier 3는 관찰된 특징 셋을 가진 검색 질의다. 환자별 시간 경과, 인구학적 정보, 질환 유병률, 관찰되지 않았거나 명시적으로 부재한 특징은 채점에 들어가지 않는다. 양성 라벨 역시 사용한 온톨로지에 기록된 연관성에 의존한다. 어떤 관련성이 빠져 있는지에 따라 실제로 함께 나타날 수 있는 특징에 대해서도 검색기가 점수를 받지 못할 수 있다. 이 제약에서 성능을 비교하면 구조화된 관련성을 회수하는 능력을 분석할 수 있으며, 환자 맥락을 통합하는 능력을 평가하려면 추가 입력이 필요하다. [Zhang et al., §3.2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=3), [Limitations](https://aclanthology.org/2026.emnlp-main.595.pdf#page=9)

학습과 평가가 온톨로지 어휘를 공유하기 때문에, 모델은 다른 과제에서 학습한 같은 개체나 역방향 관계를 활용할 수 있다. 나아가 세 Tier 사이에서는 후보 수와 정답 개수도 변한다. 표현형 세 개의 조합 자체가 성능을 얼마나 떨어뜨리는지 알기 위해서는 동일한 질병 후보군을 두고 표현형 개수와 정보량을 바꾸는 비교가 필요하다. 새 질병에 대한 동작을 확인하려면 양성 대상의 과제별 holdout을 넘어 학습 전반에서 해당 개체 또는 관련 간선을 제거하는 실험이 필요하다. [Zhang et al., §3.3](https://aclanthology.org/2026.emnlp-main.595.pdf#page=4), [Limitations](https://aclanthology.org/2026.emnlp-main.595.pdf#page=9)

### 감독 효과와 재순위화의 비교 조건

통합 학습은 관계 예시, 조합 예시, 학습 데이터 규모를 함께 바꾼다. 어느 요소가 Tier 3의 향상에 가장 많이 기여했는지 알려면 총 학습량을 맞추고 관계와 조합 감독을 하나씩 추가해야 한다. 단일 seed 실행은 데이터나 학습 초기화가 달라졌을 때 효과가 얼마나 안정적인지도 보여 주지 못한다. 재순위화 역시 하나의 고정 후보 생성기와 후보별 독립 채점을 사용한 평가다. 관련 질병이 후보에 있는 질의만 따로 잡은 순위 결과와, 첫 단계에서 다른 후보를 얻었을 때의 전체 성능을 함께 보고하면 검색과 채점에 필요한 개선을 더 구체적으로 판단할 수 있다. [Zhang et al., §4.2](https://aclanthology.org/2026.emnlp-main.595.pdf#page=5), [§5.4](https://aclanthology.org/2026.emnlp-main.595.pdf#page=7), [Limitations](https://aclanthology.org/2026.emnlp-main.595.pdf#page=9)

## 시사점 / Takeaways

- **관련성의 근거를 검색기에 보여주는 방식이 중요하다.** 텍스트가 간결해서 주석 관계가 드러나지 않는다면, 온톨로지로 정의한 정답을 텍스트 점수만으로 맞히기 어렵다. 구조에 접근하는 참조 점수와 텍스트 검색 점수의 간격은 이 정보의 차이를 포함한다.
- **모델 선택은 검색 목적에 맞춘다.** 개념 정의를 찾는 데 강한 학습 구성과 표현형 조합의 질병을 찾는 데 강한 구성이 다를 수 있다. 각 과제의 목표 지표를 따로 보면 통합 학습의 절충점이 드러난다.
- **재순위화 전에 후보 회수를 측정한다.** 관련 문서가 목록에 없는 질의와 순위만 낮은 질의를 구별하면, 후보 생성에 투자할지 채점을 바꿀지 판단할 근거가 생긴다.
- **오류 유형과 정답 분할을 함께 읽는다.** 조합 오류의 비율은 규칙으로 정의된 사례 집합에 대한 결과다. 논문이 어떤 관계를 평가에서 가렸고 어떤 관계가 다른 과제에 남았는지 확인해야 점수를 다른 검색 환경에 적용할 수 있다.

## 설치 및 사용법

### 공개 과제의 BM25 평가

저자 공개 저장소의 Python CLI에는 논문 평가용 8개 과제와 BM25 평가기가 들어 있다. 아래 명령은 Python 3.11에서 확인한 저장소 커밋을 설치하고, 과제 목록을 확인한 뒤 Gene→Def를 평가한다. 데이터 체크섬 검사를 거친 이 과제의 BM25 nDCG@10은 0.087108로, Table 2의 0.087과 반올림 기준으로 일치했다. CLI 실습에는 GPU나 API 키가 필요하지 않다. [공개 코드와 설치 안내](https://github.com/cindyzhangxy/OntologyBench/tree/28b5b8330ae6eab7f8099b00a5aa2d4b0b515eff)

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

훈련용 관련 쌍은 Hugging Face에서도 제공한다. GitHub의 평가용 과제 파일에는 순위를 매길 후보 문서와 질의, 관련성 라벨이 함께 들어 있다. 양성 쌍만 배포하는 Hugging Face 학습·평가 split과 역할이 다르다. 공개 저장소는 학회판 부록의 안내와 달리 체크포인트와 trainer state를 제공하지 않는다고 명시한다. 이 예제로 확인한 범위는 BM25의 공개 데이터와 평가 경로까지다. [Hugging Face 데이터](https://huggingface.co/datasets/cxyzhang/OntologyBench), [저장소의 배포 범위](https://github.com/cindyzhangxy/OntologyBench/tree/28b5b8330ae6eab7f8099b00a5aa2d4b0b515eff#what-is-released)

## 참고 자료

- EMNLP 2026 학회판. Xiao Yu Cindy Zhang, Wyeth W. Wasserman, Jian Zhu, *OntologyBench: Can Dense Retrieval Satisfy Structured Biomedical Constraints?* [ACL Anthology](https://aclanthology.org/2026.emnlp-main.595/), [arXiv:2609.08174](https://arxiv.org/abs/2609.08174)
- 그림 1과 표 1·2·3·4·12·13은 EMNLP 2026 학회판의 해당 영역을 잘라 사용했다. 원본 저작권은 © 2026 Association for Computational Linguistics, 라이선스는 CC BY 4.0이다. [학회판 PDF](https://aclanthology.org/2026.emnlp-main.595.pdf), [ACL 저작권 정책](https://aclanthology.org/faq/copyright/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- 평가 코드와 저장된 결과의 출처. [GitHub 공개 버전](https://github.com/cindyzhangxy/OntologyBench/tree/28b5b8330ae6eab7f8099b00a5aa2d4b0b515eff), [평가 결과 기록](https://github.com/cindyzhangxy/OntologyBench/tree/28b5b8330ae6eab7f8099b00a5aa2d4b0b515eff/results/paper), [공개 관련성 쌍](https://huggingface.co/datasets/cxyzhang/OntologyBench)

## 더 읽어보기

- **[Clinical Diagnostics in Human Genetics with Semantic Similarity Searches in Ontologies](https://pmc.ncbi.nlm.nih.gov/articles/PMC2756558/)** (Köhler et al., 2009): HPO 표현형 집합 사이의 의미 유사도를 이용해 후보 질병을 정렬하는 Phenomizer의 배경.
- **[Self-Alignment Pretraining for Biomedical Entity Representations](https://arxiv.org/abs/2010.11784)** (Liu et al., NAACL 2021): 같은 생의학 개체의 이름들을 가까이 배치하는 SapBERT의 학습 방법.
- **[ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT](https://arxiv.org/abs/2004.12832)** (Khattab and Zaharia, SIGIR 2020): 토큰별 표현을 유지하고 MaxSim으로 질의를 채점하는 late-interaction 검색.
