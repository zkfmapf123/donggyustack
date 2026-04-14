---
name: office-hours
preamble-tier: 3
version: 2.0.0
description: |
  YC Office Hours — two modes. Startup mode: six forcing questions that expose
  demand reality, status quo, desperate specificity, narrowest wedge, observation,
  and future-fit. Builder mode: design thinking brainstorming for side projects,
  hackathons, learning, and open source. Saves a design doc.
  Use when asked to "brainstorm this", "I have an idea", "help me think through
  this", "office hours", or "is this worth building".
  Proactively invoke this skill (do NOT answer directly) when the user describes
  a new product idea, startup concept, or asks for help thinking through something.
allowed-tools:
  - Bash
  - Read
  - Write
  - WebSearch
---

> **언어 설정:** 이 스킬의 모든 응답, 질문, 출력 문서는 **한국어**로 작성합니다.
> 디자인 문서 및 산출물은 `./docs/` 또는 `./.pm/plans/`에 저장합니다 (`~/.gstack` 사용 금지).

```bash
# gstack 원본 스킬 경로 탐색
SKILL_NAME="office-hours"
GSTACK_PATHS=(
  "$HOME/.claude/skills/gstack/$SKILL_NAME/SKILL.md"
  "$(git rev-parse --show-toplevel 2>/dev/null)/.claude/skills/gstack/$SKILL_NAME/SKILL.md"
)

GSTACK_SKILL=""
for p in "${GSTACK_PATHS[@]}"; do
  if [ -f "$p" ]; then
    GSTACK_SKILL="$p"
    break
  fi
done

if [ -n "$GSTACK_SKILL" ]; then
  echo "✓ gstack $SKILL_NAME 스킬 로드: $GSTACK_SKILL"
else
  echo "⚠️ gstack 원본 스킬을 찾을 수 없습니다. 기본 동작으로 진행합니다."
fi
```

위 bash 실행 후, `$GSTACK_SKILL` 경로의 파일을 Read 도구로 읽고 그 지시에 따라 실행합니다.

**단, 다음 규칙을 반드시 적용합니다:**
1. 모든 질문, 응답, 분석은 **한국어**로 작성
2. 생성되는 디자인 문서는 `./docs/requirements/` 또는 `./.pm/plans/`에 저장
3. `~/.gstack/` 경로 사용 금지 — 프로젝트 로컬 경로만 사용
