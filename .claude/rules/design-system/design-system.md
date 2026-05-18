# Design System

> 이 파일은 프로젝트의 **모든 UI 결정의 단일 기준(Single Source of Truth)**입니다.
> 모든 디자인 관련 스킬(`/design-html`, `/design-review`, `/design-shotgun`, `/plan-design-review`, `/design-consultation`)이 이 파일을 자동으로 읽고 따릅니다.
>
> **사용법:** 아래 각 섹션을 프로젝트에 맞게 채우세요. 비어있는 섹션이 있으면 구현 시 사용자에게 확인합니다.

---

## 브랜드 개요

- **프로젝트명:**
- **디자인 컨셉:** <!-- 예: "미니멀 다크", "친근한 라이트", "프리미엄 글래스모피즘" -->
- **레퍼런스:** <!-- 예: "Spotify", "Linear", "Notion", "Apple" -->
- **테마:** <!-- light | dark | both -->

---

## 색상 팔레트

### Primary
| 이름 | Hex | 용도 |
|------|-----|------|
| Background | | 앱 배경 |
| Surface | | 카드, 패널 배경 |
| Primary | | CTA, 액센트, 활성 상태 |
| On Primary | | Primary 위의 텍스트/아이콘 |

### Text
| 이름 | Hex | 용도 |
|------|-----|------|
| Text Primary | | 주 텍스트, 헤딩 |
| Text Secondary | | 보조 텍스트, 플레이스홀더 |
| Text Disabled | | 비활성 텍스트 |

### Semantic
| 이름 | Hex | 용도 |
|------|-----|------|
| Success | | 성공, 완료 |
| Warning | | 경고, 주의 |
| Error | | 에러, 삭제 |
| Info | | 정보, 링크 |

### Extended (선택)
<!-- 프로젝트에 필요한 추가 색상이 있으면 여기에 정의 -->

---

## 타이포그래피

- **폰트:** <!-- 예: Inter, Pretendard, Noto Sans KR -->
- **폰트 로드:**
```css
/* 예시 */
/* @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap'); */
```

### 스케일
| 레벨 | 크기 | 굵기 | 용도 |
|------|------|------|------|
| Display | | | 히어로 섹션 |
| H1 | | | 페이지 타이틀 |
| H2 | | | 섹션 제목 |
| H3 | | | 카드 제목 |
| H4 | | | 소제목 |
| Body 1 | | | 본문 주 텍스트 |
| Body 2 | | | 본문 보조 텍스트 |
| Caption | | | 캡션, 메타 정보 |

---

## 스페이싱

- **기본 단위:** <!-- 예: 4px -->
- **스케일:** <!-- 예: 4, 8, 12, 16, 24, 32, 48, 64 -->

---

## 모서리 (Border Radius)

| 용도 | 값 |
|------|-----|
| 버튼 | <!-- 예: 9999px (pill), 8px, 4px --> |
| 카드 | |
| 입력 필드 | |
| 모달/다이얼로그 | |

---

## 그림자 / 이펙트

```css
/* 카드 기본 */
/* box-shadow: ; */

/* 호버 */
/* box-shadow: ; */

/* 팝업/드롭다운 */
/* box-shadow: ; */
```

---

## 레이아웃

```
<!-- 앱 레이아웃 구조를 ASCII로 정의 -->
<!-- 예:
app-layout:
  ┌─────────────────────────────┐
  │ Header (64px)               │
  ├──────────┬──────────────────┤
  │ Sidebar  │  Main Content    │
  │ (240px)  │  (flex-1)        │
  └──────────┴──────────────────┘
-->
```

### 반응형 브레이크포인트
| 이름 | 너비 | 변경 사항 |
|------|------|-----------|
| Mobile | | |
| Tablet | | |
| Desktop | | |

---

## 컴포넌트

### Button

**PrimaryButton**
```css
/* 주요 CTA 버튼 스타일 */
```

**SecondaryButton**
```css
/* 보조 버튼 스타일 */
```

**TextButton**
```css
/* 텍스트 전용 버튼 */
```

### Input
```css
/* 입력 필드 기본 스타일 */
```

### Card
```css
/* 카드 컴포넌트 기본 스타일 */
```

### Navigation
```css
/* 네비게이션 스타일 */
```

### Dropdown
```css
/* 드롭다운/셀렉트 스타일 */
```

<!-- 필요한 컴포넌트를 추가로 정의하세요 -->

---

## Tailwind 커스텀 설정 (선택)

```js
/** @type {import('tailwindcss').Config} */
export default {
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {
      colors: {
        // 위 색상 팔레트에 맞게 정의
      },
      fontFamily: {
        // 위 타이포그래피에 맞게 정의
      },
    },
  },
  plugins: [],
}
```

---

## 적용 규칙

1. 이 파일에 정의된 색상/폰트/스페이싱만 사용
2. 정의되지 않은 값이 필요하면 사용자에게 먼저 확인
3. 모든 인터랙션에 `transition` 기본 적용
4. 반응형 기준은 위 브레이크포인트를 따름
