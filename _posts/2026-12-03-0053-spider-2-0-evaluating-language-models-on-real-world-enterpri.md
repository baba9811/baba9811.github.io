---
layout: post
title: "[논문 리뷰] Spider 2.0: Evaluating Language Models on Real-World Enterprise Text-to-SQL Workflows"
date: 2026-12-03 18:52:02 +0900
description: "Spider 2.0의 기업 데이터베이스 과제에서 스키마 탐색, SQL 실행 피드백, 결과물 채점이 성능을 어떻게 가르는지 살펴본다."
tags: [text-to-sql, sql, llm, agents, evaluation, benchmark]
categories: paper-review
giscus_comments: false
thumbnail: assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/fig1-enterprise-workflow.png
bibliography: papers.bib
toc:
  beginning: true
lang: ko
permalink: /papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/
en_url: /en/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/
---

{% include lang_toggle.html %}

## 메타정보

| 항목 | 내용 |
|------|------|
| 저자 | Fangyu Lei et al. (16명, 홍콩대 · Google · Salesforce Research 외) |
| 학회 | ICLR · 2025 |
| arXiv | [2411.07763](https://arxiv.org/abs/2411.07763) |
| Code | [xlang-ai/Spider2](https://github.com/xlang-ai/Spider2) |
| 데이터 | Spider 2.0 학회판의 기업 데이터 워크플로 과제 632개 |
| <span style="white-space: nowrap">리뷰 일자</span> | 2026-12-03 |

## TL;DR

- Spider 2.0은 실제 데이터베이스와 코드 프로젝트에서 가져온 632개 과제로 대형 스키마 탐색, SQL 방언, 복수 단계 분석과 변환을 평가한다.
- 전체 Spider 2.0에서는 에이전트가 문서와 코드를 읽고 쿼리를 실행해 텍스트, 표 또는 데이터베이스를 완성한다. Lite와 Snow에서는 제출한 SQL을 실행해 얻은 결과를 비교한다.
- ICLR 2025 학회판에서 Spider-Agent와 o1-preview를 조합한 전체 과제 성공률은 21.36%였다. 기존 SQL 파서 DAIL-SQL과 GPT-4o를 조합한 실행 정확도는 Spider 1.0에서 86.6%, BIRD에서 57.4%, Lite에서 5.68%, Snow에서 2.20%였다.
- 실패 분석에서는 집계와 쿼리 계획, 테이블·열 연결이 큰 비중을 차지했다. SQL 실행에 성공하더라도 코호트 분모나 회사의 지표 정의를 잘못 구현하면 답은 달라진다.

## 소개 (Introduction)

“지난달에 처음 결제한 고객 중 한 달 뒤에도 이용한 비율을 채널별로 보고해 주세요.” 첫 결제 날짜와 이용 여부를 이미 한 테이블에 정리해 두었다면 한두 번의 집계로 답할 수 있다. 실제 분석에서는 결제 이벤트의 상태 코드부터 확인해야 한다. 승인 뒤 취소된 결제를 제외할지, 고객의 첫 결제는 서비스 전체 이력에서 찾을지, 한 달 뒤는 다음 달 전체를 가리키는지에 따라 숫자가 달라진다. 이런 정의가 지표 문서에 있고 고객 ID와 이벤트가 별도 테이블에 있다면, 먼저 정의를 찾아 데이터에 연결해야 한다. 이 문단의 결제 사례는 과제 구조를 설명하기 위한 예시다.

쿼리 결과로 파일을 제출하는 작업과 다음 작업이 읽을 데이터 모델을 고쳐야 하는 작업도 다르다. 예를 들어 Salesforce 활동 보고서용 dbt 모델을 추가하면 일정과 이벤트, 영업 기회가 서로 다른 원본에서 들어온다. 결과 열의 계약은 YAML에, 기존 집계 규칙은 인접 SQL 모델에 남아 있을 수 있다. SQL 웨어하우스에서 빈 결과가 나오면 기간이나 조건을 다시 확인하고, dbt 실행 결과가 계약을 어기면 어떤 모델에서 잘못된 값이 생겼는지 거슬러 올라가야 한다.

{% include figure.liquid loading="eager"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/fig1-enterprise-workflow.png"
   class="img-fluid"
   alt="영업 활동 보고서 요청을 받은 모델이 데이터베이스의 스키마와 프로젝트 문서 및 코드에 접근하고, SQL이나 Python을 실행해 피드백을 받는 환경."
   caption="그림 1. 영업 활동 보고서 작성에 쓰이는 DB 스키마·문서·프로젝트 코드와 SQL·Python 실행 피드백"
   zoomable=true %}

Lei et al.의 Spider 2.0은 이런 일을 언어 모델에 맡기는 평가 환경이다. 기존 Spider 1.0이 처음 보는 스키마와 질의에 대한 일반화를 시험했다면, 이 논문은 어떤 정보를 읽고 어떤 쿼리를 먼저 실행할지까지 평가의 일부로 삼았다. 실험 결과는 ICLR 2025 학회판을 기준으로 설명한다. 공개 저장소의 구성은 이후 바뀌었으므로 사용법에서는 확인한 코드 버전을 따로 고정했다.

## 핵심 기여 (Key Contributions)

- **기업 데이터 작업의 과제화.** 공개 데이터 웨어하우스, 기술 튜토리얼, 포럼, dbt 프로젝트에서 과제를 만들고 대형 스키마와 여러 SQL 방언을 포함했다.
- **두 가지 출력 계약.** 전체 과제는 실행 가능한 워크플로를 거쳐 결과물을 제출한다. Lite와 Snow는 구성된 스키마와 문서를 입력으로 받고 SQL을 제출한다.
- **과제별 실행 채점.** 문자열, 표, DuckDB 결과에 맞춰 검사를 달리한다. 표에서는 요청을 충족하는 핵심 열을 비교해 형식이 다른 유효한 답도 인정한다.
- **실패 원인의 분해.** 오류를 SQL 함수 사용, 계산, 쿼리 계획, 스키마 연결 등으로 나눠 살핀다. 실행 에이전트의 점수와 전통적 파서의 점수를 함께 제시한다.

## 관련 연구 / 배경 지식

### 스키마 연결과 값 연결

Text-to-SQL의 첫 단계에는 자연어 표현을 실제 데이터 구조에 대응시키는 스키마 연결(schema linking)이 있다. “지난달에 완료한 영업 기회”라는 표현에는 기회 테이블, 완료 여부, 기준 날짜의 후보가 각각 있다. 날짜 열이 생성일, 변경일, 종료일로 나뉘면 단어가 비슷한 열을 고르는 것만으로는 충분하지 않다. 다섯 테이블에 있는 `account_id`가 모두 같은 자료형이어도 집계 단위와 관계 방향은 다를 수 있다. 고객당 여러 연락처가 있는 테이블을 먼저 조인하면 영업 기회 건수가 부풀 수 있다. 이 경우 테이블과 열은 모두 존재하고 쿼리도 실행되지만 결과의 의미가 바뀐다.

값 연결(value linking)은 사용자의 표현을 열에 저장된 값과 맞추는 문제다. “완료”가 문자열 `'Closed Won'` 하나인지, 성공과 실패를 아우르는 상태 그룹인지, 아니면 별도 Boolean 열인지 확인해야 한다. 값 샘플은 자료형으로는 보이지 않는 표기 규칙을 드러낸다. BIRD는 이런 데이터 값과 외부 지식의 역할을 강조했다. KaggleDBQA는 실제 문서가 포함된 zero-shot 파싱 평가의 선례다. Spider 2.0은 같은 종류의 연결을 더 큰 스키마에서 수행하게 하고, 일부 과제에서는 필요한 문서나 자료를 여러 번 찾아 읽을 수 있게 한다.

### 중첩 열, SQL 방언, 집계 단위

이벤트를 저장할 때 키와 값의 목록을 구조체 배열 한 열에 담기도 한다. 이 구조에서는 `page_location`이 배열 안의 키로 들어갈 수 있다. BigQuery라면 `UNNEST`로 내부 레코드를 펼친 뒤 키마다 올바른 값 필드를 읽어야 한다. 펼친 결과는 원래 이벤트 한 건에 여러 행이 생길 수 있으므로, 그대로 `COUNT(*)`를 적용하면 펼쳐진 파라미터 행을 센다. 어떤 함수를 쓸지와 함수 뒤에 무엇을 한 행으로 볼지는 별개의 결정이다.

또한 날짜 차이, 배열 접근, 공간 좌표, 시간대 처리의 함수와 문법은 엔진에 따라 달라진다. 함수 이름을 검색하면 인자 순서와 자료형은 확인할 수 있다. 그러나 데이터에서 어느 배열을 펼칠지, WHERE 조건을 조인 전후 어디에 둘지, 어떤 기간을 분모로 삼을지는 사용자 의도와 스키마를 읽고 정해야 한다. ReAct와 InterCode에서처럼 행동을 먼저 실행하고 관찰값을 다음 입력으로 받는 구조는 여기서 오류의 단서를 제공한다. 관찰값으로 쿼리의 문법과 데이터 형태를 검사하더라도 지표 정의에 맞는지는 별도로 판단해야 한다.

## 방법 / 아키텍처 상세

### 1. 워크플로 에이전트와 SQL 파서

전체 Spider 2.0은 자연어 요청, 프로젝트 코드·설정·문서, 데이터베이스 인터페이스를 준다. 에이전트는 테이블을 조회하거나 필요한 파일을 읽고, SQL이나 Python을 작성해 실행한다. 컬럼이 없거나 자료형이 맞지 않는다는 오류, 쿼리의 중간 결과, 파일 경로 같은 관찰을 받은 뒤 다음 행동을 정한다. 최종 결과는 과제에 따라 문자열이나 숫자, 표, 변환한 데이터베이스다. 평가기에 넘기는 것은 그 결과물이다. 결과를 얻는 과정에서 여러 쿼리와 파일 수정이 가능하고, 어떤 중간 SQL을 꼭 써야 한다는 조건은 없다.

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/fig2-task-settings.png"
   class="img-fluid"
   alt="위쪽 파서는 질문과 스키마를 받아 SQL을 출력한다. 아래쪽 에이전트는 코드베이스와 DB, 문서에 접근해 중간 실행 결과를 받고 최종 결과물을 제출한다."
   caption="그림 2. Spider 2.0-lite·snow의 SQL 출력과 전체 Spider 2.0의 실행 피드백·최종 결과물"
   zoomable=true %}

Lite와 Snow에서는 입력으로 자연어 질문, 사전에 정리한 스키마, 필요한 보조 문서를 준다. Lite는 BigQuery, Snowflake, SQLite를 포함하고 Snow는 모두 Snowflake에서 실행된다. 전통적인 비교에서는 파서가 SQL 한 개를 제출하고 평가기가 해당 SQL을 실행한다. 저자들은 Spider-Agent를 이 설정에 적용한 별도 실험도 했다. 이때 에이전트는 중간에 데이터베이스를 탐색하고 실행 feedback을 활용할 수 있지만, 최종 평가 단위는 여전히 제출 SQL의 실행 결과다. 따라서 ‘Lite 점수’만으로는 도구가 열려 있었는지 알 수 없다.

두 설정의 질문도 같은 원자료를 가공해 별도로 작성했다. 프로젝트가 붙은 경우 짧은 요청에 나오지 않는 열 정의를 YAML이나 문서에서 읽을 수 있다. SQL 파서에게 주는 질문은 관련 파일을 탐색하지 않고도 조건을 알 수 있도록 보다 명시적으로 작성했다. 애플리케이션과 플랫폼 범위도 다르므로 Lite와 전체 과제의 EX와 SR을 직접 빼서 실행 feedback의 효과로 해석하기 어렵다.

### 2. dbt 모델의 의존성과 출력 계약

dbt에서 각 SQL 모델은 원천 데이터나 다른 모델을 참조한다. 참조 관계를 이으면 DAG가 되고, 실행 시에는 필요한 상류 모델이 먼저 준비된다. 저자들은 Fivetran의 Salesforce 변환 프로젝트를 예로 든다. 정상 실행으로 원래 의존 관계와 산출물을 확인한 뒤, 일부 데이터 흐름에 해당하는 SQL 파일을 제거하고 지시와 프로젝트 파일을 남긴다. 논문의 DAG 그림은 주석 작성에 쓰였다. 에이전트가 실제로 받는 근거는 디렉터리에 남은 YAML, Markdown, SQL과 데이터베이스다.

영업 활동을 날짜별로 집계하려면 활동 일정과 이벤트, 리드, 기회를 한 기준으로 묶어야 한다. 원본 행을 먼저 한데 합치면 여러 활동이 있는 날짜에서 조인으로 행이 증식할 수 있다. 어떤 열을 반환할지 YAML에서 읽고, 주변 모델을 바탕으로 각 데이터의 집계 단위와 참조 경로를 정하는 이유다. SQL 파일을 작성한 다음 `dbt run`으로 실제 모델을 만들고 만들어진 테이블을 검사한다. 부록의 성공 사례에서는 에이전트가 두 SQL 스크립트를 작성한 뒤 파일과 데이터베이스를 여러 차례 확인했다. 다른 사례에서는 월 반복 매출의 분류 문서를 놓쳐 데이터가 만들어진 뒤에도 값의 의미가 요구와 달랐다.

### 3. Spider-Agent의 행동과 실행 피드백

Spider-Agent는 ReAct의 추론·행동·관찰 순환을 데이터 작업에 맞춘 기준선이다. 처음에는 작업 폴더와 자료를 조사하고, 필요하면 웨어하우스에서 테이블 이름과 스키마를 구한다. 다음에는 상세 열 정보와 행 샘플을 가져와 가설을 좁힌다. SQL 실행, 파일 생성·편집, 셸에서 dbt 실행을 하나의 작업 안에서 이어 갈 수 있다. 완료 시 최종 답을 반환하고, 진행이 불가능하다고 판단하면 실패로 끝낸다. 부록 C.1은 최대 30단계를 요청하는 휴리스틱, 한 행동이 120초를 넘거나 동일 결과가 세 번 연속 나올 때의 종료 조건을 보고한다.

특허 데이터 사례에서는 쿼리 실행 중 날짜 함수를 정수 열에 적용하는 오류가 났다. 모델은 이 값이 연·월·일을 붙인 정수임을 파악하고 문자열 형태와 날짜 변환을 다시 맞췄다. 이런 오류는 엔진이 실패 사유를 알려 주므로 다음 시도에 반영할 수 있다. 같은 함수가 정상 실행된 뒤 일부 날짜가 조용히 제외되면 엔진은 비즈니스 규칙을 알려 주지 않는다. 그때는 변환 전후 행 수나 기간별 집계를 확인하거나, 요청에 있는 계산을 작은 데이터에서 수작업으로 검산해야 한다. 이 차이가 이후의 오류 분석에서 반복된다.

## 평가 목표 / 지표 정의

### 과제 성공률과 결과물별 채점

전체 과제의 Success Rate(SR)는 완료한 과제 수를 전체 과제 수로 나눈 값이다. 과제별 평가 스크립트는 0 또는 1을 준다. 텍스트 답변은 요구 문자열이나 수치를 확인하고 필요한 경우 제외 조건이나 수치 정밀도를 적용한다. 표는 비교할 핵심 열을 지정할 수 있고, 행의 순서가 의미 없는 과제라면 순서를 무시할 수 있다. DuckDB 파일은 필요한 테이블과 각 테이블의 결과 열을 검사한다. 예를 들어 주가 보고서 요청에서는 종목과 연초 이후 변동률이 맞으면 요청에 없는 보조 열을 포함해도 통과할 수 있다(부록 A, Figure 6).

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/fig6-focused-evaluation.png"
   class="img-fluid"
   alt="예측 표와 정답 표에서 종목 코드와 연초 이후 변동률을 대조한다. 두 열의 값이 맞으면 추가 열이 있어도 1점을 받는다."
   caption="그림 6. 연초 이후 주가 변동 보고서의 종목 코드·변동률 열 비교와 행 순서 무시 조건"
   zoomable=true %}

