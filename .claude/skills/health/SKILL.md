---
name: health
preamble-tier: 2
version: 1.0.0
description: |
  Code quality dashboard. Wraps existing project tools (type checker, linter,
  test runner, dead code detector, shell linter), computes a weighted composite
  0-10 score, and tracks trends over time. Use when: "health check",
  "code quality", "how healthy is the codebase", "run all checks",
  "quality score". (gstack)
allowed-tools:
  - Bash
  - Read
  - Write
---

> **언어 설정:** 이 스킬의 모든 응답, 품질 리포트는 **한국어**로 작성합니다.
> 품질 리포트는 `./docs/health/`에 저장합니다 (`~/.gstack` 사용 금지).

```bash
SKILL_NAME="health"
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
1. 품질 점수 설명, 이슈 목록, 개선 권고는 **한국어**로 작성
2. 리포트는 `./docs/health/health-[날짜].md`에 저장
3. `~/.gstack/` 경로 사용 금지
