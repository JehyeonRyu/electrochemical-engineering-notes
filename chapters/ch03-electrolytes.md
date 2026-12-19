# Ch 3. Electrolytes and Ion Conduction — 전해질과 이온 전도

[← Ch 2](ch02-electrode-potential.md) · [목차](../README.md) · [Ch 4 →](ch04-kinetics.md)

## 1. 이온 전도도 (Ionic conductivity)
- 전해질(염 용액)은 **이온 이동**에 의해 전도성을 가짐
- 전도도 $`\kappa`$ [S/cm = Ω⁻¹cm⁻¹]:

$$\kappa = F\sum_i |z_i|\,u_i\,C_i$$

- $`z`$: 전하수, $`C`$: 농도, $`u`$: 이동도(mobility, 이온이 얼마나 잘 움직이는가)
- 전도도를 높이려면: 이온 농도 ↑(적정 범위), 전하수 ↑, 이동도 ↑ (작은 이온·낮은 점도·높은 온도)

### 수송수 (Transport number)
- 한 이온이 전체 전도도에 기여하는 비율

$$t_i = \frac{|z_i|u_iC_i}{\sum_j |z_j|u_jC_j}, \qquad \sum t_i = 1$$

- 예) NaCl: $`t_{Na^+} + t_{Cl^-} = 1`$ ($`t_{Na^+} \approx 0.39`$)

### 셀 상수 (Cell constant)
$$R = \frac{1}{\kappa}\frac{l}{A} \ \Rightarrow\ \kappa = \frac{1}{R}\cdot\frac{l}{A}$$

- $`l/A`$: 측정 장치 고유값 = **셀 상수** → 셀 상수를 알면 **저항 측정으로 $`\kappa`$ 계산**

## 2. 농도에 따른 전도도
- 저농도: 농도 ↑ → $`\kappa`$ ↑
- 고농도: **이동도 감소**로 $`\kappa`$ ↓ (최댓값 존재)
- 이동도 감소의 두 원인
  1. **Relaxation effect (완화 효과)**: 전기장에서 이온이 움직이면 주변 이온 분위기(반대 이온)가 비대칭 → 뒤로 끌어당김
  2. **Electrophoretic effect (전기영동 효과)**: 농도 ↑ → 점도 ↑ / 반대이온 용매화 흐름이 역방향 → 이동도 ↓
- 이동도 정의: 단위 전기장에서의 drift velocity, $`u = v/E`$
- **Einstein 관계**: 이동도 ∝ 확산계수

$$u_i = \frac{|z_i|F D_i}{RT}$$

## 3. 몰 전도도 (Molar conductivity)
$$\Lambda_m = \frac{\kappa}{C}$$

- 농도 ↑ → $`\Lambda_m`$ ↓ (relaxation + electrophoretic effect)
- **Kohlrausch 법칙** (강전해질, 묽은 용액):

$$\Lambda_m = \Lambda_m^0 - K\sqrt{C}$$

- $`\Lambda_m^0`$: 무한 희석 몰 전도도 (이온 독립 이동 법칙: $`\Lambda_m^0 = \nu_+\lambda_+^0 + \nu_-\lambda_-^0`$)
- **강전해질 vs 약전해질**: 약전해질은 농도 ↑에 따라 $`\Lambda_m`$이 훨씬 급격히 감소 (이온쌍 형성·해리도 감소)

## 4. 확산 전위 (Diffusion / Liquid junction potential)
- 예: 같은 SCE 두 개, 한쪽은 HCl, 한쪽은 KCl에 담금 → 반응·조건 동일하니 ΔV = 0?
- 실제로는 **≈ 27 mV** 발생 — 분리막을 통한 **양이온 확산 속도 차이** 때문
- H⁺가 K⁺보다 훨씬 빠름 → 분리막 건너편으로 H⁺ 먼저 이동 → 전하 분리 → 전기장 형성 → 빠른 이온 감속·느린 이온 가속 → 두 확산 속도가 같아지는 **정상상태** → 전위차 정의 (비평형인데도!)
- 최소화 방법: 불균형 이온 분포 제거 → **염다리(salt bridge)** 사용 (KCl처럼 $`t_+ \approx t_-`$ 인 고농도 염)

## 5. Donnan 전위
- 확산 전위는 결국 양쪽 농도가 같아지면(평형) 사라짐
- 그런데 한쪽에 **이동 불가능한 이온**(예: 고분자 전해질 R⁻)이 있으면?
  - K⁺가 반대쪽으로 확산 → 전기중성 위해 Cl⁻도 함께 이동 → 막 양쪽 이온 농도 차이 유지
  - 완전 확산을 막는 방향의 전위차가 **평형 상태에서도** 유지 → **Donnan potential**
