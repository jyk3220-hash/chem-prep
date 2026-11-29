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

## 완료: Batch 5 = Ch.29~35 (64문항, id 1283~1346, label C29-1~C35-10)

| 장 | 제목 | PDF | 문항 | id | 영역 |
|---|---|---|---|---|---|
| 29 | Trusses | p.108–111 | 6 | 1283–1288 | engsci |
| 30 | Pulleys, Cables, and Friction | p.112–114 | 6 | 1289–1294 | engsci |
| 31 | Centroids and Moments of Inertia | p.115–122 | 13 | 1295–1307 | engsci |
| 32 | Indeterminate Statics | p.123–124 | 4 | 1308–1311 | engsci |
| 33 | Kinematics | p.125–129 | 15 | 1312–1326 | engsci |
| 34 | Kinetics | p.130–134 | 10 | 1327–1336 | engsci |
| 35 | Kinetics of Rotational Motion | p.135–138 | 10 | 1337–1346 | engsci |

Ch.28 Transport Phenomena(p.107)는 편집자 안내면(0문항)이라 건너뛰었으므로 열린 장은 Ch.1~27 + Ch.29~35 = **34개**입니다.
정답은 PDF SOLUTIONS와 100% 일치 — **346/346**. 5개 배치 누적 **346문항**(558문항 중).
도표 37개 크롭(Batch 5): C29 6개(`q01`~`q06` 트러스·브레이스·캔틸레버), C30 5개(`q01`~`q05` 경사·상자·파이프·케이블·풀리),
C31 13개(복합형상·원·I형·앵글·T형·원호·삼각·개구부), C32 4개(고정단 보 3개·트러스), C34 5개(경사블록·원판·플라이휠·원통),
C35 4개(링크기구·슬라이더·핀 막대 2개). assets/ 총 105개.

### Batch 5 작업 메모
* Ch.33은 도표가 전혀 없습니다(전부 수식·서술형). Ch.30 Q6·Ch.33 전 문항·Ch.35 대부분도 도표 없음.
* Ch.29 Q1·Ch.32 Q1~Q3은 고정단 모멘트(FEM)와 반력의 부호 규약이 핵심이라 해설에 $\Sigma M_A$·$\Sigma M_B$를 모두 보여 줍니다.
* Ch.32 Q4는 단위하중법 표(8부재)를 HTML `<table class="tbl">`로 옮기고 120 m·kN → 0.12 cm 환산을 명시했습니다.
* Ch.35 Q7·Q10은 $I_{CG}$와 평행축 정리로 $I_C=7ML^2/48$을 유도하는 과정을 단계로 나눴습니다.

### Batch 4 작업 메모
* 지면의 표 5개는 HTML `<table class="tbl">`로 옮김: C22-12·C22-14(반응열·비열표), C25-13·C26-2·C26-11(물성치표).
* 구조식 보기(C23-5)는 이미지 대신 축약 구조식 + KaTeX로 표기(휴대폰에서 확대 없이 읽히도록).
* C26-9은 원서가 증기표의 $h_{fg}$(110°C, 2230 kJ/kg)를 지문에 주지 않아 해설에서 표값을 명시.
* C25-10·C25-12는 해설에 자기정정 문장이 들어가지 않도록 계산을 한 번에 정리(최종 24.8 min, 27.4 W).
* C26-11은 C25-13과 같은 데이터(원봉 직교유동)로, 두 장의 반복 출제를 그대로 유지.

## 완료: Batch 6 = Ch.36~40 (55문항, id 1347~1401, label C36-1~C40-5)

| 장 | 제목 | PDF | 문항 | id | 영역 |
|---|---|---|---|---|---|
| 36 | Energy and Work | p.139–143 | 12 | 1347–1358 | engsci |
| 37 | Electrostatics | p.144–147 | 10 | 1359–1368 | engsci |
| 38 | Direct-Current Circuits | p.148–153 | 12 | 1369–1380 | engsci |
| 39 | Alternating-Current Circuits | p.154–159 | 16 | 1381–1396 | engsci |
| 40 | Rotating Machines | p.160–161 | 5 | 1397–1401 | engsci |

