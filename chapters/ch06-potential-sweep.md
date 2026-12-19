# Ch 6. Electrochemical Analysis — Potential Sweep Methods (LSV, CV)

[← Ch 5](ch05-potential-step.md) · [목차](../README.md) · [Ch 7 →](ch07-impedance.md)

## 1. 전위 주사법
- WE 전위를 **시간에 선형으로** 변화시키며 전류 측정
  - **LSV (Linear Sweep Voltammetry)**: 한 방향 1회
  - **CV (Cyclic Voltammetry)**: 왕복 (초기 → 최종 → 초기)
- 용도: ① 전하/물질 전달 파라미터 측정 ② **반응 메커니즘 규명** — 가장 널리 쓰이는 분석법
- 주사 속도(scan rate) $`v`$: 1 mV/s ~ 1 V/s

## 2. LSV
- (−) 방향 주사 → **환원**. 표면의 O 농도 감소 → 농도 구배 기울기가 **증가했다가 감소** → 전류 **peak** 존재
- Nernstian이면 peak 전위:

$$E_{pc} = E_{1/2} - \frac{28.5}{n}\ \text{mV}\ (25^\circ C)$$

- $`C_O(0,t) = 0`$ 이후에는 확산층이 넓어지며 Cottrell처럼 감소
- **Peak 전류 (Randles–Ševčík 식, 가역, 25°C)**:

$$\boxed{i_{pc} = (2.69\times10^5)\,n^{3/2}AD_O^{1/2}C_O^*v^{1/2}}\quad (A[\text{cm}^2], D[\text{cm}^2/\text{s}], C[\text{mol/cm}^3], v[\text{V/s}])$$

- **$`i_p \propto v^{1/2}`$**: 빠르게 주사할수록 확산층이 얇은 상태에서 반응 → 농도 구배 ↑ → 전류 ↑

### 충전 전류
- 이중층 충전 전류: $`i_{dl} = AC_dv`$ → **$`v`$에 비례**
- 측정 전류 = $`i_{pc}`$(faradaic) + $`i_{dl}`$
- $`\dfrac{i_{dl}}{i_{pc}} \propto \dfrac{v^{1/2}}{C_O^*}`$ → 충전 전류 영향 줄이려면 **느린 $`v`$, 높은 $`C_O^*`$**

