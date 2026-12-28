# real-superdeal-data

토스 미니앱 **《진짜 초특가》**(`real-superdeal`)가 실시간으로 읽는 공개 데이터 저장소예요.

- `deals.json` — 오늘의 가격 역전딜 데이터 (앱의 탭 1·탭 2가 그대로 사용)
- `deals/*.jpg` — 딜 카드 상품 썸네일 (360×360)

## 앱이 읽는 주소

- JSON: `https://raw.githubusercontent.com/yusin8192/real-superdeal-data/main/deals.json`
- 이미지: `https://raw.githubusercontent.com/yusin8192/real-superdeal-data/main/deals/<파일명>`

앱은 열릴 때마다 `deals.json`을 다시 불러오고, 백그라운드에서 돌아올 때도 60초 쿨다운으로 재조회해요.
새 딜을 추가할 때는 `deals.json`의 `deals` 배열에 항목을 넣고 이미지를 `deals/`에 올린 뒤 `main` 브랜치에 커밋·푸시하면 돼요.
(`deals.json`의 `image`는 `deals/파일명.jpg` 같은 상대 경로 또는 `https://...` 절대 주소 모두 지원)

## 갱신 일정

매일 09:00 · 12:00 · 15:00 · 19:00 (Asia/Seoul)
