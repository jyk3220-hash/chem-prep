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

## 완료: Batch 2 = Ch.9~13 (61문항, id 1058~1118, label C9-1~C13-18)

| 장 | 제목 | PDF | 문항 | id |
|---|---|---|---|---|
| 9 | Numerical Methods | p.23–25 | 5 | 1058–1062 |
| 10 | Probability and Statistics | p.26–32 | 24 | 1063–1086 |
| 11 | Fluid Properties | p.33–34 | 7 | 1087–1093 |
| 12 | Fluid Statics | p.35–38 | 7 | 1094–1100 |
| 13 | Fluid Dynamics | p.39–45 | 18 | 1101–1118 |

## 완료: Batch 3 = Ch.14~20 (82문항, id 1119~1200, label C14-1~C20-16)

| 장 | 제목 | PDF | 문항 | id | 영역 |
|---|---|---|---|---|---|
| 14 | Fluid Measurement and Similitude | p.46–49 | 8 | 1119–1126 | fluids |
| 15 | Compressible Fluid Dynamics | p.50–51 | 6 | 1127–1132 | fluids |
| 16 | Fluid Machines | p.52–54 | 6 | 1133–1138 | fluids |
| 17 | Properties of Substances | p.55–59 | 12 | 1139–1150 | thermo |
| 18 | Laws of Thermodynamics | p.60–66 | 18 | 1151–1168 | thermo |
| 19 | Power Cycles and Entropy | p.67–71 | 16 | 1169–1184 | thermo |
| 20 | Mixtures of Gases, Vapors, and Liquids | p.72–77 | 16 | 1185–1200 | thermo |

전 문항: 영문 지문 + 4지선다 + 단계별 해설(approach/steps/trapNote/calcTip) + FE Handbook 10.6 참조 + 한글 지문 + 용어.
정답은 `data/pp_answer_key.json`(PDF SOLUTIONS의 `The answer is (X)`)와 대조 완료 — **200/200 일치**.
도표 4개 크롭(Batch 3): `assets/pp_c16_q01`(송풍기·수주 마노미터), `pp_c17_q11`(p–v 상태선도),
`pp_c17_q12`(3차원 상평형도), `pp_c19_q11`(터빈 입·출구). Batch 2의 13개와 합쳐 총 17개.

## 다음 배치

**Batch 4 = Ch.21~27 (PDF p.78~106, 92문항)** — Chemistry + Combustion + Heat Transfer

| 장 | 제목 | PDF | 문항 | 영역 |
|---|---|---|---|---|
| 21 | Inorganic Chemistry | p.78–82 | 18 | chem |
| 22 | Combustion | p.83–88 | 15 | thermo |
| 23 | Organic Chemistry | p.89–90 | 5 | chem |
| 24 | Biochemistry | p.91–92 | 9 | chem |
| 25 | Conduction | p.93–98 | 13 | heat |
| 26 | Convection | p.99–103 | 12 | heat |
| 27 | Radiation | p.104–106 | 10 | heat |

작업 순서:
1. `data/pp_c21.py` … 모듈 추가 (pp_c13.py와 같은 형식: Q / HB / TRAP / CALC / KO)
2. `data/pp_build.py`의 import·CHAPTER_MODULES에 추가
3. `data/pp_answer_key.json`에 장별 정답 추가
4. `python3 data/build_data.py && python3 data/pp_build.py && python3 verify_extract.py && python3 test_app.py`
   (verify는 "부분 추출 금지" 규칙을 검사하므로 장 경계에서 끊어야 통과)
   (`test_app.py`는 열린 장 수를 검사합니다 — Batch 4 후 `nch != 27`으로 올려야 합니다)
5. index.html·questions.js·assets를 `../chem-prep-repo`로 복사 → commit → push → Pages 200 확인

## 알려진 특이사항

* Ch.8 Q11: PDF 지문은 `0.11t`인데 PPI 해설·정답(6.6 m)은 `0.011t` 기준. 지문은 그대로 두고 해설에 각주로 명시.
* Ch.10 Q18·Q24: 지면의 표를 HTML `<table class="tbl">`로 옮김(스캔 크롭 대신). 표 안의 수식은 KaTeX.
* Ch.11 Q2: 원서 지문의 오식 `stationary oily`는 `stationary oil`로 고쳤습니다.
* Ch.12 Q4·Q6: 처음 읽을 때 정답을 (C)·(B)로 잘못 볼 수 있으나, SOLUTIONS면 확인 결과 (B) 13 kPa·(D) 91 kN입니다.
* Ch.16 Q6: 지문은 비조도 `1 mm`인데 PPI 해설은 상용강관의 `0.0002 ft`를 씁니다. 어느 쪽이든 Moody 계수 0.032~0.034로
  정답 (D) 11,000 hp가 유지되므로 지문은 원문대로 두고 해설에 각주로 명시.
* Ch.18 Q4·Q17: 지면의 조건표·(V, p) 표를 `<table class="tbl">`로 옮김. Q17은 사다리꼴 적분으로 17 MJ.
* Ch.18 Q6: 압축비 "4:1"은 압력비가 아니라 체적비입니다(원서 해설도 체적비 기준).
* Ch.20 Q7·Q14: 습공기선도 판독값(0.016, 0.0135→28%)을 정답으로 사용.
* Ch.28 Transport Phenomena는 편집자 안내면(문항 0). 558문항 합계에 영향 없음.
* 장별 문항 수는 각 장 마지막 SOLUTIONS 면의 최대 문항 번호로 확인.
