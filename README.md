# 바이브코딩 항해일지 – 책 소개 웹페이지

『**바이브코딩 항해일지 – AI와 함께한 30일간의 프로젝트**』(동준상 저, 에이콘출판)를 소개하는 정적 랜딩 페이지입니다. 바이브코딩 입문자를 대상으로 책의 핵심 내용, 5부 30제 로드맵, 구매 링크를 한 페이지에서 확인할 수 있습니다.

## 책 정보

| 항목 | 내용 |
|------|------|
| 제목 | 바이브코딩 항해일지 – AI와 함께한 30일간의 프로젝트 |
| 저자 | 동준상 (넥스트플랫폼) |
| 출판사 | 에이콘출판 |
| 출간 | 2026년 4월 |

## 링크

- [예스24에서 구매](https://www.yes24.com/product/goods/186936120)
- [교보문고에서 구매](https://product.kyobobook.co.kr/detail/S000219726261)
- [GitHub 예제 코드 모음](https://nextplatform.net/book-the-vibe-coding-log-a-30-day-voyage-github-repos/)
- [책 소개 원문 (넥스트플랫폼)](https://nextplatform.net/book-the-vibe-coding-log-a-30-day-voyage/)

## 프로젝트 구조

```
book_20260526/
├── index.html      # 메인 페이지
├── vibe_book.PNG   # 히어로 배너 이미지
├── css/
│   └── style.css   # 스타일 (항해 테마, 반응형)
├── js/
│   └── main.js     # 스무스 스크롤, 모바일 메뉴
└── README.md
```

## 로컬에서 실행

빌드 도구 없이 브라우저에서 바로 열 수 있습니다.

1. `index.html` 파일을 더블클릭하여 브라우저에서 열기  
2. 또는 VS Code / Cursor의 **Live Server** 확장으로 실행

```bash
# Python이 설치되어 있다면 간단한 로컬 서버도 가능합니다
python -m http.server 8080
# 브라우저에서 http://localhost:8080 접속
```

## 페이지 구성

- **Hero** – 책 배너 이미지, 부제, 구매/로드맵 CTA
- **소개** – 책 개요 및 저자 정보
- **핵심 가치** – AI 바이브코딩, 30제, GitHub 소스, 5단계 로드맵
- **독자층** – 중·고등학생, 대학생, 실무자/교사
- **5부 로드맵** – 30일 프로젝트 단계별 안내
- **대표 예제** – 6개 프로젝트 미리보기
- **CTA** – 예스24, 교보문고, GitHub 예제 링크

## 기술 스택

- HTML5 (시맨틱 마크업)
- CSS3 (CSS 변수, Flexbox/Grid, 반응형)
- Vanilla JavaScript (ES5 호환)

## GitHub Pages 배포

1. 이 폴더를 GitHub 리포지토리에 push
2. **Settings → Pages**에서 Source를 `main` 브랜치, `/ (root)`로 설정
3. 배포된 URL에서 `index.html`이 자동으로 표시됩니다

## 라이선스

책 콘텐츠 및 이미지 저작권은 저자·출판사에 있습니다. 이 웹페이지 소스는 학습·소개 목적으로 사용합니다.
