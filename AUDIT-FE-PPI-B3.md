# FE PPI 스캔본 순차 대조 — 배치 3/4 (Ch.29–40)

요청: *"228쪽 스캔본 순차대조해줘"* — FE PPI Chapters 1–54 (228쪽 순수 스캔 PDF, 562문항) 중 **배치 3: Ch.29–40**
원천: `attachments/2026-11-28/FE Chemical PP Chapters 1-54-48f0611092fa436995890cf02e69c55f.pdf` (텍스트 레이어 0 → 전 페이지 이미지 직접 판독)
대상: `work/chem-prep/questions.js` / 원천 빌더 `work/chem-prep/data/pp_c29.py … pp_c40.py` — **119문항 (id 1283–1401)**, PDF **p.108–161**

---

## 1. 결론

| 항목 | 결과 |
|---|---|
| 대조 문항 | **119 / 119** (Ch.29 6 · 30 6 · 31 13 · 32 4 · 33 15 · 34 10 · 35 10 · 36 12 · 37 10 · 38 12 · 39 16 · 40 5) |
| **정답(`ans`) vs 원서 `The answer is (X)`** | **119 / 119 일치 — 불일치 0** |
| 보기(`options`) 값·단위·순서 | **119 / 119 일치** (도표 보기 C31-1·3·5·9·11·12, 그림 보기 C33-4·12·37-1·6·8·10, 기구 도해 C35-4·5·10, 회로 C38·39 전 문항 포함) |
| 보기·지문 문구 | **4건 원서 문구로 복원** (C37-4 보기 A, C40-1·2·5 지문 — 아래 3-1) |
| 풀이·수치·공식·단위 | 119문항 해설 전수 대조 후 **46문항 수정** (아래 3-2) |
| 그림 문항 영문 발문 누락 | **0건** (Ch.29–35 도표 문항 전부 발문 확인) |
| 배포 | 커밋 **`5c09ea0`** → `main` 푸시 완료. **단, Pages 확인 불가** — 배포 시점에 저장소가 private로 바뀌어 `github.io`가 404 (6절 참조) |

**정답 오류는 0건**이다. 54쪽(문제면 30쪽 + 해설면 24쪽)을 문항 단위로 직접 읽어 `The answer is (X)`와 앱의 채점 키를 1:1로 맞춘 결과 119문항 전부 일치했고, 이번 배치에서 고친 것은 ① 원서와 어긋난 지문·보기 문구 4건, ② 원서 풀이와 모순되거나 산술이 틀린 해설 문장 46건이다.

### 장별 정답 대조 (원서 SOLUTIONS 표기 → 앱 `ans`)

| 장 | 원서 정답 | 앱 | 장 | 원서 정답 | 앱 |
|---|---|---|---|---|---|
| 29 | D C A D A B | 일치 | 35 | B D C D D B C C C C | 일치 |
| 30 | A C B C B B | 일치 | 36 | C A D B D D C A C B B C | 일치 |
| 31 | C D D D C C C D D B D C B | 일치 | 37 | B C D D D B B B A D | 일치 |
| 32 | B B D A | 일치 | 38 | D B D A A D C B C C B B | 일치 |
| 33 | A A B C C B D B C C C B A B A | 일치 | 39 | C C B C A D B D C C C B A B B D | 일치 |
| 34 | D D C B C C D C B B | 일치 | 40 | B A B A C | 일치 |

---

## 2. 검수 범위 (PDF 쪽)

