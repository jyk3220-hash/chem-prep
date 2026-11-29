# ChemPrep — FE / PE Chemical 문제은행

FE Chemical 두 개의 문제 팩을 한 앱에서 오갑니다.

| 팩 | 내용 | 상태 |
|---|---|---|
| **2020 공식 모의고사** (`fe-chemical-2020`) | NCEES *FE Chemical Practice Exam* 100문항 | 완료 |
| **PPI Chapters 1-54** (`fe-chemical-pp`) | PPI *FE Chemical Practice Problems* — 54장·558문항 중 **Ch.1~27 282문항** | 진행 중 (Batch 4) |

(PE Chemical 탭은 준비 중 상태로 자리만 잡아 두었습니다.)

## 실행

빌드 도구가 필요 없습니다. 정적 파일 3개만 있으면 됩니다.

```
index.html      앱 본체 (KaTeX CDN 사용)
questions.js    문제 데이터 (window.CHEM_DATA)
assets/*.png    도표·그래프 이미지 (PDF에서 잘라낸 것)
```

로컬 확인:

```bash
cd chem-prep && python3 -m http.server 8777
# 브라우저에서 http://127.0.0.1:8777/index.html
```

## 탭 구성

| 탭 | 내용 |
|---|---|
| **📘 과목별 풀기** (`study`) | **문제 팩 선택**(2020 / PPI) · PPI는 **장(Chapter) 필터**(Ch.1~27) · 14개 영역 필터 · 진행률/정답률 · 즉시 채점 · ①접근 전략 ②핸드북 참조 ③풀이 단계 ④함정 포인트(+계산기 팁) · 문제별 메모 자동 저장 |
| **⏱ 모의고사** (`exam`) | 25/50/100문항, 100문항은 **1부–휴식–2부**(상태 저장) · 미니 타이머 · 번호판 바텀시트(전체/미응답/응답/깃발) · 플래그 · 14영역 점수표 |
| **🔁 오답·복습** (`review`) | 오답·깃발·북마크 자동 수집 · SM-2 간격반복(`❌ 모름` 10분 뒤 / `⭕ 앎` 1→6→×EF) · 틀린 이유 1탭 태그 · 되돌리기 스낵바 1회 |
| **📐 공식·단위** (`ref`) | `[단위변환]` psia/psig·atm·bar, Btu/kJ/kcal, 유량·점도·온도 · `[공식·개념 요약]` 14개 영역 1분 요약 카드 + 영문 용어 사전(검색) |

## 데이터 스키마 (`questions.js`)

```jsonc
{
  "meta":   { "exam": "FE", "edition": "2020 NCEES Practice Exam", "handbook": "FE Reference Handbook 10.6",
              "packs": { "FE": [
                { "id": "fe-chemical-2020", "name": "2020 NCEES Practice Exam", "short": "2020 공식 모의고사", "live": true, "count": 100 },
                { "id": "fe-chemical-pp",   "name": "PPI Chapters 1-54", "short": "PPI Chapters 1-54", "live": true,
                  "count": 282, "problems": 558, "openChapters": [1, 27],
                  "chapters": [ { "ch": 1, "title": "Units", "pages": [1,1], "problems": 3,
                                  "filter": "math", "topic": "Mathematics", "open": true, "count": 3, "startId": 1001 }, …54개 ] }
              ] } },
  "questions": [{
    "id": 1001, "label": "C1-1",            // PPI 문항: 1001~ / 2020 문항: 1~100
    "pack": "fe-chemical-pp", "ch": 1, "n": 1, "chTitle": "Units",
    "exam": "FE", "source": "PPI PP Ch.1", "topic": "Mathematics",
    "type": "mcq",                  // mcq | multi | numeric | match | plot
    "q": "…HTML + $TeX$…", "options": ["…"], "ans": "A",
    "handbookRef": { "section": "Units and Conversion Factors", "keyword": "joule", "page": 3 },
    "explanation": {
      "approach": "① 접근 전략 (한 줄)",
      "steps": [{ "title": "…", "formula": "$$…$$", "note": "…HTML…" }],
      "trapNote": "④ 함정 포인트",
      "calcTip": "🧮 계산기 팁 (선택)"
    },
    "stemKo": "한글 해석", "keyTerms": [{ "en": "line", "ko": "직선" }],
    "givenFind": { "given": "…", "find": "…" },
    "img": "assets/pp_c4_q05.png", "detail": "전체 풀이(마크다운+TeX)"
  }]
}
```

