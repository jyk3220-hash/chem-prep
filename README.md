# ChemPrep — FE / PE Chemical 문제은행

**FE Chemical**과 **PE Chemical** 두 시험을 한 앱에서 오갑니다. **822문항**이 들어 있고, 도표 238개(FE 172 + PE 19 + PPI PE 47)를 문항에 붙였습니다.

| 시험 | 팩 | 내용 | 상태 |
|---|---|---|---|
| FE | **2020 공식 모의고사** (`fe-chemical-2020`) | NCEES *FE Chemical Practice Exam* 100문항 | 완료 |
| FE | **PPI Chapters 1-54** (`fe-chemical-pp`) | PPI *FE Chemical Practice Problems* — 54장·**562문항 전권** (Ch.28은 편집 안내면, 문제 0) | **완료 (전권)** |
| PE | **NCEES PE 공식 모의고사** (`pe-chemical-ncees`) | NCEES *PE Chemical Practice Exam* (©2019) **80문항 전 문항** + 공식 정답·해설 | **완료** |
| PE | **PPI PE 모의고사** (`pe-chemical-ppi`) | PPI *PE Chemical Practice Exam* (52쪽) Morning 40 + Afternoon 40 = **80문항 전 문항** + 공식 정답표 | **완료** |

PE 두 팩 **160문항 모두** `detail`("전체 풀이 자세히 보기")이 있습니다(2026-11-30 보강, 158문항 신규 작성).

상단 **FE Chemical / PE Chemical** 스위처로 시험을 바꿉니다. PE에는 **NCEES 공식 모의고사**와 **PPI 모의고사** 두 팩이 있고, 고른 팩에 따라 모의고사 출제 범위도 그 팩으로 바뀝니다(20/40/80문항). 과목 필터·복습·공식 카드는 PE 기준으로 동작합니다.

## 현재 상태 (2026-12-09)

### 2026-12-09 수정 — 중 버그 2건 (모의고사 세션 시간 · PPI 정답키)

* **PE 80문항 풀세트 시간 불일치** — 계획 카드는 "세션당 3시간 35분"인데 실제 타이머는 160분(2시간 40분)으로 고정돼 있었습니다. 타이머가 0이 되면 자동 제출·채점되므로, 3시간 35분을 예상한 사용자는 마지막 55분을 쓰지 못했습니다. NCEES 기준(80문항 · 세션 4시간 · 총 8시간, 휴식 50분 별도)으로 **카드 문구·휴식 화면·타이머를 모두 240분**으로 통일했습니다. 세션 길이는 이제 계획 데이터의 `sessionMins` 한 값에서 문구(`durText`)와 타이머가 함께 계산됩니다. FE 100문항 풀세트(각 2시간 40분)는 그대로입니다.
* **PPI 정답키 파일 드리프트** — `data/pp_answer_key.json` Ch.47 8번이 `A`로 남아 `verify_extract.py`가 `C47-8: answer D != PDF key A`로 실패했습니다. 원서 스캔(47-8 해설면)은 "The answer is (D)"이고 앱·빌더·해설도 D(귀환 경로에 H가 있어 `E=R/(1+CGH)`)이므로 키를 **D로 갱신**하고 사유를 파일 안 `_revisions`에 남겼습니다. 앱 데이터(`questions.js`)는 변경 없습니다.

검증: `verify_extract.py` OK · `verify_ppi_pe.py` · `test_app.py` · `test_fe_smoke.py` · `test_pe.py` · `test_ppi_pe.py` · `test_sync.py` · `test_ux_fixes.py` 전부 통과. PE 80문항 시작 직후 타이머 실측 `3:59:59`, 1부 제출 후 휴식 화면 "2부는 40문항 · 4시간입니다". (컨테이너 `/dev/shm` 64MB 제약 때문에 테스트 실행 사본에서만 브라우저 인자 `--disable-dev-shm-usage`를 붙였고, 앱 소스는 그대로입니다.)

### 2026-12-06 UX 개선 — 닐슨 휴리스틱 평가 상(`상`)·중(`중`) 14건 반영

평가 리포트 `chem-prep-heuristic-evaluation.md`(상 4 · 중 10)의 처방을 그대로 반영했습니다. 데이터(`questions.js`)·문항 수(822)·채점 로직은 그대로입니다.

