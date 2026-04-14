---
name: cso
preamble-tier: 2
version: 2.0.0
description: |
  Chief Security Officer mode. Infrastructure-first security audit: secrets archaeology,
  dependency supply chain, CI/CD pipeline security, LLM/AI security, skill supply chain
  scanning, plus OWASP Top 10, STRIDE threat modeling, and active verification.
  Two modes: daily (zero-noise, 8/10 confidence gate) and comprehensive (monthly deep
  scan, 2/10 bar). Trend tracking across audit runs.
  Use when: "security audit", "threat model", "pentest review", "OWASP", "CSO review".
allowed-tools:
  - Bash
  - Read
  - Write
  - Grep
  - Glob
---

> **언어 설정:** 이 스킬의 모든 응답, 질문, 출력 문서는 **한국어**로 작성합니다.
> 보안 감사 리포트는 `./docs/security/`에 저장합니다 (`~/.gstack` 사용 금지).

```bash
SKILL_NAME="cso"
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
1. 보안 취약점 설명, 위협 모델, 권고사항은 **한국어**로 작성
2. 심각도 분류: 치명적 / 높음 / 중간 / 낮음
3. 보안 리포트는 `./docs/security/cso-[날짜].md`에 저장
4. `~/.gstack/` 경로 사용 금지
