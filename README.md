# GMP AI QA Toolkit

**작은 제약회사도 쓸 수 있는, GMP 품질보증(QA) 업무용 AI 활용 도구 모음**
*An open toolkit for using AI safely in GMP quality assurance — built so that small and mid-sized pharmaceutical manufacturers can do it too.*

---

## 왜 만들었나 (Why)

국내 대형 제약사는 큰 비용을 들여 품질 시스템과 AI 시스템을 구축합니다.
하지만 대부분의 중소 제약사는 그럴 예산도, 전담 IT 인력도 없습니다.
그 결과 **"AI를 GMP 업무에 써도 되는지, 쓴다면 어떻게 안전하게 써야 하는지"** 에 대한 기준조차 없이
각자 시행착오를 겪고 있습니다.

이 저장소는 현직 제약 QA 팀장이 실제 업무에서 AI를 써 보며 정리한 방법 중,
**어느 회사에나 적용할 수 있는 부분만** 골라 공개한 것입니다.

목표는 세 가지입니다.

1. **누구든 할 수 있게** — 비싼 시스템 없이, 범용 AI(Claude 등)와 문서만으로 시작할 수 있는 방법
2. **안전하게** — 데이터 완전성(DI)과 사람의 최종 승인이라는 GMP 원칙을 지키는 사용 기준
3. **가르칠 수 있게** — 작은 회사의 QA 담당자에게 설명하고 교육할 수 있는 자료

> Large pharmaceutical companies spend heavily on quality and AI systems. Most small manufacturers cannot.
> This repository shares the *non-company-specific* methods a working pharma QA team leader uses with AI,
> so that anyone can start — safely, within GMP — and so the methods can be taught to small companies.

---

## 무엇이 들어 있나 (What's inside)

| 폴더 / 파일 | 내용 |
|---|---|
| [`CLASSIFICATION.md`](CLASSIFICATION.md) | **공개 / 비공개 분류 기준** — 무엇을 공개하고 무엇을 절대 공개하지 않는지, 공개 전 검토 절차 |
| [`guardrails/`](guardrails/) | GMP 환경에서 AI가 지켜야 할 규칙(가드레일) — 시스템 프롬프트로 바로 쓸 수 있는 형태 |
| [`regulatory-monitor/`](regulatory-monitor/) | 식약처·대한민국약전·FDA·EU GMP·PIC/S 규정 변화를 매일 확인하는 방법과 공개 출처 목록 |
| [`templates/`](templates/) | 일탈·CAPA·변경관리 **초안** 작성용 AI 요청 템플릿 (최종 판단은 사람) |
| [`education/`](education/) | 중소 제약사 QA 담당자 교육 과정안 |

---

## 기본 원칙 (Core principles)

- **AI는 초안을 만들고, 판단과 승인은 사람이 합니다.** 적합/부적합, 근본원인 확정, 출하 승인은 AI가 하지 않습니다.
- **AI 산출물은 AI 산출물이라고 표시합니다.** GMP 기록에 들어가기 전 반드시 검토·서명을 거칩니다.
- **근거 없는 숫자와 규정 인용은 쓰지 않습니다.** 출처를 확인할 수 없으면 "확인 필요"로 남깁니다.
- **회사 기밀과 개인정보는 외부 AI에 넣지 않습니다.** 사내 승인된 환경에서만 다룹니다. ([`CLASSIFICATION.md`](CLASSIFICATION.md) 참고)

---

## 시작하기 (Getting started)

1. [`CLASSIFICATION.md`](CLASSIFICATION.md)를 먼저 읽고, 자기 회사에서 AI에 넣어도 되는 자료와 안 되는 자료를 나눕니다.
2. [`guardrails/gmp-ai-guardrails.md`](guardrails/gmp-ai-guardrails.md)의 내용을 사용하는 AI의 시스템 프롬프트(또는 프로젝트 지침)에 붙여 넣습니다.
3. [`templates/`](templates/)의 템플릿으로 작은 업무부터 시험해 봅니다. 결과는 반드시 사람이 검토합니다.
4. 회사 내부 절차(SOP)에 AI 사용 범위와 승인 방법을 반영합니다.

---

## 주의 (Disclaimer)

이 자료는 **참고용 예시**이며, 밸리데이션된 컴퓨터화 시스템이 아닙니다.
각 회사는 자사 SOP, 컴퓨터화 시스템 밸리데이션(CSV) 요건, 관련 법규에 따라 적용 여부와 방법을 스스로 판단해야 합니다.
이 저장소의 내용은 작성자가 속한 회사의 공식 입장이 아닙니다.

*This material is a reference example, not a validated computerized system. Each company must decide applicability under its own SOPs, CSV requirements and applicable regulations. It does not represent the official position of the author's employer.*

---

## 기여 (Contributing)

중소 제약사 QA 담당자, 규제 전문가, 개발자 누구나 환영합니다. [`CONTRIBUTING.md`](CONTRIBUTING.md)를 참고하세요.
기여 전 **회사 기밀·개인정보가 들어 있지 않은지** 반드시 확인해 주세요.

## 라이선스 (License)

[MIT License](LICENSE)
