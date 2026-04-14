---
name: qa-only
preamble-tier: 4
version: 1.0.0
description: |
  Report-only QA testing. Systematically tests a web application and produces a
  structured report with health score, screenshots, and repro steps — but never
  fixes anything. Use when asked to "just report bugs", "qa report only", or
  "test but don't fix". For the full test-fix-verify loop, use /qa instead.
  Proactively suggest when the user wants a bug report without any code changes. (gstack)
allowed-tools:
  - Bash
  - Read
---

> **언어 설정:** 이 스킬의 모든 응답, QA 리포트는 **한국어**로 작성합니다.
> QA 리포트는 `./docs/qa/`에 저장합니다 (`~/.gstack` 사용 금지).

```bash
SKILL_NAME="qa-only"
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
1. 버그 리포트, 재현 단계, 심각도 분류는 **한국어**로 작성
2. 리포트는 `./docs/qa/qa-only-[날짜].md`에 저장
3. 코드 수정 없이 리포트만 작성
