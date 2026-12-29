<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2e28,50:1d4354,100:2d6a5b&height=185&section=header&text=KYEONGMIN%20KIM&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Game%20QA%208Y%20%C2%B7%20Software%20QA%20%C2%B7%20LLM%20Evaluation&descAlignY=64&descSize=16" alt="Kyeongmin Kim | Game QA 8Y · Software QA · LLM Evaluation" />

<a href="https://github.com/kokoball-eval/llm-triage-eval"><img src="https://img.shields.io/badge/llm--triage--eval-1D4354?style=for-the-badge&logo=github&logoColor=white" alt="llm-triage-eval" /></a>
<a href="https://www.linkedin.com/in/kyungmin-kim-qa/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/kokoball-eval/TIL_LLM"><img src="https://img.shields.io/badge/TIL__LLM-2D6A5B?style=for-the-badge&logo=github&logoColor=white" alt="TIL_LLM" /></a>

<br />

**Game QA 8년** &nbsp;·&nbsp; **Software QA** &nbsp;·&nbsp; **QA Automation** &nbsp;·&nbsp; **LLM Evaluation**

</div>

---

## 👋 소개

감에 의존하던 품질 기준을 **측정·자동화·재현 가능한 검증 체계**로 만듭니다.

- **핵심 프로젝트** — 로컬 LLM 1차 버그 트리아지·평가 체계 [`llm-triage-eval`](https://github.com/kokoball-eval/llm-triage-eval) 고도화 *(평가셋·회귀 게이트·사람 검토 서비스)*
- **학습 · 기록** — KANT AI 부트캠프 Private LLM 트랙(LLM 평가 · RAG · SFT · AI Agent) 수강 및 [`TIL_LLM`](https://github.com/kokoball-eval/TIL_LLM) 정리

---

## 📌 대표 프로젝트 · llm-triage-eval

### 🛡️ [llm-triage-eval](https://github.com/kokoball-eval/llm-triage-eval) `1인 · v2.2.0 공개`
> 8GB VRAM 로컬 LLM 1차 버그 트리아지·평가 체계 & Jira·Redmine 연동 오픈소스 QA 도구

- **서비스** — [`v2.2.0`](https://github.com/kokoball-eval/llm-triage-eval/releases/tag/v2.2.0) 모델(`gemma4:12b`)·확인 단계 교체 · 놓친 Critical **99 → 12개**(합성 글, 정답이 Critical인 응답 324개 중) · 핵심 세 칸 정답률 **37.4 → 69.3%**(합성 글 200건, 내부 이슈 형식은 79.5%) · 사람이 고칠 칸 건당 **3.7 → 1.8칸**(실제 리뷰 120건)
- **평가** — 평가셋 520건(합성 300 · 실제 앱스토어 리뷰 220, 각각 100건씩 봉인) · 비교 실행 전에 기준을 커밋하고 최종 세트는 한 번만 실행
- **다음 목표** — 링크 하나로 등록과 담당자 배정까지 끝내는 자동 처리 · 봉인한 두 세트(100건씩)를 모두 통과하면 켬
- **연동 · CI** — Jira·Redmine 양방향 연동 · 자동 배정 · QA 대시보드 · `pytest` **2,318개 시험**
- **외부 반응** — [검은망고](https://www.mangomarket.ai.kr/service/llm-triage-eval) 등록 *(2026년 12월 중순 PC 프로그램 245개 중 1위)* · [위비즈 PoC 카드](https://webiz.im/collab/c/6d4e243e-d107-4531-9b21-952f19668efe)

<p>
  <a href="https://www.mangomarket.ai.kr/service/llm-triage-eval?ref=llm-triage-eval&src=badge" target="_blank" rel="noopener"><img src="https://www.mangomarket.ai.kr/assets/img/bm/badge-light.svg" alt="llm-triage-eval - 검은망고 등록 서비스" width="220" height="48" /></a>
</p>

```mermaid
flowchart LR
    A["v1.0~v1.5\n평가셋·회귀 게이트"] --> B["v2.0\nJira·Redmine 서비스"]
    B --> C["v1.6\n300건·B1/B2 선발"]
    C --> D["v1.7 마감\n14단계 중 2개 채택"]
    D --> E["v1.8 마감\n실제 리뷰로 측정"]
    E --> F["v2.2.0 공개\n모델 교체·검토 경고"]
    F --> G["자동 처리\n(기준·봉인 200건 통과 후)"]

    classDef done fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef now fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef next fill:#f3f4f6,stroke:#9ca3af,color:#374151
    class A,B,C,D,E done
    class F now
    class G next
```

<sub>* 시험 개수는 CI에서 통과한 수, 성능 수치는 개발용 세트 기준입니다. 봉인한 최종 평가셋 200건은 아직 열지 않았습니다.</sub>

---

## 🏢 경력 · 게임 QA 8년

> 테스트 실행 → 프로세스 설계 → 파트 신설 → 8명 총괄 → AI 검증으로 범위를 넓혀 왔습니다.

| 기간 | 회사 · 직무 | 핵심 성과 |
| :--- | :--- | :--- |
| `24.07–26.04` | **WEMADE XR** · 선임 QA | **QA 8명 실무 총괄 · FQA 파트 신설** · *Legend of Ymir* 글로벌·Steam 출시 · AI Redmine 대시보드 |
| `22.09–24.07` | **WEMADE M** · QA | *MIR M* 글로벌 런칭 QA · 포스트모템 회고로 **이슈 발생률 약 -50% 감소** |
| `19.04–22.09` | **스마일게이트** · QA | 성능 QA 프로세스 수립(**퍼블리셔 기준 통과·출시 승인 기여**, `GCloud APM · PerfDog`) · 장비 통합 관리 |
| `18.07–19.02` | **Blueside Inc.** · QA | *Kingdom Under Fire 2* 주간 BVT 재설계 · ISTQB 기준 우선순위 분류 |

---

## 📂 팀 프로젝트 · 학습 기록

| 프로젝트 | 역할 | 핵심 성과 · 담당 |
| :--- | :--- | :--- |
| 📊 [**findart-sft-rag**](https://github.com/kokoball-eval/findart-sft-rag) | `SFT · 평가` | Qwen3-14B SFT·QLoRA · BM25 RAG (`sft-test-200` **36.5% → 59.0%**, `+22.5%p`) · 블라인드 검증 |
| ⚓ [**maritime-rag-judge**](https://github.com/kokoball-eval/maritime-rag-judge) | `채점 전담` | 해운 PDF RAG 3방식 비교 · RAGAS Faithfulness · 채점 4항목 · Langfuse 연동 |
| 💌 [**love-code-saju-mbti**](https://github.com/kokoball-eval/love-code-saju-mbti) | `평가 · CI` | 해설 모델 비교 평가 · GitHub Actions PR 자동 검증 CI(`uv · ruff · pytest · npm`) |
| 📚 [**TIL_LLM**](https://github.com/kokoball-eval/TIL_LLM) | `학습 기록` | LLM 평가 · RAG · SFT · AI Agent · QA 자동화 학습 기록 |

---

## 💡 작업 원칙

- **기준 먼저 고정** — 평가 기준은 측정 전 커밋, 최종 세트는 봉인해 1회만 실행
- **실패도 근거로 기록** — 미채택 시도(LLM 채점관·확신도 라우팅 등)까지 투명 공개
- **상위 결함 → 하위 회귀 테스트** — 모델·E2E 결함은 단위·가짜 모델 테스트로 CI 고정
- **반복은 양식·도구·CI로 자동화** — 현업 8년의 정량 기준·대시보드 표준화를 AI 검증 체계로 확장

---

## 🛠️ Tech Stack

| Area | Stack |
| :--- | :--- |
| **LLM · Fine-Tuning** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Unsloth](https://img.shields.io/badge/Unsloth-10B981?style=flat-square) |
| **RAG · Evaluation** | ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square) ![RAGAS](https://img.shields.io/badge/RAGAS-6366F1?style=flat-square) ![Langfuse](https://img.shields.io/badge/Langfuse-111827?style=flat-square) |
| **QA · Test Automation** | ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black) |
| **BTS · Performance QA** | ![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white) ![Redmine](https://img.shields.io/badge/Redmine-B32024?style=flat-square&logo=redmine&logoColor=white) ![GCloud APM](https://img.shields.io/badge/GCloud%20APM-0284C7?style=flat-square) ![PerfDog](https://img.shields.io/badge/PerfDog-EA580C?style=flat-square) |
| **Backend · Workflow** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=uv&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |
