# gstack 한국어 PM 에디션

> gstack 기반의 한국어 AI 개발 환경. PM Agent가 동적으로 sub-agent를 조율하며, 모든 산출물은 현재 프로젝트 폴더에 저장됩니다.

---

## 기존 gstack과의 차이점

| | 기존 gstack | 이 버전 |
|--|--|--|
| 언어 | 영어 | 한국어 |
| 오케스트레이션 | 수동 (커맨드 직접 호출) | PM Agent가 동적으로 판단 |
| 파일 저장 위치 | `~/.gstack/` (전역) | 현재 프로젝트 `./docs/`, `./.pm/` |
| 디자인 시스템 | 없음 | `/design-system` 스킬로 관리 |
| 스킬 수 | 37개 | 39개 (+ pm, design-system) |

---

## 새 프로젝트에 적용하기

```bash
# 이 템플릿을 새 프로젝트의 .claude/로 복사
cp -r /path/to/this-template/. ./새프로젝트/.claude/
```

복사 후 프로젝트 폴더에서 Claude Code를 열면 자동으로 적용됩니다.

---

## 기본 사용법

### 복잡한 작업은 PM에게 맡기기

목표가 여러 단계에 걸쳐 있거나 어떻게 시작할지 모를 때:

```
/pm
```

PM이 요청을 분석하고 어떤 agent를 어떤 순서로 쓸지 계획을 세운 후 실행합니다.

**예시:**
- "구독 관리 플랫폼 MVP 만들어줘" → PM이 기획 → 설계 → 구현 → QA 순서로 조율
- "로그인 버그 고쳐줘" → PM이 investigate → review → qa 순서로 조율
- "새 프로젝트 시작하고 싶어" → PM이 프로젝트 초기화부터 안내

### 단일 작업은 직접 호출

| 커맨드 | 언제 |
|--------|------|
| `/office-hours` | 아이디어가 있는데 구체화가 필요할 때 |
| `/plan-ceo-review` | 제품 범위와 전략을 다시 검토하고 싶을 때 |
| `/plan-eng-review` | 아키텍처와 기술 설계를 확정할 때 |
| `/design-system` | 디자인 시스템을 정의하거나 수정할 때 |
| `/review` | 코드 머지 전 리뷰 |
| `/qa` | 브라우저로 QA 테스트 + 버그 수정 |
| `/ship` | PR 생성 및 배포 |
| `/investigate` | 버그 근본 원인 분석 |
| `/cso` | 보안 감사 (OWASP Top 10) |
| `/retro` | 주간 회고 |

---

## 추천 워크플로우

### MVP 신규 개발

```
1. /pm  →  "구독 관리 앱 MVP 만들어줘"

   PM이 자동으로:
   ├── /office-hours      아이디어 구체화
   ├── /plan-ceo-review   제품 범위 확정
   ├── /plan-eng-review   아키텍처 설계
   ├── /design-system     디자인 시스템 정의
   ├── [구현]
   ├── /review            코드 리뷰
   ├── /qa                QA 테스트
   └── /ship              PR 생성
```

### 기능 추가

```
1. /pm  →  "알림 기능 추가해줘"
   → PM이 규모 파악 후 최소 경로 결정
```

### 버그 수정

```
1. /investigate  →  근본 원인 파악
2. [수정]
3. /review       →  수정 내용 검토
4. /qa           →  검증
```

---

## 프로젝트 파일 구조

이 버전은 모든 산출물을 현재 프로젝트에 저장합니다.

```
프로젝트/
├── .pm/
│   ├── project.md          # 프로젝트 설정 (기술 스택, 디자인 시스템 요약 등)
│   ├── status.md           # 현재 진행 상황
│   ├── learnings.md        # 세션 간 학습 내용
│   ├── plans/              # 플래닝 문서 (CEO/Eng/Design 리뷰)
│   └── checkpoints/        # 작업 체크포인트
└── docs/
    ├── design-system/      # 디자인 시스템 문서
    ├── requirements/       # 요구사항 문서
    ├── architecture/       # 아키텍처 문서
    ├── qa/                 # QA 리포트
    ├── security/           # 보안 감사 리포트
    ├── retro/              # 회고 문서
    └── performance/        # 성능 측정 리포트
```

---

## 디자인 시스템

### 파일 위치

```
.claude/rules/design-system/design-system.md
```

현재 적용 중인 디자인 시스템: **Glow UI** (Spotify 다크 테마 기반)