* **S-01 채점 직후 판정이 화면 위로 사라짐** — `#sFeedback`을 `block:'start'`로 스크롤하고 `scroll-margin-top:calc(var(--header-h) + 10px)`을 걸어, 정답/오답 줄이 헤더 바로 아래(390·360 모두 y≈135)에 고정됩니다.
* **S-02 시험 타이머가 고정되지 않음** — `html,body{overflow-x:clip}`으로 sticky를 되살리고, `.exambar{top:var(--header-h)}`에 JS 실측 헤더 높이를 넣었습니다. 긴 문항을 끝까지 스크롤해도 타이머가 헤더 바로 아래(360에서 scrollY 842, bar top 61)에 남습니다. 시험 중에는 FE/PE 스위처를 숨겨 상단 고정 UI를 44px 줄였습니다.
* **E-01 '불러오기' 무검증 덮어쓰기** — `JSON.parse` + 학습 기록 스키마(`answers`/`memo`/`flags`/`bookmarks`/`sm2`/`tags` 중 1개 이상) 검증, Gist 파일(`{state:{…}}`) 자동 인식, "이 파일의 답안 N개로 지금 기록(답안 M개)을 바꿀까요?" 확인, 스낵바 `되돌리기`(5.2초), 내보내기=주요 버튼·불러오기=보조로 위계 교체.
* **A-01 수식 잘림** — ≤430px에서 `.katex` 0.92em, 얇은 가로 스크롤바, 넘치는 수식에 `.ovf` 그림자 + "⇄ 수식이 길어요 — 좌우로 넘겨 보세요" 한 줄.
* **S-03 동기화 미설정 표시** — 홈 카드에 `이 기기에만 저장되고 있어요 · 기기 간 동기화 켜기`(누르면 동기화 모달).
* **M-01 '오답 N개' 집계 오류** — 버튼을 `복습 N개`로 바꾸고 `오답 n · 표시 n · 북마크 n` 내역을 함께 표시. 제출·시험에서 자동으로 담긴 표시는 `flags[id]='auto'`로 저장해 배지에서 `자동 복습`으로 구분(직접 누른 표시는 `표시`), 병합에서도 수동 표시가 우선.
* **M-02 틀린 이유 패널 불일치** — 이전 문항 패널(`#rvTagHost`)을 없애고, 평가 바(`#ratebar`) 안에 현재 카드의 태그 3개를 그립니다.
* **M-03 틀린 이유가 해설 맨 끝** — 판정 줄 바로 아래(390에서 y≈164) 칩 줄로 이동.
* **C-01 팩 카드 선택 표시** — 미정의 `var(--acc)`(검정 폴백) 대신 `--pri` 테두리, `opacity:.78` 제거(메타 대비 3.12:1 → 6.08:1), `aria-pressed`, 미선택 배지 `이 팩으로 풀기`.
* **E-02 '1부 제출 · 휴식' 무확인** — "1부를 제출하고 휴식으로 넘어갈까요? 답한 문항 n/m · 제출한 1부는 다시 열 수 없어요." 확인 후 실행(2부 제출도 답한 문항 수 표시).
* **V-01 홈 중복 신호** — 상단 `n / 100` 배지와 팩 카드 `✓` 제거(진행률은 통계 타일 1곳).
* **A-02 44px 미만 탭 타깃** — `.iconbtn` 44×44, `.btn.sm`·`.chip`·`.lab`·`.sel/.inp`·`#refTabs button`·`#lbClose`·`#shClose` 최소 높이 44, `.aidbtn` 44.
* **A-03 대비** — `--mut` `#64748b`→`#55637a`(4.40→5.63:1), 글자가 얹히는 청록 면은 `--pri-solid`(라이트 `#0f766e` 5.47:1 · 다크 `#2dd4bf`+`#06231f` 8.90:1)로 분리, 알림 배지 다크 대비 수정, 통계·내비 라벨 11.5px.
* **A-04 모달·시트·라이트박스 접근성** — `role="dialog"` `aria-modal="true"` `aria-labelledby`, 열 때 첫 컨트롤로 초점, Tab 순환, ESC 닫기, 닫을 때 원래 요소로 초점 복귀.

검증: `test_ux_fixes.py`(신규, 390·360·1280 라이트 + 다크 = 120 check) · `test_app.py` · `test_pe.py` · `test_ppi_pe.py` · `test_sync.py` · `test_fe_smoke.py` 전부 통과.

## 이전 상태 (2026-12-01)

### 2026-12-01 해설 전수 검수 — 원서(책)와 웹앱 불일치 5문항 정정

822문항 전체를 원서 PDF와 대조했습니다(정답표 + 해설 문장·수치). 전체 결과는 `AUDIT-2026-12-01.md`에 있습니다.