| PDF 쪽(1-based) | 인쇄면 | 내용 |
|---|---|---|
| 108–111 | 29-1–29-4 | Ch.29 Trusses (1–6) |
| 112–114 | 30-1–30-3 | Ch.30 Pulleys, Cables, and Friction (1–6) |
| 115–122 | 31-1–31-8 | Ch.31 Centroids and Moments of Inertia (1–13) |
| 123–124 | 32-1–32-2 | Ch.32 Indeterminate Statics (1–4) |
| 125–129 | 33-1–33-5 | Ch.33 Kinematics (1–15) |
| 130–134 | 34-1–34-5 | Ch.34 Kinetics (1–10) |
| 135–138 | 35-1–35-4 | Ch.35 Kinetics of Rotational Motion (1–10) |
| 139–143 | 36-1–36-5 | Ch.36 Energy and Work (1–12) |
| 144–147 | 37-1–37-4 | Ch.37 Electrostatics (1–10) |
| 148–153 | 38-1–38-6 | Ch.38 Direct-Current Circuits (1–12) |
| 154–159 | 39-1–39-6 | Ch.39 Alternating-Current Circuits (1–16) |
| 160–161 | 40-1–40-2 | Ch.40 Rotating Machines (1–5) |

방법: PyMuPDF로 150 dpi PNG 렌더(`_audit_b3/pNNN.png`, index = PDF쪽) 후 54쪽 전부를 직접 판독. 문제면에서 발문·보기·도표·회로를, 해설면에서 `The answer is (X)`·수식·수치를 앱 데이터와 문항별로 비교했고, 그림 문항(C29-1·2·3·4·5·6, C30-2·4·5, C31-1·2·3·4·5·6·8·9·10·11·12·13, C32-1·3·4, C34-1·7·8·9·10, C35-4·5·7·10, C36-1·5·10·12, C37-1·2·6·8·10, C38 전 문항, C39-4·5·6·7·8·10·14·15·16)은 앱 그림 자산(`assets/pp_c*_q*.png`)과 원서 그림을 대조했다.

---

## 3. 발견·수정 내역

### 3-1. 지문·보기 문구 원서 복원 4건 (정답·해설 경로 변경 없음)

| 문항 | 수정 전(앱) | 수정 후(원서) |
|---|---|---|
| **C37-4** (1362) 보기 (A) | "Its direction depends on the orientation of the conductor relative to the field." | **"The potential difference depends on the speed with which the conductor cuts the magnetic field."** — 원서 문항은 속도·길이·자속밀도·지름 중 거짓을 고르는 문항이고, 앱은 (A)를 방향 이야기로 바꿔 놓아 선택지 구성이 원서와 달랐다. 해설의 (A) 판정도 "속도에 비례 → 참"으로 교체 |
| **C40-1** (1397) 지문 | "…an armature voltage constant of 0.5 V·min/Wb, **and an armature resistance of 12 Ω**." | "A DC generator turns at 2000 rpm and has an output of 200 V. The armature constant is 0.5 V·min/Wb, and the field constant of the machine is 0.02 H." (원서에 없는 전기자 저항 삭제, trapNote도 그에 맞춰 수정) |
| **C40-2** (1398) 지문 | "A 3 HP, 2-pole induction motor is supplied with 60 Hz, 240 V, and 10 A. It operates at 3420 rpm." | "A two-pole induction motor operates on a three-phase, 60 Hz line-to-line supply. The motor speed is 3420 rpm, and the rms voltage is 240 V." |
| **C40-5** (1401) 지문 | "A 3 HP, 4-pole induction motor is connected to a 60 Hz, 240 V rms power source." | "A four-pole induction motor operates on a three-phase, 60 Hz, 240 V line-to-line supply. The slip is 2%." |

### 3-2. 해설·함정 설명 정정 46건

앱 해설은 원서 풀이를 옮긴 본문 외에 "이렇게 틀리면 이 보기가 나온다"는 자체 서술을 덧붙인다. 그중 **원서와 모순되거나 산술이 틀린 문장**을 계산해 확인하고 바로잡았다(정답·보기·풀이 경로는 그대로).