이 채점은 분석 결과를 유연하게 받는다. 사람이 읽는 보고서도 필요한 값은 같으면서 열 순서나 표시 항목은 다를 수 있다. 반면 평가기가 의도적으로 제외한 열에 잘못된 정보가 붙거나, 핵심 열의 값만 맞고 코드의 유지보수성이 낮은 경우까지 점수에 반영되지는 않는다. 따라서 SR은 과제별 출력 계약을 만족한 비율로 해석하는 것이 정확하다.

### 실행 정확도와 정답 열 포함 조건

Lite와 Snow의 Execution Accuracy(EX)는 예측 SQL 실행 결과에 정답을 이루는 모든 열 벡터가 들어 있는지 평균한다. 아래에서 $N$은 과제 수, $V\_i$와 $\hat{V}\_i$는 과제 $i$의 정답과 예측의 열 벡터 집합이다. 괄호 안 조건이 성립하면 그 과제는 1점을 얻는다.

$$
\mathrm{EX} = \frac{1}{N}\sum_{i=1}^{N}
\mathbf{1}\!\left[V_i \subseteq \hat{V}_i\right].
$$

이 식은 실행 결과의 열 벡터를 데이터 값으로 비교한다. 서로 다른 SQL이라도 요구된 결과를 내면 맞을 수 있다. 반대로 쿼리가 파싱되고 실행되더라도 다른 환율이나 날짜 기준을 쓰면 정답 열의 값이 달라진다. 연구에서 쓰는 참조 결과는 특정 데이터에서 계산한 것이므로, 그 데이터에서 우연히 같은 값이 나온 다른 쿼리가 가능한지까지는 이 채점만으로 판단하기 어렵다.