- (Donnan 평형) $`[K^+]_\alpha[Cl^-]_\alpha = [K^+]_\beta[Cl^-]_\beta`$,
  $`\ \Delta\phi = \dfrac{RT}{F}\ln\dfrac{[K^+]_\beta}{[K^+]_\alpha}`$

## 6. 이온 선택성 전극 — pH meter
- 구성: **기준전극(SCE)** + **지시전극(indicator)**
  - SCE: Hg(l)/Hg₂Cl₂(s)/Cl⁻(4 M), +0.24 V vs SHE
  - 지시전극: Ag/AgCl(s) in 0.1 M HCl, 유리막을 사이에 두고 시험 용액과 접촉
- **유리막**: Na₂O–CaO–SiO₂. Na⁺ 같은 양이온은 이동 가능, O²⁻ 골격은 고정 → 일종의 **Donnan 막**
- 계면 5개 → 전위차 $`\phi_1, \phi_2, \phi_3, \phi_4, \phi_{lj}`$
  - $`\phi_1, \phi_4, \phi_{lj}`$ 일정 → 전체 변화는 $`\phi_2, \phi_3`$ (유리막 양면) 에만 의존 → **시험 용액의 H⁺ 활동도**에 의해 결정
- 막 전위 $`E_m`$ = (유리막/용액 계면의) **Donnan 전위** + (유리막 내부 수화층/비수화층 사이) **확산 전위**
- 정리하면 (Nikolsky–Eisenman 형태):

$$E_m = \text{const} + \frac{RT}{F}\ln\left(a_{H^+} + k^{pot}_{H^+,Na^+}\,a_{Na^+}\right)$$

  → Na⁺ 무시 가능하면 $`E_m = \text{const} - 0.0592\,\text{pH}`$ → **pH 측정 가능**
- **Potentiometric selectivity constant** $`k^{pot}_{H^+,Na^+}`$: 방해 이온(Na⁺) 영향 정도
- **Alkali error**: 강알칼리(H⁺ 매우 적음)에서 Na⁺가 응답에 끼어드는 오차
- 줄이려면 $`k^{pot}`$이 작은 유리막 → 이온교환 반응 $`H^+_{glass} + Na^+_{sol} \rightleftharpoons Na^+_{glass} + H^+_{sol}`$ 의 $`K`$가 작아야 함 (= Na⁺ 방출·H⁺ 흡수가 잘 되는 막)
- 상용 pH meter: $`k^{pot} \approx 10^{-11}`$

## 7. 전기이중층 구조 (Electric double layer)
- 전극 전위 ≠ 0 → 계면에 전하 분리 → 정전기적 재배열
- **Space charge region (공간전하 영역)**: 전하가 재배열된 영역
  - 두께(**Debye length**)는 온도, 전하 운반체 밀도로 결정 → **운반체 밀도 ↓ → 두께 ↑**
- 직접 측정 어려움 → 이론 모델: **Gouy–Chapman–Stern (GCS) 모델**
  - **IHP (Inner Helmholtz Plane)**: **특이 흡착(specific adsorption)** 이온층 (탈수화, 전극 쪽으로 포함)
  - **OHP (Outer Helmholtz Plane)**: 정전기력으로 고정된 **수화된** 반대 전하 이온층
  - **Compact layer (Helmholtz / Stern layer)** = IHP + OHP
  - **Diffuse layer (확산층)**: OHP 바깥, 약하게 묶인 이동 가능한 반대 이온층. 두께 ∝ $`1/\sqrt{\text{이온 세기}}`$
- 전위 분포: **compact layer → 선형 감소**, **diffuse layer → 지수 감소**
- 커패시턴스는 직렬: $`\dfrac{1}{C_{dl}} = \dfrac{1}{C_H} + \dfrac{1}{C_D}`$

## ✅ 핵심 키워드
이온 전도도, 이동도, 수송수, 셀 상수, relaxation/electrophoretic effect, Einstein 관계, 몰 전도도, Kohlrausch 법칙, 강/약전해질, 확산(액간) 전위, 염다리, Donnan 전위, 이온 선택성 전극, potentiometric selectivity constant, alkali error, 전기이중층, 공간전하 영역, GCS 모델, IHP/OHP, compact/diffuse layer