| 문항 | 수정 전 | 수정 후 (근거) |
|---|---|---|
| **C29-1** (1283) | "Cut members EF, **EB**, and BC … where three of the cut members … intersect" | 절단 부재는 **EF·EC·BC**이고 E를 지나는 것은 EF·EC와 B의 수직하중 (그림·원서 표기 EC) |
| **C29-4** (1286) | "Multiplying by $3/4$ … gives a number near 160 N" | $200\times(4/5)=160$ — 즉 **5/4로 나눈** 경우. TRAP도 동일 수정 |
| **C29-6** (1288) | "Using the 2.5 cm diameter as the radius **quadruples** $I$ and pushes the answer past 800 N" | 지름을 반지름으로 쓰면 $I$는 **16배** → $P_{cr}\approx7.9$ kN, $P\approx6$ kN. $4/3$을 뒤집으면 662 N |
| **C30-3** (1291) | "Using 110° instead of 1.92 rad in $e^{\mu\theta}$ **collapses the ratio toward 1**" | 110을 라디안 자리에 넣으면 $e^{22}$로 **폭발**한다. 1.92 rad을 다시 도로 바꿔 0.0335 rad을 넣을 때 1.007로 1에 붙는다 |
| **C31-2** (1296) | 제목 "Why it is not $10\pi r^4/2$" + 접점 기준 설명 | $d^2A$를 빼면 $J=\pi r^4=5600$ → **(B)**. TRAP의 $1.5\pi r^4$도 $\pi r^4$로 교체 |
| **C31-3** (1297) | "Using $bh^3/12$ for HCBA … gives option (C)" | 그 실수는 993 cm⁴로 여전히 **(D)** 부근이다. 서술을 "축에서 6.25 cm 떨어진 큰 조각의 $Ad^2$=957 cm⁴가 총합을 지배한다"로 교체 |
| **C31-4** (1298) | "ignoring the short end segments gives 1.75 cm" | 재현 불가(1.825) → 면적 도심 **1.66 cm = (B)**만 명시 |
| **C31-7** (1301) | "Treating the shape as a filled area gives 1.0 cm in $x$, **which is option (B)**" | 면적 도심 $x$는 1.78 cm로 1.0이 아니다 → 수치 단정 없이 "면적 도심은 다른 점"으로 서술. TRAP도 함께 수정 |
| **C31-10** (1304) | 분모 $39.64$, $92.6/39.64=2.54$ | 분모는 $7.5+18+9\pi/2-\pi=\mathbf{36.5}$ → $92.6/36.5=2.537$ (CALC도 수정) |
| **C31-13** (1307) | "dividing $A$ by $I_y$ and taking a root gives **1.9 cm**" | $\sqrt{A/I_y}=0.32$ → "$\sqrt{I/A^2}=0.51$만 나오고 차원이 맞는 것은 $\sqrt{I/A}$"로 교체 |
| **C32-1** (1308) | $L=30\ \text{ft}+10\ \text{ft}=40\ \text{ft}$ (N·m와 혼용) | 원서 인쇄 오식(ft)을 **m**로 통일 — 그림도 30 m·10 m이고 결과는 N·m 단위 |
| **C32-4** (1311) | $\delta=1.2\times10^{7}/1\times10^{12}=0.12$ cm (나눗셈이 성립하지 않음) | 분모를 $AE=(5\times10^{-4})(200\times10^{9})=1\times10^{8}$ N으로 명시 → $1.2\times10^{7}/1\times10^{8}=0.12$ cm |
| **C33-1** (1312) | "32 m/s is the position at $t=1$ s" | $s(1)=21$ m, **$s(2)=32$ m**. 단위도 m로 |
| **C33-3** (1314) | "$v_0\cos\theta$ … 또는 $v_0/g$ … gives numbers near **12 s and 11 s**" | $v_0\cos20^\circ$를 수직식에 쓰면 **21 s**, $v_0/g$는 **11.2 s** |
| **C33-4** (1315) | $\mathbf{v}(4)=-1.31\mathbf{i}-(-3.03)\mathbf{j}$ / "$2+4$ as a scalar sum gives 2.7" | $-1.31\mathbf{i}\mathbf{+}3.03\mathbf{j}$로 표기 수정, 4°로 넣으면 약 **2.0** |
| **C33-8** (1319) | "Forgetting the $2\pi$ gives **24** rad/s² … **16** rad/s² comes from 5 min as 5 s" | 2π를 빠뜨리면 120 rev/s를 rad/s로 보고 **0.40 rad/s² = (A)**. 24·16은 재현 불가 → 삭제 |
| **C33-10** (1321) | "Skipping the conversion of 70 km/h leaves **3.1 m/s²**, and using 15 s as $t^2$ gives 0.18" | 식의 **계수 2를 빼면** 0.185 → **0.18 = (A)**. TRAP도 동일 수정 |
| **C33-11** (1322) | "Using $\sin60^\circ$ … gives **1200 m**" | $85\sin60^\circ\times15=1104$ m → "약 1100 m(가장 가까운 보기 1200 m=(D))" |
| **C34-1** (1327) | "using $\mu=0.15$ on the sine term … gives about **7 m/s**" | 재현 불가 → 마찰 무시 시 **12.3 m/s**만 남기고 5-12-13 판독 주의로 대체 |
| **C34-2** (1328) | "using 6 m/s × 1 s gives 6 m" | $x=at^2/2$에서 $t/2$를 빠뜨리면 $at=6$ m — 식 기준으로 서술 |
| **C34-3** (1329) | "(D) 890 N comes from applying the acceleration to the combined **1075 kg**" | 1075 kg로는 11.6 kN이 나온다. 890 N은 **$mg+2ma=886$ N**(가속항 이중 계산) |
| **C34-4** (1330) | "Adding the car's weight in the denominator … leads to options (A) and (C)" | $2000/(800\times9.81)=0.25$는 **계수**이지 가속도가 아니다 — 그렇게 서술 |
| **C34-5** (1331) | "Using $\cos$ on the gravity term … **lands near 0.85**" | 경사 인자를 아예 빼면 $(g-a)/g=$**0.847** |
| **C34-7** (1333) | $\sum F_t=m[mg\sin\phi-\ldots]/m$ (m 중복), "F has a component down the slope" | $ma_t=mg\sin\phi-F\cos\phi-\mu(\ldots)$로 정리. F는 **경사 위쪽(상승) 성분** — 그림의 383 N은 오른쪽(상승 방향)을 가리킨다 |
| **C34-8** (1334) | "(radius as diameter) … **doubles the answer to about 26** rad/s²" | 접점 기준 + 순수 구름 가정 $\alpha=F/(1.5mr)=$**25.9** → 26 = (D). 반지름/지름 혼동 설명은 삭제 |
| **C35-8** (1344) | "swapping them changes the answer to about **5.9**" | 림 반지름을 회전반지름으로 쓰고($I=112.5$) 블록 관성을 빼면 **6.54 = (B)** |
| **C35-10** (1346) | $\sum M_C=(3W/4)(3L/4)-(W/4)(L/4)=WL/2\cdot1/2=WL/4$ (팔 길이 오류) | 팔은 **$3L/8$·$L/8$** → $9WL/32-WL/32=WL/4$ (무게중심 $L/4$ 한 줄로도 동일). "Sanity check"의 $g/4$ 설명도 교체 |
| **C36-1** (1347) | "Multiplying by $\sqrt2$ **twice** … gives 1.9 m" | $\sqrt{4mgh/k}$는 $\sqrt2$를 **한 번 더** 쓴 경우 |
| **C36-3** (1349) | "$\mu mgd$로 계산하면 **96 kJ** 부근" | $\mu mgd$는 정답과 같은 675 kJ. 96 kJ는 **트레일러만의 운동에너지** |
| **C36-4** (1350) | "…(giving 0.14) or keeping the speed in km/h (giving **5.1**)" | 0.14·5.1 모두 재현 불가 → "$\mu g=5.89$ m/s², km/h 그대로 빼면 단위 혼합"으로 교체 |
| **C36-5** (1351) | "but 220 J is what you get by using a 0.13 m rise" | 재현 불가 → 7 m·6 m 오류만 명시 |
| **C36-7** (1353) | "Subtracting speeds instead of energies (8 kJ - …) or forgetting the second ball" | 한 공만 계산하면 $1296-400=896$ J=**0.91 kJ = (B)** |
| **C36-11** (1357) | "total kinetic energy **carried per second** is $\frac12\dot m v^2=0.141$ J" | $\frac12\dot m v^2=2.4\times10^{-3}$ W로 틀림. 원서의 0.14는 **8 L(7.98 kg) 묶음 전체의 $\frac12Mv^2=0.142$ J**이고, 단위질량당은 **0.0178 J/kg**((A) 0.0089는 그 절반). memo·trapNote 동일 수정 |
| **C37-1** (1359) | "14 m comes from using the charge ratio instead of its square root" | 비율 3을 그대로 쓰면 2.5 m. 6.3 m가 "반대 전하에서 잰 거리"라는 설명만 유지 |
| **C37-2** (1360) | "The 0.098 N and 0.34 N choices come from dividing by $r$ … or dropping a factor of 10" | $F/r=30$ N이라 서술이 성립하지 않음 → 검증된 22 N(0.25 m 사용)·5.4 N($r$=0.5 m)만 남김 |
| **C37-5** (1363) | "…$10^{-4}$ m/s of **random-walk drift**; 1.6e19 is dividing by the charge 1.6" | $10/1.6=6.25$이므로 성립하지 않음 → 표류속도는 구리에서 1 mm/s 미만, 개수는 전류만으로 결정된다고 서술 |
| **C37-6** (1364) | "Using 5 m gives **4.1e-5** N" | 5 m를 쓰면 $F_{23}=4.3\times10^{-5}$ N이고 합성은 5.2e-5 N. 검증된 4.4e-5 N(크기 단순합)만 남김 |
| **C37-9** (1367) | "Using the 400 kV figure as a current gives answers in the **micro-newton** range" | 400 kA를 넣으면 kN/m 규모 → "(B) 330 nN/m는 양 도선을 두 번 센 값"으로 교체 |
| **C38-1** (1369) | "adding 15, 5, and only 4 of the parallel pair" | 24 H는 병렬 쌍을 **4 H**로 본 경우($15+5+4$) |
| **C38-2** (1370) | "dividing by the diameter squared … gives **0.017 Ω**" | 재현 불가(3.5 Ω) → 반지름/지름 혼동의 **18 Ω = (D)**만 유지 |
| **C38-3** (1371) | "The 83 μC and 83 pC choices come from dividing by $\pi/4$ or misreading the prefix" | $C/V=10^{-3}/12=$**83 μC** — 곱해야 할 것을 나눈 경우 |
| **C38-9** (1377) | "The 2 A source forces its whole current through the 8 Ω into node A" / trap "(D) 18 V" | 8 Ω는 전류원과 같은 가지, 절점식의 8 Ω는 **2 Ω+6 Ω 직렬**임을 구분. (A) 6.0 V가 전류원 무시 시 값 |
| **C38-10** (1378) | "Using 550 (ft·lb/s) … or dividing 588 by 746 twice, lands on **0.1 hp**" | 소수점 한 자리 이동이 **8 hp = (D)** |
| **C39-4** (1384) | "dividing instead of multiplying by $2\pi$ … gives **1.9 Hz or 4.6 Hz**" | 289 rad/s의 소수점 이동이 4.6 → 그렇게 서술 |
| **C39-10** (1390) | "Treating the dielectrics as **stacked in series** … gives about **9.9 pF**" | 직렬로 보면 **1.33 pF**다. 9.9 pF는 재현 불가 → 8.1 mm(30.1 pF)+1.9 mm(0.67 pF) 병렬 근거로 교체 |
| **C39-13** (1393) | "**Squaring** the ratio (giving 6.0) is the other trap" | 6.0은 **크기의 차** $11-5$ |

