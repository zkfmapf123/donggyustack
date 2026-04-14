---
name: autoplan
preamble-tier: 3
version: 1.0.0
description: |
  Auto-review pipeline — reads the full CEO, design, eng, and DX review skills from disk
  and runs them sequentially with auto-decisions using 6 decision principles. Surfaces
  taste decisions (close approaches, borderline scope, codex disagreements) at a final
  approval gate. One command, fully reviewed plan out.
  Use when asked to "auto review", "autoplan", "run all reviews", or "make the decisions for me".
  Proactively suggest when the user has a plan file and wants to run the full review pipeline.
allowed-tools:
  - Bash
  - Read
  - Write
---

> **언어 설정:** 이 스킬의 모든 응답, 질문, 출력 문서는 **한국어**로 작성합니다.
> 플래닝 문서는 `./.pm/plans/`에 저장합니다 (`~/.gstack` 사용 금지).

```bash
SKILL_NAME="autoplan"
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
1. 모든 리뷰 단계, 결정 사항, 최종 플랜은 **한국어**로 작성
2. 생성된 플래닝 문서는 `./.pm/plans/autoplan-[날짜].md`에 저장
3. `~/.gstack/` 경로 사용 금지
