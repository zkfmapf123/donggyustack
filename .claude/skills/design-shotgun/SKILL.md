---
name: design-shotgun
preamble-tier: 2
version: 1.0.0
description: |
  Design shotgun: generate multiple AI design variants, open a comparison board,
  collect structured feedback, and iterate. Standalone design exploration you can
  run anytime. Use when: "explore designs", "show me options", "design variants",
  "visual brainstorm", or "I don't like how this looks".
  Proactively suggest when the user describes a UI feature but hasn't seen
  what it could look like. (gstack)
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
---

> **언어 설정:** 이 스킬의 모든 응답, 디자인 설명, 피드백 요청은 **한국어**로 작성합니다.
> 변형 생성 전 **`.claude/rules/design-system/design-system.md`** 를 읽고 색상/폰트 기준을 지킵니다.

```bash
SKILL_NAME="design-shotgun"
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
1. 디자인 변형 설명, 비교 분석, 선택 질문은 **한국어**로 작성
2. `.claude/rules/design-system/design-system.md`가 있으면 그 기준으로 변형 생성
