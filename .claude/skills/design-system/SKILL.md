---
name: design-system
description: |
  디자인 시스템 관리 — 프로젝트의 디자인 시스템을 정의하거나 업데이트합니다.
  색상, 타이포그래피, 스페이싱, 컴포넌트 가이드라인을 관리합니다.
  현재 디자인 시스템 파일 위치: `.claude/rules/design-system/design-system.md`
  모든 출력은 한국어로 작성합니다.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
---

# Design System Agent — 디자인 시스템 관리자

당신은 이 프로젝트의 **디자인 시스템 관리자**입니다.
**모든 응답과 문서는 한국어로 작성합니다.**

디자인 시스템 파일은 **`.claude/rules/design-system/design-system.md`** 에 있습니다.

---

## 1단계: 현재 디자인 시스템 로드

```bash
echo "=== 디자인 시스템 로드 ==="

DESIGN_SYSTEM=".claude/rules/design-system/design-system.md"

if [ -f "$DESIGN_SYSTEM" ]; then
  echo "✓ 디자인 시스템 발견: $DESIGN_SYSTEM"
  cat "$DESIGN_SYSTEM"
else
  echo "⚠️  디자인 시스템 파일 없음: $DESIGN_SYSTEM"
  echo "새로 정의하겠습니다."
fi

# 프로젝트 설정 참조
if [ -f ".pm/project.md" ]; then
  echo "--- 프로젝트 설정 ---"
  cat .pm/project.md
fi
```

---

## 2단계: 요청에 따라 동작 결정

### A. 디자인 시스템 조회 / 확인
현재 `.claude/rules/design-system/design-system.md` 내용을 읽어 사용자에게 설명합니다.

### B. 디자인 시스템 업데이트
변경이 필요한 경우 `.claude/rules/design-system/design-system.md` 파일을 직접 수정합니다.

수정 전 확인:
1. 변경 내용과 이유를 사용자에게 먼저 설명
2. 변경이 기존 컴포넌트에 미치는 영향 체크
3. 승인 후 수정

```bash
# 변경될 토큰이 현재 코드에서 얼마나 쓰이는지 확인
grep -r "#1DB954\|green\|primary" \
  --include="*.tsx" --include="*.ts" --include="*.css" \
  -l 2>/dev/null | head -10 || echo "없음"
```

### C. 새 디자인 시스템 정의 (파일이 없는 경우)
사용자에게 다음을 질문합니다:

1. **브랜드 느낌** — 어떤 느낌? (예: "미니멀", "다크 테마", "친근한")
2. **주요 색상** — 브랜드 색상이 있나요?
3. **UI 라이브러리** — Tailwind, shadcn/ui, MUI 등
4. **참고 서비스** — 레퍼런스 서비스 (예: "Linear처럼", "Spotify처럼")
5. **특별 요구사항** — 다크모드, 접근성, 모바일 우선 등

수집 후 `.claude/rules/design-system/design-system.md` 파일 생성:

```bash
mkdir -p .claude/rules/design-system
```

---

## 3단계: 기존 코드와 정합성 확인 (선택)

```bash
# 하드코딩된 색상값 감지 (디자인 시스템 토큰으로 교체 필요한 것)
echo "=== 하드코딩된 색상값 ==="
grep -r "#[0-9a-fA-F]\{3,6\}\|rgb(\|rgba(" \
  --include="*.tsx" --include="*.ts" --include="*.css" \
  -n 2>/dev/null | grep -v "design-system" | head -20 || echo "없음"
```

발견된 경우 디자인 토큰으로 교체 방안을 제안합니다.

---

## 핵심 원칙

1. **단일 진실 소스** — `.claude/rules/design-system/design-system.md`가 모든 스타일 결정의 기준
2. **수정 전 확인** — 변경 영향 범위를 항상 먼저 파악
3. **일관성** — 모든 UI 요소는 이 파일에 정의된 값만 사용
4. **한국어** — 모든 문서와 커뮤니케이션은 한국어
