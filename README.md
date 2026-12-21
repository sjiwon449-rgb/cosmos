# 테라-II 2차 선발 탐사대 탑승 절차

학교 축제 귀신의 집 부스 홍보·사전 접수용 정적 사이트. 흐름: 지원 공고 → 동의서·설문 → 대원 등록(콜사인) → 심사 대기 → 선정 통보(탑승권 조회 메뉴 열림). 서버 없이 `index.html` 하나로 동작하며, 작성 내용은 방문자 브라우저(localStorage)에만 저장된다.

## 부스 운영 전에 바꿀 값 (`index.html` 맨 아래 스크립트 첫 줄)
- `SELECT_DELAY_SEC` — 지원서 제출 후 '선정' 통보까지 걸리는 시간(초, 기본 30)
- `STAFF_CODE` — 진행 요원 탑승 확인 코드 (기본 `1428`)
- `ARCHIVE_FREQ` — 기록 열람 주파수 (기본 `142.8`)
- `LOST_AFTER_MIN` — 탑승 확인 후 '교신 두절'로 바뀌는 시간(분)

## 테스트용 초기화
주소 뒤에 `#reset`을 붙여 열면 그 기기의 기록이 지워지고 처음부터 다시 시작한다.
https://sjiwon449-rgb.github.io/cosmos/#reset

## 배포
Settings → Pages → Source: Deploy from a branch → Branch `main` / `(root)` → Save
주소: https://sjiwon449-rgb.github.io/cosmos/