* **PE PPI 정답 4건 정정** — 책자 인쇄 28쪽 버블 정답표를 다시 확대 판독하고 해설의 `The answer is (X)`와 1:1로 대조한 결과, 62·63·64·66번이 앱과 달랐습니다.
  * **PP62** C(69,000) → **A(18,000)** : 원서는 플래싱 후 *증기* 질량유량 17,583을 답으로 인쇄(총 86,912, 액체 69,329 — 세 값 모두 해설에 병기)
  * **PP63** B(7.5×10⁴) → **D(7.9×10⁴)** : 제거율을 반영한 출구 톨루엔 분압 34.81 mmHg → 응축온도 84.1 °F, 열부하 79,126 Btu/hr
  * **PP64** A(0.78) → **C(1.7 kg/min)** : 신선공기 유입수분 3.674 − 실1 0.816 − 실2 1.165 = 1.69
  * **PP66** D(4.0 m³) → **C(2.2 m³)** : 368 K에서 k=31.56 h⁻¹·K=2.474, −r=85.30 → V=344(0.55)/85.30=2.218
* **PP52 해설 계산 정정** (정답 B 유지) — 양 끝점으로 43,070 cal/mol을 구해 놓고 50,000을 답으로 적어 계산과 정답이 14% 어긋나 있던 것을, 원서가 쓴 948 K·1000 K 두 점(→50,364 cal/mol)으로 고쳤습니다.
* **나머지 817문항은 원서와 일치** — FE 2020 100/100, FE PPI 562/562(장별 정답 키 + 표본 20문항 페이지 대조), PE NCEES 80/80(정답표 p.30). FE 2020 Q19 정정과 PE PPI 6·47번의 "원서 정답 유지 + 실제 값 병기"도 그대로입니다.
* 검증: `verify_extract.py` OK · `verify_ppi_pe.py` PASSED · `test_app.py` OK · `test_pe.py` OK(3 뷰포트) · `test_sync.py` OK · `audit_katex.py` 822문항 오류 0.

### 2026-12-01 수정 — 오답·복습 재풀이, 트랙 분리, 모의고사 연동, 수식·아이콘

* **오답·복습은 이제 백지에서 시작합니다.** 이전 답안은 카드에 미리 선택·잠금되지 않고(영구 기록 `answers`는 그대로 보존), 선지를 새로 골라 다시 푼 뒤 `답·해설 보기`를 누르면 정답·오답이 표시됩니다. 세션 선택 상태는 `rv.pick`으로 분리했습니다.
* **`모름` / `앎` 평가 후 카드가 실제로 넘어갑니다.** 세션 대기열(`rv.queue`)에서 현재 카드를 빼고 다음 카드의 본문·선지·해설·틀린 이유 태그(`#rvTagHost`)를 함께 다시 그립니다. `모름` 카드는 대기열 끝으로 돌아가고, `앎` 카드는 오늘 목록에서 빠집니다.
* **FE / PE 오답·복습 분리.** `오답 N개`·`오늘 복습`·하단 배지·대기열이 모두 현재 트랙만 셉니다. 상단 트랙 전환은 `공식·단위`·`오답·복습`·`모의고사` 탭을 유지한 채 그 탭만 다시 그립니다.
* **모의고사 채점 연동.** 선지를 누르는 즉시 `답 N`이 올라가고, 종료 시 **오답·미응답·표시** 문항이 영구 `flags`에 저장되어 복습 대기열·백업 JSON·Gist 동기화에 모두 반영됩니다. 성적표 영역 수는 고정 `14개`가 아니라 실제 출제된 영역 수입니다.
* **FE 2020 Q19 해설 정정.** 주기율표 그림(`assets/q19.png`)의 열 표시는 C1=I족(1)·C2=II족(2)·**C3=VIII족 철족(Fe·Ru·Os·Hs)**·**C4=III족 붕소족(B·Al·Ga·In·Tl)**·C5=VII족 할로겐입니다. 기존 해설이 C3를 13족(붕소족), C4를 15족(질소족)으로 잘못 적었던 것을 NCEES 공식 해설(“Elements in C3 (iron group) and C4 (boron group)”)에 맞춰 고쳤습니다(`solution`·`memo`·`explanation`·`detail`, 원천 빌더 `data/b2.py`·`meta1.py`·`meta2.py`). 보기·정답(`C`, `D`)은 그대로입니다.
* **수식·아이콘.** 전 822문항을 브라우저로 렌더해 `$…$` 밖으로 새어 나온 LaTeX(`e^{+5t}` 등 14문항 17곳)를 보완하고 0건을 확인했습니다(원천 빌더 `data/meta1.py`·`pp_c07.py`·`pp_c08.py`·`pe_a6.py`·`ppi_pe_a7.py`도 함께 수정 후 재생성). 깨지던 `⚑ ⚐ ⏸ ⇅ ✕ ★ ☆` 등은 인라인 SVG 아이콘으로 교체했고, 압력 변환에 `psig`(계기압, `psia = psig + 14.696`)를 추가했습니다.

## 이전 상태 (2026-11-30)

### PE Chemical (PPI 모의고사 80문항 — 2026-11-30 추가)

