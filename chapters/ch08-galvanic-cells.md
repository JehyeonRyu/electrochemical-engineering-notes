# Ch 8. Galvanic Cells — 전지, 슈퍼커패시터, 연료전지

[← Ch 7](ch07-impedance.md) · [목차](../README.md) · [Ch 9 →](ch09-photoelectrochemistry.md)

## 1. 갈바니 셀의 분류
- **자발적 전기화학 반응 → 전기 에너지**
- **전지(Battery)**: 셀 내부에 채워진 반응물 사용, **닫힌계**
  - **1차 전지**: 재충전 불가
  - **2차 전지 (rechargeable)**: 재충전 가능
- **연료전지(Fuel cell)**: 연료(H₂, CO 등)와 공기를 **연속 공급**, **열린계**

## 2. Daniell 전지 (가장 단순한 예)
- Anode: $`Zn \rightarrow Zn^{2+} + 2e^-`$ ($`E^0 = -0.76`$ V)
- Cathode: $`Cu^{2+} + 2e^- \rightarrow Cu`$ ($`E^0 = +0.34`$ V)
- Overall: $`Zn + Cu^{2+} \rightarrow Zn^{2+} + Cu`$, $`E^0_{cell} = 1.10`$ V
- $`\Delta G^0 = -nFE^0_{cell} < 0`$ → 자발적. 실제 전압 $`E_{cell} = E^{eq}_c - E^{eq}_a`$
- 반응 진행 → Zn²⁺ ↑, Cu²⁺ ↓ → $`E_{cell} \to 0`$ → 전류 멈춤

## 3. 전지 성능 용어
| 용어 | 정의 | 단위 |
|---|---|---|
| 작동 전압 $`E_{wk}`$ | 실제 출력 전압, $`E_{wk} < E_{cell}`$, 방전 중 변화 | V |
| 용량 (Capacity) | 질량/부피당 얻을 수 있는 전하량 $`Q`$ | Ah/kg, Ah/L |
| 에너지 밀도 | $`Q \times E_{wk}`$ (질량당 = **specific energy**, 부피당 = **energy density**) | Wh/kg, Wh/L |
| 출력 밀도 | $`I \times E_{wk}`$ (**specific power** / **power density**) | W/kg, W/L |
| 사이클 안정성 | 성능 유지 가능한 충방전 횟수 | 회 |
| 자가방전율 | 미사용 중 방전 속도 (= shelf life) | |
| 과충전/과방전 | 활물질 소진 후 추가 충/방전 → 전해질 산화/환원 → 수명·안전성 저하 | |
| 에너지 효율 | 방전 에너지 / 충전 에너지 (충방전 전압 차이에서 손실) | % |

- 응용: 소형(전자기기, 의료기기) / 대형(자동차 **SLI** = starting·lighting·ignition, 비상전원, **load leveling**)

## 4. 1차 전지
### 알칼리 전지
- Zn(−, 겔화제 혼합) / 분리막 / MnO₂(+), 전해질 **KOH 수용액**
- 강알칼리 → Zn 전극의 자가방전·H₂ 발생 억제 (Ch 2 **혼합 전위** 참고)

$$Zn + 2OH^- \rightarrow ZnO + H_2O + 2e^-\quad (E^0 = -1.28\text{ V})$$
$$2MnO_2 + H_2O + 2e^- \rightarrow Mn_2O_3 + 2OH^-\quad (E^0 = +0.15\text{ V})$$
$$\text{Overall: } Zn + 2MnO_2 \rightarrow ZnO + Mn_2O_3\quad (E^0 = 1.43\text{ V})$$

### Zn–Ag₂O 전지 (산화은 전지)
- Anode: $`Zn + 2OH^- \rightarrow ZnO + H_2O + 2e^-`$
- Cathode: $`Ag_2O + H_2O + 2e^- \rightarrow 2Ag + 2OH^-`$
- Overall: $`Zn + Ag_2O \rightarrow ZnO + 2Ag`$ (~1.6 V)
- 전체 반응에 OH⁻/H₂O가 나타나지 않고 반응물·생성물이 모두 고체(활동도 1) → $`E_{cell} = E^0_{cell}`$ → **방전 중 전압이 일정(안정)**

