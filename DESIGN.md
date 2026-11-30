# Design System — Blue Round PPT Style
> **기준 디자인:** Free Blue Round PPT (GoodPello 스타일)  
> **적용 프로젝트:** 2022 개정 교육과정 총론 초등학교 교사용 발표자료  
> **추출일:** 2026-11-30

---

## 1. 폰트 (Typography)

### 기본 폰트
| 역할 | 폰트명 | 파일 | 비고 |
|---|---|---|---|
| **전체 한글 기본 폰트** | 부산단디고딕 B | `부산단디고딕B.ttf` | 폴더 내 사용 폰트 |
| **영문/숫자 보조** | 부산단디고딕 B (내장) | — | 한글 고딕 계열로 통일 |
| **CSS @font-face fallback** | `'Noto Sans KR'`, `'Malgun Gothic'`, `sans-serif` | — | 웹/HTML 렌더링 시 |

### 폰트 크기 체계 (Scale)
```
Display  (슬라이드 대형 제목)   : 42–48pt  Bold
H1       (표지 메인 타이틀)      : 36–42pt  Bold
H2       (슬라이드 주 제목)      : 22–26pt  Bold
H3       (카드/섹션 소제목)      : 14–16pt  Bold
Body     (본문 텍스트)           : 11–13pt  Regular
Caption  (주석/출처/푸터)        :  8–10pt  Regular / Light
Label    (번호·뱃지·태그)        :  9–11pt  Bold
```

### 폰트 색상 규칙
| 구분 | 색상 | 용도 |
|---|---|---|
| White | `#FFFFFF` | 어두운 배경 위 주 텍스트 |
| Light Gray | `#E2E8F0` | 어두운 배경 위 보조 텍스트 |
| Blue Accent | `#60A5FA` / `#93C5FD` | 강조 키워드, 소제목 (어두운 배경) |
| Gold / Yellow | `#FDE68A` | 타임라인 연도, 하이라이트 강조 |
| Dark Text | `#1E293B` | 밝은 배경 위 주 텍스트 |
| Muted | `#475569` | 보조·설명 텍스트 |

---

## 2. 색상 팔레트 (Color Palette)

### 주요 배경 색상 (Dark Theme 기반)
```
Deep Navy     #0A0F1E  (슬라이드 전체 배경, 가장 어두운 베이스)
Navy          #0F294A  (헤더 바, 카드 상단 강조)
Navy Mid      #1B3F6E  (그라디언트 중간, 사각형 장식 레이어)
Teal Dark     #0E6B6B  (그라디언트 우측 끝, 포인트 블루-그린)
```

### 블루 계열 (Blue Accent)
```
Blue Primary  #2563EB  (버튼, 번호 뱃지 강조)
Blue Mid      #3B82F6  (차트 바, 아이콘 채우기)
Blue Light    #60A5FA  (소제목 텍스트, 아이콘 테두리)
Sky           #93C5FD  (파트 라벨, 보조 강조)
Teal          #0F766E  (카드 상단 포인트, 콜아웃 왼쪽 선)
```

### 중립·어두운 계열 (Dark Neutrals)
```
Dark Card     #1E293B  (카드 배경)
Dark Gray     #334155  (카드 테두리, 구분선)
Slate         #475569  (보조 텍스트)
Muted Border  #64748B  (약한 구분선)
```

### 강조 색상 (Accent)
```
Gold / Yellow   #FDE68A  (타임라인 연도, 하이라이트)
Amber           #D97706  (경고성 카드 상단)
Amber BG        #FFFBEB  (경고 카드 배경, 밝은 화면용)
Amber Highlight #FEF9C3  (테이블 행 강조)
White           #FFFFFF  (텍스트, 아이콘)
```

### 그라디언트 (Gradient)
```
Cover Gradient:
  direction: 145deg
  stop 0%  : #0F294A  (Deep Navy)
  stop 55% : #1B3F6E  (Navy Mid)
  stop 100%: #0E6B6B  (Teal Dark)

Header Bar Gradient:
  direction: 90deg
  stop 0%  : #0F294A
  stop 100%: #0F766E

Accent Line (Header 하단):
  solid #0F766E  height: 3–4px
```

---

## 3. 형태 & 레이아웃 (Shape & Layout)