* **80문항 전 문항** — id **3001~3080**, label `PP1`~`PP80`, `session` = Morning(1~40) / Afternoon(41~80).
* 공식 정답표(책자 인쇄 28쪽)와 문항별 해설의 `The answer is (X)`를 **양쪽에서 대조해 80/80 일치**. 인쇄 정답표의 일부 버블은 판독이 갈려 계산·해설로 확정했습니다(30번 0.21 mg/L, 38번 100 m², 46번 190 lbm, 61번 1.8×10⁴ ft³, 73번 8.4 m).
  * **2026-12-01 재판독**: 위 80/80은 버블판 판독이 섞여 62·63·64·66번 4건이 실제로는 어긋나 있었습니다. 정답표를 다시 읽어 **A·D·C·C**로 정정하고 해설도 원서 계산으로 다시 썼습니다(→ `AUDIT-2026-12-01.md`).
* 유형: `mcq` 74 · `multi` 2(42·80) · `match` 2(33 밸브 기호·60 용기 기호) · `plot` 2(18·27 도표 위 표시).
* 12·14번은 책자에서 **빈칸 채우기**(정답 sensor / loop)인데 앱에 텍스트 입력형이 없어 같은 ISA 용어 4지선다로 옮겼습니다.
* 문항마다 영문 지문 + 4파트 한글 해설 + PE Reference Handbook 2.6 실제 페이지 + 한글 해석 + 핵심 용어.
* 도표 **47개**(`assets/pe_ppi_*.png`, 300 dpi): 벤추리·연소실·증류탑·3성분 선도·냉동사이클·배관계·밸브/용기 기호 등. 테두리 2 px 흰 여백 검사로 잘린 획·라벨이 없음을 확인했습니다. 29번(펌프·게이트밸브·체크밸브·300/100 ft 입상관)과 58번(개방 탱크 분지 배관, 1~4점)은 원서 스캔이 360 px에서 판독이 어려워 **matplotlib로 다시 그렸습니다**(`redraw/draw_ppi_figs.py`, 흰 배경·15 pt 라벨, 원서의 치수·승강 방향·밸브 위치 그대로).
* **전체 풀이**: 80문항 모두 `detail`("전체 풀이 자세히 보기")이 있고, 원서 조건·공식과 PE Handbook 2.6 페이지를 근거로 결론 → 지배식 전개 → 단위 환산·검산 → 오답(보기) 분석 4단으로 정리했습니다. 6·47번은 PPI 인쇄 정답이 갈린 이유까지 함께 적었습니다.
* **검증**: `verify_ppi_pe.py`(스키마·정답 80/80·도표) + `test_ppi_pe.py` 80문항 × 3 뷰포트(360×640 / 390×844 / 1280×800)에서 KaTeX 오류 0, 콘솔 오류 0, 가로 넘침 0, 이미지 로드 실패 0, 채점 불일치 0.
* **문장부호·수식 정리(2026-11-30)**: 전 822문항을 브라우저로 열어 **KaTeX 오류(.katex-error·오류색 수식) 0, 화면에 남은 LaTeX 명령(`\text`·`\cdot`·`\n` 등) 0**을 확인했습니다. `\text{...}` 안의 가운뎃점(·)은 KaTeX가 오류로 표시해 `\text{V}\cdot\text{cm}` 형태로, `$$...$$` 사이의 잘못된 `\n`은 실제 줄바꿈으로, `\text{(C) … \gt …}`는 수식 모드로 고쳤습니다.
* **fx-991CW 계산기 팁(2026-11-30)**: **822문항 전부 `calcTip` 보유(빈 항목 0)**. FE 2020 68개 + PPI 100개를 새로 썼고, 기존 `TI-36X Pro` / `[2nd]` 표기 5개(Q2·3·7·9·60)를 fx-991CW 키 경로(`HOME` → `Calculate`/`Equation`/`Statistics`/`Table`/`Matrix`, `CATALOG` 확률·단위환산, `SHIFT`+`ln`(e^x), `x^-1`, `x^y`)로 다시 썼습니다. 계산이 필요 없는 개념·윤리·이론 문항은 억지 계산 대신 `계산 불필요 — OO 판별` + 그 문항의 판별 포인트(단위·부호·정의·도표 읽기)를 적었습니다.
* **풀이 단계 2단 미만 0**: FE 2020 5문항(Q3·7·10·15·34)과 PPI 1문항(C2-4)의 `detail`을 2~3단으로 나눠 `steps`가 2개 이상 나오게 했습니다.

