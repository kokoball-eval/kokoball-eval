<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-kyungmin--kim--qa-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kyungmin-kim-qa/)
[![llm-triage-eval](https://img.shields.io/badge/Project-llm--triage--eval-0EA5E9?style=flat-square&logo=github&logoColor=white)](https://github.com/kokoball-eval/llm-triage-eval)
[![TIL_LLM](https://img.shields.io/badge/TIL-Today%20I%20Learned-4B32C3?style=flat-square&logo=github&logoColor=white)](https://github.com/kokoball-eval/TIL_LLM)
[![검은망고 PC 프로그램 1위](https://img.shields.io/badge/검은망고-PC%20프로그램%201위%20·%20HOT-16A34A?style=flat-square)](https://www.mangomarket.ai.kr/service/llm-triage-eval)
[![위비즈 협업 카드](https://img.shields.io/badge/webiz-PoC%20협업%20카드-4F46E5?style=flat-square)](https://webiz.im/collab/c/6d4e243e-d107-4531-9b21-952f19668efe)

</div>

---

## 👋 About

**Game QA 8년 → Software QA · SDET · LLM Evaluation**
감에 의존하던 품질 기준을 **측정·자동화·재현 가능한 검증 체계**로 만듭니다. *(KANT AI Bootcamp Private LLM 트랙)*

---

## 🛠️ Tech Stack

| Area | Stack |
| :--- | :--- |
| **LLM · RAG · SFT** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Unsloth](https://img.shields.io/badge/Unsloth-10B981?style=flat-square) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square) ![RAGAS](https://img.shields.io/badge/RAGAS-6366F1?style=flat-square) ![Langfuse](https://img.shields.io/badge/Langfuse-111827?style=flat-square) |
| **QA · CI · BTS** | ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black) ![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white) ![Redmine](https://img.shields.io/badge/Redmine-B32024?style=flat-square&logo=redmine&logoColor=white) |
| **Backend · Tools** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=uv&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

---

## 📌 Featured Projects

### 🛡️ [llm-triage-eval](https://github.com/kokoball-eval/llm-triage-eval) `Solo · v2.0 Released · v1.7 In Progress`
> 8GB VRAM 로컬 LLM 1차 버그 트리아지·평가 체계 & Jira·Redmine 연동 오픈소스 QA 도구

- **평가** — 300건 평가셋(봉인 최종용 100건) · 26개 모델 B1/B2 검증 · 블라인드 날조 확인(**20/20** 일치)
- **서비스 · CI** — Jira·Redmine 양방향 연동 · 자동 배정 · QA 대시보드 · `pytest` **887개 시험**
- **외부 반응** — [검은망고](https://www.mangomarket.ai.kr/service/llm-triage-eval) **PC 프로그램 245개 중 1위 · 전체 13위 · HOT** · [위비즈 PoC 카드](https://webiz.im/collab/c/6d4e243e-d107-4531-9b21-952f19668efe)

<p>
  <a href="https://www.mangomarket.ai.kr/service/llm-triage-eval?ref=llm-triage-eval&src=badge" target="_blank" rel="noopener"><img src="https://www.mangomarket.ai.kr/assets/img/bm/badge-light.svg" alt="llm-triage-eval - 검은망고 등록 서비스" width="220" height="48" /></a>
</p>

| 프로젝트 | 역할 | 핵심 성과 · 담당 |
| :--- | :--- | :--- |
| 📊 [**findart-sft-rag**](https://github.com/kokoball-eval/findart-sft-rag) | `SFT · Eval` | Qwen3-14B SFT·QLoRA · BM25 RAG (`sft-test-200` **36.5% → 59.0%**, `+22.5%p`) · 블라인드 검증 |
| ⚓ [**maritime-rag-judge**](https://github.com/kokoball-eval/maritime-rag-judge) | `Judge 전담` | 해운 PDF RAG 3방식 비교 · RAGAS Faithfulness · Judge 4항목 · Langfuse 연동 |
| 💌 [**love-code-saju-mbti**](https://github.com/kokoball-eval/love-code-saju-mbti) | `Eval · CI` | 해설 모델 비교 평가 · GitHub Actions PR 자동 검증 CI(`uv · ruff · pytest · npm`) |
| 📚 [**TIL_LLM**](https://github.com/kokoball-eval/TIL_LLM) | `Archive` | LLM Eval · RAG · SFT · AI Agent · QA 자동화 학습 기록 |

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

## 🏢 Experience · Game QA 8 Years

| 기간 | 회사 · 직무 | 핵심 성과 |
| :--- | :--- | :--- |
| `2024.07 – 2026.04` | **WEMADE XR** · 선임 QA | *Legend of Ymir* 국내·글로벌·Steam TQA/FQA 총괄 · AI Redmine 대시보드 구축 |
| `2022.09 – 2024.07` | **WEMADE M** · QA | *MIR M* 글로벌 런칭 QA · 포스트모템 회고로 **이슈 발생률 약 -50% 감소** |
| `2019.04 – 2022.09` | **스마일게이트** · QA | 공식 성능 QA 프로세스 신규 수립(`GCloud APM · PerfDog`) · 장비 통합 관리 |
| `2018.07 – 2019.02` | **Blueside Inc.** · QA | *Kingdom Under Fire 2* 주간 BVT 재설계 · ISTQB 기준 우선순위 분류 |

---

## 💡 Principles

- **기준 먼저 고정** — 평가 기준은 측정 전 커밋, 최종 세트는 봉인해 1회만 실행
- **실패도 근거로 기록** — 미채택 시도(LLM 채점관·확신도 라우팅 등)까지 투명 공개
- **상위 결함 → 하위 회귀 테스트** — 모델·E2E 결함은 단위·가짜 모델 테스트로 CI 고정

---

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=kokoball-eval&theme=dark&hide_border=true&background=0D1117" />
    <img src="https://streak-stats.demolab.com?user=kokoball-eval&theme=default&hide_border=true" alt="GitHub Streak" />
  </picture>
</div>
