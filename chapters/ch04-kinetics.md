# Ch 4. Electrochemical Kinetics — 전기화학 반응 속도론

[← Ch 3](ch03-electrolytes.md) · [목차](../README.md) · [Ch 5 →](ch05-potential-step.md)

> 강의자료는 `Ch4_s_updated.pdf` 기준 (Mass transfer / Supporting electrolyte 부분 추가본)

## 1. 개요
- 두 단계: **charge transfer** & **mass transfer**
- 반응 속도 = 전류 $`i`$, 둘 중 **느린 단계**가 결정
- Charge transfer 속도는 전위에 **지수적으로** 의존

## 2. 전하 전달 속도 (O + e⁻ ⇌ R)
- 정반응(환원) / 역반응(산화) 속도상수:

$$k_f = k^0 \exp\left[\frac{-\alpha nF(E - E^{0'})}{RT}\right], \qquad k_b = k^0 \exp\left[\frac{(1-\alpha)nF(E - E^{0'})}{RT}\right]$$

- **$`k^0`$ (standard rate constant)**: $`E = E^{0'}`$에서의 속도상수 [cm/s]. 전위와 무관한 **고유값**. 클수록 전하 전달이 본질적으로 빠름
- **$`\alpha`$ (transfer coefficient)**: 보통 ≈ 0.5. 인가 전위가 활성화 에너지를 얼마나 낮추는지의 비율
- $`E > E^{0'}`$ 이면 산화 방향 활성화 에너지 ↓ ($`\Delta G_a^\ddagger = \Delta G_{0a}^\ddagger - (1-\alpha)F(E-E^{0'})`$) → **산화 전류 지수적 증가**
- 전류:

$$i_c = nFAk_fC_O(0,t), \quad i_a = nFAk_bC_R(0,t)$$
$$i_{net} = i_c - i_a = nFAk^0\left[C_O(0,t)e^{-\alpha nf(E-E^{0'})} - C_R(0,t)e^{(1-\alpha)nf(E-E^{0'})}\right],\quad f = \frac{F}{RT}$$

(부호 관례: 강의는 환원 전류 $`i_c`$를 +로 둠)

## 3. 교환 전류 (Exchange current)
- 평형에서 $`i_{net} = 0`$, $`i_c = |i_a| \equiv i_0`$ (**교환 전류**), 표면 농도 = bulk 농도
- 이 조건에서 Nernst 식이 그대로 나옴: $`E_{eq} = E^{0'} + \frac{RT}{nF}\ln\frac{C_O^*}{C_R^*}`$

$$i_0 = nFAk^0\,{C_O^*}^{(1-\alpha)}{C_R^*}^{\alpha}$$

## 4. 전류–과전압 식 → Butler–Volmer 식
과전압 $`\eta = E - E_{eq}`$ 로 정리:

$$i_{net} = i_0\left[\frac{C_O(0,t)}{C_O^*}e^{-\alpha nf\eta} - \frac{C_R(0,t)}{C_R^*}e^{(1-\alpha)nf\eta}\right]$$

- 앞항 = 환원 전류 $`i_c`$, 뒤항 = 산화 전류 $`i_a`$
- **농도비 항 = mass transfer**, **지수 항 = charge transfer**

**Mass transfer가 충분히 빠르면** ($`C(0,t) \approx C^*`$) → **Butler–Volmer 식**:

$$\boxed{i_{net} = i_0\left[e^{-\alpha nf\eta} - e^{(1-\alpha)nf\eta}\right]}$$

- $`\eta = 0`$ ($`E = E_{eq}`$) → $`i_{net} = 0`$
- $`\eta < 0`$ → 환원 전류 지수 증가, $`\eta > 0`$ → 산화 전류 지수 증가
- 이 과전압 = **활성화 과전압 (activation / charge-transfer overpotential)**

## 5. 전기화학적 가역성 (Electrochemical reversibility)
- **가역 ⇔ $`i_0`$ ($`k^0`$) 매우 큼** → 작은 과전압에서도 $`i_c`$, $`i_a`$가 넓은 전위 범위에서 동시에(양방향으로) 크게 흐름
- 가역 반응은 표면에서 **Nernst 식을 만족** → **"Nernstian"**