* **원서 특이사항**: 6번과 47번은 같은 단열포화기 조건(75°F → 50°F, 14.7 psia)인데 PPI 공식 해설이 서로 다른 답(0.71 / 12%)을 싣고 있습니다. 앱은 **공식 정답표 값 그대로 채점**(6번 B, 47번 C)하되, 두 문항 해설에 **엔탈피 수지로 계산한 실제 값 0.11(11%)**과 두 인쇄값이 갈린 이유를 함께 적었습니다(6번 해설이 $c_p(T_1-T_2)$ 항의 부호를 뒤집어 0.71이 됨). 73번 관 길이는 U튜브 **2패스 기준 패스당 길이**(8.4 m)로 채점합니다.

### PE Chemical (NCEES 공식 모의고사 80문항)

* **80문항 전 문항** — id **2001~2080**, label `Q1`~`Q80` (FE 기록 `1..100`·`1001..1562`와 충돌 없음 → 기존 학습 기록 100% 보존).
* **NCEES PE Chemical CBT 출제기준(2020-01-01 시행) 7개 지식영역** 그대로 필터 구성: Mass/Energy Balances · Thermodynamics · Heat Transfer · Chemical Reaction Engineering · Fluids · Mass Transfer · Plant Design and Operation (문항별 하위영역 `subTopic` 표시).
* 유형: `mcq` 76 · `multi` 1(6지선다) · `match` 1(ISA 기호) · `plot` 1(3성분 선도에 조성 표시) · `numeric` 1(공식 허용범위 2,230–2,250).
* 문항마다 영문 지문 + 4파트 한글 해설(접근 전략·풀이 단계·함정 포인트·계산기 팁) + **PE Chemical Reference Handbook 2.6 실제 페이지** 참조(80/80 텍스트 대조 통과) + 한글 해석 + 핵심 용어.
* 도표 **19개**(`assets/pe_ncees_*.png`): PFD, 엔탈피-농도 선도, P-h·h-s 선도, 플랜트 계통도, P-T 상태도, 보일링 곡선 4종(보기 이미지), McCabe-Thiele, Eckert 압력손실 선도, 3성분 선도, 펌프 곡선 2종, 여과 곡선, P&ID, 용기·증발기 도면.
* 공식 정답키 대조 **80/80** 일치(2번은 허용범위, 62·69번은 정답 표시형).
* **전체 풀이 80/80** — 문항마다 `detail`에 결론 → 지배식 전개(핸드북 2.6 해당 페이지) → 단위 환산·검산 → 보기별 오답 분석을 넣었습니다. 차트 판독(12·14·56·61번)·도해(29·62번) 문항은 읽는 순서와 좌표 기준을 따로 적었습니다.
* PE 전용 모의고사: **20문항 / 40문항 / 80문항(2부·40+40, 세션당 4시간)** — NCEES 80문항·총 8시간(휴식 50분 별도) 형식.

### FE Chemical

* **662문항** = 2020 모의고사 100 + PPI Ch.1~54 562. id 662개 고유, PPI label(`C1-1`~`C54-7`) 562개 고유·중복 0, 장별 번호 1..n 연속.
* **14개 학습 영역 전부 열림** — Mathematics / Probability and Statistics / Engineering Sciences / Materials Science / Chemistry and Biology / Fluid Mechanics / Thermodynamics / Material and Energy Balances / Heat Transfer / Mass Transfer and Separation / Solids Handling / Chemical Reaction Engineering / Economics+Process Design / Process Control+Safety, Health, and Environment+Ethics.
* 문항마다 영문 지문 + 4지선다(`mcq` 651 / `multi` 4 / `match` 5 / `numeric` 1 / `plot` 1) + 4파트 해설(접근 전략·풀이 단계·함정 포인트·계산기 팁) + FE Handbook 10.6 참조 + 한글 해석 + 용어 + `detail` 전체 풀이.
* 도표 **`assets/` 239개**(2026-12-26 기준) — 문항이 참조하는 234개는 모두 존재합니다. 참조되지 않던 원문 해설면 크롭 5개(`q14sol`·`q41sol`·`q62sol`·`q78sol`·`q87sol.png`)는 2026-12-26에 정리했습니다.
* 정답키 대조 **2020 100/100 · PPI 562/562** (PDF SOLUTIONS의 `The answer is (X)`와 1:1).
* **PE 스크리닝 완료(2026-11-29)**: 80문항 × 3 뷰포트(360×640 / 390×844 / 1280×800) = 240회 렌더에서 KaTeX 오류 0, 콘솔 오류 0, 가로 넘침 0, 이미지 로드 실패 0, 정답 채점 불일치 0.
* **전수 스크리닝 완료(2026-11-29)**: 데이터 검사(662 id·필수 필드 누락 0·이미지 참조) + 브라우저 렌더 662문항 × 3 뷰포트(360×640 / 390×844 / 1280×800) = **1,986회**에서 KaTeX 오류 0, 마크다운 `**`·표 파이프 잔여 0, 렌더 안 된 `$$` 0, 가로 넘침 0, 이미지 로드 실패 0, 콘솔 오류 0. 이 과정에서 Q19 채점 불가 정답 표기, 수식으로 먹히던 금액 표시, HTML 표 안에 남은 `**` 등을 고쳤습니다.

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

