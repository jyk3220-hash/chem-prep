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

## 완료: Batch 4 = Ch.21~27 (82문항, id 1201~1282, label C21-1~C27-10)

| 장 | 제목 | PDF | 문항 | id | 영역 |
|---|---|---|---|---|---|
| 21 | Inorganic Chemistry | p.78–82 | 18 | 1201–1218 | chem |
| 22 | Combustion | p.83–88 | 15 | 1219–1233 | thermo |
| 23 | Organic Chemistry | p.89–90 | 5 | 1234–1238 | chem |
| 24 | Biochemistry | p.91–92 | 9 | 1239–1247 | chem |
| 25 | Conduction | p.93–98 | 13 | 1248–1260 | heat |
| 26 | Convection | p.99–103 | 12 | 1261–1272 | heat |
| 27 | Radiation | p.104–106 | 10 | 1273–1282 | heat |

전 문항: 영문 지문 + 4지선다 + 단계별 해설(approach/steps/trapNote/calcTip) + FE Handbook 10.6 참조 + 한글 지문 + 용어.
정답은 `data/pp_answer_key.json`(PDF SOLUTIONS의 `The answer is (X)`)와 대조 완료 — **282/282 일치**.
도표 7개 크롭(Batch 4): `pp_c21_q17`(질량수지 흐름도), `pp_c25_q01`(복합벽: 유리섬유+백송),
`pp_c25_q03`(막계수 포함 복합벽), `pp_c25_q05`(2층 벽 단면), `pp_c25_q08`(A·B 2층 벽),
`pp_c25_q09`(단열 파이프 단면), `pp_c27_q02`(동심 원통 복사). Batch 1~3의 61개와 합쳐 assets/ 총 68개.

### Batch 4 작업 메모
* 지면의 표 3개는 HTML `<table class="tbl">`로 옮김: C22-12·C22-14(반응열·비열표), C25-13·C26-2·C26-11(물성치표).
* 구조식 보기(C23-5)는 이미지 대신 축약 구조식 + KaTeX로 표기(휴대폰에서 확대 없이 읽히도록).
* C26-9은 원서가 증기표의 $h_{fg}$(110°C, 2230 kJ/kg)를 지문에 주지 않아 해설에서 표값을 명시.
* C25-10·C25-12는 해설에 자기정정 문장이 들어가지 않도록 계산을 한 번에 정리(최종 24.8 min, 27.4 W).
* C26-11은 C25-13과 같은 데이터(원봉 직교유동)로, 두 장의 반복 출제를 그대로 유지.

## 다음 배치

**Batch 5 = Ch.29~35 (PDF p.108~138)** — Engineering Sciences (Trusses ~ Kinetics of Rotational Motion)

| 장 | 제목 | PDF | 문항 | 영역 |
|---|---|---|---|---|
| 29 | Trusses | p.108–111 | 6 | engsci |
| 30 | Pulleys, Cables, and Friction | p.112–114 | 6 | engsci |
| 31 | Centroids and Moments of Inertia | p.115–122 | 13 | engsci |
| 32 | Indeterminate Statics | p.123–124 | 4 | engsci |
| 33 | Kinematics | p.125–129 | 15 | engsci |
| 34 | Kinetics | p.130–134 | 10 | engsci |
| 35 | Kinetics of Rotational Motion | p.135–138 | 10 | engsci |

Ch.28 Transport Phenomena(p.107)는 편집자 안내면(0문항)이므로 건너뜁니다.

작업 순서:
1. `data/pp_c29.py` … 모듈 추가 (pp_c25.py와 같은 형식: Q / HB / TRAP / CALC / KO)
2. `data/pp_build.py`의 import·CHAPTER_MODULES에 추가
3. `data/pp_answer_key.json`에 장별 정답 추가
4. `python3 data/build_data.py && python3 data/pp_build.py && python3 verify_extract.py && python3 test_app.py`
   (verify는 "부분 추출 금지" 규칙을 검사하므로 장 경계에서 끊어야 통과)
   (`test_app.py`의 열린 장 수 검사는 Batch 4에서 `nch != 27`로 올려 두었습니다. Batch 5 후 `nch != 35`로.)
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
* Ch.21 Q17: 지문의 출구 조성(0.4 물)을 산 조성으로 착각하면 1000 kg/h가 나옵니다. 정답 (D) 1300 kg/h.
* Ch.22 Q3의 보기는 원서 그대로 `carbon monoxide / carbon dioxide / water / ammonia` 조합입니다.
* Ch.23 Q9(대장균군)는 두 시험을 함께 써도 인간/동물/토양이 '두 그룹'으로만 나뉜다는 점이 핵심입니다.
* Ch.25 Q13와 Ch.26 Q11은 같은 문제(원봉 직교유동)입니다. 원서가 두 장에 중복 수록했습니다.
* Ch.26 Q9은 지문에 없는 $h_{fg}$를 증기표에서 찾아야 합니다(110°C, 2230.2 kJ/kg).
* 장별 문항 수는 각 장 마지막 SOLUTIONS 면의 최대 문항 번호로 확인.
  Ch.21~27 합계는 82문항이며, 4개 배치 누적 282문항입니다(558문항 중).
