# 오토런(AutoRun) 대시보드 HTML 구현 계획

## 개요

docs.md 기반 데스크탑 주문관리 프로그램의 **대시보드(진입) 화면**을 Tailwind CSS를 사용하여 HTML로 구현한다. 테이블 중심의 촘촘한 레이아웃으로 많은 정보를 한눈에 파악 가능하게 설계한다.

***

## 디자인 시스템 요약

| 항목         | 값                                   |
| ---------- | ----------------------------------- |
| 스타일        | Data-Dense Dashboard (촘촘한 데이터 대시보드) |
| Primary    | #1E40AF (blue-800)                  |
| Secondary  | #3B82F6 (blue-500)                  |
| CTA/Accent | #F59E0B (amber-500)                 |
| Background | #F8FAFC (slate-50)                  |
| Text       | #1E3A8A (blue-900)                  |
| 폰트         | Fira Sans (본문) + Fira Code (숫자/데이터) |
| 아이콘        | Heroicons (SVG, 이모티콘 금지)            |

***

## 파일 구조

```
autorunlab2/
├── index.html          ← 메인 대시보드 페이지 (실행 파일)
```

단일 HTML 파일로 구성 (Tailwind CDN 사용, 내장 CSS/JS)

***

## 페이지 레이아웃 구성

### 전체 구조 (데스크탑 앱 스타일)

```
┌─────────────────────────────────────────────────────────┐
│  [로고] 오토런              [알림🔔] [사용자명 ▼]      │  ← 상단 헤더 (fixed, h-14)
├──────┬──────────────────────────────────────────────────┤
│      │                                                  │
│  메뉴 │           대시보드 메인 콘텐트                    │
│      │                                                  │
│ 📊대시보드│  ┌──────────────────────────────────────┐   │
│ 🔗마켓연동│  │     마켓별 주문 현황 테이블            │   │
│ 📦주문관리│  │   (마켓 / 결제완료 / 배송준비중 / ...)  │   │
│ 📋클레임  │  └──────────────────────────────────────┘   │
│ 💬1:1문의│  ┌──────────┐ ┌─────────────────────────┐   │
│ ⚙️시스템  │  │주문수집버튼│ │   공지사항 리스트         │   │
│      │  └──────────┘ └─────────────────────────┘   │
│      │                                                  │
└──────┴──────────────────────────────────────────────────┘
```

### 1. 상단 헤더 (Header Bar)

* **높이**: `h-14` (56px), fixed top

* **좌측**: 오토런 로고 + 타이틀

* **우측**: 알림 벨 아이콘 (신규주문 배지 표시), 사용자 이름 + 드롭다운

* **배경**: white, border-bottom

### 2. 좌측 사이드바 (Sidebar Navigation)

* **너비**: `w-56` (224px), fixed left

* **메뉴 목록** (docs.md 4장 참조):

  * 📊 대시보드 (active 상태)

  * 🔗 마켓연동

  * 📦 주문관리 (배지: 신규주문 수)

  * 📋 클레임관리

  * 💬 1:1문의 (일반사용자용, 하단 분리선)

  * ⚙️ 시스템관리 (관리자만 노출)

* **활성 메뉴**: 왼쪽 테두리 인디케이터 + 배경색 강조

* **아이콘**: Heroicons outline set (w-5 h-5)

### 3. 대시보드 메인 콘텐트 영역

#### 3.1 페이지 헤더

* 제목: "대시보드"

* 우측: 마지막 수집 시간 표시 + 새로고침 버튼

#### 3.2 마켓별 주문 현황 테이블 (핵심 컴포넌트)

* **구조**: 촘촘한 데이터 테이블 (`text-sm`, `p-2`, `whitespace-nowrap`)

* **컬럼**:

| 컬럼    | 설명                                         |
| ----- | ------------------------------------------ |
| 마켓    | 마켓名 + 아이콘 (스마트스토어, 지마켓, 옥션, 쿠팡, 11번가, 롯데온) |
| 결제완료  | 숫자 (클릭 시 해당 필터로 이동)                        |
| 배송준비중 | 숫자                                         |
| 배송중   | 숫자                                         |
| 배송완료  | 숫자                                         |
| 취소요청  | 숫자                                         |
| 취소완료  | 숫자                                         |
| 반품요청  | 숫자                                         |
| 반품완료  | 숫자                                         |
| 합계    | 굵게 표시                                      |

* **행**: 연동된 각 마켓 계정별 행 + 하단 합계행

* **스타일**:

  * `border-collapse`, `text-xs` 또는 `text-sm`

  * 헤더: `bg-slate-100`, `font-semibold`, `text-slate-600`

  * 데이터 셀: `px-3 py-2`, `text-center` (숫자열)

  * 호버: `hover:bg-slate-50`

  * 합계행: `bg-blue-50 font-bold`, 상단 `border-t-2`