배포: `main` 브랜치에 push하면 GitHub Pages(`https://jyk3220-hash.github.io/chem-prep/`)에 그대로 올라갑니다(`.nojekyll` 포함).

## 탭 구성

| 탭 | 내용 |
|---|---|
| **📘 과목별 풀기** (`study`) | **문제 팩 선택**(2020 / PPI) · PPI는 **장(Chapter) 필터**(Ch.1~54, 53개 — 문제 0인 Ch.28 제외) · 14개 영역 필터 · 진행률/정답률 · 즉시 채점 · ①접근 전략 ②핸드북 참조 ③풀이 단계 ④함정 포인트(+계산기 팁) · 문제별 메모 자동 저장 |
| **⏱ 모의고사** (`exam`) | FE는 25/50/100문항(100문항은 **1부–휴식–2부**), PE는 20/40/80문항(80문항은 40+40 2부) · 미니 타이머 · 선지 클릭 즉시 `답 N` 갱신 · 번호판 바텀시트 · 표시(플래그) · 실제 출제 영역 수대로 표시되는 점수표 |
| **🔁 오답·복습** (`review`) | 현재 트랙(FE/PE)의 오답·깃발·북마크만 수집 · **카드는 백지에서 시작해 다시 풀 수 있음** · SM-2 간격반복(`모름` 10분 뒤 / `앎` 1→6→×EF) · 틀린 이유 1탭 태그 · 되돌리기 스낵바 1회 · 모의고사의 오답·미응답·표시 문항 자동 유입 |
| **📐 공식·단위** (`ref`) | `[단위변환]` psia/psig·atm·bar, Btu/kJ/kcal, 유량·점도·온도 · `[공식·개념 요약]` 시험별 1분 요약 카드(FE 14영역 / PE 7영역) + 핸드북 섹션별 공식 카드(FE 10.6 / PE 2.6) + 영문 용어 사전(검색) |

문제 카드의 지문·한글 해석·접근 전략·풀이 단계 note·함정 포인트·`전체 풀이 자세히 보기`(`q.detail`)는 모두 `mdHTML()`을 거칩니다. 굵게(`**…**`), 기울임, 인라인 코드, `*`·`-`·`1.` 목록, 파이프 표(`| … |`), 빈 줄 문단을 지원하고, `$…$`/`$$…$$` 수식·손으로 쓴 HTML 표·`<img>`·`&#36;` 엔티티는 그대로 보존합니다(문장 속 달러 금액이 수식으로 짝지어지지 않도록 `mny` 처리).

## ☁️ 기기 간 동기화 (비공개 GitHub Gist)

1인용 진도 동기화입니다. 학습 기록을 **Secret Gist**(`public:false`) 한 곳에 두고, 다른 기기에서 같은 Gist ID로 이어서 풉니다.

| 항목 | 내용 |
|---|---|
| 진입 | 상단 **☁️** 버튼, 또는 **⇅ 백업/복원** 모달 안의 `☁️ 기기 간 진도 동기화` 섹션 |
| 토큰 | `https://github.com/settings/tokens/new?scopes=gist&description=ChemPrep-Sync` — classic PAT, `gist` 권한만 체크된 페이지 |
| Gist ID | 비워 두면 `POST /gists`로 새 비공개 Gist를 만들고 ID를 저장, 두 번째 기기에서는 그 ID를 붙여 넣음 |
| API | `POST/GET/PATCH https://api.github.com/gists[/{id}]`, 파일 `chem-prep-progress.json` |
| 자동 | 시작 시 `GET`→병합, 학습 기록이 바뀌면 **1.5초 디바운스** 후 `PATCH`(여러 입력은 한 번으로 묶임) |
| 상태 | 헤더 아래 `☁️ 동기화됨 (방금 전)` / `🔄 저장 중...` / `⚠️ 동기화 오류` |

**저장 위치 분리** — 토큰·Gist ID는 `localStorage['chemp-sync-v1']`에만 있고, 학습 데이터(`chemp-v2`), JSON 백업, Gist 본문 어디에도 들어가지 않습니다(토큰은 `Authorization` 헤더로 api.github.com에만 전송). 브라우저 저장소에 남는 값이므로 **`gist` 권한만 가진 전용 토큰**을 쓰고, 토큰 페이지에서 `Gist` 하나만 체크된 상태로 발급받는 것을 권장합니다.