## 평가 데이터와 파이프라인

### 출처 수집과 SQL 재작성

주석은 SQL에 능숙한 저자 여덟 명이 맡았다. 먼저 BigQuery 공개 데이터, Snowflake Marketplace 등에서 200개를 넘는 열을 갖거나 중첩 스키마를 쓰는 데이터베이스를 모았다. 튜토리얼과 포럼의 쿼리는 공백 기준 50토큰을 넘기는 예를 수집 대상으로 삼았다. 오픈소스 변환 프로젝트도 함께 살폈다. 저자들이 보고한 초기 수집 규모는 SQL 1,021개와 프로젝트 157개이며, 이 단계의 최종 선별 결과는 SQL 547개와 dbt 프로젝트 78개였다.

공개 예제를 그대로 쓰면 모델이 이미 접한 SQL을 떠올릴 수 있다. 표 1의 표면 재작성은 답변 형식 변경, 조건 조정, 고급 계산을 포함한다. 의미 재작성은 요구사항을 넓히거나 관련 쿼리를 결합하거나 프로젝트 파일을 변경하는 방식이다. 첫 번째 유형이 적용된 예는 84.2%, 두 번째 유형이 적용된 예는 42%다. 두 범주는 겹칠 수 있다. 시카고 인근 기상 관측소 탐색과 뉴욕의 비 내리는 날 자전거 이용 분석을 결합한 사례처럼, 단순한 리터럴 변경을 넘어 어떤 중간 값을 먼저 만들어야 할지 달라지는 재작성도 있었다. 주석자는 바뀐 SQL이 허용 시간 안에 실행되고 비어 있지 않은 결과를 내는지 확인했다.

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/tab1-sql-rewrites.png"
   class="img-fluid"
   alt="표면 재작성에는 답변 형식, 조건, 고급 계산이 포함된다. 의미 재작성에는 요구사항 확장, 관련 SQL 결합, 프로젝트 파일 변경이 포함된다."
   caption="표 1. 표면·의미 재작성의 유형과 SQL·프로젝트 변경 사례"
   zoomable=true %}

