# Ch 1. Introduction — 전기화학 반응의 기본

[← 목차](../README.md) · [Ch 2 →](ch02-electrode-potential.md)

## 1. 전기화학 반응이란
- **전기화학 반응**: 전류의 흐름을 일으키거나 전류를 동반하는 반응. 대부분 **고체(전극)와 액체(전해질) 사이의 전자 이동**을 포함 → 산화/환원 반응
- 기본 구성: **전극(electrode) + 전해질(electrolyte, 보통 용액)**
- 대표 예: 물 전기분해
- 반응 단계: **물질 전달(mass transfer) → 전하(전자) 전달(charge transfer) → 전자 이동(전류)**

## 2. 전극 전위 (Electrode potential) = 전자 에너지의 표현
- **전위(electrical potential)**: 무한대에서 어떤 상까지 **양전하**를 가져오는 데 필요한 에너지. 단위 J/C = V
- 물리학은 "양전하" 기준, 전기화학은 "전자(음전하)" 기준 → 부호 감각 주의
  - 전극에 (−) 전압 인가 → 전자 축적 → **전자 에너지 ↑ → 전극 전위 ↓**
- 전극 전위를 조절하면(= 전자 에너지 조절) 전극 표면에서 반응을 일으킬 수 있음
  - 전자 에너지 ↑ (전위 ↓) → 전극→반응물로 전자 이동 → **환원**
  - 전자 에너지 ↓ (전위 ↑) → 반응물→전극으로 전자 이동 → **산화**
- **Potentiostat**: 전극 전위를 제어하는 장비

## 3. 반응은 전극 "표면"에서만 일어난다
- 전극에 도달한 분자만 전자를 주고받음 → 표면 근처 반응물 농도 감소 → **농도 구배 → 확산** (일반 화학반응과 다른 특징)
- **3전극 셀**: 작업전극(WE), 상대전극(CE), 기준전극(RE)
- **확산층(diffusion layer)**: 반응물이 반응에 참여할 수 있는 용액 영역 (≈ 1 µm ~ 1 mm). 그 바깥은 **bulk**
- **전기이중층(electric double layer, EDL)**: 전극과 반대 전하의 이온층

## 4. 반응은 여러 단계로 진행된다
- **Mass transfer**: 확산(diffusion), 대류(convection), 이동(migration, 하전종일 때 전기장에 의해)
- **Charge transfer**: 서로 다른 상의 계면에서 일어남 → *heterogeneous* charge transfer
- 그 외: 흡착/탈착, 결정화, 상변화, 표면 이동 등
- **전체 반응 속도 = 가장 느린 단계(율속 단계, RDS)가 결정**

## 5. 전류 = 반응 속도
반응 $`O + ne^- \rightarrow R`$ 에서 생성된 몰수 $`N`$:

$$N = \frac{Q}{nF}, \qquad \frac{dN}{dt} = \frac{i}{nF}\ \ [\text{mol/s}]$$

- $`F`$ = 96,485 C/mol (전자 1 mol의 전하량)
- 전류(A) ↔ 반응 속도(mol/s), 전류밀도로 쓰면 $`\dfrac{i}{nFA}`$ [mol/(cm²·s)]

## 6. 전류는 닫힌 회로(closed loop)를 따라 흐른다
- 4요소: **전원 → (환원)전극 → 전해질 → (산화)전극 → 전원**
- 산화전극(anode)과 환원전극(cathode)은 항상 짝을 이룸
- 전해질 내에서는 **이온**이 전하를 운반
- $`|i_{anodic}| = |i_{cathodic}|`$

## 7. 율속 단계에 따른 전류 거동
### (1) Charge transfer 율속
- 일반 화학반응: rate = $`k[A][B]`$, $`k \propto \exp(-E_A/RT)`$
- 전기화학반응: **전극 전위가 속도상수에 직접 영향** → $`k \propto e^{\alpha nFE/RT}`$
- **과전압(overpotential)**: $`\eta = E - E_{eq}`$
- 전류는 전위에 대해 **지수적으로** 변함 (→ Ch 4 Butler–Volmer)
- 전위와 전류는 **동시에 제어 불가**
  - **Potentiostat**: 전위 제어, 전류 측정
  - **Galvanostat**: 전류 제어, 전위 측정

### (2) Mass transfer 율속
- 대류·migration 없다고 가정하면 확산만 고려 → 전류 ∝ 확산 속도 (Fick 1법칙)

