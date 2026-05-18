---
name: plan-design-review
preamble-tier: 3
version: 1.0.0
description: |
  Designer's eye plan review — interactive, like CEO and Eng review.
  Rates each design dimension 0-10, explains what would make it a 10,
  then fixes the plan to get there. Works in plan mode. For live site
  visual QA (after implementation), use /design-review.
  Use when asked to "design review", "review the design plan", or "rate the design".
allowed-tools:
  - Bash
  - Read
  - Write
---

> **언어 설정:** 이 스킬의 모든 응답, 질문, 출력 문서는 **한국어**로 작성합니다.
> 디자인 평가 기준: **`.claude/rules/design-system/design-system.md`** 를 먼저 읽고 그 규칙과 대조합니다.

```bash
SKILL_NAME="plan-design-review"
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
1. 디자인 평가, 점수 설명, 개선 방향은 **한국어**로 작성
2. `.claude/rules/design-system/design-system.md`를 기준으로 평가
3. `~/.gstack/` 경로 사용 금지
