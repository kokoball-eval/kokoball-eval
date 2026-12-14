# 김경민 (Kyungmin Kim) · `@kokoball-eval`

> **Game QA 8 yrs → Software QA · SDET · LLM Evaluation**
> 사람의 눈으로 확인하던 품질 기준을 **측정 가능하고 반복 가능한 검증 체계**로 만듭니다.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-kyungmin--kim--qa-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kyungmin-kim-qa/)
[![검은망고 PC 프로그램 1위](https://img.shields.io/badge/검은망고-PC%20프로그램%201위%20·%20전체%2013위-2E7D32)](https://www.mangomarket.ai.kr/service/llm-triage-eval)
[![위비즈 협업 카드](https://img.shields.io/badge/webiz-협업%20카드-4F46E5)](https://webiz.im/collab/c/6d4e243e-d107-4531-9b21-952f19668efe)

---

### 핵심 프로젝트

| 프로젝트 | 역할 · 핵심 내용 | 기술 스택 |
| :--- | :--- | :--- |
| **[`llm-triage-eval`](https://github.com/kokoball-eval/llm-triage-eval)** *(1인 · v2.0)* | 로컬 LLM 1차 버그 트리아지·평가 체계(300건 평가셋·봉인 최종용 100건·회귀 게이트·`pytest` 887개 시험) & Jira·Redmine 양방향 연동 QA 도구 · **검은망고 PC 프로그램 245개 중 1위(전체 13위 · HOT)** | Python, Ollama, FastAPI, SQLite, pytest, GitHub Actions, Jira/Redmine API |
| **[`findart-sft-rag`](https://github.com/kokoball-eval/findart-sft-rag)** *(4차 팀)* | DART 기업 공시 기반 Qwen3-14B SFT·RAG 챗봇 (`sft-test-200` 36.5% → 59.0%, `+22.5%p`) · 공식 SFT 기준선 설계, QLoRA 파인튜닝, 선호쌍 작성, BM25 문맥 예산 RAG 및 블라인드 품질 검증 | Qwen3-14B, Unsloth, QLoRA, BM25, FastAPI, Langfuse |
| **[`maritime-rag-judge`](https://github.com/kokoball-eval/maritime-rag-judge)** *(3차 팀)* | 해운 PDF 15종 기반 RAG 검색 3방식(`naive`·`hybrid`·`hybrid_rerank`) 비교 · `judge` 영역 전담(RAGAS Faithfulness, Judge 4항목, `null` 규칙, 원문 대조·사람 확인) | Python, LangChain, Qdrant, RAGAS, Langfuse |
| **[`love-code-saju-mbti`](https://github.com/kokoball-eval/love-code-saju-mbti)** *(2차 팀)* | BERT 16유형 분류 + LangChain/OpenAI 해설 웹 서비스 · 해설 모델 비교 평가 및 PR 자동 검증 CI 파이프라인 구축 | GitHub Actions, uv, ruff, pytest, FastAPI, Next.js |
| **[`TIL_LLM`](https://github.com/kokoball-eval/TIL_LLM)** *(기록)* | SW QA · SDET · LLM Evaluation 관점의 학습·실험 기록 아카이브 | Markdown, Python |

---

### 경력 요약 (Game QA 8년 · 2018.07 – 2026.04)

- **WEMADE XR** (선임 QA, 2024.07–2026.04) — *Legend of Ymir* 국내·글로벌·Steam 런칭 TQA/FQA 총괄, AI 기반 Redmine 실시간 이슈 대시보드 구축
- **WEMADE M** (QA, 2022.09–2024.07) — *MIR M* 글로벌 런칭 QA, 포스트모템 회고 프로세스 운영으로 **이슈 발생률 약 -50% 감소**
- **스마일게이트** (QA, 2019.04–2022.09) — 공식 성능 QA 프로세스 신규 수립(GCloud APM · PerfDog), 테스트 장비 통합 관리 체계 구축
- **Blueside** (QA, 2018.07–2019.02) — *Kingdom Under Fire 2* 주간 BVT 프로세스 재설계, ISTQB 기준 우선순위 분류

---

### 작업 원칙

- **측정 전 기준 고정**: 평가 기준·규칙은 결과를 보기 전에 사전 등록하고, 최종 평가용 세트는 봉인해 한 번만 실행합니다.
- **기각된 가설도 근거로 남김**: 기준을 넘지 못한 시도(LLM 채점관·확신도 라우팅 등)를 그대로 기록해 재현 가능한 의사결정 근거로 삼습니다.
- **자동화 회귀 방어**: 상위 계층에서 발견한 결함은 단위·가짜 모델 통합 테스트로 내려 CI에서 재발을 막습니다.