### 3-3. 원서 자체의 특이점 (앱은 원서와 동일 — 정답 유지)

* **C36-11** (1357): 원서는 "per unit mass"를 물으면서 $\frac12 Mv^2$를 1 kg으로 나눠 0.141 J/kg을 답으로 제시한다(실제 단위질량당 0.0178 J/kg). 앱은 원서 정답 **(B) 0.14**를 유지하고 해설에서 원서 산술의 성격을 밝혔다.
* **C35-10** (1346): 원서 모멘트 식의 팔 길이 표기($3L/4$·$L/4$)가 틀렸으나 최종 $WL/4$는 맞다. 앱은 올바른 팔($3L/8$·$L/8$)로 유도해 같은 결과를 보인다(정답 (C) 3g/7).
* **C32-1** (1308): 원서가 그림의 30 m·10 m를 "ft"로 인쇄. 앱은 m로 통일(수치·정답 불변).
* **C38-7** (1375): 지문은 $V_N$·$R_N$을 묻는데 정답 (C)는 $I_N=1$ A/$R_N=5\ \Omega$로 표기돼 있다($V_N=5$ V, $R_N=5\ \Omega$와 동일 회로). 앱은 원서 정답 (C) 유지 + 해설에서 세 값의 일관성을 설명.
* **C39-1** (1381)·**C37-4** (1362)·**C34-6** (1332)·**C40-4** (1400): 개념 문항으로 보기 문구가 곧 판정 근거 — 원서 문구와 대조 완료.

