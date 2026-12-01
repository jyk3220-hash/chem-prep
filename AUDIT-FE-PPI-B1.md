# FE PPI 스캔본 순차 대조 — 배치 1/4 (Ch.1–14)

요청: *"228쪽 스캔본 순차대조해줘"* — FE PPI Chapters 1–54 (228쪽 순수 스캔 PDF, 562문항) 중 **배치 1: Ch.1–14**
원천: `attachments/2026-11-28/FE Chemical PP Chapters 1-54-48f0611092fa436995890cf02e69c55f.pdf` (텍스트 레이어 0 → 전 페이지 이미지 직접 판독)
대상: `work/chem-prep/questions.js` / 원천 빌더 `work/chem-prep/data/pp_c01.py … pp_c14.py` — **126문항 (id 1001–1126)**

---

## 1. 결론

| 항목 | 결과 |
|---|---|
| 대조 문항 | **126 / 126** (Ch.1 3 · Ch.2 5 · Ch.3 6 · Ch.4 11 · Ch.5 5 · Ch.6 3 · Ch.7 13 · Ch.8 11 · Ch.9 5 · Ch.10 24 · Ch.11 7 · Ch.12 7 · Ch.13 18 · Ch.14 8) |
| **정답(`ans`) vs 원서 `The answer is (X)`** | **126 / 126 일치 — 불일치 0** |
| 보기(`options`) 값·단위·순서 | **126 / 126 일치** (그림 보기 C7-6 포함, 원서 그림 자산과 4개 패널 방향 일치) |
| 풀이·수치·공식·단위 | 126문항 해설 전수 대조 — **계산·정답 경로 일치** |
| 이번에 고친 것 | **20문항** — ① 그림 문항 영문 발문 누락 15건 복원, ② 해설 5건 정정 (아래 3절) |
| 배포 | 커밋 `4fd6719` → `d53f6df` (main), Pages 재배포 확인 (questions.js SHA-256 일치) |

**정답 오류는 0건**이다. 스캔본 페이지를 문항 단위로 직접 읽어 확인한 결과, 앱의 채점 키와 보기는 원서와 완전히 일치했고, 고친 것은 ① 그림이 있는 문항에서 영문 발문의 마지막 질문 문장이 잘려 있던 문제, ② 원서와 어긋나거나 산술적으로 틀린 해설 문장이다.

---

## 2. 검수 범위 (PDF 쪽)

| PDF 쪽(1-based) | 인쇄면 | 내용 |
|---|---|---|
| 1 | 1-1 | Ch.1 Units (문제+해설 한 면) |
| 2–3 | 2-1–2-2 | Ch.2 Algebra |
| 4–5 | 3-1–3-2 | Ch.3 Vectors |
| 6–8 | 4-1–4-3 | Ch.4 Analytic Geometry |
| 9–10 | 5-1–5-2 | Ch.5 Trigonometry |
| 11–12 | 6-1–6-2 | Ch.6 Linear Algebra |
| 13–17 | 7-1–7-5 | Ch.7 Calculus |
| 18–22 | 8-1–8-5 | Ch.8 Differential Equations |
| 23–25 | 9-1–9-3 | Ch.9 Numerical Methods |
| 26–32 | 10-1–10-7 | Ch.10 Probability and Statistics |
| 33–34 | 11-1–11-2 | Ch.11 Fluid Properties |
| 35–38 | 12-1–12-4 | Ch.12 Fluid Statics |
| 39–45 | 13-1–13-7 | Ch.13 Fluid Dynamics |
| 46–49 | 14-1–14-4 | Ch.14 Fluid Measurement and Similitude |

방법: PyMuPDF로 160 dpi PNG 렌더(`_audit_b1/pNNN.png`, index = PDF쪽−1) 후 전 49쪽을 직접 판독. 쪽마다 문항 번호·발문·보기·`The answer is (X)`·풀이 수식을 앱 데이터와 1:1로 비교했고, 그림 문항(C4-5, C5-1·2·4, C7-6, C8-9, C12-2~7, C13-9·10·12·13·14·18, C14-2·3·4)은 앱의 그림 자산(`assets/pp_c*_q*.png`)을 원서 그림과 대조했다.

---

## 3. 발견·수정 내역

### 3-1. 그림 문항 영문 발문 누락 15건 복원 (질문 문장이 없어 영어만으로는 풀 수 없던 상태)