| 항목 | 값 |
|------|-----|
| 배경 | `#121212` |
| 카드 배경 | `#181818` |
| 액센트 | `#1DB954` (그린) |
| 주 텍스트 | `#FFFFFF` |
| 보조 텍스트 | `#B3B3B3` |
| 폰트 | Inter |

### 자동 참조되는 스킬

UI 관련 작업 시 아래 스킬들이 **자동으로** `.claude/rules/design-system/design-system.md`를 읽고 기준으로 적용합니다:

| 스킬 | 적용 방식 |
|------|-----------|
| `/design-html` | 구현 전 색상/폰트/컴포넌트 규칙 로드 |
| `/design-review` | 감사 기준으로 사용 |
| `/design-shotgun` | 변형 생성 시 색상/폰트 기준 준수 |
| `/design-system` | 직접 조회·수정 |
| `/plan-design-review` | 플랜 평가 기준으로 사용 |

### 디자인 시스템 수정하기

```
/design-system
```

파일을 직접 수정할 수도 있습니다:

```bash
# 직접 편집
open .claude/rules/design-system/design-system.md
```

### 새 프로젝트에서 디자인 시스템 교체하기

`.claude/rules/design-system/design-system.md` 파일 내용을 새 프로젝트의 디자인 시스템으로 교체하면 모든 스킬이 자동으로 새 시스템을 따릅니다.

---

## 스킬 전체 목록

### 신규 (이 버전에서 추가)
| 커맨드 | 설명 |
|--------|------|
| `/pm` | 동적 PM 수퍼바이저 — 목표 분석 후 agent 조율 |
| `/design-system` | 디자인 시스템 정의/관리 |

### 기획 / 설계
| 커맨드 | 설명 |
|--------|------|
| `/office-hours` | YC 오피스아워 — 아이디어 구체화 |
| `/autoplan` | CEO → 디자인 → 엔지니어링 리뷰 자동 실행 |
| `/plan-ceo-review` | CEO 관점 제품 범위 검토 |
| `/plan-eng-review` | 아키텍처 및 기술 설계 |
| `/plan-design-review` | 디자인 플랜 리뷰 (0-10 점수) |
| `/plan-devex-review` | 개발자 경험 플랜 리뷰 |
| `/design-consultation` | 디자인 시스템 컨설팅 |

### 개발 / 구현
| 커맨드 | 설명 |
|--------|------|
| `/design-shotgun` | UI 변형 4-6개 생성 후 선택 |
| `/design-html` | 디자인을 프로덕션 HTML로 구현 |
| `/investigate` | 버그 근본 원인 분석 |
| `/careful` | 파괴적 명령어 실행 전 경고 |
| `/freeze` | 특정 디렉토리만 편집 허용 |
| `/unfreeze` | 편집 제한 해제 |
| `/guard` | `/careful` + `/freeze` 동시 적용 |
| `/checkpoint` | 작업 상태 저장/복원 |

### 리뷰 / 테스트
| 커맨드 | 설명 |
|--------|------|
| `/review` | 코드 리뷰 + 버그 탐지 |
| `/qa` | 브라우저 QA 테스트 + 버그 수정 |
| `/qa-only` | QA 테스트만 (코드 수정 없음) |
| `/design-review` | 디자인 감사 + 수정 |
| `/devex-review` | 개발자 경험 실제 테스트 |
| `/cso` | 보안 감사 (OWASP + STRIDE) |
| `/benchmark` | 성능 측정 |
| `/health` | 코드 품질 대시보드 |
| `/codex` | OpenAI Codex 독립 코드 리뷰 |

### 배포 / 운영
| 커맨드 | 설명 |
|--------|------|
| `/ship` | 테스트 → PR 생성 |
| `/land-and-deploy` | PR 머지 → CI → 프로덕션 배포 확인 |
| `/canary` | 배포 후 모니터링 |
| `/document-release` | 배포 후 문서 자동 업데이트 |
| `/retro` | 주간 회고 |
| `/learn` | 프로젝트 학습 내용 관리 |

### 브라우저
| 커맨드 | 설명 |
|--------|------|
| `/browse` | 헤드리스 브라우저 자동화 |
| `/open-gstack-browser` | 가시적 브라우저 실행 (anti-bot) |
| `/connect-chrome` | Chrome 연결 |
| `/setup-browser-cookies` | 브라우저 쿠키 임포트 |
| `/pair-agent` | 원격 AI agent에 브라우저 공유 |

### 설정
| 커맨드 | 설명 |
|--------|------|
| `/setup-deploy` | 배포 설정 구성 |
| `/gstack-upgrade` | gstack 업데이트 |