### 리튬 1차 전지
- Anode: **Li 금속**, Cathode: MnO₂, (CFₓ)ₙ, Ag₂V₄O₁₁, SO₂, SOCl₂ 등
- 전해질: 리튬염(LiPF₆ 등)을 녹인 **유기 용매** (물과 반응하므로 비수계)
- Li 원자량 7 → **고용량** (3,830 mAh/g), 작동 전압 3~4 V, **자가방전 매우 낮음**
- **SEI (Solid Electrolyte Interphase)**: Li의 매우 낮은 표준전위(~−3 V) → 강한 환원제 → 용매 환원 → 리튬 알킬 카보네이트, Li₂CO₃, LiF 등이 표면에 퇴적
  - **전자 전도도 매우 낮음** (추가 환원 차단 → **부동화**, 낮은 자가방전)
  - **이온 전도도는 충분** (Li⁺ 투과) → 전류 계속 생성 가능

## 5. 2차 전지
### 납축전지 (Lead-acid)
- 자동차 SLI, UPS, 부하 조절에 가장 널리 사용. 방전 반응:
  - Anode(−): $`Pb + SO_4^{2-} \rightarrow PbSO_4 + 2e^-`$
  - Cathode(+): $`PbO_2 + 4H^+ + SO_4^{2-} + 2e^- \rightarrow PbSO_4 + 2H_2O`$
  - Overall: $`Pb + PbO_2 + 2H_2SO_4 \rightarrow 2PbSO_4 + 2H_2O`$ (≈ 2.0 V)
- 특징
  1. 황산 소모·물 생성 → **과량의 황산** 필요
  2. 황산 농도 감소 → 어는점 상승
  3. 양 전극에 PbSO₄(부도체) 생성 → 저항 증가
  → 방전이 진행될수록 전압 감소 (방전율이 클수록 더 빨리)
- **이론 비에너지 계산**: Pb 1 mol당 전자 2 mol

$$\frac{2 \times 96485\text{ C} \times 2.04\text{ V}}{(207.2 + 239.2 + 2\times98.1)\text{ g}} \approx \frac{53.6\text{ Ah}\times2.04\text{ V}}{0.643\text{ kg}} \approx 170\text{ Wh/kg}$$

  실제로는 물·분리막·집전체 등 무게 때문에 훨씬 낮음

### Ni–Cd 전지
- Anode: $`Cd + 2OH^- \rightarrow Cd(OH)_2 + 2e^-`$
- Cathode: $`2NiOOH + 2H_2O + 2e^- \rightarrow 2Ni(OH)_2 + 2OH^-`$
- Overall: $`Cd + 2NiOOH + 2H_2O \rightarrow Cd(OH)_2 + 2Ni(OH)_2`$ (≈ 1.3 V)
- 특징
  1. KOH는 전체 반응에 참여 X → 과량 불필요
  2. 물은 참여하지만 전해질에 물이 충분 → KOH 농도 변화 작음
  3. Cd/Cd(OH)₂ 전위가 H₂ 발생 전위와 비슷하지만 **H₂ 과전압이 커서** H₂ 거의 발생 안 함
  4. (과충전 시) 양극에서 생긴 O₂는 음극에서 환원되도록 설계 → 밀폐형 가능
  5. 수명·신뢰성 좋지만 **메모리 효과**, **Cd 오염**으로 사용 감소

### Ni–MH 전지
- Ni–Cd에서 음극만 **수소 저장 합금(M)** 으로 대체
- $`MH + OH^- \rightarrow M + H_2O + e^-`$ (금속에서 수소 방출 → 수소 산화, −0.83 V)
- KOH 반응 참여 X, 수소 발생 가능성 → **완전 밀폐**, O₂는 물로 전환

### 리튬 이온 전지
- 구성: **흑연(−) / 전해질 / 리튬 금속 산화물(+)** (LiₓCoO₂ 층상, LiₓMn₂O₄ 스피넬)
- 방전 전압 3.5~4.0 V
- 충방전: Li⁺가 두 전극 사이를 오가며 **삽입/탈리 (intercalation/de-intercalation)** — "rocking chair"
  - (−) $`LiC_6 \rightleftharpoons C_6 + Li^+ + e^-`$
  - (+) $`Li_{1-x}CoO_2 + xLi^+ + xe^- \rightleftharpoons LiCoO_2`$