**문항 수 정정**: 지도(map)의 Ch.38=11·Ch.39=13은 '문제 지면의 마지막 번호'로 센 값이었습니다.
실제로는 Ch.38 Q12가 p.150 왼쪽 단 상단(해설면 첫 장)에, Ch.39 Q14~16이 p.156(해설면 39-3)에 있어
각각 12문항·16문항입니다. 이에 `pp_meta.CH`의 두 장을 12·16으로 고치고 책 전체 문항 수를 558 → **562**로 정정했습니다.
(Ch.38 이후 id가 1~4 밀리지만 Ch.1~35의 id는 그대로여서 `chemp-v2` 기존 기록은 영향 없음.)

정답은 PDF SOLUTIONS와 100% 일치 — **401/401**. 6개 배치 누적 **401문항**(562문항 중). 열린 장 39개(Ch.1~27 + Ch.29~40).
도표 28개 크롭(Batch 6): C36 4개(Q1·Q5·Q10·Q12 스프링/레일·상자 견인), C37 5개(Q1 두 전하, Q2 좌표축, Q6 전하 배치,
Q8 평행판 T1~T4, Q10 대전 평판), C38 10개(Q1 인덕터, Q3 축전기, Q4 접합점, Q5 두 전원, Q6 전지 2개,
Q7 노턴, Q8 단자 A-B, Q9 전류원, Q11 저항 3개, Q12 노드 A-B), C39 9개(Q4·Q5·Q6·Q7·Q8 회로, Q10 유전체 단면,
Q14 정상상태 회로, Q15 파형, Q16 스위치 회로). C40은 도표 없음. assets/ 총 133개.

### Batch 6 작업 메모
* Ch.36 Q11: PPI 해설은 단위질량당 운동에너지를 구하면서 총 운동에너지 0.141 J의 수치를 0.14 J/kg으로 표기했습니다.
  보기 (B) 0.14가 정답이므로 해설에서 "수치상 총 운동에너지"임을 명시했습니다.
* Ch.37 Q6: $Q_1$은 (0,5), $Q_3$은 원점, $Q_2$는 (6,1). $Q_2$–$Q_3$ 거리는 $\sqrt{6^2+1^2}=6.08$ m(5 m 아님)이고
  성분 합이 $3.0\times10^{-5}$ N입니다.
* Ch.37 Q8: 세로 7 mm만 일에 기여(가로 4 mm는 등전위) — 4.6 aJ. 4 mm를 더하면 7.2 aJ.
* Ch.38 Q7: 지문은 "Norton equivalent voltage"라고 하지만 보기 (C)는 $I_N=1$ A·$R_N=5\ \Omega$ 형태입니다.
  $V_N=5$ V, $R_N=5\ \Omega$, $I_N=1$ A가 모두 같은 등가회로이므로 (C)가 정답입니다.
* Ch.38 Q6: 두 메시가 $R_3$를 공유 — $i_2=-1.91$ A. 중첩으로 풀어도 0.82+1.09=1.91 A로 같습니다.
* Ch.39 Q10: 두 유전체는 나란히 놓인 **병렬** 축전기(30.1 pF + 0.67 pF = 30.8 pF). 직렬로 보면 9.9 pF.
* Ch.39 Q14: 직류 정상상태에서 $L$은 단락, $C$는 개방 — 4 A가 5 Ω 두 갈래로 2 A씩, $V_C=4$ V.
* Ch.40 Q3: 지문은 "1000 rpm·0.05 Wb에서의 새 전압"을 묻고(정답 50 V), 속도를 묻는 문제가 아닙니다.

## 다음 배치

