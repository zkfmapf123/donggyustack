---
name: design-consultation
preamble-tier: 3
version: 1.0.0
description: |
  Design consultation: understands your product, researches the landscape, proposes a
  complete design system (aesthetic, typography, color, layout, spacing, motion), and
  generates font+color preview pages. Creates DESIGN.md as your project's design source
  of truth. For existing sites, use /plan-design-review to infer the system instead.
  Use when asked to "design system", "brand guidelines", or "create DESIGN.md".
  Proactively suggest when starting a new project's UI with no existing design system. (gstack)
allowed-tools:
  - Bash
---

> **언어 설정:** 이 스킬의 모든 응답, 디자인 제안, 문서는 **한국어**로 작성합니다.
> 디자인 시스템 출력: **`.claude/rules/design-system/design-system.md`** 에 저장합니다 (`~/.gstack` 사용 금지).

```bash
SKILL_NAME="design-consultation"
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
1. 디자인 시스템 제안, 색상/폰트 설명, 권고사항은 **한국어**로 작성
2. DESIGN.md 대신 `.claude/rules/design-system/design-system.md`에 저장
3. `~/.gstack/` 경로 사용 금지