### 슬라이드 비율
```
Size: 16:9 Widescreen
Width : 33.87 cm (13.33 in)
Height: 19.05 cm  (7.50 in)
```

### 대표 장식 요소: 라운드 사각형 레이어 (Blue Round)
이미지의 핵심 디자인 모티프로, **둥근 모서리 사각형을 여러 겹 겹쳐** 깊이감을 표현합니다.

```
Shape: Rounded Rectangle
Border Radius: 20–40px (슬라이드 크기 대비 비율 적용)
Layering: 3–5겹, 각 레이어마다 색상을 한 단계씩 밝게 (Navy → Navy Mid → Blue Mid)
Rotation: 약 -15° ~ -30° 기울여 배치
Opacity: 100% (불투명, 단 작은 레이어는 50–70%)
Placement: 슬라이드 우측 하단 / 좌측 상단 / 중앙 등 슬라이드 유형에 따라 배치
```

#### 레이어 색상 순서 (안쪽 → 바깥쪽)
| 레이어 | 색상 | 크기(상대) |
|---|---|---|
| 1 (안) | `#2563EB` Blue Primary | 작음 (핵심) |
| 2 | `#1B3F6E` Navy Mid | 중간 |
| 3 | `#0F294A` Navy | 큰 |
| 4 (밖) | `#0A0F1E` Deep Navy (배경과 거의 동화) | 가장 큰 |

### 다이아몬드 아이콘 (Numbered Steps)
```
Shape: Square rotated 45°
Size: 약 60×60px
Colors:
  - Active / Primary step : #2563EB (Blue Primary)
  - Inactive / Gray step  : #334155 (Dark Gray)
Border Radius: 6–8px (살짝 라운드)
Center Number: White, Bold, 14–16pt
연결선 (Connector): 가로 실선, #3B82F6, 1–2px, 화살표 없음
```

### 그리드 & 여백
```
Margin (외부 여백):
  Top/Bottom : 약 10–14mm
  Left/Right : 약 12–16mm

Column Grid: 2-column (좌우 균등) 또는 1-column 전체
Gutter (카드 간격): 10–14pt (~3–5mm)

Card Internal Padding:
  Top    : 10–12pt (상단 색상 바 직후부터)
  Left   : 10–14pt
  Right  : 10–14pt
  Bottom : 10–12pt
```

---

## 4. 컴포넌트 (Components)

### 4-1. 헤더 바 (Slide Header)
```
위치: 슬라이드 상단 고정
높이: 약 1.0–1.1 in (70–80pt)
배경: Navy → Teal 그라디언트 (90deg)
하단 강조선: 3–4pt, Teal (#0F766E) solid

구성:
  - Part Label (소제목): 10pt, Bold, Sky Blue (#93C5FD), 왼쪽 정렬, 상단 여백 6pt
  - Main Title (대제목): 20–22pt, Bold, White, 왼쪽 정렬
```

### 4-2. 푸터 바 (Slide Footer)
```
위치: 슬라이드 하단 고정
높이: 약 24–28pt
배경: Navy (#0F294A)
구성:
  - 왼쪽: 발표자료명, 8.5pt, Light Gray (#CBD5E1)
  - 오른쪽: 슬라이드 번호 (n / 12), 8.5pt, Light Gray, 오른쪽 정렬
```

### 4-3. 카드 (Card)
```
배경: 카드 유형에 따라
테두리: 0.75pt solid, Slate Border (#CBD5E1)  — 밝은 테마
       0.75pt solid, Dark Gray (#334155)     — 어두운 테마

상단 색상 바 (Top Accent):
  높이: 4–5pt
  색상: 카드 역할에 따라 (Navy / Teal / Amber / Slate 중 선택)

카드 유형:
  .card-navy   : 상단 #0F294A, 배경 #F0F7FF (밝은 Blue Tint)
  .card-teal   : 상단 #0F766E, 배경 #F0FDFA (밝은 Teal Tint)
  .card-amber  : 상단 #D97706, 배경 #FFFBEB (밝은 Amber Tint)
  .card-dark   : 상단 #2563EB, 배경 #1E293B (어두운 테마)
```