---

## 4. 수정 위치 (원천 빌더)

| 파일 | 변경 |
|---|---|
| `data/pp_c29.py` | C29-1 절단 부재(EC), C29-4 해설·TRAP, C29-6 해설 |
| `data/pp_c30.py` | C30-3 해설 |
| `data/pp_c31.py` | C31-2 해설·TRAP, C31-3 해설, C31-4 해설, C31-7 해설·TRAP, C31-10 해설·CALC, C31-13 해설 |
| `data/pp_c32.py` | C32-1 해설·GIVENFIND(ft→m), C32-4 해설·memo |
| `data/pp_c33.py` | C33-1·3·4·8·10·11 해설, C33-10 TRAP |
| `data/pp_c34.py` | C34-1·2·3·4·5·7·8 해설, C34-8 TRAP |
| `data/pp_c35.py` | C35-8 해설·TRAP, C35-10 모멘트 유도·Sanity check |
| `data/pp_c36.py` | C36-1·3·4·5·7·11 해설, C36-11 memo·TRAP, C36-3 TRAP |
| `data/pp_c37.py` | C37-1·2·4(보기 A·해설)·5·6·9 해설, C37-6 TRAP |
| `data/pp_c38.py` | C38-1·2·3·9·10 해설 |
| `data/pp_c39.py` | C39-4·10·13 해설, C39-10 TRAP |
| `data/pp_c40.py` | C40-1·2·5 지문·KO·해설, C40-1 TRAP |

