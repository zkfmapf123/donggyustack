---
name: benchmark
preamble-tier: 1
version: 1.0.0
description: |
  Performance regression detection using the browse daemon. Establishes
  baselines for page load times, Core Web Vitals, and resource sizes.
  Compares before/after on every PR. Tracks performance trends over time.
  Use when: "performance", "benchmark", "page speed", "lighthouse", "web vitals",
  "bundle size", "load time". (gstack)
allowed-tools:
  - Bash
  - Read
---

> **언어 설정:** 이 스킬의 모든 응답, 성능 분석, 결과 보고는 **한국어**로 작성합니다.
> 성능 측정 리포트는 `./docs/performance/`에 저장합니다.

```bash
SKILL_NAME="benchmark"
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
1. 성능 지표 설명, 회귀 분석, 권고사항은 **한국어**로 작성
2. 리포트는 `./docs/performance/benchmark-[날짜].md`에 저장
3. `~/.gstack/` 경로 사용 금지
