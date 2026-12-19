# Ch 7. Electrochemical Analysis — AC Impedance Method (EIS)

[← Ch 6](ch06-potential-sweep.md) · [목차](../README.md) · [Ch 8 →](ch08-galvanic-cells.md)

## 1. 개요
- 모든 전기화학계는 **R, C, L**의 조합인 **등가회로**로 표현 가능
- 세 요소 모두 전류를 억제
  - R → **저항(resistance)**: 주파수 무관
  - C → **용량성 리액턴스** $`X_C = \dfrac{1}{\omega C} = \dfrac{1}{2\pi fC}`$ (주파수에 반비례)
  - L → **유도성 리액턴스** $`X_L = \omega L = 2\pi fL`$ (전기화학 실험 주파수 범위에선 거의 무시)
- 저항 + 리액턴스 = **임피던스 (Impedance)**
- **AC 임피던스법**: 넓은 주파수 범위의 작은 AC 전압을 걸고 AC 전류를 측정해 $`R_{ct}`$, $`D_O`$, $`C_{dl}`$ 등 파라미터를 구함

## 2. 임피던스 기초
- $`e = E\sin\omega t`$ 인가
  - R만: $`i = \dfrac{E}{R}\sin\omega t`$ (위상차 0)
  - C만: $`i = \dfrac{E}{X_C}\sin(\omega t + \pi/2)`$ (전류가 90° 앞섬)
  - R–C 직렬: $`i = \dfrac{E}{Z}\sin(\omega t + \phi)`$, $`\ Z = \sqrt{R^2 + X_C^2}`$, $`\ \tan\phi = \dfrac{X_C}{R}`$
- 복소수로 표현: $`Z^* = Z_{Re} - jZ_{Im}`$ → **크기 $`|Z|`$ 와 위상차 $`\phi`$** 만 알면 전류 거동 예측 가능

## 3. Nyquist plot
- x축 실수부 $`Z_{Re}`$ (저항), y축 $`-Z_{Im}`$ (리액턴스), 각 점 = 한 주파수
- **R만**: 실수축 위 한 점 ($`Z_{Re} = R`$)
- **C만**: 허수축 위 수직선 (ω ↓ → $`Z_{Im}`$ ↑)
- **R–C 직렬**: $`Z^* = R - jX_C`$ → $`Z_{Re} = R`$ 에서 **수직선**
- **R–C 병렬**: 어드미턴스 $`A^* = \dfrac{1}{Z^*} = \dfrac{1}{R_p} + j\omega C_p`$

$$Z_{Re} = \frac{R_p}{1+(\omega R_pC_p)^2},\quad Z_{Im} = \frac{\omega R_p^2C_p}{1+(\omega R_pC_p)^2}$$

$$\left(Z_{Re} - \frac{R_p}{2}\right)^2 + Z_{Im}^2 = \left(\frac{R_p}{2}\right)^2$$

  → 중심 $`(R_p/2, 0)`$, 반지름 $`R_p/2`$ 인 **반원**
  - **반원 지름 = $`R_p`$**
  - $`Z_{Im}`$ 최대점에서 $`\omega_{max}R_pC_p = 1`$ → $`C_p = \dfrac{1}{\omega_{max}R_p}`$
- **R + (R∥C)** (Randles 단순형): 반원이 $`R`$만큼 오른쪽으로 평행이동 → 고주파 절편 = $`R`$, 저주파 절편 = $`R + R_p`$

## 4. 전기화학 반응의 임피던스 — Randles 등가회로
- 구성: **$`R_\Omega`$ (용액 저항)** 과 직렬로 [**$`C_{dl}`$** ∥ **$`Z_f`$ (faradaic 임피던스)**]
- **임피던스 분석기**: 주파수 10⁻³ Hz ~ 10 MHz, 진폭 5~50 mV
- $`Z_f`$ 분리: **$`Z_f = R_{ct} + Z_W`$**
  - $`R_{ct}`$: 전하 전달
  - $`Z_W`$ (**Warburg 임피던스**, $`R_W`$ + $`C_W`$ 직렬): 물질 전달(확산)

$$Z_W = \sigma\omega^{-1/2} - j\sigma\omega^{-1/2}, \qquad \sigma = \frac{RT}{n^2F^2A\sqrt2}\left(\frac{1}{D_O^{1/2}C_O^*} + \frac{1}{D_R^{1/2}C_R^*}\right)$$

- $`\omega \to 0`$: $`Z_W \gg R_{ct}`$ → $`Z_f \approx Z_W`$ → **저주파에서 물질 전달 정보**
- $`\omega \to \infty`$: $`Z_W \ll R_{ct}`$ → $`Z_f \approx R_{ct}`$ → **고주파에서 전하 전달 정보**

## 5. 전체 Nyquist plot 형태
- **저주파 영역** ($`\omega \to 0`$):

$$Z_{Re} = R_\Omega + R_{ct} + \sigma\omega^{-1/2},\quad Z_{Im} = \sigma\omega^{-1/2} + 2\sigma^2C_{dl}$$
$$\Rightarrow Z_{Im} = Z_{Re} - R_\Omega - R_{ct} + 2\sigma^2C_{dl}$$

  → **기울기 1 (45°) 직선** (Warburg line). 직선의 실수축 외삽 절편 = $`R_\Omega + R_{ct} - 2\sigma^2C_{dl}`$
- **고주파 영역** ($`\omega \to \infty`$): Warburg 무시 → $`R_\Omega + (C_{dl} \parallel R_{ct})`$ → **반원** (중심 $`R_\Omega + R_{ct}/2`$, 지름 $`R_{ct}`$)
- 합치면: **고주파 반원 + 저주파 45° 직선**
  - 고주파 실수축 절편 → $`R_\Omega`$
  - 반원 지름 → $`R_{ct}`$ (→ $`i_0`$, $`k^0`$ 계산 가능)
  - 반원 꼭대기 $`\omega_{max} = 1/(R_{ct}C_{dl})`$ → $`C_{dl}`$
  - 45° 직선 → $`\sigma`$ → **확산계수 $`D`$**
- 예: 염료감응 태양전지 EIS에서 중간 주파수 반원 반지름 = 전자 수송 저항 → 반원 작을수록 셀 성능 좋음

## 6. AC 임피던스법의 장점
- 전하 전달 + 물질 전달 파라미터를 **동시에** 측정
- 주파수에 따라 임피던스가 달라짐 → **각 과정의 속도를 분리해서** 평가
- 작은 진폭(5~50 mV) → 전극 변형/손상 최소 (단, 저주파 영역은 측정 시간이 길어 주의)

## ✅ 핵심 키워드
AC 임피던스, R/C/L, 등가회로, 저항·용량성/유도성 리액턴스, 임피던스·어드미턴스, 직렬/병렬, Nyquist plot, 반원(지름 = $`R_p`$), 임피던스 분석기, Randles 회로, Warburg 임피던스(45°), $`R_\Omega`$·$`R_{ct}`$·$`C_{dl}`$·$`\sigma`$