* `pack` 필드가 없는 문항은 `fe-chemical-2020`으로 간주합니다(기존 진행 기록 호환).
* 진행 기록은 문항 `id`로만 저장되므로 **팩을 바꿔도 그대로 남습니다**(`localStorage` 키 `chemp-v2`, 활성 팩은 `S.pack`).
* 모의고사 탭은 항상 2020 공식 100문항으로 출제됩니다.

* `numeric` 정답은 `{ "value": 714.5, "tolerance": 0.0028, "display": "714–715 lb" }` (허용오차 = 상대비).
* `match` 정답은 `{ "행 라벨": ["보기 라벨", …] }`, `plot`은 `plot.frame` 안의 정규화 좌표로 클릭 채점.
* 금액(`$5,031`)은 `&#36;` 엔티티로 저장돼 KaTeX 수식과 충돌하지 않습니다.

## 재생성 · 검증

```bash
python3 data/build_data.py     # 2020 NCEES 100문항 → questions.json
python3 data/pp_build.py       # PPI Ch.1~27 282문항 병합 + 54장 맵(meta.packs) → questions.js/json, data/pp_chapters_map.json
python3 verify_extract.py      # 두 팩 스키마·이미지·LaTeX·정답 대조(+PP는 PDF 정답키와 대조)
python3 test_app.py            # Playwright 360×640 / 390×844 / 1280×800 E2E (+팩 전환·장 필터)
```

반드시 `build_data.py` 다음에 `pp_build.py`를 실행합니다(뒤가 앞의 결과에 병합).

* `verify_extract.py`는 2020 팩은 PDF 60쪽의 **공식 정답표를 직접 파싱**해 대조하고,
  PPI 팩은 `data/pp_answer_key.json`(장별 `The answer is (X)`)과 대조하며 54장 맵의 페이지·문항 수 합(558)도 검사합니다.
* `test_app.py`는 `LD_LIBRARY_PATH`용 라이브러리를 `../_browser_libs`에서 찾습니다(이 컨테이너의 chromium 의존성).

## PPI 54장 맵

* `data/pp_chapters_map.json` — 54장의 제목·PDF 페이지 범위·문항 수·14개 영역 매핑·열림 여부.
* `data/pp_meta.py` — 같은 표의 원본(빌드 입력). 문항 수는 각 장 마지막 SOLUTIONS 면의 최대 문항 번호로 확인했습니다.
* Batch 1 = **Ch.1~8 (57문항)**: Units / Algebra / Vectors / Analytic Geometry / Trigonometry / Linear Algebra / Calculus / Differential Equations.
* Batch 2 = **Ch.9~13 (61문항)**: Numerical Methods / Probability and Statistics / Fluid Properties / Fluid Statics / Fluid Dynamics (id 1058~1118).
* Batch 3 = **Ch.14~20 (82문항)**: Fluid Measurement and Similitude / Compressible Fluid Dynamics / Fluid Machines / Properties of Substances / Laws of Thermodynamics / Power Cycles and Entropy / Mixtures of Gases, Vapors, and Liquids (id 1119~1200).
* Batch 4 = **Ch.21~27 (82문항)**: Inorganic Chemistry / Combustion / Organic Chemistry / Biochemistry / Conduction / Convection / Radiation (id 1201~1282).
* 남은 276문항은 Ch.28(Transport Phenomena, 안내면 0문항)을 건너뛰고 Ch.29(Trusses)부터 Batch 5로 이어 붙입니다.

## 데이터 출처

* 문제·정답·풀이: NCEES *FE Chemical Practice Exam* (2020) — 개인 학습용
* 문제·정답·풀이: PPI *FE Chemical Practice Problems*, Chapters 1-54 (스캔 PDF 228쪽) — 개인 학습용
* 핸드북 참조(`handbookRef`): NCEES *FE Reference Handbook 10.6* (섹션·키워드·인쇄면수)
