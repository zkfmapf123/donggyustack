---
name: land-and-deploy
preamble-tier: 4
version: 1.0.0
description: |
  Land and deploy workflow. Merges the PR, waits for CI and deploy,
  verifies production health via canary checks. Takes over after /ship
  creates the PR. Use when: "merge", "land", "deploy", "merge and verify",
  "land it", "ship it to production". (gstack)
allowed-tools:
  - Bash
  - Read
  - Write
  - Glob
---

> **언어 설정:** 이 스킬의 모든 응답, 배포 상태 업데이트는 **한국어**로 작성합니다.

```bash
SKILL_NAME="land-and-deploy"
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
1. 머지 상태, CI 결과, 배포 확인 메시지는 **한국어**로 작성
2. 배포 성공/실패 알림도 한국어로
