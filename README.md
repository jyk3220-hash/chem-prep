# ChemPrep — FE / PE Chemical 문제은행

FE Chemical **2020 NCEES Practice Exam 100문항**을 단계별 해설·핸드북 참조·한글 보조와 함께 푸는 모바일 우선 웹앱입니다.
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
| **📘 과목별 풀기** (`study`) | 14개 영역 필터 · 진행률/정답률 · 즉시 채점 · ①접근 전략 ②핸드북 참조 ③풀이 단계 ④함정 포인트(+계산기 팁) · 문제별 메모 자동 저장 |
| **⏱ 모의고사** (`exam`) | 25/50/100문항, 100문항은 **1부–휴식–2부**(상태 저장) · 미니 타이머 · 번호판 바텀시트(전체/미응답/응답/깃발) · 플래그 · 14영역 점수표 |
| **🔁 오답·복습** (`review`) | 오답·깃발·북마크 자동 수집 · SM-2 간격반복(`❌ 모름` 10분 뒤 / `⭕ 앎` 1→6→×EF) · 틀린 이유 1탭 태그 · 되돌리기 스낵바 1회 |
| **📐 공식·단위** (`ref`) | `[단위변환]` psia/psig·atm·bar, Btu/kJ/kcal, 유량·점도·온도 · `[공식·개념 요약]` 14개 영역 1분 요약 카드 + 영문 용어 사전(검색) |

## 데이터 스키마 (`questions.js`)

```jsonc
{
  "meta":   { "exam": "FE", "edition": "2020 NCEES Practice Exam", "handbook": "FE Reference Handbook 10.6" },
  "topics": [ …17 NCEES 지식영역… ],
  "filters":[ …14개 학습 영역(17개 지식영역을 묶음)… ],
  "concepts":{ "math": { "name", "principles[]", "formulas[]", "quantities[]" }, … },
  "questions": [{
    "id": 1, "exam": "FE", "source": "2020 NCEES", "topic": "Mathematics",
    "type": "mcq",                  // mcq | multi | numeric | match | plot
    "q": "…HTML + $TeX$…", "options": ["…"], "ans": "A",
    "handbookRef": { "section": "Mathematics", "keyword": "Straight Line", "page": 37 },
    "explanation": {
      "approach": "① 접근 전략 (한 줄)",
      "steps": [{ "title": "…", "formula": "$$…$$", "note": "…HTML…" }],
      "trapNote": "④ 함정 포인트",
      "calcTip": "🧮 계산기 팁 (선택)"
    },
    "stemKo": "한글 해석", "keyTerms": [{ "en": "line", "ko": "직선" }],
    "givenFind": { "given": "…", "find": "…" },
    "img": "assets/q05.png", "detail": "전체 풀이(마크다운+TeX)"
  }]
}
```

* `numeric` 정답은 `{ "value": 714.5, "tolerance": 0.0028, "display": "714–715 lb" }` (허용오차 = 상대비).
* `match` 정답은 `{ "행 라벨": ["보기 라벨", …] }`, `plot`은 `plot.frame` 안의 정규화 좌표로 클릭 채점.
* 금액(`$5,031`)은 `&#36;` 엔티티로 저장돼 KaTeX 수식과 충돌하지 않습니다.

## 재생성 · 검증

```bash
python3 data/build_data.py     # data/b1..b10 + meta + ko + concepts → questions.js/json
python3 verify_extract.py      # 100문항·스키마·이미지·LaTeX·NCEES 정답표 대조 + 핸드북 페이지 확인
python3 test_app.py            # Playwright 360×640 / 390×844 / 1280×800 E2E
```

* `verify_extract.py`는 PDF 60쪽의 **공식 정답표를 직접 파싱**해 앱의 `ans`와 대조합니다.
* `test_app.py`는 `LD_LIBRARY_PATH`용 라이브러리를 `../_browser_libs`에서 찾습니다(이 컨테이너의 chromium 의존성).

## 데이터 출처

* 문제·정답·풀이: NCEES *FE Chemical Practice Exam* (2020) — 개인 학습용
* 핸드북 참조(`handbookRef`): NCEES *FE Reference Handbook 10.6* (섹션·키워드·인쇄면수)
