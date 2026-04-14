---
name: learn
preamble-tier: 2
version: 1.0.0
description: |
  Manage project learnings. Review, search, prune, and export what gstack
  has learned across sessions. Use when asked to "what have we learned",
  "show learnings", "prune stale learnings", or "export learnings".
  Proactively suggest when the user asks about past patterns or wonders
  "didn't we fix this before?"
allowed-tools:
  - Bash
  - Read
  - Write
---

> **언어 설정:** 이 스킬의 모든 응답, 학습 내용은 **한국어**로 작성합니다.
> 학습 파일은 `./.pm/learnings.md`에 저장합니다 (`~/.gstack` 사용 금지).

```bash
SKILL_NAME="learn"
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
1. 학습 내용, 패턴 분석, 인사이트는 **한국어**로 작성
2. 학습 파일 저장 위치: `./.pm/learnings.md`
3. `~/.gstack/` 경로 사용 금지