그다음 코드와 필요한 문서를 준비하고, 에이전트용과 파서용 지시를 각각 썼다. 쿼리가 지시의 의미를 담고 있는지 대조해 답이 모호한 부분을 다듬었다. 평가 코드도 직접 작성했다. 저자들은 최소 세 명이 지시, 정답 SQL, 채점 스크립트를 검토했다고 보고한다. 첫 검토의 오류 발견 비율은 45%, 수정 후 두 번째 검토에서는 5%였다. 저자들은 남은 오류를 수정했고, 맞는 결과의 여러 형태와 틀린 결과를 채점기에 넣는 검사도 수행했다. 이 절차는 공개 예제의 답을 기억하는 것과 채점기 때문에 틀리는 일을 줄이지만, 훈련 데이터와의 중복이 모두 사라졌다는 독립적인 검증을 제공하지는 않는다.

### 과제 규모와 비교 단위

학회판 Table 2에 따르면 전체 Spider 2.0은 테스트 과제 632개와 테스트 데이터베이스 213개를 포함한다. 데이터베이스 하나당 평균 열 수는 743.5개, 참조 SQL의 평균 길이는 148.3토큰이다. 같은 표의 Spider 1.0은 27.1열·18.5토큰, BIRD는 54.2열·30.9토큰이다. Lite와 Snow는 각각 547개 SQL 과제를 다루며, 평균 열 수는 803.6개와 812.1개다. 데이터베이스 구성과 집계 대상이 달라 전체 설정과 파서 설정의 평균 열 수는 서로 다를 수 있다.

