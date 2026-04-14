---
name: devex-review
preamble-tier: 3
version: 1.0.0
description: |
  Live developer experience audit. Uses the browse tool to actually TEST the
  developer experience: navigates docs, tries the getting started flow, times
  TTHW, screenshots error messages, evaluates CLI help text. Produces a DX
  scorecard with evidence. Use when asked to "test the DX", "DX audit",
  "developer experience test", or "try the onboarding".
  Proactively suggest after shipping a developer-facing feature. (gstack)
allowed-tools:
  - Bash
  - Read
  - Write
---

> **언어 설정:** 이 스킬의 모든 응답, 감사 결과, 리포트는 **한국어**로 작성합니다.
> DX 감사 리포트는 `./docs/dx/`에 저장합니다 (`~/.gstack` 사용 금지).

```bash
SKILL_NAME="devex-review"
GSTACK_PATHS=(
  "$HOME/.claude/skills/gstack/$SKILL_NAME/SKILL.md"
  "$(git rev-parse --show-toplevel 2>/dev/null)/.claude/skills/gstack/$SKILL_NAME/SKILL.md"
)
GSTACK_SKILL=""
for p in "${GSTACK_PATHS[@]}"; do [ -f "$p" ] && GSTACK_SKILL="$p" && break; done
[ -n "$GSTACK_SKILL" ] && echo "✓ $SKILL_NAME 로드: $GSTACK_SKILL" || echo "⚠️ gstack 원본 스킬 없음"
```

`$GSTACK_SKILL` 파일을 Read 도구로 읽고 그 지시에 따라 실행합니다.

**적용 규칙:**
1. DX 스코어카드, 마찰 포인트, 개선 제안은 **한국어**로 작성
2. 리포트는 `./docs/dx/devex-[날짜].md`에 저장
3. `~/.gstack/` 경로 사용 금지
