# Glow UI Design System

Spotify 디자인 시스템 기반의 다크 테마 UI 시스템.
어두운 배경 + 그린 액센트 + 세련된 타이포그래피가 핵심.

---

## 색상 팔레트

### Primary
| 이름 | Hex | 용도 |
|------|-----|------|
| Green | `#1DB954` | CTA, 액센트, 활성 상태, 아이콘 강조 |
| White | `#FFFFFF` | 주 텍스트, 헤딩 |
| Black | `#121212` | 앱 배경 |

### Decorative (선택적 강조)
| 이름 | Hex | 용도 |
|------|-----|------|
| Blue Moon | `#4C5CDB` | 정보, 링크 강조 |
| Red Red Wine | `#C0392B` | 경고, 삭제 |
| Mellow Yellow | `#F5C518` | 알림, 배지 |
| Evergreen | `#27AE60` | 성공, 완료 상태 |
| Pretty in Pink | `#FF6B9D` | 여성 타겟 강조 |
| Pink Moon | `#C278E7` | 프리미엄, 특별 |
| Yellow Submarine | `#F9CA24` | 하이라이트 |

### UI / Greys
| 이름 | Hex | 용도 |
|------|-----|------|
| Grey 0 | `#FFFFFF` | 가장 밝은 텍스트 |
| Grey 1 | `#B3B3B3` | 보조 텍스트, 플레이스홀더 |
| Grey 2 | `#535353` | 비활성 요소 |
| Grey 3 | `#404040` | 구분선, 테두리 |
| Grey 4 | `#282828` | 카드 배경 |
| Grey 5 | `#212121` | 사이드바, 섹션 배경 |
| Grey 6 | `#121212` | 앱 배경 (=Black) |

---

## 타이포그래피

폰트: **Inter** (Google Fonts) — Circular 대체재

```css
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap');

body { font-family: 'Inter', sans-serif; }
```

### 스케일
| 레벨 | 크기 | 굵기 | 용도 |
|------|------|------|------|
| Display | 96px / 6rem | 900 | 히어로 섹션 |
| Heading 1 | 48px / 3rem | 800 | 페이지 타이틀 |
| Heading 2 | 32px / 2rem | 700 | 섹션 제목 |
| Heading 3 | 24px / 1.5rem | 700 | 카드 제목 |
| Heading 4 | 20px / 1.25rem | 600 | 소제목 |
| Heading 5 | 16px / 1rem | 600 | 레이블 |
| Heading 6 | 14px / 0.875rem | 600 | 소레이블 |
| Body 1 | 16px / 1rem | 400 | 본문 주 텍스트 |
| Body 2 | 14px / 0.875rem | 400 | 본문 보조 텍스트 |
| Caption | 12px / 0.75rem | 400 | 캡션, 메타 정보 |

---

## 스페이싱

4px 기반 그리드:
```
4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96
```

Tailwind 기준: `p-1(4px)` / `p-2(8px)` / `p-4(16px)` / `p-6(24px)` / `p-8(32px)` / `p-12(48px)` / `p-16(64px)`

---

## 그림자 / 이펙트

```css
/* 카드 기본 */
box-shadow: 0 4px 60px rgba(0,0,0,0.5);

/* 호버 */
box-shadow: 0 8px 24px rgba(0,0,0,0.5);

/* 팝업/드롭다운 */
box-shadow: 0 16px 24px rgba(0,0,0,0.3), 0 6px 8px rgba(0,0,0,0.2);
```

---

## 레이아웃

```
app-layout:
  ┌─────────────────────────────┐
  │ Header (64px)               │
  ├──────────┬──────────────────┤
  │LeftMenu  │  Main Content    │
  │ (240px)  │  (flex-1)        │
  └──────────┴──────────────────┘

반응형:
  - desktop: sidebar + main
  - mobile: sidebar 숨김, bottom nav 또는 hamburger
```

---

## 컴포넌트

### Button

**PrimaryButton** — 녹색 배경, 흰 텍스트, pill 형태
```css
background: #1DB954;
color: #000;
border-radius: 9999px; /* pill */
padding: 12px 32px;
font-weight: 700;
font-size: 14px;
letter-spacing: 0.1em;
text-transform: uppercase;

hover: { background: #1ed760; transform: scale(1.04); }
active: { transform: scale(0.98); }
```

**SecondaryButton** — 투명 배경, 흰 테두리
```css
background: transparent;
color: #FFFFFF;
border: 1px solid #FFFFFF;
border-radius: 9999px;
padding: 11px 32px;

hover: { border-color: #1DB954; color: #1DB954; }
```

**TextButton** — 테두리 없음, 텍스트만
```css
background: transparent;
color: #B3B3B3;
padding: 8px 0;

hover: { color: #FFFFFF; }
```

**ActionButton** — 아이콘 전용 원형 버튼
```css
background: transparent;
color: #B3B3B3;
width: 32px; height: 32px;
border-radius: 50%;

hover: { color: #FFFFFF; }
active: { color: #1DB954; }
```

