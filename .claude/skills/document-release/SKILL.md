---
name: document-release
preamble-tier: 2
version: 1.0.0
description: |
  Post-ship documentation update. Reads all project docs, cross-references the
  diff, updates README/ARCHITECTURE/CONTRIBUTING/CLAUDE.md to match what shipped,
  polishes CHANGELOG voice, cleans up TODOS, and optionally bumps VERSION. Use when
  asked to "update the docs", "sync documentation", or "post-ship docs".
  Proactively suggest after a PR is merged or code is shipped. (gstack)
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
---

> **언어 설정:** 이 스킬의 모든 응답, 문서 업데이트 내용은 **한국어**로 작성합니다.

```bash
SKILL_NAME="document-release"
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
1. 문서 업데이트 설명, 변경 사항 요약은 **한국어**로 작성
2. README, CHANGELOG 등 프로젝트 문서도 한국어 기반이면 한국어로 업데이트
