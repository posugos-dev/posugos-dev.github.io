매출 한눈 대시보드 — 오프라인 HTML 대시보드 1호 (2026-12-29)
============================================================

■ 무엇인가
- 파일 1개(index.html)로 된 오프라인 HTML 대시보드 시제품이다.
- 인터넷·CDN·외부 전송 0. 브라우저 안에서만 계산한다.
- 처음 열면 가상의 샘플 숫자 40줄(채널 4개 × 10일)이 그려진다.

■ 쓰는 법
1) index.html 파일을 브라우저(크롬·엣지·삼성 인터넷 등)로 연다.
2) 「CSV 파일 고르기」 버튼을 누르거나, CSV 파일을 그 칸에 끌어다 놓는다.
3) 브라우저 안에서 바로 다시 계산된다. 「샘플으로 되돌리기」를 누르면 처음 화면.
4) 함께 있는 예시_CSV.csv 로 먼저 시험해 봐도 된다.

■ CSV 형식 (첫 줄은 머리글)
  날짜,채널,목표,매출,주문수
  2026-12-19,온라인샵,300000,342000,11

- 날짜: 2026-12-19 / 2026/12/19 / 2026.12.19 모두 된다.
- 채널: 글자 아무거나(같은 이름끼리 합쳐진다).
- 목표·매출: 숫자. 쉼표(1,200)는 있어도 된다.
- 주문수: 있어도 되고 없어도 된다(없으면 어제→오늘 비교만 빠진다).
- 같은 날짜·채널 줄이 여러 개면 더해진다.
- 엑셀에서 저장한 CSV(UTF-8 또는 EUC-KR/CP949)를 알아서 읽는다.

■ 화면 규칙 (설계 기준)
- 문제 중심 색: 평소엔 차분한 회색, 목표 미달·급락·끊김에만 주황 + 바로 옆에 다음 행동 1줄.
- 정직한 숫자: 어제 1건 → 오늘 0건은 「1→0」 그대로 적는다. −100%처럼 과장하지 않는다.
- 360px 안드로이드 폰에서 가로 넘침 0, 넓은 화면(PC)에서는 열이 늘어난다.
- 외부 통신 0: CSP로 연결 자체를 막아 두었다(default-src 'none', connect-src 'none').

■ 라이선스 고지 (MIT)
화면 설계 기준을 참고한 원본:
  dashboard-design-skill — https://github.com/abdiraimov-otabek/dashboard-design-skill
  Copyright (c) 2026 Otabek Abdiraimov
  MIT License

MIT License

Copyright (c) 2026 Otabek Abdiraimov

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