빌드 체인 `build_data.py → pp_build.py → pe_build.py → ppi_pe_build.py` 재실행.
재생성 전/후 diff: **의도한 50문항 외 0건** (`meta`·`topics`·`filters`·`concepts`·PE 팩 전부 동일).

---

## 5. 검증

| 검사 | 결과 |
|---|---|
| `audit_katex.py` | **822문항 스캔, hits 0, 콘솔 오류 0** |
| `test_app.py` | **OK — 360/390/1280, 822문항, 0 note** |
| `test_pe.py` | **OK — 80문항 × 360x640 / 390x844 / 1280x800 각각 통과, note 0** |
| `test_sync.py` | **OK** — 비공개 Gist 동기화 전 과정 |
| 화면 확인 | `#q=1362`(C37-4 보기 복원)·`1397`(C40-1 지문)·`1401`(C40-5)·`1333`(C34-7 수식)·`1346`(C35-10)·`1357`(C36-11) 렌더: 콘솔 오류 0, 수식·도표 정상 (`_audit_b3/shots/`) |

## 6. 배포

* 커밋 **`5c09ea0`** — `work/chem-prep-clone` `main` 푸시 완료 (`784741e..5c09ea0`)
* 저장소 반영 확인: `git hash-object questions.js` = `git rev-parse origin/main:questions.js` = **`395833c8bde471067556f59f2cbed7cdc8eacb13`** (로컬 파일과 원격 blob 동일)
* `questions.js` 로컬 SHA-256 = **`da4a2990059d798c5ec8f36b00a9f7893e36e0927982517df69e8a08670e6ec2`**