Table 3에서 과제 출력은 문자열·숫자 162개, 표 392개, 데이터베이스 78개다. 같은 표의 엔진별 과제 수에는 BigQuery 214개, Snowflake 198개, SQLite 135개, DuckDB 68개, PostgreSQL 10개, ClickHouse 7개가 기록돼 있다. DuckDB 68개는 엔진별 수치이며, 학회판은 프로젝트 수준 과제를 78개로 집계했다. 난이도는 공백으로 토큰화한 참조 SQL 기준으로 80 미만, 80 이상 160 미만, 160 이상이다. 길이는 재현하기 쉬운 기준이고, 문서 안의 지표 예외나 파일 여러 개에 걸친 의존성은 짧은 쿼리에도 나타날 수 있다.

## 실험 결과

### 전체 워크플로의 성공률

학회판 Table 6에서 Spider-Agent의 전체 SR은 o1-preview 21.36%, Claude-3.5-Sonnet 14.87%, GPT-4o 12.34%였다. GPT-4o를 사용한 다른 에이전트 프레임워크는 CodeR 7.91%, Reflexion 7.28%, AutoEval 5.70%였다. 같은 GPT-4o 표기에서 Spider-Agent와 CodeR의 차이는 4.43%p다. 따라서 데이터 작업을 위해 설계한 도구와 상호작용 절차를 포함한 전체 조합이 실험에서 더 많은 과제를 풀었다. 개별 도구를 하나씩 빼는 대조는 이 표에 없으므로, 격차를 특정 도구 하나의 효과로 해석하기는 어렵다.

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/tab6-agent-results.png"
   class="img-fluid"
   alt="Spider-Agent와 o1-preview에서 21.36%, Claude-3.5-Sonnet에서 14.87%, GPT-4o에서 12.34%. GPT-4o를 쓴 CodeR, Reflexion, AutoEval은 각각 7.91%, 7.28%, 5.70%."
   caption="표 6. 전체 Spider 2.0의 모델·에이전트 프레임워크별 과제 성공률(SR, %)"
   zoomable=true %}

부록 Table 21은 예제당 평균 API 비용으로 Spider-Agent와 o1-preview 조합에 0.75달러, GPT-4o 조합에 0.32달러를 보고한다. 이는 보고된 실험의 모델 API 비용이다. 데이터 웨어하우스 사용료나 재시도에 따른 서비스 전체 비용은 이 표에 포함되지 않는다. 점수와 비용을 함께 읽으면, 같은 환경에서도 어느 모델과 실행 정책을 짝지었는지에 따라 성공률과 예산이 달라진다는 점이 보인다.

### SQL 파서와 실행 가능한 에이전트의 EX

Table 5의 전통적 파서 비교에서 DAIL-SQL과 GPT-4o 조합의 EX는 Spider 1.0에서 86.6%, BIRD에서 57.4%, Lite에서 5.68%, Snow에서 2.20%였다. 동일한 방법·모델 이름을 따라가면 새 벤치마크로 옮겨 갔을 때의 하락을 직접 볼 수 있다. CHESS와 GPT-4o는 BIRD에서 66.7%, Lite에서 3.84%를 기록했다. 광범위한 text-to-SQL 데이터로 미세조정한 SFT CodeS-15B는 Lite에서 0.73%였다. 논문 초록의 91.2%와 73.0%는 Spider 1.0과 BIRD의 이전 성과를 가리키므로, Table 5의 DAIL-SQL 행을 읽을 때는 해당 행의 수치를 사용해야 한다.

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/tab5-parser-results.png"
   class="img-fluid"
   alt="DIN-SQL, DAIL-SQL, CHESS, SFT CodeS-15B 비교. DAIL-SQL과 GPT-4o는 Spider 1.0 86.6%, BIRD 57.4%, lite 5.68%, snow 2.20%."
   caption="표 5. Spider 1.0·BIRD·Spider 2.0-lite·snow의 SQL 파서별 실행 정확도(EX, %)"
   zoomable=true avoid_scaling=true %}

