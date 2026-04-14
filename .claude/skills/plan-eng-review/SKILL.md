---
name: plan-eng-review
preamble-tier: 3
version: 1.0.0
description: |
  Eng manager-mode plan review. Lock in the execution plan — architecture,
  data flow, diagrams, edge cases, test coverage, performance. Walks through
  issues interactively with opinionated recommendations. Use when asked to
  "review the architecture", "engineering review", or "lock in the plan".
  Proactively suggest when the user has a plan or design doc and is about to
  start coding — to catch architecture issues before implementation.
allowed-tools:
  - Bash
  - Read
  - Write
---

> **언어 설정:** 이 스킬의 모든 응답, 질문, 출력 문서는 **한국어**로 작성합니다.
> 아키텍처 문서는 `./docs/architecture/`에 저장합니다 (`~/.gstack` 사용 금지).

```bash
SKILL_NAME="plan-eng-review"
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
1. 모든 질문, 응답, 리뷰 내용은 **한국어**로 작성
2. 아키텍처 문서는 `./docs/architecture/eng-review-[날짜].md`에 저장
3. `~/.gstack/` 경로 사용 금지