원서는 그림 아래에 질문 문장이 이어지는데, 앱의 영문 `q`가 그림 직전에서 끊겨 있었다(한글 번역 `stemKo`에는 질문이 있어 증상이 가려져 있었음). 원서 문장 그대로 뒤에 붙였다. **정답·보기·해설은 변경 없음.**

| 문항 | 원서에서 복원한 문장 |
|---|---|
| C12-2 (1095) | What is most nearly the difference in pressure between points A and B? |
| C12-3 (1096) | (문장 중간 "up to the water" → "up to the water surface.") What is most nearly the pressure in the tank relative to the atmospheric pressure? |
| C12-4 (1097) | The vacuum within the vessel is most nearly |
| C12-5 (1098) | The total force on the gate is most nearly |
| C12-6 (1099) | The normal force acting on the upper surface of the plate is most nearly |
| C12-7 (1100) | The magnitude and direction (in degrees from the horizontal) of the water force over the length of wall from point A to point C is most nearly |
| C13-9 (1109) | Most nearly, what is the gage pressure at the inlet? |
| C13-10 (1110) | Neglecting the mass of the fluid, what is most nearly the horizontal force needed to hold the reducer elbow in a stationary position? |
| C13-12 (1112) | If the fluid depth is reduced to half of what it is now, what will most nearly be the flow rate? |
| C13-13 (1113) | The elevation of the inlet is 20 m above the outlet and the pressure drop is 150 kPa. Most nearly, what is the Darcy friction factor? |
| C13-14 (1114) | If the pressure remains constant, what is most nearly the vertical distance, h, between the two sections? |
| C13-18 (1118) | Most nearly, what is the average shear stress on the plates? |
| C14-2 (1120) | Most nearly, what is the rate of discharge? |
| C14-3 (1121) | Most nearly, what is the height of water in the pitot tube? |
| C14-4 (1122) | Neglecting friction, what is most nearly the flow through the meter? |

특히 **C13-13은 발문에만 있던 조건(입구가 출구보다 20 m 높음, 압력강하 150 kPa)이 빠져 있어 숫자만으로는 풀 수 없는 상태**였고, 이번에 복원되었다.

### 3-2. 해설 정정 5건

| 문항 | 수정 전 | 수정 후 (근거) |
|---|---|---|
| **C7-6** (1039) | "(A) 화살표는 시계방향 회전 F=yi−xj, (B)는 바깥쪽 방사형 F=xi+yj" | 원서·앱 그림 자산 실측: **(A)가 바깥쪽 방사형(xi+yj), (B)가 시계방향 회전(yi−xj)**. A·B 설명을 원서 그림에 맞게 교체 (정답 C는 그대로) |
| **C10-8** (1070) | Z=0.78 → R(0.78)=0.2119, Z=−0.96 → R(−0.96)=0.1587 (표값과 Z가 서로 다른 값) | 원서 풀이대로 **Z≈0.80/−1.00으로 반올림해 R(0.80)=0.2119, R(1.00)=0.1587**로 읽도록 수정. 반올림 안 한 Z로는 0.387로 역시 0.37(C)이 가장 가깝다는 점도 명시. calcTip 동일 수정 |
| **C10-13** (1075) | "이항계수를 제곱(21²)하면 10⁻² 스케일 오답이 나온다" | 사실과 다름(21²=441 → 3.3×10⁻³, 보기에 없음). **1/365 대신 (1/365)²을 쓰는 실수**(21×(1/365)×0.986=0.057)로 교체 |
| **C10-24** (1086) | "보기 (C) 3.5는 기울기를 2.3, 절편을 44로 반올림하면 나온다" | 계산해 보면 10.6이 나와 틀린 서술. **"3.5는 어떤 정도(正道)의 계산으로도 나오지 않는다. b를 −2.3으로 반올림해도 ŷ=39.5, 잔차 6.6으로 (D)"** 로 교체 |
| **C1-2** (1002) | trapNote "1000 lbf와 1000 lbm은 약 32.2배 차이" | 단위 설명 오류. **"표준중력에서 1 lbf는 1 lbm의 무게에 해당하며, 32.2는 1 slug = 32.2 lbm 환산값"** 으로 교체 |

### 3-3. 원서 자체의 오식 (앱은 올바르게 처리 — 수정 없음)

