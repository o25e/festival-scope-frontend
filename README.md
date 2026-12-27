# FestivalScope (페스티벌스코프)

> **축제를 기획하기 전에, 데이터로 먼저 진단하세요.**
>
> FestivalScope는 축제 기획안과 관광 데이터를 바탕으로 기획 타당성 및 운영 리스크를 진단하고, 분석 결과를 기반으로 개선 방향을 제안하는 AI 기반 웹 서비스입니다.

[서비스 바로가기](https://festival-scope-fe.vercel.app/)
<img width="2380" height="1526" alt="image" src="https://github.com/user-attachments/assets/d4be67d4-2ab0-4825-a756-9df0bc35b7b4" />

---

## 1. 프로젝트 소개

**FestivalScope**는 지방자치단체 축제 담당 공무원 및 축제 기획·운영 실무자를 위한 데이터 기반 축제 기획 의사결정 지원 서비스입니다.

기존 축제 기획 과정에서는 과거 축제 실적, 유사 축제 사례, 검색 트렌드, 지역 관광수요 등의 데이터가 분산되어 있어 기획안의 타당성을 종합적으로 검토하기 어려웠습니다.

FestivalScope는 이러한 데이터를 통합적으로 분석하여 축제 기획 단계에서 발생할 수 있는 문제를 사전에 진단하고, 항목별 분석 근거와 개선 권고사항을 리포트로 제공합니다.

**Frontend Repository**

본 저장소는 FestivalScope의 프론트엔드 프로젝트입니다. 축제 기획안 입력 및 검토, 분석 요청, 진행 상태 표시, 분석 결과 및 최종 리포트 조회 등 사용자 인터페이스를 담당하며, 데이터 수집 및 분석 처리는 백엔드 API와 연동합니다.

### 핵심 목표

- **기획안 검토 효율화**: 축제 기획안의 주요 정보를 구조화하여 분석 과정에 활용
- **데이터 기반 의사결정**: 관광·축제 데이터를 바탕으로 기획 타당성 및 운영 리스크 검토
- **실질적인 개선 방향 제시**: 항목별 분석 근거와 수정 권고사항을 제공하여 기획안 보완 지원

## 2. 주요 기능

### 2-1. 축제 기획안 입력 및 정보 추출

- 축제 기획안 PDF 업로드 및 정보 추출 요청
- AI가 추출한 축제명, 개최 지역, 일정, 목표 방문객, 프로그램 등 주요 정보 확인
- 추출된 정보를 사용자가 직접 검토하고 수정
- 축제 개최 유형, 지역, 행사장 및 프로그램 정보 입력
- 네이버 지도 기반 행사장 위치 검색 및 확인

### 2-2. 데이터 기반 축제 종합 진단

축제 기획안을 바탕으로 6개 항목을 분석합니다.

| 구분 | 분석 항목 | 주요 내용 |
|---|---|---|
| 기획 타당성 평가 | 목표 방문객 타당성 | 유사 축제 실적과 목표 방문객 규모 비교 |
| 기획 타당성 평가 | 트렌드 핏 | 콘텐츠 검색 관심도와 개최 시기별 트렌드 분석 |
| 기획 타당성 평가 | 지역·시기 관광수요 적합성 | 지역 및 시기별 관광수요와 접근성 분석 |
| 별도 진단 | 일정 중복 및 혼잡 위험 | 주변 행사 이력을 바탕으로 일정 중복 및 혼잡 가능성 진단 |
| 별도 진단 | 날씨 리스크 | 과거 기상 통계를 바탕으로 강수·고온·강풍 등 위험 요인 진단 |
| 별도 진단 | 관광 연계 잠재력 | 행사장 주변 관광·문화·음식·숙박 자원 분석 |

**기획 타당성 점수는 3개 평가 항목을 종합하여 산출**하며, 일정 중복 및 혼잡 위험, 날씨 리스크, 관광 연계 잠재력은 별도 진단 결과로 제공합니다.

#### 분석 결과 화면
<img width="2000" height="1411" alt="image" src="https://github.com/user-attachments/assets/34baaf19-0667-44ec-adb7-ae3cc768e190" />

### 2-3. 분석 결과 및 상세 리포트

- 기획 타당성 종합 점수 및 등급 확인
- 6개 분석 항목별 결과와 판단 근거 확인
- 항목별 상세 분석 정보 조회
- 분석 결과를 종합한 우선순위별 개선 권고사항 확인
- 최종 리포트 인쇄 및 PDF 저장

### 2-4. 기획안 및 분석 이력 관리

- 기존 축제 기획안 및 분석 문서 목록 조회
- 기획안별 분석 결과 접근
- 분석 결과 및 최종 리포트 재조회

## 3. 기술 스택

| 분류 | 기술 | 활용 |
|---|---|---|
| Frontend | React | 컴포넌트 기반 UI 개발 |
| Build Tool | Vite | 개발 서버 및 프로덕션 빌드 |
| Language | JavaScript (ES Modules) | 프론트엔드 로직 구현 |
| API Communication | Fetch API | REST API 통신 및 인증 처리 |
| Real-time Communication | @microsoft/fetch-event-source | SSE 기반 분석 진행 상태 수신 |
| Map | NAVER Maps JavaScript API | 행사장 위치 시각화 |
| Location Search | NAVER Search API HUB | 행사장 주변 장소 검색 |
| Deployment | Vercel | 프론트엔드 배포 및 Serverless Function 운영 |

## 4. 주요 기술 구현

### 4-1. 공통 API 통신 및 인증 처리

- 공통 HTTP 요청 모듈(`http.js`)을 통한 API 통신 관리
- Access Token 기반 인증 요청 처리
- Access Token 만료 시 Refresh Token을 이용한 재발급 처리
- 여러 요청에서 중복 토큰 갱신이 발생하지 않도록 공통 Promise 관리
- API 오류 응답을 `ApiError` 형태로 정규화하여 예외 처리

### 4-2. SSE 기반 분석 진행 상태 처리

`@microsoft/fetch-event-source`를 활용하여 서버에서 전달하는 분석 진행 상태를 실시간으로 수신합니다.

- 분석 ID를 기준으로 진행 상태 이벤트 수신
- 분석 완료 및 실패 상태에 따른 종료 처리
- 일시적인 네트워크 및 서버 오류에 대한 재연결 처리
- 인증 만료 시 Access Token 갱신 후 연결 재시도
- 요청 취소 및 연결 종료 시 리소스 정리

### 4-3. 네이버 지역 검색 API 프록시

Vercel Serverless Function을 활용하여 NAVER Search API HUB와 연동합니다.

- 서버리스 함수를 통한 네이버 지역 검색 API 중계
- API 인증 정보를 서버 환경 변수로 관리하여 클라이언트 노출 방지
- 검색어 필수값 검증 및 요청 파라미터 범위 제한
- 외부 API 응답 및 오류 상태 처리

### 4-4. 축제 기획안 데이터 정규화

AI가 추출한 축제 기획안 정보를 프론트엔드 입력 데이터 구조에 맞게 변환하고, 사용자가 검토 및 수정할 수 있도록 처리합니다.

- 추출된 축제 정보와 기존 입력 데이터 병합
- 지역명 및 축제 유형 코드 정규화
- 프로그램 후보와 사용자 선택 정보 분리
- 행사장 주소 및 좌표 정보를 바탕으로 위치 데이터 구성
- 추출된 정보의 유효성 검토 및 입력 데이터 반영

### 4-5. 페이지 라우팅 및 화면 관리

- 브라우저 History API를 활용한 페이지 이동 처리
- `popstate` 이벤트를 통한 브라우저 뒤로 가기 및 앞으로 가기 대응
- URL 경로에 따른 페이지 상태 관리
- 분석 ID를 기반으로 분석 결과 및 리포트 화면 연결

| 경로 | 화면 |
|---|---|
| `/` | 랜딩 페이지 |
| `/documents` | 기획안 및 분석 문서 목록 |
| `/plans` | 기획안 및 분석 문서 목록 |
| `/plans/new` | 축제 기획안 입력 |
| `/analyses/:id` | 분석 결과 |
| `/reports/:id` | 최종 리포트 |

## 5. 시스템 구성

```text
                  사용자
                    │
                    ▼
          React + Vite (Frontend)
                    │
         ┌──────────┼───────────┐
         │          │           │
         ▼          ▼           ▼
      REST API     SSE      NAVER Maps
         │          │
         ▼          ▼
       Backend   분석 진행 상태
         │
         └── 축제 기획안 / 분석 / 리포트

          Frontend
              │
              ▼
      Vercel Serverless Function
              │
              ▼
       NAVER Search API HUB
```

프론트엔드는 백엔드 API를 통해 축제 기획안과 분석 결과를 요청하고, SSE를 통해 분석 진행 상태를 수신합니다. 행사장 위치 및 장소 검색 기능은 네이버 지도와 지역 검색 API를 연동하여 제공합니다.

## 6. 프로젝트 구조

```text
festival-scope-frontend/
├── api/
│   └── naver/
│       └── local-search.js       # 네이버 지역 검색 API 프록시
│
├── src/
│   ├── api/
│   │   ├── analyses.js           # 분석 관련 API 및 SSE
│   │   ├── auth.js               # 인증 API
│   │   ├── festivalPlans.js      # 축제 기획안 API
│   │   └── http.js               # 공통 HTTP 요청 처리
│   │
│   ├── auth/
│   │   ├── AuthProvider.jsx      # 인증 상태 관리
│   │   └── authStorage.js        # 인증 정보 저장 및 관리
│   │
│   ├── components/               # 공통 UI 컴포넌트
│   ├── data/                     # 서비스 데이터 및 프로토타입 데이터
│   │
│   ├── features/
│   │   ├── analysis/             # 분석 결과 및 상세 진단
│   │   ├── auth/                 # 로그인
│   │   ├── documents/             # 기획안 및 분석 문서 목록
│   │   ├── input/                # 기획안 입력 및 정보 추출
│   │   ├── landing/              # 랜딩 페이지
│   │   ├── loading/              # 분석 진행 화면
│   │   ├── report/               # 최종 리포트
│   │   ├── review/               # 기획안 검토
│   │   └── venue/                # 행사장 위치 검색
│   │
│   ├── utils/                    # 공통 유틸리티
│   ├── App.jsx                   # 애플리케이션 구성
│   ├── main.jsx                  # 애플리케이션 진입점
│   └── routing.js                # 라우팅 및 페이지 이동 관리
│
├── .env.example                  # 환경 변수 예시
├── index.html
├── package.json
├── package-lock.json
├── vercel.json
└── vite.config.js
```

## 7. 실행 방법

### 7-1. 프로젝트 클론

```bash
git clone https://github.com/o25e/festival-scope-frontend.git
cd festival-scope-frontend
```

### 7-2. 패키지 설치

```bash
npm install
```

### 7-3. 환경 변수 설정

프로젝트 루트에 `.env` 파일을 생성하고 필요한 환경 변수를 설정합니다.

```env
# NAVER Maps JavaScript API
VITE_NAVER_MAP_CLIENT_ID=YOUR_NAVER_MAP_CLIENT_ID

# Backend API Base URL
VITE_API_BASE_URL=YOUR_BACKEND_API_URL

# NAVER Search API HUB (Serverless Function)
NAVER_SEARCH_CLIENT_ID=YOUR_NAVER_SEARCH_CLIENT_ID
NAVER_SEARCH_CLIENT_SECRET=YOUR_NAVER_SEARCH_CLIENT_SECRET
```

- `VITE_NAVER_MAP_CLIENT_ID`: 네이버 지도 API 클라이언트 ID
- `VITE_API_BASE_URL`: 백엔드 API 서버 주소
- `NAVER_SEARCH_CLIENT_ID`: 네이버 검색 API 클라이언트 ID
- `NAVER_SEARCH_CLIENT_SECRET`: 네이버 검색 API 클라이언트 시크릿

`VITE_` 접두사가 붙은 변수는 프론트엔드에 노출될 수 있으므로, API 인증 정보와 같은 비밀 값은 반드시 서버 환경 변수로 관리합니다.

실제 배포 환경에서는 Vercel 프로젝트의 환경 변수에도 필요한 값을 설정해야 합니다.

### 7-4. 개발 서버 실행

```bash
npm run dev
```

### 7-5. 프로덕션 빌드

```bash
npm run build
```

빌드 결과 미리보기:

```bash
npm run preview
```

**참고:** `npm run dev`는 Vite 개발 서버를 실행합니다. Vercel Serverless Function인 `/api/naver/local-search`까지 로컬에서 실행하려면 Vercel CLI 환경이 별도로 필요합니다.

## 8. 배포

- **Frontend**: Vercel
- **Serverless Function**: Vercel
- **Production URL**: https://festival-scope-fe.vercel.app/

## 9. 관련 링크

- [서비스 바로가기](https://festival-scope-fe.vercel.app/)
- [Frontend GitHub Repository](https://github.com/o25e/festival-scope-frontend)
- [Backend GitHub Repository](https://github.com/sunguk0410/festival-scope-backend)

---

**FestivalScope | 팀스코퍼**

2026 관광데이터 활용 공모전 · 웹·앱 구현 부문
