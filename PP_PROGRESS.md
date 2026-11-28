# PPI FE Chemical Practice Problems — 배치 진행 상황

## 완료: Batch 1 = Ch.1~8 (57문항, id 1001~1057, label C1-1~C8-11)

| 장 | 제목 | PDF | 문항 | id |
|---|---|---|---|---|
| 1 | Units | p.1 | 3 | 1001–1003 |
| 2 | Algebra | p.2–3 | 5 | 1004–1008 |
| 3 | Vectors | p.4–5 | 6 | 1009–1014 |
| 4 | Analytic Geometry | p.6–8 | 11 | 1015–1025 |
| 5 | Trigonometry | p.9–10 | 5 | 1026–1030 |
| 6 | Linear Algebra | p.11–12 | 3 | 1031–1033 |
| 7 | Calculus | p.13–17 | 13 | 1034–1046 |
| 8 | Differential Equations | p.18–22 | 11 | 1047–1057 |

전 문항: 영문 지문 + 4지선다 + 단계별 해설(approach/steps/trapNote/calcTip) + FE Handbook 10.6 참조 + 한글 지문 + 용어.
정답은 `data/pp_answer_key.json`(PDF SOLUTIONS의 `The answer is (X)`)와 대조 완료.
도표 6개 크롭: `assets/pp_c4_q05, pp_c5_q01, pp_c5_q02, pp_c5_q04, pp_c7_q06, pp_c8_q09`.

## 다음 배치

PDF p.23부터. `data/pp_meta.py`의 CH 표가 장별 페이지·문항 수의 기준.
Batch 2 후보: Ch.9~13 (수치해석 5 + 확률·통계 24 + 유체물성 7 + 유체정역학 7 + 유체동역학 18 = 61문항).

작업 순서:
1. `data/pp_c09.py` … 모듈 추가 (pp_c08.py와 같은 형식: Q / HB / TRAP / CALC / KO)
2. `data/pp_build.py`의 import·CHAPTER_MODULES에 추가
3. `data/pp_answer_key.json`에 장별 정답 추가
4. `python3 data/build_data.py && python3 data/pp_build.py && python3 verify_extract.py && python3 test_app.py`
   (verify는 "부분 추출 금지" 규칙을 검사하므로 장 경계에서 끊어야 통과)
5. index.html·questions.js·assets를 `../chem-prep-repo`로 복사 → commit → push → Pages 200 확인

## 알려진 특이사항

* Ch.8 Q11: PDF 지문은 `0.11t`인데 PPI 해설·정답(6.6 m)은 `0.011t` 기준. 지문은 그대로 두고 해설에 각주로 명시.
* Ch.28 Transport Phenomena는 편집자 안내면(문항 0). 558문항 합계에 영향 없음.
* 장별 문항 수는 각 장 마지막 SOLUTIONS 면의 최대 문항 번호로 확인.
