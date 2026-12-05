# STRUCTURE · solenoon-sample (v0.1 · 원페이지 · Monthly Notice)

```
solenoon-sample/
├─ index.html                   단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml                name = solenoon-sample → solenoon-sample.lgt3232.workers.dev
├─ .assetsignore                img/ · _old/ · 문서 · _deploy 배포 제외
├─ sn-dmserif-v01.woff2         영문 세리프(DM Serif Display · 라틴만)
├─ sn-dmserif-italic-v01.woff2  영문 이탤릭
├─ sn-pretendard-v01.woff2      본문 · 한글(Pretendard 300–700)
├─ sn-hero.webp                 히어로(img #89 · 1:1)
├─ sn-l1–6.webp                 Looks(#12 · #20 · #85 · #74 · #60 · #13 · 4:5)
├─ sn-door.webp                 매장 문(#35 · 4:5)
├─ og-solenoon.jpg · favicon.png
├─ img/                         원본 127장 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서
헤더(+ `.snav`) → 히어로(이달 Booking open + 사진 · 900 이상 세로 SOLENOON) → `#design`(띠) → `#looks`(3×2 · 모바일 2열) → `#menu`(띠 · 목차 4묶음 · 점선 리더) → `#booking`(버튼 3 + 안내 3) → `#visit`(띠 · 문 사진 + 정보 5줄 + 지도) → 푸터 + `.quick`.

## 규칙
- 색: 종이 #F5F3EE · 띠 #E9EDE8 · 먹색 #1E1E1C · 보조 #5B5B57 · 선 #DCD9D1 · 회녹 #4E5E55(포인트 글자 · 메인 버튼 · 하단 바 첫 칸).
- 이달 이름: Intl(en-US · Asia/Seoul · month long) · 실패 시 「Monthly」.
- 숫자 lining + 가격 tabular · `p:not([class])`(R-62/64) · 헤더 불투명(R-61) · 앵커 112/78(R-60) · `.snav`(R-59) · `is-in`(R-57) · R-25 앵커(R-68) · 메뉴 nowrap · 899.98(R-70) · 시간 nw(R-74) · 지도 좌표(R-75) · 「네이버 플레이스」(R-77 · R-79) · 모서리 2px.
- 나타나기: 902디자인 방식(화면에 들어온 것만 · 스크롤로 지나친 것 켜기 · 다 켜지면 감시 해제 · 인쇄 땐 전부) · 리빌 안 absolute 없음(세로 워드마크는 리빌 밖).

## 링크
- 문자 sms:01073605895(메인) · 전화 010-7360-5895 · 네이버 플레이스 1169510955 · 인스타 @solenoon._