* **0값 처리**: `-` 또는 회색 표시

* **클릭 가능**: 숫자 셀 클릭 시 주문관리 해당 탭으로 필터 이동 (`cursor-pointer text-blue-600 hover:text-blue-800 hover:underline`)

#### 3.3 하단 2단 레이아웃

**좌측: 주문수집 영역**

* "주문 수집" 버튼 (CTA, amber 색상 `bg-amber-500 hover:bg-amber-600`)

* 부문: "전체 연동 마켓에서 최신 주문을 수집합니다"

* 수집 상태: 진행 중일 때 spinner + 진행률

**우측: 공지사항 리스트**

* compact 테이블 형태

* 컬럼: 번호, 제목, 작성자, 날짜

* 최근 5\~8건 표시

* 행 클릭 시 레이어 팝업 (모달)로 상세 내용 표시

* 관리자일 경우: "공지작성" 버튼 추가

***

## 구현 상세 사양

### Tailwind CDN

```html
<script src="https://cdn.tailwindcss.com"></script>
```

### 폰트 (Google Fonts)

```html
<link href="https://fonts.googleapis.com/css2?family=Fira+Sans:wght@300;400;500;600;700&family=Fira+Code:wght@400;500;600&display=swap" rel="stylesheet">
```

### 아이콘 (Heroicons - inline SVG)

* sidebar-menu 아이콘들

* header 알림 벨

* action 버튼 아이콘들

* 모든 아이콘은 inline SVG로 직접 삽입 (외부 의존성 없음)

### 색상 변수 (Tailwind config extend)

```javascript
tailwind.config = {
  theme: {
    extend: {
      fontFamily: {
        sans: ['Fira Sans', 'sans-serif'],
        mono: ['Fira Code', 'monospace'],
      },
      colors: {
        primary: { DEFAULT: '#1E40AF', light: '#3B82F6' },
        accent: '#F59E0B',
      }
    }
  }
}
```

### 반응형

* **기본**: 데스크톱 1440px 기준 (최소 1024px)

* 테이블은 `overflow-x-auto`로 가로 스크롤 지원

* 사이드바는 데스크톱에서 항상 노출

### 모달 (공지사항 상세 + 신규주문 알림)

* backdrop blur (`backdrop-blur-sm bg-black/30`)

* centered modal (`max-w-lg`)

* close button (X) + ESC 닫기

* 외부 클릭 시 닫기

***

## 구현 단계

### Step 1: HTML 기본 구조 및 Tailwind 설정

* DOCTYPE, html, head, body 기본 구조

* Tailwind CDN 로드

* Google Fonts 로드

* Tailwind custom config (폰트, 색상)

### Step 2: 상단 헤더 구현

* Fixed top header bar

* 로고 영역

* 알림 아이콘 (배지 포함)

* 사용자 프로필 드롭다운

### Step 3: 좌측 사이드바 네비게이션 구현

* Fixed left sidebar

* 메뉴 아이템 리스트 (Heroicons SVG)

* active 상태 스타일링

* 권한별 메뉴 분기 (관리자/일반사용자)

### Step 4: 대시보드 메인 영역 레이아웃

* Header 여백 + Sidebar 너비만큼 offset

* 페이지 타이틀 영역

* 콘텐트 그리드 레이아웃

### Step 5: 마켓별 주문 현황 테이블 구현 (핵심)

* 테이블 구조 (thead, tbody, tfoot)

* 6개 마켓 행 + 상태별 컬럼 (9컬럼)

* 촘촘한 스타일링 (text-sm, tight padding)

* 호버 효과 및 클릭 인터랙션

* 합계행

* 더미 데이터 (실제 데이터 형태)

### Step 6: 하단 영역 - 주문수집 + 공지사항

* 2-column grid layout

* 주문수집 카드 (버튼 + 상태)

* 공지사항 compact 테이블

* 더미 공지사항 데이터 5건

### Step 7: 모달 (공지사항 상세 팝업)

* Hidden by default

* JS로 toggle

* backdrop + content

* 닫기 기능

### Step 8: 최종 검토 및 폴리시

* 이모티콘 없음 (SVG only)

* cursor-pointer 확인

* hover transition 확인

* 텍스트 대비율 확인

* 레이아웃 깨짐 없음 확인

***

## 시각적 목표

> **"한눈에 파악하는 주문 현황"** - 엑셀처럼 정보가 빽빽하지만 정돈되어 있고, 데스크톱 앱처럼 안정감 있는 느낌