Table 4에서는 Spider-Agent 계열로 제출용 SQL을 생성했다. Lite의 전체 EX는 o3-mini 23.40%, o1-preview 23.22%, GPT-4o 13.16%였고, Snow에서는 o1-preview가 23.77%, o3-mini가 19.20%, GPT-4o가 12.98%였다. 같은 o1-preview가 Lite의 Easy·Hard 조건에서 각각 33.59%와 15.03%를 기록했다. Snow에서는 각각 39.84%와 15.61%였다. Lite의 5.68%는 전통적 파서 비교의 최고값, 23.40%는 실행 가능한 에이전트와 o3-mini를 조합한 결과다. 모델까지 달라지는 비교로부터 피드백만의 인과 효과를 얻을 수는 없다.

## 결과 분석 / Ablation

### 중첩 열, 외부 문서, dbt의 성과 차이

Table 7의 비-dbt 과제 분석에서 중첩 열이 있을 때 SR은 10.34%, 없을 때는 27.38%였다. Table 8의 외부 문서 필요 여부 비교에서는 11.54%와 26.64%였다. Table 9는 dbt 과제에서 12.82%, 그 밖의 과제에서 23.22%를 보고했다. 앞의 두 비교는 비-dbt 과제 안에서 계산했고, 마지막 비교는 전체 평가를 나눴다. 과제 속성은 중복될 수 있고 나머지 조건도 같지 않다. 예를 들어 문서가 붙은 과제에 복잡한 집계와 중첩 열이 함께 있을 수 있다. 이 수치는 어느 과제 묶음에서 실패가 잦았는지 알려 주지만, 해당 조건을 하나 넣거나 뺄 때 성능이 몇 %p 달라진다고 말해 주지는 않는다.

문서가 있는 실패 사례에서는 상품 목록 페이지와 상품 상세 페이지를 URL 구조로 분류해야 했다. 모델이 상품 카테고리 이름과 더하기 기호를 검색할 수는 있어도, URL에서 어느 조각을 읽고 어떤 조건이 동시에 맞아야 하는지까지 구현해야 한다. 중첩 스키마에서는 문서를 잘 읽어도 필요한 이벤트 변수가 배열 안에 숨을 수 있다. dbt 사례에서는 문서를 발견하고 열을 해석한 뒤, 그 규칙을 올바른 모델에 배치해야 한다. 세 묶음 모두 답에 필요한 정보가 하나의 프롬프트 위치나 테이블에 모여 있지 않다.

### 계수 단위와 코호트 분모의 실패

저자들은 무작위로 뽑은 300개 예에서 오류를 분석했다. Section 4.2의 큰 범주에서 잘못된 데이터 분석이 35.5%, 스키마 연결이 27.6%, JOIN 오류가 8.3%였다. 데이터 분석의 세부 항목은 복잡한 쿼리 계획(전체 분류 오류의 17.7%), 방언 함수 사용(10.3%), 고급 계산(7.5%)이다. 이 수치는 저자가 분류한 오류의 구성비다. 예를 들어 스키마 연결을 개선하면 전체 632개 과제의 성공률이 27.6%p 오른다는 뜻으로 쓸 수 없다. 한 실패에는 잘못 택한 열과 틀린 계산이 함께 남을 수 있다.

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/fig4-error-distribution.png"
   class="img-fluid"
   alt="오류 비중은 데이터 분석 35.5%, 스키마 연결 27.6%, 조건 필터 11.5%, JOIN 8.3%, 구문 7.4%, 과도한 프롬프트 길이 5.1%, 외부 지식 오해 4.7%."
   caption="그림 4. SQL 생성 오류의 유형별 비중(%), 쿼리 계획·스키마 연결·JOIN 등"
   zoomable=true %}

Figure 5(a)의 택시 예에서 요청은 운행 시간을 분으로 반올림하고, 1~50분 사이의 값을 열 구간으로 나누는 일이다. 모델은 개별 운행 건을 원래 소요 시간순으로 정렬해 건수가 비슷한 그룹으로 갈랐다. 자주 나오는 소요 시간에 그만큼 큰 비중이 실리므로, 정답처럼 분 단위로 먼저 집계한 뒤 나눌 때와 경계가 달라질 수 있다. 준비 단계의 집계 단위를 보존하고, 평균 요금은 해당 구간의 총요금을 총운행 건수로 나눠야 한다. `NTILE`이라는 올바른 함수 이름을 생성해도 적용 전에 무엇을 한 행으로 만드는지에 따라 답이 바뀐다.

