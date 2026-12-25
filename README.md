# 소망교회 주간 식단 (somang-menu)

**공개 정적 페이지** — 폰에서 열면 **오늘 날짜** 기준으로 이번 주 식단을 보여줍니다.
GitHub Pages에서 24/7 동작하며, PC 서버가 켜져 있지 않아도 됩니다.

- 공개 URL: `https://wonspapaopenclaw.github.io/somang-menu/`
- 소스: `index.html` + `app.js`가 `data/menu.json`을 읽어 오늘(Asia/Seoul) 식단을 표시

## 메뉴 등록 (Hermes가 담당)

주간 식단표 **이미지**를 Hermes에 넘기면 아래 흐름으로 페이지가 갱신됩니다.
OCR은 **PC의 LM Studio**(`localhost:1234`)에서, 배포는 **GitHub Actions**에서 수행합니다.

```
[Hermes: 이미지 OCR] ──▶ data/menu.json ──push──▶ [GitHub Actions] ──▶ [GitHub Pages]
   (tools/publish.py)        (정적 사이트 데이터)      (자동 배포)        (공개 URL 갱신)
```

### 사용법
PC에서 (LM Studio 켜진 상태):
```bash
cd somang-menu
python tools/publish.py <이미지경로> --monday YYYY-MM-DD [--model ID] --push
```
- `--monday`: 식단표에 찍힌 **그 주차의 실제 월요일** (예: 12/28~1/3 주차 → `2026-12-28`). 연도 넘김 자동 처리.
- `--push` 없이 실행하면 `data/menu.json`만 쓰고, 확인 후 `--push`로 배포합니다.
- OCR은 카테고리 라벨(국/찌개·찬·후식)을 제외하고 **메뉴 이름만** 추출합니다.

`data/menu.json`이 push되면 `main` 워크플로가 Pages로 자동 배포되어 공개 페이지가 즉시 갱신됩니다.

## 데이터 구조 (`data/menu.json`)
```json
{
  "week_monday": "2026-12-28",
  "updated": "2026-12-25 10:30",
  "days": [
    {"date":"2026-12-28","day_label":"12/28 (월)",
     "breakfast":"소고기무국 / 쌀밥 / 두부조림",
     "lunch":"...","dinner":"...","notes":"간편식: ..."}
  ]
}
```

## 파일
```
somang-menu/
├── index.html                 # 공개 페이지 (오늘 식단 + 요일 탭)
├── app.js                     # menu.json 로드·오늘 날짜 표시
├── style.css                  # 소망교회 그린 테마 (somang-worship과 동일)
├── data/menu.json            # OCR 결과 (Hermes가 갱신)
├── tools/ocr_menu.py          # LM Studio 비전 OCR (주간 식단표)
├── tools/publish.py           # 이미지 → menu.json → git push
└── .github/workflows/deploy-pages.yml   # GitHub Actions 자동 배포
```