**Batch 7 = Ch.41~42 (PDF p.162~170, 25문항)** — Materials Science

| 장 | 제목 | PDF | 문항 | 영역 |
|---|---|---|---|---|
| 41 | Material Properties and Testing | p.162–166 | 14 | materials |
| 42 | Engineering Materials | p.167–170 | 11 | materials |

작업 순서:
1. `data/pp_c41.py`, `pp_c42.py` 추가 (pp_c40.py와 같은 형식: Q / HB / TRAP / CALC / KO)
2. `data/pp_build.py`의 import·CHAPTER_MODULES에 추가
3. `data/pp_answer_key.json`에 장별 정답 추가
4. `python3 data/build_data.py && python3 data/pp_build.py && python3 verify_extract.py && python3 test_app.py`
   (`test_app.py`의 열린 장 수 검사는 Batch 6에서 `nch != 39`로 올려 두었습니다. Batch 7 후엔 `nch != 41`.)
   책 전체 문항 수는 현재 562로 `verify_extract.py`에 들어 있습니다 — 장별 문항 수를 고치면 함께 갱신하세요.
5. index.html·questions.js·assets를 `../chem-prep-repo`로 복사 → commit → push → Pages 200 확인

**주의**: 지도의 장별 문항 수는 '문제 지면의 마지막 번호' 기준이라, 문제 번호가 해설면으로 넘어간 장은
1~4문항 적게 적혀 있을 수 있습니다. 배치를 시작할 때 각 장 **SOLUTIONS 열의 마지막 번호**까지 확인하세요
(Ch.38 +1, Ch.39 +3이 이 때문에 정정되었습니다).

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
* Ch.29 Q6: 원서 지문의 탄성계수 42.0 GPa과 반지름 1.25 cm를 그대로 쓰고, 좌굴하중 $P_{cr}=\pi^2EI/(KL)^2$에 $I=\pi r^4/4$를 대입합니다.
* Ch.30 Q1: 지문의 "34° incline"은 그림과 함께 읽어야 합니다(수평 기준 각).
* Ch.32 Q2·Q3: 고정단 모멘트는 $Pab^2/L^2$ — $a$는 A에서 가까운 쪽, $b$는 먼 쪽입니다.
* Ch.32 Q4: 원서 해설은 120 m·kN을 cm 단위로 환산해 0.12 cm를 얻습니다. 지문의 20 kN은 우측 반력 $S=10$ kN과 구분해야 합니다.
* Ch.33 Q2: 지문의 530 m는 원서 해설에서 쓰이지 않습니다(25 s 동안 실제 이동거리는 약 320 m).
  정답 (A) 31 km/h는 "25 s 감속 후 속도"로만 성립하므로 해설에 그 점을 명시했습니다.
* Ch.34 Q7: 수평력 383 N의 수직성분($F\sin\phi$)이 수직항력을 키워 마찰을 크게 만듭니다. 이 항을 빼면 감속이 작아져 거리가 짧아집니다.
* Ch.35 Q4: 순간중심까지 거리 $OB=4$ m(링크 길이 5 m가 아님)를 써야 12.5 rad/s가 됩니다.
* Ch.36 Q11: PPI 해설의 "0.14 J/kg"은 수치상 총 운동에너지 0.141 J입니다(단위질량당은 0.018 J/kg). 보기 (B)가 정답.
* Ch.38 Q7: 지문의 "Norton equivalent voltage"와 달리 보기 (C)는 $I_N$으로 표기되어 있습니다. 같은 등가회로($V_N=5$ V, $R_N=5\ \Omega$).
* Ch.39 Q9(열전자 방출)는 FE Handbook에 해당 항목이 없어 가장 가까운 "Current"(p.362)를 참조로 두었습니다.
* Ch.38 이후 id는 Batch 6의 문항 수 정정(+4)으로 1~4 밀렸습니다(Ch.41부터는 1402~). Ch.1~35는 불변.