- **전해질 전기화학 안정창**: 0.8 ~ 4.3 V vs Li/Li⁺ → 흑연 전위(≈0.1 V)는 창 밖 → 약간의 전해질 분해로 **SEI 형성** (보호막)
- 정전류 충방전 곡선
  - **1st cycle**: 충전한 Li⁺ 일부가 SEI 형성에 소모 → **비가역 용량**
  - **2nd cycle 이후**: 대부분 사용 → **가역 용량**
- 평탄 전위 구간 = 흑연 그래핀 층 사이 Li 삽입의 **staging 현상**
- 제조: 활물질 + 도전재 + 바인더 + 용매 → 슬러리 → 집전체 코팅 → 건조·압연 → 젤리롤(Jelly-roll) 권취

## 6. 슈퍼커패시터
- 짧은 시간에 큰 전류(**고출력**). 표면 전하 저장
- **EDLC (전기이중층 커패시터)**: **ideally polarizable electrode**, 전기이중층에 전하 저장 (non-faradaic) → 높은 전도도·비표면적 소재 (활성탄, CNT)
- **Pseudo-capacitor**: 표면 faradaic 반응 이용 (Ch 6 흡착종 CV, $`i_p \propto v`$)
- 정전류 충방전: $`t`$–$`V`$ 직선 → $`C = \dfrac{I}{dV/dt}`$ (**기울기의 역수**에 비례)
- 전지 대비: **출력 밀도 ↑, 에너지 밀도 ↓** (표면에서만 저장)
- **Ragone plot**: 에너지 밀도 vs 출력 밀도로 전지·커패시터 비교

## 7. 연료전지
- 연료(H₂, CO 등)의 산화환원 → 전기. 열/기계 에너지 변환 없음 → 원리상 화력보다 **고효율**, NOx/SOx·소음 없음
- 종류 (전해질 기준): AFC(KOH), PAFC(인산), MCFC(용융탄산염), **SOFC**(고체산화물), **PEMFC**(고분자막), DMFC(메탄올)
- **SOFC**: 전해질 Y₂O₃/ZrO₂(YSZ), **O²⁻ 이온 전도**, **800~1000°C** 고온 작동. 밀봉, 열팽창 차이에 의한 열화 문제. 대규모 발전용
  - (−) $`H_2 + O^{2-} \rightarrow H_2O + 2e^-`$, (+) $`\tfrac12O_2 + 2e^- \rightarrow O^{2-}`$
- **PEMFC**: **H⁺ 교환 고분자막** 전해질 (대표: **Nafion**). 연료극/막/공기극. 건물·자동차용
  - (−) $`H_2 \rightarrow 2H^+ + 2e^-`$, (+) $`\tfrac12O_2 + 2H^+ + 2e^- \rightarrow H_2O`$
  - **MEA (Membrane Electrode Assembly)**: 탄소 담체 위 Pt 촉매 + 이오노머 → 다공성 촉매층. 넓은 삼상계면, 원활한 기체·이온 수송, Pt 입자 크기 최소화로 표면적 극대화가 핵심
- **분극 곡선 (전류–작동전압)**: 출력 밀도 = 전류밀도 × 작동전압
  1. 저전류: **활성화(전하 전달) 과전압**에 의한 급격한 전압 강하
  2. 중간: **iR drop** (선형 감소)
  3. 고전류: **물질 전달(농도) 과전압**에 의한 급강하

## ✅ 핵심 키워드
갈바니 셀, 1차/2차 전지, 연료전지, Daniell 전지, 작동 전압, 용량, 비에너지/에너지 밀도, 비출력/출력 밀도, shelf life, 과충전/과방전, 에너지 효율, 알칼리 전지, Zn–Ag₂O, 리튬 1차 전지, SEI, 납축전지, Ni–Cd(메모리 효과), Ni–MH, 리튬 이온 전지, intercalation, 전기화학 안정창, 비가역/가역 용량, staging, EDLC, pseudo-capacitor, Ragone plot, SOFC, PEMFC, MEA, Nafion