* **C9-2**: 원서 해설이 f(2)=2³−4(2)−5를 "= 5"로 인쇄한 뒤 계산에는 −5를 사용. 앱은 −5로 서술(정답 A 동일).
* **C8-11**: 문제 본문·첫 줄은 누출률 0.11t, 실제 풀이·정답(6.6 m)은 0.011t를 사용. 앱은 0.11t를 본문에 두고 **해설에서 원서 풀이가 0.011t를 쓴다는 점을 명시**(정답 B 동일).
* **C10-8**: 원서가 R(0.08)=0.2119로 인쇄(0.80의 오식). 앱은 0.80으로 바로잡음.
* **C2-3**: 원서 II번 문장은 "added or subtracted"까지만, 앱은 미분·적분까지 포함해 서술 — 논리·정답(D)에 영향 없음.

---

## 4. 수정 위치 (원천 빌더)

| 파일 | 변경 |
|---|---|
| `data/pp_c01.py` | TRAP[1002] 문장 교체 |
| `data/pp_c07.py` | C7-6 solution의 (A)·(B) 설명 교체 |
| `data/pp_c10.py` | C10-8 solution·memo·CALC, C10-13 solution, C10-24 solution 문장 교체 |
| `data/pp_c12.py` | C12-2~7 `q`에 발문 복원 |
| `data/pp_c13.py` | C13-9·10·12·13·14·18 `q`에 발문 복원 |
| `data/pp_c14.py` | C14-2·3·4 `q`에 발문 복원 |

빌드 체인 `build_data.py → pp_build.py → pe_build.py → ppi_pe_build.py` 재실행.
재생성 전/후 diff: **의도한 20문항 외 0건** (meta·topics·filters·concepts 포함 동일).

---

## 5. 검증

| 검사 | 결과 |
|---|---|
| `audit_katex.py` | **822문항 스캔, hits 0, 콘솔 오류 0** |
| `test_app.py` | **OK** — 360/390/1280, 822문항 |
| `test_pe.py` | **OK** — 80문항 × 3 뷰포트, 실패 0 (360·390 전체 + 1280 단독 재실행으로 확인) |
| `test_sync.py` | **OK** — 비공개 Gist 동기화 전 과정 |
| 화면 확인 | `#q=1098`(C12-5)·`1110`(C13-10) 렌더: 복원한 발문이 그림과 함께 정상 표시, 콘솔 오류 0 (`_audit_b1/shots/`) |

## 6. 배포

* 커밋 **`4fd6719`** (발문 15건 + 해설 4건) → **`d53f6df`** (C10-8 해설) — `work/chem-prep-clone` `main` 푸시 완료
* `https://jyk3220-hash.github.io/chem-prep/` **HTTP 200**
* `questions.js` **HTTP 200 · 2,857,451 B · SHA-256 `efc3a09ce10ecb7ad1713403ad9b3d8ae034bdd0a7a3d095d76983ff4a20637e`** — 로컬 파일과 바이트 일치

---

## 7. 다음 배치 (Ch.15–27)

* 대상: **id 1127–1282, 156문항** (Ch.15 6 · 16 6 · 17 12 · 18 18 · 19 16 · 20 16 · 21 18 · 22 15 · 23 5 · 24 9 · 25 13 · 26 12 · 27 10 / Ch.28은 원서에 없음)
* PDF 위치: **50쪽부터** (1-based, index 49) — `15 Compressible Fluid Dynamics` 시작면. Ch.15 문제는 50–51쪽, 해설 52쪽부터.
* 이번 배치와 같은 함정이 예상되는 곳: 그림이 있는 문항의 영문 발문 절단(Ch.17~27에 다수), 원서 자체의 오식.

## 8. 남은 위험

* 스캔본이라 문장 단위 자동 대조가 불가능해 전 페이지를 눈으로 읽는 방식이며, 49쪽 전부를 판독했으나 미세한 활자(아래첨자·단위)는 160 dpi에서 판독했다. 의심스러운 부분은 240~420 dpi로 확대해 재확인했다(C7-6 그림, C12 상단 수두 등).
* 앱 해설의 "오답이 이렇게 나온다"식 부연은 원서에 없는 앱 자체 서술이므로, 산술적으로 틀린 것(C7-6·C10-13·C10-24)만 정정하고 나머지는 원서와 모순되지 않으면 유지했다.
