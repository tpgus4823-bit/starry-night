# 코스트코 세일 스크래퍼

블로그에 올라온 코스트코 세일 사진을 자동으로 크롤링하고, Claude Vision AI로 분석하여 엑셀로 정리해주는 웹앱입니다.

## 주요 기능

- **블로그 크롤링** — 네이버 블로그 URL을 입력하면 세일 가격표 이미지를 자동 추출
- **AI 이미지 분석** — Claude Vision API로 상품명, 정가, 할인가, 할인금액을 인식
- **엑셀 다운로드** — 분석 결과를 서식이 적용된 `.xlsx` 파일로 다운로드
- **결과 테이블** — 정렬 가능한 테이블 + 할인율 30% 이상 하이라이트 + 요약 카드

## 기술 스택

| 영역 | 기술 |
|------|------|
| 서버 | Node.js, Express |
| 크롤링 | Puppeteer, Cheerio |
| AI 분석 | Anthropic Claude Vision API (Sonnet) |
| 클라이언트 | Vanilla HTML/CSS/JS |
| 엑셀 생성 | SheetJS (클라이언트 사이드) |
| 폰트 | Pretendard (CDN) |

## 시작하기

### 1. 의존성 설치

```bash
npm install
```

### 2. 환경 변수 설정

`.env` 파일에 Anthropic API 키를 설정합니다:

```
ANTHROPIC_API_KEY=sk-ant-...
```

### 3. 서버 실행

```bash
npm start
```

브라우저에서 `http://localhost:3000` 접속

## 프로젝트 구조

```
projectsale/
├── server/
│   ├── index.js          # Express 서버 엔트리포인트
│   ├── config.js         # 서버 상수 설정
│   └── routes/
│       └── api.js        # API 라우트 (크롤링, 분석)
├── public/
│   ├── index.html        # 메인 HTML (3단계 위저드)
│   ├── app.js            # 클라이언트 JS (UI, 엑셀, 정렬)
│   └── style.css         # 스타일시트
├── .env                  # 환경 변수 (API 키)
├── package.json
├── CLAUDE.md             # Claude Code 지침
└── README.md
```

## API 엔드포인트

### `POST /api/scrape`

블로그 URL에서 세일 이미지를 추출합니다.

**요청:**
```json
{ "url": "https://blog.naver.com/..." }
```

**응답:**
```json
{
  "success": true,
  "blogTitle": "블로그 제목",
  "imageCount": 10,
  "images": [{ "url": "https://...", "index": 0 }]
}
```

### `POST /api/analyze`

이미지 배열을 Claude Vision으로 분석합니다.

**요청:**
```json
{ "images": [{ "url": "https://..." }] }
```

**응답:**
```json
{
  "success": true,
  "totalImages": 10,
  "analyzedImages": 9,
  "failedImages": 1,
  "products": [
    {
      "productName": "신라면",
      "originalPrice": 12900,
      "discountAmount": 3000,
      "salePrice": 9900,
      "discountRate": 23.3
    }
  ]
}
```

## 사용 흐름

1. 코스트코 세일 정보가 담긴 네이버 블로그 URL을 입력
2. 서버가 Puppeteer로 블로그를 크롤링하여 이미지를 추출
3. 각 이미지를 Claude Vision API로 분석하여 상품 정보 추출
4. 결과를 테이블로 표시하고, 엑셀 파일로 다운로드 가능

## 에러 처리

- Claude API 429/5xx 에러 시 자동 재시도 (최대 2회)
- 일부 이미지 실패 시 성공 결과만으로 응답 생성
- 클라이언트 fetch 5분 타임아웃 + 네트워크 에러 토스트 알림
- JSON 파싱 실패 시 방어적 처리 (BOM 제거, 가격 문자열 정규화)

## 라이선스

MIT
