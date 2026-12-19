# Ch 5. Electrochemical Analysis — Potential Step Methods

[← Ch 4](ch04-kinetics.md) · [목차](../README.md) · [Ch 6 →](ch06-potential-sweep.md)

## 1. 전위 계단법 (Potential step method)
- 반응이 없는 전위에서 시작 → 반응이 일어나는 전위로 **급격히(step) 변화** → 시간에 따른 **전류 $`i`$** 또는 **전하량 $`Q`$** 측정
  - **Chronoamperometry**: $`t`$ vs $`i`$
  - **Chronocoulometry**: $`t`$ vs $`Q`$
- 일반 가정
  1. **작은 면적 전극** → bulk 농도 변화 없음
  2. **지지 전해질** 사용 → migration 무시
  3. **교반 없음** → 확산만으로 물질 전달
- Nernstian(가역)이면 전하 전달이 빠르므로 **확산이 율속** → 전류는 확산으로 결정, 시간에 따라 $`t^{-1/2}`$로 감소

## 2. Fick 2법칙 풀이 → Cottrell 식
$$\frac{\partial C_O(x,t)}{\partial t} = D_O\frac{\partial^2C_O(x,t)}{\partial x^2}$$

경계조건 (3개):
- 초기 조건: $`C_O(x,0) = C_O^*`$
- 반무한 조건: $`\lim_{x\to\infty}C_O(x,t) = C_O^*`$
- 표면 조건 (확산 한계 전위로 step): $`C_O(0,t) = 0\ (t>0)`$

Laplace 변환으로 풀면:

$$C_O(x,t) = C_O^*\,\text{erf}\left(\frac{x}{2\sqrt{D_Ot}}\right)$$

- $`\text{erf}(z) = \frac{2}{\sqrt\pi}\int_0^z e^{-y^2}dy`$, $`\text{erfc} = 1 - \text{erf}`$
- 체크: $`x \to 0`$ → 0, $`x \to \infty`$ → $`C_O^*`$, $`t \to 0`$ → $`C_O^*`$
- 확산층 두께는 대략 $`\sqrt{\pi D_Ot}`$ 정도로 시간에 따라 확장

전류 $`i = nFAD_O\left(\dfrac{\partial C_O}{\partial x}\right)_{x=0}`$ 에 대입 → **Cottrell 식**:

$$\boxed{i_d(t) = \frac{nFAD_O^{1/2}C_O^*}{\pi^{1/2}t^{1/2}}}$$

## 3. Chronocoulometry & Anson plot
- Cottrell 식 적분:

$$Q_d = \frac{2nFAD_O^{1/2}C_O^*t^{1/2}}{\pi^{1/2}}$$

- 측정 전류 = **확산(faradaic) 전류 $`i_f`$** + **충전 전류 $`i_c`$** (이중층)
- 총 전하량 (흡착종이 있으면 $`Q_{ads} = nFA\Gamma_O`$ 추가):

$$Q = \frac{2nFAD_O^{1/2}C_O^*}{\pi^{1/2}}t^{1/2} + Q_{dl} + nFA\Gamma_O$$

- **Anson plot**: $`Q`$ vs $`t^{1/2}`$ → 직선
  - **기울기** → $`D_O`$ 계산
  - **y절편** → $`Q_{dl}`$ (흡착 없을 때) 또는 $`Q_{dl} + Q_{ads}`$
  - 흡착 O가 있으면, 흡착 없는 조건(바탕 용액)의 절편과 비교해서 **흡착량 $`\Gamma_O`$** 계산

## 4. 한계: 충전 시간 (Charging time)
- 전위 step 직후에는 **이중층 충전 전류 $`i_{dl}`$**가 지배 → $`i_f`$는 충전 이후에 보임
- 너무 오래 지나면 **자연 대류**가 확산을 교란
- → $`i_f`$는 **충전 후 ~ 자연대류 전** (Anson plot의 선형 구간)에서 측정해야 함
- 충전 전류 (RC 회로):

$$i_{dl} = \frac{\Delta E}{R_u}e^{-t/R_uC_{dl}}, \qquad \tau = R_uC_{dl}\ \text{(시정수)}$$

- $`\tau`$ 작을수록 충전이 빠름 (대략 $`3\tau`$ 후 95% 충전) → $`\tau`$ 최소화:
  - $`R_u`$ ↓: 전해질 저항 ↓, **WE–RE 거리 ↓**
  - $`C_{dl}`$ ↓: **전극 면적 ↓** (단, 저항과 함께 최적화)

## 5. 초미세전극 (Ultramicroelectrode, UME)
- 일반 평판 microelectrode: 전극에 수직인 **선형 확산 (linear diffusion)** 지배
- 평판 UME: 가장자리로도 들어오는 **구형(반구형) 확산 (spherical diffusion)** → 반응물 유입 ↑ → 전류 ↑
- 구형 좌표 Fick 2법칙:

$$\frac{\partial C_O}{\partial t} = D_O\left(\frac{\partial^2C_O}{\partial r^2} + \frac{2}{r}\frac{\partial C_O}{\partial r}\right)$$

- 구형 전극(반지름 $`r_0`$)의 해:

$$i_d(t) = nFAD_OC_O^*\left(\frac{1}{(\pi D_Ot)^{1/2}} + \frac{1}{r_0}\right) = i_{Cottrell} + \frac{nFAD_OC_O^*}{r_0}$$

- $`t \to \infty`$: 선형 확산 전류 → 0, 구형 확산 전류 → **정상상태 전류** $`\dfrac{nFAD_OC_O^*}{r_0}`$ (원판 UME는 $`i_{ss} = 4nFD_OC_O^*r_0`$)
- 전극이 작을수록
  1. **더 빨리 정상상태 도달**
  2. **정상상태 전류(밀도) 증가**
  → 충전 문제 해결 + 정상상태 전류를 빠르게 측정 가능

## ✅ 핵심 키워드
potential step, chronoamperometry/chronocoulometry, 확산 전류(faradaic)/충전 전류, Cottrell 식, Anson plot, Fick 2법칙, erf/erfc, 충전 시간·시정수 $`R_uC_{dl}`$, 평판 microelectrode vs UME, 선형 vs 구형 확산, 정상상태 전류
