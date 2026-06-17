# 사립유치원 현금출납부 목별 검토 도구

현금출납부 Excel 파일과 사립유치원 예·결산 지침 HWPX 파일을 브라우저에서 읽어, 제목 기준으로 목 부적정 의심 항목을 선별하는 무료 정적 웹사이트입니다.

## 주요 기능

- 현금출납부 `.xlsx` 파일 업로드
- 예·결산 지침 `.hwpx` 파일 업로드 및 텍스트 추출 상태 확인
- 제목, 적요, 세부항목명, 원가비목 기반 의심 항목 자동 분류
- `목 부적정 의심`, `추가 확인 필요`, `과목경정·반납 확인` 구분
- 결과표 화면 조회
- 검토결과 `.xlsx` 및 `.csv` 다운로드

## 중요한 한계

이 도구는 AI 판단 도구가 아니라 규칙 기반 1차 선별 도구입니다.

- 제목만 보고 판단하므로 확정 지적 자료로 사용하면 안 됩니다.
- 품의서, 지출결의서, 거래명세서, 계약서, 검수조서 등 증빙 확인이 필요합니다.
- 유치원별 현금출납부 열 이름이 다르면 자동 탐색 정확도가 낮아질 수 있습니다.
- 지침 HWPX 파일은 텍스트 추출 여부 확인용으로 사용하며, 실제 분류 규칙은 `rules.js`에 내장되어 있습니다.

## 파일 구성

```text
index.html   : 웹 화면
styles.css   : 화면 디자인
rules.js     : 목별 검토 규칙
app.js       : 파일 읽기, 검토 실행, 결과 다운로드 로직
README.md    : 사용 및 배포 안내
```

## 로컬 실행 방법

별도 설치 없이 `index.html` 파일을 브라우저에서 열어도 됩니다.
다만 일부 브라우저 보안 정책 때문에 로컬 파일 실행이 제한되면 아래 방법을 사용하세요.

```bash
python -m http.server 8000
```

브라우저에서 다음 주소를 엽니다.

```text
http://localhost:8000
```

## GitHub + Cloudflare Pages 배포 방법

1. GitHub에서 새 Repository를 만듭니다.
2. 이 폴더 안의 파일 전체를 Repository 루트에 업로드합니다.
3. Cloudflare 대시보드에서 Workers & Pages 또는 Pages 메뉴로 이동합니다.
4. Create application → Pages → Connect to Git을 선택합니다.
5. GitHub Repository를 연결합니다.
6. 빌드 설정은 다음과 같이 둡니다.
   - Framework preset: None 또는 Static HTML
   - Build command: 비워둠
   - Build output directory: `/` 또는 비워둠
7. Deploy를 누릅니다.
8. 이후 GitHub에 코드를 push하면 Cloudflare Pages가 자동으로 재배포합니다.

## 보안 메모

- 업로드한 현금출납부와 지침 파일은 서버로 전송하지 않고 브라우저 안에서 처리합니다.
- 현재 배포본은 SheetJS와 JSZip을 CDN에서 불러옵니다.
- 내부 업무망 또는 보안이 중요한 환경에서는 두 라이브러리를 내려받아 프로젝트 폴더에 포함하고, `index.html`의 CDN 주소를 로컬 파일 경로로 바꾸는 방식을 권장합니다.

## 규칙 수정 방법

`rules.js`의 `AUDIT_RULES` 배열을 수정하면 됩니다.

예시:

```js
{
  id: "example_rule",
  type: "expense",
  expected: "권장 목",
  severity: "check",
  keywords: ["제목에 포함될 단어"],
  currentNegative: ["현재 목에 포함되면 의심할 단어"],
  opinion: "검토 의견"
}
```

`severity` 값은 다음 중 하나를 사용합니다.

- `warn`: 목 부적정 의심
- `check`: 추가 확인 필요
- `adjust`: 과목경정·반납 확인
