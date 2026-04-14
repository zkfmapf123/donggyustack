---
name: plan-devex-review
preamble-tier: 3
version: 2.0.0
description: |
  Interactive developer experience plan review. Explores developer personas,
  benchmarks against competitors, designs magical moments, and traces friction
  points before scoring. Three modes: DX EXPANSION (competitive advantage),
  DX POLISH (bulletproof every touchpoint), DX TRIAGE (critical gaps only).
  Use when asked to "DX review", "developer experience audit", "devex review",
  or "API design review".
  Proactively suggest when the user has a plan for developer-facing products.
allowed-tools:
  - Bash
  - Read
  - Write
---

> **언어 설정:** 이 스킬의 모든 응답, 질문, 리뷰 내용은 **한국어**로 작성합니다.
> DX 리뷰 문서는 `./.pm/plans/`에 저장합니다 (`~/.gstack` 사용 금지).

```bash
SKILL_NAME="plan-devex-review"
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
1. 개발자 경험 분석, 점수 설명, 개선 방향은 **한국어**로 작성
2. 리뷰 문서는 `./.pm/plans/devex-review-[날짜].md`에 저장
3. `~/.gstack/` 경로 사용 금지
