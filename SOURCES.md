# 출처 (Sources)

이 가이드는 아래 **1차 자료**를 한국어로 정리·재구성한 것입니다. 정확한 원문과 최신 내용은 항상 원 출처를 확인하세요.

## 가장 권위 있는 1차 자료 — Anthropic Engineering Blog

이 가이드의 본문은 주로 다음 4개 문서에 근거합니다.

1. **Building Effective Agents** — 워크플로우 vs 에이전트, Augmented LLM, 6가지 패턴, Simplicity First
   https://www.anthropic.com/engineering/building-effective-agents

2. **Effective Context Engineering for AI Agents** — 컨텍스트 엔지니어링 정의, 최소 고신호 토큰, context rot, 시스템 프롬프트 고도, 컴팩션/노트테이킹/서브에이전트
   https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents

3. **Effective Harnesses for Long-Running Agents** — 다중 세션, 이니셜라이저/코딩 에이전트, 피처 리스트(JSON), 진행 아티팩트, 세션 시작 프로토콜
   https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents

4. **Writing Effective Tools for AI Agents** — 도구 통합·명명·네임스페이싱, 응답 설계, 오류 처리, 평가 주도 개발
   https://www.anthropic.com/engineering/writing-tools-for-agents

## 보조 자료 (참고/배경)

- Anthropic — Building Agents with the Claude Agent SDK
  https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk
- Anthropic — Building Effective AI Agents: Architecture Patterns and Implementation Frameworks (PDF)
  https://resources.anthropic.com/hubfs/Building%20Effective%20AI%20Agents-%20Architecture%20Patterns%20and%20Implementation%20Frameworks.pdf
- Daily Dose of DS — The Anatomy of an Agent Harness
  https://www.dailydoseofds.com/p/the-anatomy-of-an-agent-harness/
- MindStudio — What Is an Agent Harness? (Claude Code / Codex / Cursor 아키텍처)
  https://www.mindstudio.ai/blog/what-is-agent-harness-architecture-explained
- awesome-harness-engineering (커뮤니티 큐레이션 목록)
  https://github.com/ai-boost/awesome-harness-engineering

> 주: 본문 수치(예: 정확도가 떨어지기 시작하는 ~32K 토큰)와 권고는 위 1차 자료 기준이며, 모델 세대에 따라 달라질 수 있습니다. 항상 사용 중인 모델의 최신 문서를 함께 확인하세요.
