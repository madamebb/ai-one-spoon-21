# AI 한 스푼 챌린지 — 참가 신청 페이지

2027년 1월 1일 ~ 1월 21일, 21일 연속 창작 챌린지의 모바일 우선 신청 랜딩 페이지입니다.
포스터 이미지를 누르거나 `참가 신청하기` 버튼을 누르면 Google Form 신청서가 새 창에서 열립니다.

- 신청서(공개 링크): https://docs.google.com/forms/d/e/1FAIpQLSeZD-WeNyNqBcTQ44B04dh4JzU0fdBFLOXH_VuyKmG6iwb5Zg/viewform
- 신청서 편집: https://docs.google.com/forms/d/1CxgI85GLsV2iCFij_rGrL7Dj_7urNyXCbF1Jc0XhyOU/edit
- 배포 주소: https://madamebb.github.io/ai-one-spoon-21/

## 구성

- `index.html` — 단일 페이지 (HTML/CSS/JS 인라인, 의존성 없음)
- `poster.png` — 포스터 이미지 (895×1120)
- `preview-mobile.png`, `preview-desktop.png` — 배포본 미리보기

## 수정 안내

- Google Form 주소가 바뀌면 `index.html`의 `poster-link`와 `cta` 링크 두 곳을 함께 바꿔 주세요.
- 계좌번호는 `#copy-account` 버튼의 `data-copy`와 본문 두 곳에 있습니다.