**충돌 병합** — 한쪽으로 덮어쓰지 않고 레코드 단위로 합칩니다. 각 레코드의 변경 시각(`chemp-sync-v1.mt`)이 있으면 그것을, 없으면 문항 기록은 `ts`·시도 횟수, SM-2는 `last`·`due`를 기준으로 최신·큰 쪽을 남깁니다. 오답/북마크는 합집합(더 새로운 삭제만 반영), 메모는 양쪽 내용을 모두 보존(`---`로 이어 붙임), 모의고사 기록은 `(시작시각, 플랜, 문항수)` 단위로 합칩니다. 기기별 값인 현재 팩·진행 위치(`pos`)와 진행 중인 모의고사(`exam`)는 동기화하지 않습니다.

## 데이터 스키마 (`questions.js`)

```jsonc
{
  "meta":   { "exam": "FE", "edition": "2020 NCEES Practice Exam", "handbook": "FE Reference Handbook 10.6",
              "packs": { "FE": [
                { "id": "fe-chemical-2020", "name": "2020 NCEES Practice Exam", "short": "2020 공식 모의고사", "live": true, "count": 100 },
                { "id": "fe-chemical-pp",   "name": "PPI Chapters 1-54", "short": "PPI Chapters 1-54", "live": true,
                  "count": 562, "problems": 562, "openChapters": [1, 54],
                  "note": "Chapter 28 (Transport Phenomena) is an editorial note page: PPI states that transport-phenomena problems are folded into the representative chapters, so it carries no problems.",
                  "chapters": [ { "ch": 1, "title": "Units", "pages": [1,1], "problems": 3,
                                  "filter": "math", "topic": "Mathematics", "open": true, "count": 3, "startId": 1001 }, …54개 ] }
              ] } },
  "questions": [{
    "id": 1001, "label": "C1-1",            // PPI 문항: 1001~1562 / 2020 문항: 1~100 (label 없음)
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
* `meta.topics` 17개는 FE Chemical 시험 명세(NCEES 지식영역·문항 범위)이고, 학습 필터 14개(`meta.filters`)는 이를 묶은 단위입니다.

* `numeric` 정답은 `{ "value": 714.5, "tolerance": 0.0028, "display": "714–715 lb" }` (허용오차 = 상대비).
* `match` 정답은 `{ "행 라벨": ["보기 라벨", …] }`, `plot`은 `plot.frame` 안의 정규화 좌표로 클릭 채점.
* 금액(`$5,031`)은 `&#36;` 엔티티로 저장돼 KaTeX 수식과 충돌하지 않습니다.

## 재생성 · 검증

```bash
python3 data/build_data.py     # 2020 NCEES 100문항 → questions.json
python3 data/pp_build.py       # PPI Ch.1~54 562문항 병합 + 54장 맵(meta.packs) → questions.js/json, data/pp_chapters_map.json
python3 verify_extract.py      # 662문항 스키마·이미지·LaTeX·정답 대조(2020 100/100 · PPI 562/562)
python3 test_app.py            # Playwright 360×640 / 390×844 / 1280×800 E2E (+팩 전환·장 필터)
python3 test_sync.py           # 비공개 Gist 동기화 E2E (모의 api.github.com: 생성·병합·디바운스·오류·해제)
python3 verify_ppi_pe.py       # PPI PE 80문항 스키마·정답표 80/80·도표 테두리 검사
python3 test_ppi_pe.py         # PPI PE 80문항 × 3 뷰포트 렌더·채점·도표·KaTeX
python3 test_fe_smoke.py       # FE 회귀 스모크(팩·필터·표본 문항·모의고사 플랜)
python3 screen_data.py         # 데이터 전수 스크리닝(고유 id·label·필수 필드·정답키·이미지 참조)
python3 screen_browser.py --viewports 390x844   # 662문항 렌더 전수(뷰포트당 ~4분, 3개 뷰포트 = 1,986회)
python3 probe_money.py         # 금액이 수식으로 먹히는 곳 탐지
python3 check_live_md.py       # 라이브 바이트 일치 + 상세 풀이 스모크
```

반드시 `build_data.py` 다음에 `pp_build.py`를 실행합니다(뒤가 앞의 결과에 병합).

* `verify_extract.py`는 2020 팩은 PDF 60쪽의 **공식 정답표를 직접 파싱**해 대조하고,
  PPI 팩은 `data/pp_answer_key.json`(장별 `The answer is (X)`)과 대조하며 54장 맵의 페이지·문항 수 합(562)도 검사합니다.
* `test_app.py`는 `LD_LIBRARY_PATH`용 라이브러리를 `../_browser_libs`에서 찾습니다(이 컨테이너의 chromium 의존성).

## PPI 54장 맵

