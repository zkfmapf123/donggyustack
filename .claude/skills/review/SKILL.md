---
name: review
preamble-tier: 4
version: 1.0.0
description: |
  Pre-landing PR review. Analyzes diff against the base branch for SQL safety, LLM trust
  boundary violations, conditional side effects, and other structural issues. Use when
  asked to "review this PR", "code review", "pre-landing review", or "check my diff".
  Proactively suggest when the user is about to merge or land code changes.
allowed-tools:
  - Bash
  - Read
---

> **언어 설정:** 이 스킬의 모든 응답, 질문, 출력 문서는 **한국어**로 작성합니다.

```bash
SKILL_NAME="review"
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
1. 모든 리뷰 코멘트, 버그 설명, 제안은 **한국어**로 작성
2. 버그 심각도 분류도 한국어로 (치명적 / 높음 / 중간 / 낮음)