$$E = E^{0'} + \frac{RT}{nF}\ln\frac{C_O(0,t)}{C_R(0,t)}$$

- 의미: 전위를 빠르게 바꿔도 **표면 농도가 즉시 Nernst 식을 따라감** (비가역이면 천천히 변함)
  - 예) 전위 472 mV 변화 → 농도비 10⁸배 변화
- 기준(대략): **가역 $`k^0 > 2\times10^{-2}`$ cm/s**, **비가역 $`k^0 < 5\times10^{-3}`$ cm/s**
- $`\eta`$가 매우 커지면 표면 반응물 고갈 → **mass transfer가 율속** → **한계 전류(limiting current)** 에서 포화

## 6. 작은 과전압 영역 — 전하 전달 저항
$`|\eta|`$ 작을 때 $`e^x \approx 1 + x`$:

$$i = -i_0 \frac{nF}{RT}\eta \quad\Rightarrow\quad R_{ct} = -\frac{\eta}{i} = \frac{RT}{nFi_0}$$

- **$`R_{ct}`$**: B–V 곡선의 선형 영역 기울기의 역수
- 가역($`i_0`$ 큼) → $`R_{ct} \to 0`$: **ideally non-polarizable electrode**
- 비가역($`i_0`$ 작음) → $`R_{ct} \to \infty`$: **ideally polarizable electrode** (슈퍼커패시터)
- $`R_{ct}`$ ↑ → 같은 전류에 더 큰 $`\eta`$ 필요

## 7. 큰 과전압 영역 — Tafel plot
- $`\eta \ll 0`$: $`i_{net} \approx i_c = i_0e^{-\alpha nf\eta}`$, $`\eta \gg 0`$: $`i_{net} \approx i_a`$
- 로그를 취하면 (**Tafel 식**):

$$\eta = a + b\log|i|, \qquad a = \frac{2.303RT}{\alpha nF}\log i_0,\quad b = -\frac{2.303RT}{\alpha nF}$$

- **Tafel plot**: $`\log|i|`$ vs $`\eta`$ → 큰 $`|\eta|`$에서 **직선** (Tafel region)
  - 기울기 → $`\alpha`$, 직선을 $`\eta = 0`$으로 외삽한 절편 → $`\log i_0`$
  - (25°C, α=0.5, n=1이면 Tafel slope ≈ 118 mV/decade)
- 아주 큰 $`|\eta|`$에서는 mass transfer 한계로 직선에서 벗어남

## 8. 물질 전달 속도 (Mass transfer rate)
- Mass transfer 율속이면 전류 = 물질 전달 속도에 비례: $`\dfrac{i}{nFA} = -J_O(0)`$
- **Nernst–Planck 식** (1차원):

$$J_i(x) = \underbrace{-D_i\frac{\partial C_i}{\partial x}}_{\text{diffusion}} \;\underbrace{-\,\frac{z_iF}{RT}D_iC_i\frac{\partial\phi}{\partial x}}_{\text{migration}} \;+\; \underbrace{C_iv(x)}_{\text{convection}}$$

  (migration 항은 이동도 $`u_i`$로 써도 됨)

## 9. 확산 전류와 이동 전류
- 대류 없으면 $`i = i_d + i_m`$
- Cu 환원 예: 반응종의 전하 종류에 따라 migration 기여가 달라짐
  - **양이온** (Cu²⁺, 음극 쪽으로 끌림): $`i = i_d + i_m`$ → 전류 ↑
  - **음이온** (CuCl₄²⁻, 음극에서 밀려남): $`i = i_d - |i_m|`$ → 전류 ↓
  - **중성** (Cu(NH₃)…): $`i_m = 0`$
- HCl 전기분해 예: 과량의 KNO₃ 첨가 시 전하 운반은 대부분 K⁺/NO₃⁻가 담당 → H⁺는 **확산으로만** 전극에 도달

### 지지 전해질 (Supporting electrolyte)
- 전기화학 셀에 **과량** 첨가하는 비활성 전해질
- 역할: ① **용액 저항 감소** ② **전기활성종의 migration 최소화** (→ 확산만 고려 가능)

## ✅ 핵심 키워드
charge transfer 율속 vs mass transfer 율속, $`k^0`$, $`\alpha`$, Butler–Volmer 식, $`i_c`$·$`i_a`$·$`i_0`$, 활성화(전하전달) 과전압, 가역성·Nernstian, ideally (non-)polarizable, $`R_{ct} = RT/nFi_0`$, Tafel plot/영역, mass flux, 확산·이동·대류, 지지 전해질