### LSV로 혼합물 분석
- 환원 전위가 비슷한 O, O'가 공존 → 전류가 겹침
- O만 환원되고 O'는 환원되지 않는 전위 $`E^*`$에서 고정해 O의 환원 곡선을 얻고, 전체에서 빼서 $`i'_{pc}`$ 구함

## 3. CV — 가역(Nernstian) 반응
처음에 O만 존재한다고 가정. 농도 profile에 따른 전류:

| 지점 | 상태 |
|---|---|
| (a) $`E \gg E^{0'}`$ | 반응 없음 |
| (b) $`E = E^{0'}`$ | $`C_O(0)/C_R(0) = 1`$, $`C_O(0) = \frac12C_O^*`$ |
| (c) $`E = E^{0'} - 28.5`$ mV | 농도 기울기 최대 → **환원 peak** |
| (d) $`E \ll E^{0'}`$ | $`C_O(0) = 0`$, 기울기 감소 → 전류 감소 |
| (e) 계속 | 확산층 확장 → 전류 더 감소 |
| 역주사 (f) $`E = E^{0'}`$ | $`C_O(0)/C_R(0) = 1`$ |
| (g) | $`C_R`$ 기울기 최대 → **산화 peak** |
| (h) | $`C_R`$ 기울기 감소 → 산화 전류 감소 |

### 가역 CV의 진단 기준
1. $`|i_{pa}/i_{pc}| = 1`$
2. $`E_{pc}`$, $`E_{pa}`$ 위치가 $`v`$와 무관하게 고정, $`\Delta E_p = E_{pa} - E_{pc} \approx \dfrac{59}{n}`$ mV
3. $`i_p \propto v^{1/2}`$
4. $`E^{0'} \approx \dfrac{E_{pa} + E_{pc}}{2}`$
- 환원 전하량 > 산화 전하량 ($`Q_f > Q_r`$): 환원 주사에서 생긴 R 일부가 전극 표면에서 **확산해 멀어짐**

## 4. CV — 비가역 / 준가역
- **비가역**: 전하 전달 느림 → $`C_O(0,t)`$ 천천히 감소 → 기울기·전류 작음
  - 더 큰 과전압 필요: $`E_{pc} < E_{1/2} - 28.5/n`$ mV, **$`v`$ ↑ → $`E_{pc}`$ 더 음으로 이동**
  - $`i_{pa} < i_{pc}`$, 산화 peak가 없는 경우도 있음
- **준가역 (quasi-reversible)**: $`k^0`$가 중간 수준
  - 느린 $`v`$ → 전하 전달이 상대적으로 빠름 → **가역처럼**
  - 빠른 $`v`$ → 전위 변화를 못 따라감 → **비가역처럼**
  - → 가역/비가역 여부가 **주사 속도에 의존**
- 여러 $`v`$에서의 CV로 전기화학적 가역성 판정

## 5. CV로 반응 메커니즘 찾기
### EC 반응 (Electrochemical → Chemical)
- $`O + ne^- \rightarrow R`$, 이어서 $`R \xrightarrow{k} Z`$ (Z는 비전기활성)
- R이 화학반응으로 소모 → **역주사 산화 전류 $`i_{pa}`$ 감소**
- $`k`$ ↑ 또는 $`v`$ ↓ (R이 반응할 시간 ↑) → $`i_{pa}/i_{pc}`$ 더 작아짐

### 아닐린 산화
- 아닐린 산화 → 라디칼 양이온 → 커플링으로 **di-amine** 형성 → 이후 주사에서 di-amine의 산화환원 peak가 새로 나타남 → CV peak 변화로 메커니즘 추적

### 기타 예 (한글 슬라이드)
- **Pt 전극 + Ni²⁺**: 환원 전류가 늦게 상승하지만 역주사 시 높은 환원 전류 → Ni²⁺는 Pt보다 **Ni 위에서 더 잘 도금** (전하 전달 용이). 형식 전위 근처에서 Ni 용출에 의한 산화 peak
- **금속 전극 산화 LSV**: 산화 전류 증가 → 급감 (용출된 이온이 산화물/수산화물로 석출 → **부동화(passivation)**) → 더 높은 전위에서 산화층 파괴·재용출 & 물 산화(O₂ 발생)

## 6. 흡착/고정된 반응물의 CV
- O가 전극 표면에 흡착·고정 → **물질 전달 고려 X**, 전하 전달만
- $`i = -nFA\dfrac{d\Gamma_O}{dt}`$, Nernstian이면

$$i = \frac{n^2F^2}{RT}\cdot\frac{v A\Gamma_O^*\exp[nf(E-E^{0'})]}{\left(1+\exp[nf(E-E^{0'})]\right)^2}$$

$$i_p = \frac{n^2F^2}{4RT}vA\Gamma_O^*$$

1. **$`i_p \propto v`$** (확산종은 $`v^{1/2}`$) → **$`i_p`$의 $`v`$ 의존성으로 흡착 여부 판정**
   - EDLC와 같은 거동 → **pseudo-capacitor**
2. 전류 곡선이 $`E^{0'}`$에서 **대칭**, $`\Delta E_p = 0`$, 반치폭 $`= 90.6/n`$ mV

### Mediator & 개질 전극 (NADH 예)
- NADH 산화는 CV에서 **비가역**: ① 높은 과전압 ($`E_{pa} \gg E^{0'}`$) ② 환원 전류 거의 없음
- **o-quinone 작용기를 가진 고분자**를 전극에 코팅하면
  - 산화 전류 크게 증가, 환원 전류 감소
  - o-quinone(환원형)의 산화 전위인 **~0.2 V에서 큰 산화 전류**
  - 코팅된 o-quinone이 **NADH 산화의 매개체(mediator)** 역할 → NADH를 산화시키고 자신은 환원 → 전극에서 다시 산화 (그래서 환원 전류가 없음)
- **EC' (electrochemical–catalytic) 반응**: mediator가 촉매처럼 과전압을 낮춤 (예: 1.0 V → 0.7 V)
- **개질 전극 (modified electrode)**: 산화환원 가능 물질을 전극 표면에 흡착/고정 → 과전압 ↓, mediator 분리 불필요

## ✅ 핵심 키워드
LSV, CV, scan rate, peak 전류(Randles–Ševčík), $`i_p \propto v^{1/2}`$ vs $`v`$, 충전 전류, $`\Delta E_p = 59/n`$ mV, 가역/비가역/준가역, EC 반응, 흡착종 CV, pseudo-capacitor, mediator, EC' 반응, 개질 전극, passivation