Figure 5(b)에서는 앱을 처음 이용한 주별 코호트 가운데 4주차 유지율이 가장 높은 코호트를 찾는다. 예측 SQL은 4주차 활성 사용자 수로 정렬했다. 코호트가 처음부터 컸다면 활동자 수도 많기 쉽다. 정답 SQL은 해당 주에 처음 들어온 인원을 분모로 잡고, 그중 4주차에도 활동한 인원을 분자로 계산했다. 각 사용자의 첫 활동일, 코호트의 기준 월요일, 이후 주차, 쿼리 결과의 정렬 기준이 이어지는 문제다. 여러 단계로 쿼리를 나누는 CTE가 유용한 이유는 단계마다 어떤 사용자가 남았는지 점검할 수 있기 때문이다.

{% include figure.liquid loading="lazy"
   path="assets/img/papers/0053-spider-2-0-evaluating-language-models-on-real-world-enterpri/fig5-sql-failure-cases.png"
   class="img-fluid"
   alt="왼쪽 (a)는 반올림한 소요 시간과 개별 택시 운행을 각각 구간으로 나눈 차이. 오른쪽 (b)는 4주차 이용자의 비율과 인원수로 코호트를 정렬한 차이."
   caption="그림 5. 택시 소요 시간의 분위수 분할(a)과 앱 사용 코호트의 4주차 유지율(b)에서 정답·예측 SQL과 결과 비교"
   zoomable=true avoid_scaling=true %}

### Oracle 함수 문서, 예시, SQL 방언

Table 10에서 해당 과제에 필요한 함수 문서를 사람이 골라 제공하면 DAIL-SQL과 GPT-4o의 Lite EX가 5.68%에서 5.85%로 움직였다. o1-preview 조합에서는 문서 없이 12.60%, 문서를 제공했을 때 9.51%였다. 함수 문서의 도움이 전반적으로 작았다는 서술을 읽을 때, 두 모델에서 변화 방향이 같지 않았다는 점을 함께 봐야 한다. Table 11에서 같은 방언의 예시를 0개, 1개, 3개 제공한 GPT-4o 조합의 EX는 각각 5.68%, 6.40%, 6.76%였다. 질문에 맞는 스키마와 연산을 고르는 문제가 남아 있어, 적은 수의 함수 문서나 예제로 해소되는 범위가 제한적이었다.

부록 C.4에서는 같은 질문 180개를 BigQuery와 Snowflake에 제공한 조건을 따로 비교했다. 보고된 성과는 BigQuery 12.78%, Snowflake 6.6%였다. 이 비교는 전체 엔진별 점수보다 과제 구성의 차이를 일부 줄인다. 같은 질문이라도 엔진에 맞게 함수, 타입, 참조 규칙을 옮겨야 한다. 다만 이 실험도 두 엔진 사이의 차이를 개별 문법이나 함수 수준으로 분리한 비교는 아니다. 다른 모델, 프롬프트, 버전에서도 같은 격차가 생기는지는 별도 확인이 필요하다.

## 한계와 비판적 평가

### 벤치마크 분포와 공개 자료의 범위

공개 웨어하우스와 오픈소스 프로젝트는 실제처럼 큰 스키마를 구축하는 실용적 출처다. 동시에 기업 내부에서만 쓰는 약어, 접근 권한으로 가려진 테이블, 문서에 남아 있지 않은 데이터 정의를 대표하기는 어렵다. 자연어 지시가 불명확하면 작업자가 다시 물어보는 과정도 일상적이다. 논문은 채점을 위해 프로젝트 문서나 미리 준비한 파일을 남기고 지시를 다듬었다. 잘 정리된 시작 상태에서 풀 수 있는 과제의 비율과, 사용자가 추가 정보를 제공하는 운영 환경에서의 성공률은 다른 질문이다.

쿼리와 프로젝트가 공개 자료에서 출발했다는 점도 학습 데이터 노출을 완전히 통제하기 어렵게 한다. 의미 재작성은 예전에 외운 SQL을 그대로 재현하기 어렵게 하지만, 같은 스키마나 데이터 모델에 익숙한 모델은 탐색 단계에서 이점을 얻을 수 있다. 반대로 낯선 자료에서 백본이 잘 추론해도 필요한 값 검색을 못 하는 평가 설정이면 성과가 낮게 나올 수 있다.

### 도구 접근, 예산, 결과물 검사의 범위

부록 C.2는 BigQuery에서 비용 때문에 CHESS와 CodeS의 값 연결을 실행하지 않았다고 명시한다. 모든 파서에 셀 샘플을 주었지만, 샘플에 드물게 나오는 범주나 코드가 포함된다는 보장은 없다. 따라서 낮은 점수의 일부는 모델의 SQL 능력과 평가 시 제공한 검색 예산의 조합에서 나온다. 반대로 더 많은 도구 호출은 정보와 비용을 함께 늘린다. 실제 시스템과 평가를 비교하려면 어떤 검색·실행 권한을 제공했는지와 모델 비용 및 웨어하우스 비용을 함께 기록해야 한다.

