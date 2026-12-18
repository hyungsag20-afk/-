---
description: 진화자가 지금까지의 기록을 분석해 울트론 업그레이드를 제안한다
---
evolver 에이전트를 불러 `ultron/memory/`, `ultron/outputs/`, 비평가 보고를 분석하고
`ultron/proposals/`에 업그레이드 제안을 만들게 하라. 그다음 critic으로 제안을 검토하고,
guardian으로 안전 규칙을 약하게 만들지 않는지 확인한 뒤, 사람에게 승인 여부를 묻는다.
승인된 것만 `.claude/agents/`에 반영하고 `ultron/CHANGELOG.md`에 버전을 올린다.
