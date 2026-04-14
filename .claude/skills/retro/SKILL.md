---
name: retro
preamble-tier: 2
version: 2.0.0
description: |
  Weekly engineering retrospective. Analyzes commit history, work patterns,
  and code quality metrics with persistent history and trend tracking.
  Team-aware: breaks down per-person contributions with praise and growth areas.
  Use when asked to "weekly retro", "what did we ship", or "engineering retrospective".
  Proactively suggest at the end of a work week or sprint.
allowed-tools:
  - Bash
  - Read
  - Write
---

> **언어 설정:** 이 스킬의 모든 응답, 질문, 출력 문서는 **한국어**로 작성합니다.
> 회고 문서는 `./docs/retro/`에 저장합니다 (`~/.gstack` 사용 금지).

```bash
SKILL_NAME="retro"
GSTACK_PATHS=(
  "$HOME/.claude/skills/gstack/$SKILL_NAME/SKILL.md"
  "$(git rev-parse --show-toplevel 2>/dev/null)/.claude/skills/gstack/$SKILL_NAME/SKILL.md"
)

GSTACK_SKILL=""
for p in "${GSTACK_PATHS[@]}"; do
  [ -f "$p" ] && GSTACK_SKILL="$p" && break
done

[ -n "$GSTACK_SKILL" ] && echo "✓ $SKILL_NAME 로드: $GSTACK_SKILL" || echo "⚠️ gstack 원본 스킬 없음"
```

`$GSTACK_SKILL` 파일을 Read 도구로 읽고 그 지시에 따라 실행합니다.

**적용 규칙:**
1. 회고 내용, 통계, 분석은 **한국어**로 작성
2. 회고 문서는 `./docs/retro/retro-[날짜].md`에 저장
3. `~/.gstack/` 경로 사용 금지