### 4-4. 콜아웃 박스 (Callout)
```
왼쪽 강조선: 4–5pt solid
배경: 해당 색상의 연한 Tint (10–15% opacity 느낌)
테두리: 0.75pt solid (상·우·하)

유형:
  Blue Callout : 선 #1D4ED8, 배경 #F0F7FF, 테두리 #BFDBFE
  Teal Callout : 선 #0F766E, 배경 #F0FDFA, 테두리 #99F6E4
  Amber Callout: 선 #D97706, 배경 #FFFBEB, 테두리 #FDE68A
  Slate Callout: 선 #475569, 배경 #F8FAFC, 테두리 #CBD5E1
```

### 4-5. 뱃지 / 태그 (Badge / Tag)
```
크기: 2–3pt 세로 패딩 × 6–7pt 가로 패딩
Border Radius: 3–4pt

유형:
  New  : 배경 #FEF3C7, 텍스트 #B45309  (신설·변경)
  Law  : 배경 #DBEAFE, 텍스트 #1E40AF  (고시 원문)
  Tip  : 배경 #CCFBF1, 텍스트 #0F766E  (해설·팁)
```

### 4-6. 목차 (Contents Slide)
```
번호 형식: "01." "02." 등 2자리 숫자 + 점
번호 색상: Blue Primary (#3B82F6)
번호 크기: 14–16pt, Bold
항목 텍스트: White, 14pt, Regular
항목 간격: 8–12pt
정렬: 세로 중앙 정렬 (슬라이드 중앙~우측 배치)
```

### 4-7. 프로그레스 바 / 차트 바 (Bar Chart)
```
바 높이: 10–14pt
Active 바: #3B82F6 (Blue Mid) 또는 #2563EB (Blue Primary)
Inactive 바: #334155 (Dark Gray)
Label: White 또는 Light Gray, 10pt, Bold, 왼쪽 정렬
배경 트랙: 없음 (배경색과 구분)
```

### 4-8. 번호 연결 다이어그램 (Step Diagram)
```
번호 도형: 45° 회전 정사각형 (다이아몬드)
  - 활성: Blue Primary #2563EB
  - 비활성: Dark Gray #334155
  - 크기: 약 55×55px
  - 내부 번호: White, Bold, 14pt

제목 텍스트: Blue Accent (#60A5FA), Bold, 12–14pt
본문 텍스트: Light Gray (#CBD5E1), Regular, 10–11pt

연결선: 수평 가로선, Blue Mid (#3B82F6), 1–2px
배치: 삼각형 또는 계단형 배치로 흐름 표현
```

---

## 5. 슬라이드 유형별 레이아웃 패턴

### Type A — 표지 (Cover)
```
배경: Deep Navy + 라운드 사각형 레이어 그룹 (우측 대형, 좌측 소형)
레이아웃:
  좌측(60%): 뱃지 → Kicker → 대형 제목 H1 → 부제목 → 타임라인 카드
  우측(40%): 대형 Blue Round 장식
타임라인 카드:
  3열 균등 그리드, 각 카드 배경 반투명 Dark Navy, 테두리 Slate
```

### Type B — 목차 (Contents)
```
배경: Deep Navy + 우측·하단 라운드 사각형 그룹
레이아웃: 중앙 세로 정렬, 번호 목록 (01~04)
번호: Blue Bold, 항목: White Regular
```

### Type C — 일반 콘텐츠 (Content)
```
배경: Deep Navy (장식 최소화) 또는 White/Light
상단: 헤더 바 (Navy-Teal Gradient)
하단: 푸터 바 (Navy)
본문: 2-column 카드 또는 1-column 테이블/리스트
```

### Type D — 차트·데이터 (Chart)
```
우측 Blue Round 장식 배경
좌측: 슬라이드 제목 + 가로 바 차트
바: Blue Primary / Gray, Label 왼쪽 정렬
```

### Type E — 단계 다이어그램 (Step Flow)
```
중앙 or 좌측: 다이아몬드 번호 + 연결선 흐름
카드: 각 단계 옆 소제목 + 본문
번호 활성/비활성 색상 구분
```

### Type F — 마무리 (Thank You / End)
```
배경: Deep Navy + 중앙 대형 Blue Round (45° 회전 다이아몬드 형태)
중앙: 대형 텍스트 "Thank You" (White, Display, Bold)
하단: 소형 보조 텍스트 (Light Gray)
```

---

## 6. 애니메이션 & 전환 효과 (Transitions)