**Pills (필터 탭)**
```css
/* 선택됨 */
background: #FFFFFF; color: #000;
border-radius: 9999px; padding: 6px 16px;

/* 미선택 */
background: #282828; color: #FFFFFF;
```

---

### Input

**Search / Primary** — 밝은 배경, 검색 아이콘
```css
background: #FFFFFF;
color: #121212;
border-radius: 9999px;
padding: 12px 48px;
font-size: 14px;

/* 아이콘: 좌측 검색, 우측 x(지우기) */
```

**Search / Secondary** — 어두운 배경 (인라인 검색)
```css
background: #3E3E3E;
color: #FFFFFF;
border-radius: 4px;
padding: 10px 40px;
```

---

### Navigation

**LeftMenu**
```css
background: #000000;
width: 240px;
padding: 24px 8px;

/* MenuItem */
color: #B3B3B3;
padding: 8px 16px;
border-radius: 4px;
font-weight: 600;
font-size: 14px;

/* MenuItem 활성 */
color: #FFFFFF;
background: transparent;
/* 좌측 녹색 아이콘으로 구분 */
```

**Header**
```css
background: rgba(18,18,18,0.8);
backdrop-filter: blur(12px);
height: 64px;
padding: 0 32px;

/* 좌측: 뒤로/앞으로 버튼 */
/* 우측: 유저 아바타 + 이름 드롭다운 */
```

---

### Card

**일반 카드 (PlaylistCard / AlbumCard)**
```css
background: #181818;
border-radius: 6px;
padding: 16px;

hover: {
  background: #282828;
  /* play 버튼 floating 표시 */
}

/* play 버튼 (hover 시) */
position: absolute; right: 8px; bottom: 8px;
background: #1DB954;
border-radius: 50%; width: 48px; height: 48px;
box-shadow: 0 8px 8px rgba(0,0,0,0.3);
```

**ArtistCard** — 원형 썸네일
```css
/* 썸네일 */
border-radius: 50%;
aspect-ratio: 1;

/* 텍스트 */
font-weight: 700;
color: #FFFFFF;
```

---

### Hero Banner

```css
/* 아티스트/앨범 히어로 */
background: linear-gradient(transparent 0, rgba(0,0,0,.5) 100%),
            url([이미지]) center/cover;
min-height: 340px;
padding: 0 32px 24px;
display: flex; align-items: flex-end;

/* 타이틀 */
font-size: 96px; font-weight: 900; color: #FFFFFF;

/* 서브타이틀 */
font-size: 14px; color: #FFFFFF; font-weight: 400;
```

---

### List / Table

```css
/* 헤더 */
color: #B3B3B3; font-size: 12px;
letter-spacing: 0.1em; text-transform: uppercase;
border-bottom: 1px solid #282828;
padding: 0 16px 8px;

/* 행 */
padding: 8px 16px;
border-radius: 4px;
color: #B3B3B3;

/* 행 호버 */
background: #282828; color: #FFFFFF;

/* 행 선택 (active) */
background: #333333; color: #FFFFFF;
```

---

### Dropdown

```css
background: #282828;
border-radius: 4px;
padding: 4px;
box-shadow: 0 16px 24px rgba(0,0,0,0.3), 0 6px 8px rgba(0,0,0,0.2);

/* 항목 */
padding: 11px 16px;
font-size: 14px; color: #FFFFFF;
border-radius: 2px;

/* 항목 호버 */
background: #3E3E3E;

/* 구분선 */
border-top: 1px solid #535353;
margin: 4px 0;
```

---

## Tailwind 커스텀 설정 (tailwind.config.js)

```js
/** @type {import('tailwindcss').Config} */
export default {
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {
      colors: {
        green: {
          DEFAULT: '#1DB954',
          hover: '#1ed760',
        },
        gray: {
          0: '#FFFFFF',
          1: '#B3B3B3',
          2: '#535353',
          3: '#404040',
          4: '#282828',
          5: '#212121',
          6: '#121212',
        },
        black: '#121212',
      },
      fontFamily: {
        sans: ['Inter', 'sans-serif'],
      },
      borderRadius: {
        pill: '9999px',
      },
    },
  },
  plugins: [],
}
```

---

## 적용 규칙

1. **배경**: 기본 `#121212`, 카드 `#181818`, 사이드바 `#000000`
2. **텍스트**: 주 `#FFFFFF`, 보조 `#B3B3B3`, 비활성 `#535353`
3. **액센트**: 오직 `#1DB954` (녹색) 하나만 사용
4. **버튼**: 주요 액션은 PrimaryButton, 보조는 SecondaryButton
5. **호버**: 배경 밝아지거나 텍스트 흰색으로 변경
6. **전환**: `transition-all duration-200 ease-in-out` 기본 적용
7. **폰트 굵기**: 제목 700+, 레이블 600, 본문 400
