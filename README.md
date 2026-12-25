# 주말숙소노트 — 번호 카탈로그 허브

주말숙소노트(@weekend.staylog) 인스타그램 프로필에 고정으로 박아 두는 숙소 번호 카탈로그 페이지입니다.

- **고정 주소 (절대 바꾸지 않음)**: https://legendshine86-crypto.github.io/weekend-staylog/
- 번호 딥링크: `https://legendshine86-crypto.github.io/weekend-staylog/#01` (1번 숙소로 바로 필터됨)
- 호스팅: GitHub Pages (public 저장소 `legendshine86-crypto/weekend-staylog`, `main` 브랜치 루트, 무료)

## 구조

| 파일 | 용도 |
|---|---|
| `index.html` | 허브 페이지 (검색·카드 렌더링·디자인 전부 여기) |
| `stays.json` | **숙소 데이터.** 새 숙소는 여기에 한 블록만 추가 |
| `images/01.jpg` | 01번 대표 썸네일 (AI 연출 이미지, 900×1125 JPEG) |
| `.nojekyll` | GitHub Pages Jekyll 처리 생략 |

## 새 숙소 추가하는 법 (초간단 3단계)

1. **사진 넣기**: 다음 번호 파일명으로 `images/`에 추가 (예: `images/02.jpg`, 900×1125 권장, 300KB 이하)
2. **`stays.json`에 한 블록 추가** — 배열 맨 끝에 아래 블록을 복사해 값만 바꿉니다.

```json
{
  "no": "02",
  "name": "숙소 이름",
  "region": "지역 · 도시",
  "location_note": "주변 한 줄 (예: 해변 도보 5분)",
  "summary": "카드에 보일 1줄 핵심 요약",
  "stay_date": "12/28(일) 체크인 · 1박 기준",
  "price": "객실명 00,000원 · 객실명 00,000원",
  "price_items": ["객실명 00,000원", "객실명 00,000원"],
  "price_note": "할인·세금 포함 여부",
  "checked_at": "2026.12.26 10시 확인",
  "price_disclaimer": "날짜·잔여 객실에 따라 달라질 수 있어요",
  "caution": "환불 조건 주의 한 줄 (없으면 빈 문자열 \"\")",
  "link": "https://... 제휴/예약 링크",
  "image": "images/02.jpg",
  "image_alt": "사진 설명 (AI 연출 이미지)",
  "image_pos": "50% 20%",
  "image_note": "AI 연출 이미지 · 실제 객실과 다를 수 있어요",
  "keywords": ["지역", "숙소명", "검색어"]
}
```

> `price_items`는 선택 항목이에요. 넣으면 객실별 가격이 줄바꿈 단위로 깔끔하게 표시되고, 없으면 `price` 한 줄로 표시됩니다.

3. **반영 (택1)**

   - **GitHub 웹 업로드 (현재 바로 되는 방법)** — https://github.com/legendshine86-crypto/weekend-staylog/upload/main 에서 수정한 `stays.json`(과 새 `images/NN.jpg`는 `/upload/main/images`)을 드래그해 업로드 → Commit changes. 30초~1분 안에 자동 반영됩니다.
   - **git push (Pickle GitHub 연결에 이 저장소가 추가된 뒤)** —

     ```bash
     cd /workspace/projects/weekend-staylog
     git add -A && git commit -m "add stay 02" && git push
     ```

   (번호 배지·검색 칩·딥링크는 자동으로 생깁니다. 파일 업로드 경로는 GitHub 웹 UI 제한으로 `git push`가 403이 날 때의 정식 우회 경로입니다.)

## 꼭 지킬 것

- **프로필 링크(주소)는 이 주소 그대로 고정** — 바꾸지 않습니다. 숙소가 늘어나도 `stays.json`만 고칩니다.
- **쿠팡 파트너스 단축 링크가 발급되면** 해당 숙소의 `"link"` 값만 교체하면 됩니다. (현재 01번은 쿠팡트래블 원본 상품 URL)
- 링크 버튼에는 항상 `rel="noopener noreferrer sponsored"`가 붙습니다 (`index.html`에 내장).
- 상단·하단 대가성 고지 문구는 고정입니다. 지우지 마세요.
- 사진은 직접 촬영/제공받은 실제 숙소 사진이 아니면 반드시 `image_note`에 `AI 연출 이미지` 문구를 유지합니다.

## 삭제·수정

- 숙소 삭제: `stays.json`에서 해당 블록을 지우고 반영(위 3번). (번호는 재사용하지 말고 그대로 비워 두는 것을 권장 — DM으로 이미 안내한 번호가 다른 숙소를 가리키면 안 됨)
- 가격 변경: 해당 블록의 `price`·`price_items`·`stay_date`·`checked_at`만 바꾸고 반영.