**⚠️ GitHub Pages 확인 실패 — 사이트 404**

* `https://jyk3220-hash.github.io/chem-prep/` · `/questions.js` · `/index.html` 모두 **HTTP 404** (푸시 후 2분·3분 대기 후 재확인, 동일)
* `gh api repos/jyk3220-hash/chem-prep` → `"private": true`, `"has_pages": false`
* 같은 계정의 다른 앱도 모두 404: `/cadence-lang/`, `/career-pacemaker/`, `/saju-mate/`, 계정 루트 `/` 전부 **404**, 네 저장소 모두 `private: true`(updatedAt 2026-12-01T13:16–13:17Z)
* 즉 이번 배치의 문제가 아니라 **계정 전체의 Pages 공개가 내려간 상태**다. 저장소를 public으로 되돌리거나(무료 플랜 기준) 유료 플랜에서 private Pages를 켜야 링크가 살아난다.
* 저장소 공개 여부·공개 범위는 사용자가 정할 일이라 내가 바꾸지 않았다. 커밋·푸시는 정상이며, Pages가 복구되면 그대로 반영된다.

---

## 7. 다음 배치 (Ch.41–54, 마지막)

* **Ch.40 끝(p.161) → Ch.41 시작 = PDF 162쪽(1-based) `41 Material Properties and Testing`** 에서 이어간다.
* 대상: **id 1402–1562, 161문항**, PDF **p.162–228**

| 장 | 제목 | PDF | 문항 | id |
|---|---|---|---|---|
| 41 | Material Properties and Testing | 162–166 | 14 | 1402–1415 |
| 42 | Engineering Materials | 167–170 | 11 | 1416–1426 |
| 43 | Reaction Kinetics | 171–178 | 16 | 1427–1442 |
| 44 | Diffusion | 179–183 | 11 | 1443–1453 |
| 45 | Vapor-Liquid and Gas-Liquid Separation Processes | 184–190 | 16 | 1454–1469 |
| 46 | Solid-Liquid Processes | 191–192 | 2 | 1470–1471 |
| 47 | Control Loops and Control Systems | 193–203 | 23 | 1472–1494 |
| 48 | Instrumentation and Control System Hardware | 204–206 | 6 | 1495–1500 |
| 49 | Plant and Process Design | 207–209 | 7 | 1501–1507 |
| 50 | Engineering Economics | 210–217 | 20 | 1508–1527 |
| 51 | Toxicology | 218–220 | 10 | 1528–1537 |
| 52 | Industrial Hygiene | 221–222 | 3 | 1538–1540 |
| 53 | Discharge Water Quality | 223–226 | 15 | 1541–1555 |
| 54 | Air Quality | 227–228 | 7 | 1556–1562 |

주의할 점: Ch.41–42는 응력-변형률 선도·재료 시험 도표가, Ch.47·48은 제어 루프 블록선도가 많아 **그림 문항 발문 절단**을 우선 확인해야 한다. Ch.50(공학경제)은 표(현금흐름·이자표)가 본문에 들어가므로 표 데이터와 해설 수치를 함께 대조해야 한다.

## 8. 남은 위험

* 스캔본이라 문장 단위 자동 대조가 불가능해 54쪽을 눈으로 읽는 방식이다. 150 dpi로 판독했고, 도표·회로 안의 미세 수치는 앱 그림 자산·회로 재계산으로 교차 확인했다.
* 앱이 원서에 덧붙인 "오답이 이렇게 나온다"식 서술은 산술을 다시 계산해 46건을 정정했다. 재현 가능한 계산으로 특정 보기에 대응하지 않는 서술은 수치를 단정하지 않는 문장으로 일반화했다.
* `stemKo`·`givenFind`·`keyTerms`는 문항별로 원서 조건과 대조해 모순이 없음을 확인했고, 이번 배치에서는 C32-1·C40-1·2·5에서만 수정했다.
