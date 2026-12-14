<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-kyungmin--kim--qa-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kyungmin-kim-qa/)
[![llm-triage-eval](https://img.shields.io/badge/Project-llm--triage--eval-0EA5E9?style=flat-square&logo=github&logoColor=white)](https://github.com/kokoball-eval/llm-triage-eval)
[![TIL_LLM](https://img.shields.io/badge/TIL-Today%20I%20Learned-4B32C3?style=flat-square&logo=github&logoColor=white)](https://github.com/kokoball-eval/TIL_LLM)
[![검은망고 PC 프로그램 1위](https://img.shields.io/badge/검은망고-PC%20프로그램%201위%20·%20HOT-16A34A?style=flat-square)](https://www.mangomarket.ai.kr/service/llm-triage-eval)
[![위비즈 협업 카드](https://img.shields.io/badge/webiz-PoC%20협업%20카드-4F46E5?style=flat-square)](https://webiz.im/collab/c/6d4e243e-d107-4531-9b21-952f19668efe)

</div>

---

## 👋 About

**게임 개발 QA 8년 경력**을 바탕으로 **Software QA · SDET · LLM Evaluation** 영역으로 확장하고 있습니다.
사람의 눈으로 확인하던 품질 기준을 **측정 가능하고 반복 가능한 검증 체계**로 만드는 것이 목표입니다.

- **KANT AI Bootcamp** — Private LLM 트랙 진행 중 (`2026.08 – 2027.05`)
- **Domain to Engineering** — 대규모 라이브 서비스(국내·글로벌·Steam 런칭) TQA/FQA·성능 QA 리딩 경험을 **자동화 테스트·회귀 게이트·로컬 LLM 평가 파이프라인**으로 옮기고 있습니다.

---

## 🎯 Current Focus

- **LLM Evaluation & Regression Gates** — 사전 등록 기준, 봉인된 최종 평가셋(1회 실행), 블라인드 날조 검증, seed 다회차 회귀 게이트 설계
- **Local LLM in Secure Environments** — 외부 API 전송이 불가한 사내 환경(8GB VRAM 노트북)에서 동작하는 로컬 모델 트리아지·구조화 출력 검증
- **Test Automation & CI** — `pytest` 기반 단위·가짜 모델 통합·재생·의존성 구조 규칙 테스트와 GitHub Actions CI 자동화
- **QA Workflow Integration** — BTS(Jira Cloud·Redmine) 양방향 연동, 자동 배정, 스프린트 이월, QA 대응·트리아지 품질 대시보드

---

## 🛠️ Tech Stack

| Area | Stack |
| :--- | :--- |
| **Language** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **LLM · Eval** | ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![RAGAS](https://img.shields.io/badge/RAGAS-6366F1?style=flat-square) ![Langfuse](https://img.shields.io/badge/Langfuse-111827?style=flat-square) |
| **Fine-Tuning · RAG** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Unsloth](https://img.shields.io/badge/Unsloth-10B981?style=flat-square) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square) ![BM25](https://img.shields.io/badge/BM25-0284C7?style=flat-square) |
| **QA · Automation** | ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black) ![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white) ![Redmine](https://img.shields.io/badge/Redmine-B32024?style=flat-square&logo=redmine&logoColor=white) |
| **Backend · Tools** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=uv&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

---

## 📌 Featured Projects

### 🛡️ [llm-triage-eval](https://github.com/kokoball-eval/llm-triage-eval) `Solo · v2.0 Released · v1.7 In Progress`
> 사내 로컬 LLM으로 버그 리포트를 1차 트리아지·검증하고, 사람 검토 후 Jira·Redmine 등록 및 QA 업무까지 잇는 오픈소스 QA 도구

- **외부 반응**: [검은망고](https://www.mangomarket.ai.kr/service/llm-triage-eval) 초청 등록 **PC 프로그램 245개 중 1위 · 전체 13위 · HOT** (247 조회) · [위비즈 PoC 협업 카드](https://webiz.im/collab/c/6d4e243e-d107-4531-9b21-952f19668efe) 공개
- **평가 체계 (`triage_eval`)**: 300건 평가셋(개발용 200건 · 봉인 최종용 100건) + 외부 QA 유명 버그 36건, 26개 로컬 모델 B1/B2 검증, 블라인드 날조 확인(대조 카드 **20/20** 일치)
- **서비스 (`triage_service`)**: Jira Cloud · Redmine 6.0 양방향 연동, 자동 배정, 스프린트 자동 이월, QA 대응·트리아지 품질 대시보드, 역할 권한, 채팅 접수(`/new`)
- **품질 보증**: `pytest` + GitHub Actions CI **887개 시험** (가짜 모델 통합 · 재생 · 의존 방향 구조 규칙 · 실제 HTTP 차단 · 정합성 검사)

<p>
  <a href="https://www.mangomarket.ai.kr/service/llm-triage-eval?ref=llm-triage-eval&src=badge" target="_blank" rel="noopener"><img src="https://www.mangomarket.ai.kr/assets/img/bm/badge-light.svg" alt="llm-triage-eval - 검은망고 등록 서비스" width="220" height="48" /></a>
</p>

### 📊 [findart-sft-rag](https://github.com/kokoball-eval/findart-sft-rag) `Team · SFT & Eval`
> DART 기업 공시(FinDart) 기반 Qwen3-14B SFT·QLoRA · BM25 문맥 예산 RAG 질의응답 챗봇

- **팀 핵심 성과**: 지정 원문 `sft-test-200` **`36.5% → 59.0%` (`+22.5%p`)** · 실배포 `test-200` **`62.5%`** (보류 제외 `66.5%`)
- **담당 역할**: 공식 SFT 기준선(`P0 + greedy`) 설계, QLoRA 파인튜닝(Exp 1·2), 선호쌍 작성, BM25 문맥 예산 RAG 및 블라인드 품질 검증

### ⚓ [maritime-rag-judge](https://github.com/kokoball-eval/maritime-rag-judge) `Team · Judge Owner`
> 해운 PDF 15종 기반 RAG 질의응답 — 검색 3방식(`naive` · `hybrid` · `hybrid_rerank`) 비교 및 채점기 신뢰도 검증

- **담당 역할 (`judge` 영역 전담)**: RAGAS Faithfulness, Judge 4항목 채점, `null` 규칙 설계, 원문 대조·사람 확인 파이프라인 및 Langfuse 트레이싱 연동

### 💌 [love-code-saju-mbti](https://github.com/kokoball-eval/love-code-saju-mbti) `Team · Model Eval & CI`
> BERT 16유형 분류 + LangChain/OpenAI 해설 웹 서비스 (Next.js · FastAPI · Vercel 배포)

- **담당 역할**: 해설 생성 모델 비교 평가·선정 및 PR 자동 검증 CI 파이프라인 구축 (`GitHub Actions · uv · ruff · pytest · npm`)

### 📚 [TIL_LLM](https://github.com/kokoball-eval/TIL_LLM) `Ongoing`
> SW QA · SDET · LLM Evaluation 관점의 학습·실험 기록 공개 아카이브

| Track | Coverage |
| :--- | :--- |
| **LLM Evaluation** | 평가셋 설계, 블라인드 판정, 회귀 게이트, 환각 탐지, 채점기 신뢰도 |
| **RAG · Fine-Tuning** | BM25 · 하이브리드 검색 · 리랭커 · RAGAS · QLoRA · Post-Think |
| **AI Agent & Guardrails** | 구조 선택(`LLM→CHAIN→RAG→AGENT`), 구조화 출력, 호스트 권한 경계 |
| **QA Engineering** | `pytest` 아키텍처, 가짜 모델 통합 테스트, CI 파이프라인, BTS 자동화 |

---

## 🗺️ llm-triage-eval Roadmap

```mermaid
flowchart LR
    A["v1.0~v1.5\n평가셋·회귀 게이트"] --> B["v2.0\nJira·Redmine 서비스"]
    B --> C["v1.6\n300건·B1/B2 선발"]
    C --> D["v1.7\n자동 처리 개편 (5-b)"]
    D --> E["RAG·QLoRA·보안\n(3·4·6번)"]
    E --> F["D 최종 판정\n(봉인 100건 1회)"]

    classDef done fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef now fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef next fill:#f3f4f6,stroke:#9ca3af,color:#374151
    class A,B,C done
    class D now
    class E,F next
```

---

## 🏢 Experience (Game QA 8 Years · 2018.07 – 2026.04)

- **WEMADE XR** (`선임 QA 엔지니어`, 2024.07 – 2026.04) — *Legend of Ymir* 국내·글로벌·Steam 런칭 TQA/FQA 총괄, AI 기반 Redmine 실시간 이슈 대시보드 구축
- **WEMADE M** (`QA 엔지니어`, 2022.09 – 2024.07) — *MIR M* 글로벌 런칭 QA, 포스트모템 회고 프로세스 운영으로 **이슈 발생률 약 -50% 감소**
- **스마일게이트** (`QA 엔지니어`, 2019.04 – 2022.09) — 공식 성능 QA 프로세스 신규 수립(`GCloud APM · PerfDog`), 테스트 장비 통합 관리 체계 구축
- **Blueside Inc.** (`QA 엔지니어`, 2018.07 – 2019.02) — *Kingdom Under Fire 2* 주간 BVT 프로세스 재설계, ISTQB 기준 우선순위 분류

---

## 💡 Engineering Principles

- **측정 전 기준 고정** — 평가 기준과 규칙은 결과를 보기 전에 커밋하고, 최종 평가셋은 봉인해 한 번만 실행합니다.
- **기각된 가설도 근거로 남김** — 기준을 넘지 못한 시도(LLM 채점관·확신도 라우팅·단일 모델 규칙 필터 등)를 투명하게 기록해 재현 가능한 의사결정 근거로 삼습니다.
- **상위 결함의 하위 회귀화** — 실제 모델·E2E에서 발견한 결함은 단위·가짜 모델 통합 테스트로 내려 CI에서 재발을 막습니다.

---

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=kokoball-eval&theme=dark&hide_border=true&background=0D1117" />
    <img src="https://streak-stats.demolab.com?user=kokoball-eval&theme=default&hide_border=true" alt="GitHub Streak" />
  </picture>
</div>
