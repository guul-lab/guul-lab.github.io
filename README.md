# 꿀템연구소 · 번호별 꿀템 링크 허브

인스타그램 `@ggul.lab1`(꿀템연구소) 프로필 링크용 정적 페이지입니다.
릴스에 나온 번호(`[001]`, `[002]` …)를 누르면 알리익스프레스 제휴 링크로 바로 이동합니다.

- 공개 주소: https://guul-lab.github.io/
- 저장소: https://github.com/guul-lab/guul-lab.github.io

## 새 상품 추가하는 법 (매일 새벽 릴스 루틴)

1. 상품 대표 사진을 정사각형으로 잘라 `assets/{번호}.jpg` 로 저장합니다. (권장 480×480, JPEG 품질 84, 50KB 이내)
2. `products.json`의 `items` 배열 **맨 앞**에 한 항목을 추가합니다.

```json
{
  "no": "002",
  "title": "상품명",
  "info": "가격 · 배송 · 판매량 한 줄",
  "url": "https://s.click.aliexpress.com/e/...",
  "img": "assets/002.jpg"
}
```

3. `updated` 값을 오늘 날짜로 바꾸고 커밋·푸시합니다.

```bash
git add -A && git commit -m "add [002] 상품명" && git push
```

푸시 후 1~2분이면 https://guul-lab.github.io/ 에 자동 반영됩니다(별도 빌드 없음, `main` 브랜치 루트 그대로 서빙).

## 파일 구조

| 파일 | 역할 |
|---|---|
| `index.html` | 화면 (검색 필터 포함, 상품 목록은 `products.json`에서 읽음) |
| `products.json` | 상품 데이터 (여기만 고치면 됨) |
| `assets/{번호}.jpg` | 상품 썸네일 |
| `.nojekyll` | GitHub Pages가 Jekyll 없이 그대로 서빙하도록 함 |

## 참고
- 링크에는 `rel="nofollow sponsored noopener"`가 붙어 있고 새 탭으로 열립니다.
- 하단에 알리익스프레스 어필리에이트 고지 문구가 들어 있습니다.