$$i = nFAD\left(\frac{\partial C}{\partial x}\right)_{x=0}$$

- 전위 step 후 시간이 지나면 농도 구배 기울기 감소 → **전류가 시간에 따라 감소** (→ Ch 5 Cottrell, $`i \propto t^{-1/2}`$)

## 8. 열역학 vs 속도론
- **열역학**: 반응이 일어나는가? → 에너지 준위(전위) 비교
- **속도론**: 얼마나 빨리? → 전극–반응물 사이 전하 전달 속도
- 계면에서의 전류 두 종류
  - **Faradaic current**: 전하 전달(실제 산화환원) → 저항 $`R_{ct}`$ (charge transfer resistance)
  - **Non-faradaic current (charging current)**: 전기이중층 충전 → 커패시터 $`C_{dl}`$
  - → **등가회로**: $`C_{dl}`$ ∥ $`R_{ct}`$
- **Ideally polarizable electrode**: $`R_{ct} \to \infty`$ → 전류가 거의 충전전류뿐 (예: KCl 수용액 속 Hg 전극, +0.25 ~ −2.1 V 범위)
  - 열역학적으로는 −0.84 V보다 음이면 물 환원이 가능하지만 $`R_{ct}`$가 매우 커서 전류 거의 없음
  - 이온 축적/전하 저장 가능 → **슈퍼커패시터** (활성탄, CNT, 그래핀 등 고비표면적 소재)
- **Ideally non-polarizable electrode**: $`R_{ct} \to 0`$ → 전위가 거의 변하지 않음 (기준전극에 적합)
- 열역학 판단: 전극 전위 $`> E_{eq}`$ → **산화**, $`< E_{eq}`$ → **환원**
- **표준 전극 전위**: 표준 상태에서의 $`E_{eq}`$, SHE 기준으로 비교

## 9. 전기화학 셀의 종류
| | Electrolytic cell (전해 셀) | Galvanic cell (갈바니 셀) |
|---|---|---|
| 에너지 변환 | 전기 → 화학 | 화학 → 전기 |
| 예 | 전기분해 | 전지, 연료전지 |
| 실제 전압 | 이론값보다 **크게** 걸어줘야 함 | 이론값보다 **작게** 나옴 |

### 전해 셀 (예: 소금물 전기분해)
- 이론 분해 전압: $`E_{cell} = E^{eq}_a - E^{eq}_c`$ (전류가 흐르기 직전, $`i = 0`$)
- 실제 필요한 전압:

$$E_{appl} = E_{cell} + \eta_a + |\eta_c| + iR_{total}, \quad R_{total} = R_{solution} + R_{separator} + R_{circuit}$$

- 과전압의 원인
  - **활성화 과전압 (activation overpotential)**: $`R_{ct}`$ 때문 (charge transfer)
  - **농도 과전압 (concentration overpotential)**: 물질 전달 한계 때문
- 효율 향상: ① 과전압 ↓ (전극 촉매) ② $`R_{tot}`$ ↓ (특히 분리막 저항)

### 갈바니 셀 (예: H₂/O₂ 연료전지)
- 산화: $`H_2 \rightarrow 2H^+ + 2e^-`$, 환원: $`\tfrac12 O_2 + 2H^+ + 2e^- \rightarrow H_2O`$
- **기전력(electromotive force)** 이론값 $`E_{cell}`$ = 1.23 V
- 실제: $`E = E_{cell} - \eta_a - |\eta_c| - iR_{total}`$ (전해셀과 반대 방향의 손실)

## 10. 산화/환원 전극 vs anode/cathode
- 정의상: **산화 전극 = anode, 환원 전극 = cathode**
- **이차전지**: 방전 시 갈바니 셀, 충전 시 전해 셀 → 한 전극에서 산화/환원 모두 일어남
  - 그래서 전지에서는 **양극(+ electrode) / 음극(− electrode)** 라는 표현을 씀 (예: Li/MnO₂)

## ✅ 핵심 키워드
전기화학 반응, 전극 전위, potentiostat/galvanostat, 확산층·bulk·전기이중층, mass transfer(확산·대류·이동), charge transfer, 과전압(활성화/농도), Faradaic/non-Faradaic current, $`R_{ct}`$·$`C_{dl}`$ 등가회로, ideally (non-)polarizable electrode, 전해셀/갈바니셀, 기전력, 개방회로전압(OCV), 양극/음극