```
슬라이드 전환: Fade (0.22s ease-out) 또는 Morph
요소 등장: 아래→위 슬라이드 (translateY 6px → 0, opacity 0 → 1)
지속 시간: 200–250ms
이징: ease-out
```

---

## 7. 아이콘 & 장식 규칙

```
아이콘 스타일: 아웃라인 또는 단색 Filled (Heroicons / Remix Icons 계열)
아이콘 색상: Blue Accent (#60A5FA) 또는 White
아이콘 크기: 20–28px (카드 내부 타이틀 옆), 40–56px (독립 사용)

장식 도형 규칙:
  - 라운드 사각형은 항상 기울여 배치 (-15° ~ -30°)
  - 겹침 순서: 가장 밝은 색(Blue Primary)이 최전면
  - 슬라이드 모서리 밖으로 잘려도 무방 (클리핑)
  - 장식 도형은 텍스트·콘텐츠와 겹치지 않도록 우측·하단에 배치
```

---

## 8. 반응형 & 인쇄 대응

```
인쇄: A4 가로 (landscape), 여백 8mm 사이사이
      -webkit-print-color-adjust: exact (배경색 강제 출력)
      슬라이드 1장 = 1페이지

HTML 발표 뷰:
  Viewport: 100vw × 100vh
  Slide: aspect-ratio 16/9, max-width 1200px
  Controls: 하단 고정 바 (height 48px)
  Progress: 상단 3.5px 그라디언트 바 (Sky → Teal)
```

---

## 9. 폰트 적용 방법 (CSS / PPTX)

### CSS @font-face 선언
```css
@font-face {
  font-family: '부산단디고딕';
  src: url('부산단디고딕B.ttf') format('truetype');
  font-weight: 700;  /* Bold */
  font-style: normal;
}

body {
  font-family: '부산단디고딕', 'Noto Sans KR', 'Malgun Gothic', sans-serif;
}
```

### PPTX (python-pptx) 적용
```python
from pptx.util import Pt
from pptx.dml.color import RGBColor

# 텍스트 박스 폰트 설정 시
run.font.name = "부산단디고딕 B"  # 시스템에 설치된 경우
# 또는 pptx 파일 내 폰트 임베드 (python-pptx는 직접 지원하지 않으므로
# PPTX 파일을 PowerPoint에서 열고 "파일 > 옵션 > 저장 > 파일에 글꼴 포함" 체크)
```

> **권장 적용 순서:**
> 1. `부산단디고딕B.ttf` 파일을 Windows에 설치 (더블클릭 → 설치)
> 2. HTML 파일은 같은 폴더에 있으면 `@font-face`로 자동 적용
> 3. PPTX는 PowerPoint에서 열어 글꼴 포함 옵션 활성화 후 재저장

---

## 10. 디자인 토큰 요약 (Design Tokens)

```yaml
# 색상
color:
  bg-primary:    "#0A0F1E"
  bg-secondary:  "#0F294A"
  bg-card-dark:  "#1E293B"
  accent-blue:   "#2563EB"
  accent-blue-lt: "#60A5FA"
  accent-teal:   "#0F766E"
  accent-gold:   "#FDE68A"
  accent-amber:  "#D97706"
  text-primary:  "#FFFFFF"
  text-secondary:"#E2E8F0"
  text-muted:    "#94A3B8"
  border-dark:   "#334155"
  border-light:  "#CBD5E1"

# 폰트
typography:
  family-ko:   "부산단디고딕 B"
  family-en:   "부산단디고딕 B"
  fallback:    "'Noto Sans KR', 'Malgun Gothic', sans-serif"
  scale:
    display: "42–48pt / Bold"
    h1:      "36–42pt / Bold"
    h2:      "22–26pt / Bold"
    h3:      "14–16pt / Bold"
    body:    "11–13pt / Regular"
    caption: "8–10pt / Regular"

# 형태
shape:
  border-radius-card:    "8–10pt"
  border-radius-badge:   "3–4pt"
  border-radius-diamond: "6–8pt"
  card-top-bar-height:   "4–5pt"
  header-height:         "1.0–1.1in"
  footer-height:         "24–28pt"
  slide-ratio:           "16:9"

# 간격
spacing:
  margin-outer:  "10–16mm"
  card-padding:  "10–14pt"
  gutter:        "10–14pt"
  line-height:   "1.5–1.6"
```
