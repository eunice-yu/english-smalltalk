# Daily English Small Talk — 정적 사이트 패키지

2026-10-22 ~ 2026-12-17, 총 57개 레슨 (mp3 57개, 텍스트 53개).
처음 4일(10/22~25)은 음성만 있고 텍스트 없음.

## 구성
- `index.html` — 레슨 목록·검색·음성 재생·스크립트·연습 질문 (단일 페이지)
- `lessons.json` — 레슨 데이터 (날짜, 제목, 오늘의 표현, 본문, 질문)
- `audio/` — mp3 57개 (약 72MB)

빌드 도구 없음. 폴더 통째로 정적 호스팅에 올리면 끝.

## 올리는 방법 (호스팅별)
- **GitHub Pages / Vercel / Netlify**: 이 폴더를 저장소에 넣고 배포. Vercel·Netlify는 폴더 드래그&드롭 배포도 가능. 커스텀 도메인은 각 서비스 설정에서 연결.
- **VPS/개인 서버 (nginx)**: 폴더를 웹 루트(예: `/var/www/smalltalk`)에 복사하고 server block의 root를 그 폴더로 지정. mp3는 nginx가 그대로 서빙.
- **AWS S3 + CloudFront**: 버킷에 폴더 업로드, 정적 웹사이트 호스팅 활성화. 도메인은 Route 53 + CloudFront 연결.

## 새 레슨 추가
`audio/`에 mp3를 넣고 `lessons.json` 맨 앞에 항목 하나 추가하면 목록에 바로 나타남.