* `data/pp_chapters_map.json` — 54장의 제목·PDF 페이지 범위·문항 수·14개 영역 매핑·열림 여부.
* `data/pp_meta.py` — 같은 표의 원본(빌드 입력). 문항 수는 각 장 **SOLUTIONS 면의 최대 문항 번호**로 확인했습니다.
* Batch 1 = **Ch.1~8 (57문항, id 1001~1057)**: Units / Algebra / Vectors / Analytic Geometry / Trigonometry / Linear Algebra / Calculus / Differential Equations.
* Batch 2 = **Ch.9~13 (61문항, id 1058~1118)**: Numerical Methods / Probability and Statistics / Fluid Properties / Fluid Statics / Fluid Dynamics.
* Batch 3 = **Ch.14~20 (82문항, id 1119~1200)**: Fluid Measurement and Similitude / Compressible Fluid Dynamics / Fluid Machines / Properties of Substances / Laws of Thermodynamics / Power Cycles and Entropy / Mixtures of Gases, Vapors, and Liquids.
* Batch 4 = **Ch.21~27 (82문항, id 1201~1282)**: Inorganic Chemistry / Combustion / Organic Chemistry / Biochemistry / Conduction / Convection / Radiation.
* Batch 5 = **Ch.29~35 (64문항, id 1283~1346)**: Trusses / Pulleys, Cables, and Friction / Centroids and Moments of Inertia / Indeterminate Statics / Kinematics / Kinetics / Kinetics of Rotational Motion.
* Batch 6 = **Ch.36~40 (55문항, id 1347~1401)**: Energy and Work / Electrostatics / Direct-Current Circuits / Alternating-Current Circuits / Rotating Machines.
* Batch 7 = **Ch.41~42 (25문항, id 1402~1426)**: Material Properties and Testing / Engineering Materials.
* Batch 8 = **Ch.43~44 (27문항, id 1427~1453)**: Reaction Kinetics / Diffusion.
* Batch 9 = **Ch.45~46 (18문항, id 1454~1471)**: Vapor-Liquid and Gas-Liquid Separation Processes / Solid-Liquid Processes.
* Batch 10 = **Ch.47~48 (29문항, id 1472~1500)**: Control Loops and Control Systems / Instrumentation and Control System Hardware.
* Batch 11 = **Ch.49~50 (27문항, id 1501~1527)**: Plant and Process Design / Engineering Economics — **design 영역이 열려 14개 영역 전부 완료**.
* Batch 12 = **Ch.51~54 (35문항, id 1528~1562)**: Toxicology / Industrial Hygiene / Discharge Water Quality / Air Quality — **전권 완료(562/562)**.
* Ch.28(Transport Phenomena, p.107)은 편집자 안내면이라 열린 장에서 빠집니다(54장 − 1 = **53개 장 필터**).
* Batch 6에서 Ch.38·Ch.39의 문항 수를 12·16으로 정정(+4)해 전체가 558 → **562**가 되었고, 그 뒤 id가 1~4 밀렸습니다(Ch.1~35 id 불변 → `chemp-v2` 기존 기록 유지).
* 장별 제목·페이지·문항 수·id의 전체 표와 배치별 작업 메모는 `PP_PROGRESS.md`에 있습니다.

## 유지보수 주의

* 수식 안의 `<`·`>`는 HTML로 해석되어 뒤가 잘립니다. `\lt`·`\gt`를 쓰세요(`$-1\lt K\lt 3$`).
* `trapNote`에는 `**굵게**`가 적용되지 않으므로 강조 표시를 넣지 마세요.
* 문제 지문(`q.q`)은 블록 마크다운을 렌더하지 않으므로 표는 HTML `<table class="tbl">`로 씁니다.
* 360 px 화면에서 긴 수식이 넘치지 않도록 등호 단위로 2~3줄로 나누고, `check_b*.py`·`check_wide*.py`의 폭 검사를 돌립니다.
* 원서 오식·판독이 갈린 문항(Ch.8 Q11, Ch.36 Q11, Ch.43 Q7, Ch.45 Q11, Ch.46 Q1, Ch.50 Q18 등)은 지문·보기·정답을 원서대로 두고 해설·trapNote에 근거를 밝혔습니다. 전체 목록은 `PP_PROGRESS.md`의 '알려진 특이사항'.

## 데이터 출처

* 문제·정답·풀이: NCEES *FE Chemical Practice Exam* (2020) — 개인 학습용
* 문제·정답·풀이: PPI *FE Chemical Practice Problems*, Chapters 1-54 (스캔 PDF 228쪽) — 개인 학습용
* 핸드북 참조(`handbookRef`): NCEES *FE Reference Handbook 10.6* (섹션·키워드·인쇄면수)
