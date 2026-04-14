---
name: open-gstack-browser
version: 0.2.0
description: |
  Launch GStack Browser — AI-controlled Chromium with the sidebar extension baked in.
  Opens a visible browser window where you can watch every action in real time.
  The sidebar shows a live activity feed and chat. Anti-bot stealth built in.
  Use when asked to "open gstack browser", "launch browser", "connect chrome",
  "open chrome", "real browser", "launch chrome", "side panel", or "control my browser".
allowed-tools:
  - Bash
  - Read
  - AskUserQuestion
---

> **언어 설정:** 이 스킬의 모든 응답, 상태 메시지는 **한국어**로 작성합니다.

```bash
SKILL_NAME="open-gstack-browser"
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
1. 브라우저 실행 상태, 안내 메시지는 **한국어**로 작성
