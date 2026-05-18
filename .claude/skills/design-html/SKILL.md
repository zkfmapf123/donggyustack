---
name: design-html
preamble-tier: 2
version: 1.0.0
description: |
  Design finalization: generates production-quality Pretext-native HTML/CSS.
  Works with approved mockups from /design-shotgun, CEO plans from /plan-ceo-review,
  design review context from /plan-design-review, or from scratch with a user
  description. Text actually reflows, heights are computed, layouts are dynamic.
  30KB overhead, zero deps. Smart API routing: picks the right Pretext patterns
  for each design type. Use when: "finalize this design", "turn this into HTML",
  "build me a page", "implement this design", or after any planning skill.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
---

> **언어 설정:** 이 스킬의 모든 응답, 구현 설명은 **한국어**로 작성합니다.
> 구현 전 **`.claude/rules/design-system/design-system.md`** 를 반드시 먼저 읽고 색상/폰트/컴포넌트 규칙을 적용합니다.

```bash
SKILL_NAME="design-html"
GSTACK_PATHS=(
  "$HOME/.claude/skills/gstack/$SKILL_NAME/SKILL.md"
  "$(git rev-parse --show-toplevel 2>/dev/null)/.claude/skills/gstack/$SKILL_NAME/SKILL.md"
)
GSTACK_SKILL=""
for p in "${GSTACK_PATHS[@]}"; do [ -f "$p" ] && GSTACK_SKILL="$p" && break; done
[ -n "$GSTACK_SKILL" ] && echo "✓ $SKILL_NAME 로드: $GSTACK_SKILL" || echo "⚠️ gstack 원본 스킬 없음"

# 디자인 시스템 확인
if [ -f ".claude/rules/design-system/design-system.md" ]; then
  echo "✓ 디자인 시스템 발견 — 구현 시 적용합니다"
fi
```

`$GSTACK_SKILL` 파일을 Read 도구로 읽고 그 지시에 따라 실행합니다.

**적용 규칙:**
1. 구현 과정 설명, 결정 사항은 **한국어**로 작성
2. `.claude/rules/design-system/design-system.md`의 색상/폰트/스페이싱 기준을 HTML에 반영