최종 결과만 비교하면 서로 다른 구현을 허용할 수 있다. 그 대신 추가 열의 정확성, 변환 코드의 가독성, 더 최근에 적재한 데이터에서 같은 규칙이 작동하는지는 평가 범위를 벗어날 수 있다. 여러 날짜나 경계 입력을 넣어 다시 실행하거나, 출력과 함께 쿼리의 데이터 흐름을 검사하는 방식이라면 이런 차이를 더 잘 살필 수 있다. 업무에 적용할 때에는 쿼리가 실행된 뒤 조인 키, 집계 단위, 기간 조건을 지표 정의와 대조할 필요가 있다.

## 시사점 / Takeaways

- 스키마가 크면 테이블 이름 검색과 함께 데이터의 단위, 열의 실제 값, 중첩 구조를 조사해야 한다. 같은 이름의 열을 찾는 것과 올바른 열을 선택하는 것 사이에 큰 차이가 있다.
- 실행 feedback은 타입 오류와 빈 결과를 고치는 데 즉시 활용할 수 있다. 분모를 빠뜨린 비율이나 행 수가 불어난 조인은 정상 실행될 수 있으므로 별도의 검산이 필요하다.
- Lite·Snow의 EX와 전체 워크플로의 SR을 기록할 때는 평가 데이터 버전, 모델, 도구 접근, 제출 형식을 같이 남겨야 한다.
- dbt 과제는 작성한 SQL에서 의존 관계를 따라가 최종 데이터 모델까지 확인해야 끝난다. 문서의 정의를 코드와 데이터 양쪽에서 확인해야 한다.

## 설치 및 사용법

공개 버전은 학회판 이후 바뀌었다. 프로젝트의 2025년 5월 공지에 따르면 종전 통합 Spider 2.0 워크플로 트랙을 종료하고 68개 과제의 Spider 2.0-DBT를 별도 트랙으로 공개했다. 아래 예제는 고정 버전의 Lite 과제 목록을 받아 Python 표준 라이브러리로 확인한다. Python은 로컬 파일에서 첫 번째 로컬 과제의 ID, 데이터베이스, 질문을 출력한다. [프로젝트 릴리스 공지](https://spider2-sql.github.io/)

```bash
curl -fsSL \
  https://raw.githubusercontent.com/xlang-ai/Spider2/\
cafb867313aab4e674652054198f383cf4018943/spider2-lite/spider2-lite.jsonl \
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

실행 평가기가 받는 입력은 `sql` 모드의 과제별 SQL 파일 또는 `exec_result` 모드의 저장된 실행 결과다. SQL 모드로 평가하려면 각 과제의 엔진에 맞는 로컬 데이터나 클라우드 자격 증명이 필요하다. 파일 이름과 디렉터리 형식은 공식 문서의 예제 제출을 참고할 수 있다. [Spider 2.0-lite 평가 도구](https://github.com/xlang-ai/Spider2/blob/cafb867313aab4e674652054198f383cf4018943/spider2-lite/evaluation_suite/README.md)

## 참고 자료

- Lei et al. (ICLR 2025). [Spider 2.0 학회판 원문](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf).
- 원문 그림·표 출처. [그림 1](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=2), [그림 2](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=3), [표 1](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=4), [표 5·6](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=7), [그림 4](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=8), [그림 5](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=9), [그림 6](https://proceedings.iclr.cc/paper_files/paper/2025/file/46c10f6c8ea5aa6f267bcdabcb123f97-Paper-Conference.pdf#page=15).
- [Spider 2.0 arXiv](https://arxiv.org/abs/2411.07763).
- [Spider 2.0 프로젝트](https://spider2-sql.github.io/)와 [공개 코드 및 데이터](https://github.com/xlang-ai/Spider2).

## 더 읽어보기

- **[Spider: A Large-Scale Human-Labeled Dataset for Complex and Cross-Domain Semantic Parsing and Text-to-SQL Task](https://arxiv.org/abs/1809.08887)** (Yu et al., 2018): 처음 보는 데이터베이스 스키마와 SQL 질의에 대한 일반화를 평가한 Spider 1.0.
- **[Can LLM Already Serve as A Database Interface? A BIg Bench for Large-Scale Database Grounded Text-to-SQLs](https://arxiv.org/abs/2305.03111)** (Li et al., 2023): 실제 데이터 값과 외부 지식, SQL 실행 효율을 다루는 BIRD 벤치마크.
- **[KaggleDBQA: Realistic Evaluation of Text-to-SQL Parsers](https://arxiv.org/abs/2106.11455)** (Lee et al., 2021): 현실적인 스키마와 데이터베이스 문서를 사용한 zero-shot 파싱 평가.
- **[InterCode: Standardizing and Benchmarking Interactive Coding with Execution Feedback](https://arxiv.org/abs/2306.14898)** (Yang et al., 2023): 실행 행동과 관찰 결과를 주고받는 대화형 코딩 에이전트 평가.
