# 전기화학공학 (Electrochemical Engineering) 복습 노트

강의자료(Ch1 ~ Ch10)를 챕터별로 정리한 복습용 노트.
슬라이드의 수식은 이미지라서 교재(Bard & Faulkner 계열) 표준 형태로 다시 썼음.

- [📘 중간고사 범위 (Ch1 ~ Ch5)](#-중간고사-범위-ch1--ch5)
- [📗 기말고사 범위 (Ch6 ~ Ch10)](#-기말고사-범위-ch6--ch10)
- [공통 상수](#공통-상수)

---

## 📘 중간고사 범위 (Ch1 ~ Ch5)

### 목차
| Ch | 주제 | 핵심 |
|---|---|---|
| [1](chapters/ch01-introduction.md) | Introduction | 전극 전위, 물질/전하 전달, 과전압, 전해셀 vs 갈바니셀 |
| [2](chapters/ch02-electrode-potential.md) | Electrode potential | Nernst 식, 기준전극, 평형상수와 표준전위, 혼합 전위 |
| [3](chapters/ch03-electrolytes.md) | Electrolytes & ion conduction | 이온 전도도, Kohlrausch, 확산/Donnan 전위, pH meter, 전기이중층 |
| [4](chapters/ch04-kinetics.md) | Electrochemical kinetics | Butler–Volmer, 교환 전류, 가역성, 전하전달저항, Tafel, 지지 전해질 |
| [5](chapters/ch05-potential-step.md) | Potential step | Cottrell, Anson plot, 충전 시간, UME |

### 핵심 공식
| 내용 | 식 | Ch |
|---|---|---|
| Faraday 법칙 | $`N = Q/nF,\ \ dN/dt = i/nF`$ | 1 |
| 실제 전해 전압 | $`E_{appl} = E_{cell} + \eta_a + \lvert\eta_c\rvert + iR_{total}`$ | 1 |
| Nernst 식 | $`E = E^{0'} + \frac{RT}{nF}\ln\frac{C_O}{C_R}`$ | 2 |
| 자유에너지 / 평형상수 | $`\Delta G = -nFE,\ \ \ln K = \frac{nFE^0_{cell}}{RT}`$ | 2 |
| 수소 전극 pH 의존 | $`E = -0.0592\,\mathrm{pH}`$ | 2 |
| 이온 전도도 | $`\kappa = F\sum \lvert z_i\rvert u_iC_i,\ \ \kappa = \frac{1}{R}\cdot\frac{l}{A}`$ | 3 |
| 수송수 | $`t_i = \lvert z_i\rvert u_iC_i \,/\, \sum \lvert z_j\rvert u_jC_j`$ | 3 |
| Einstein 관계 | $`u_i = \lvert z_i\rvert FD_i/RT`$ | 3 |
| Kohlrausch | $`\Lambda_m = \Lambda_m^0 - K\sqrt{C}`$ | 3 |
| Butler–Volmer | $`i = i_0\left[e^{-\alpha nf\eta} - e^{(1-\alpha)nf\eta}\right],\ f = F/RT`$ | 4 |
| 교환 전류 | $`i_0 = nFAk^0C_O^{*(1-\alpha)}C_R^{*\alpha}`$ | 4 |
| 전하 전달 저항 | $`R_{ct} = RT/nFi_0`$ | 4 |
| Tafel | $`\eta = a + b\log\lvert i\rvert,\ \ \lvert b\rvert = 2.303RT/\alpha nF`$ | 4 |
| Nernst–Planck | $`J = -D\frac{\partial C}{\partial x} - \frac{zF}{RT}DC\frac{\partial\phi}{\partial x} + Cv`$ | 4 |
| Cottrell | $`i = \frac{nFAD^{1/2}C^*}{\pi^{1/2}t^{1/2}}`$ | 5 |
| Anson | $`Q = \frac{2nFAD^{1/2}C^*}{\pi^{1/2}}t^{1/2} + Q_{dl} + nFA\Gamma`$ | 5 |
| 충전 시정수 | $`i_{dl} = \frac{\Delta E}{R_u}e^{-t/R_uC_{dl}},\ \ \tau = R_uC_{dl}`$ | 5 |
| UME 정상상태 전류 | 구형 $`nFADC^*/r_0`$, 원판 $`4nFDC^*r_0`$ | 5 |

### 자주 헷갈리는 개념
- **전위 ↓ = 전자 에너지 ↑** → 환원 쪽 (전기화학은 전자 기준)
- **Anode = 산화, Cathode = 환원** (정의). 이차전지에선 그래서 **양극(+)/음극(−)** 으로 부름
- **전해셀**은 이론 전압보다 크게 걸어야 하고, **갈바니셀**은 이론 전압보다 작게 나옴 (과전압 + iR drop)
- **활성화 과전압** (전하 전달) vs **농도 과전압** (물질 전달)
- **가역** = 교환전류(표준속도상수) 큼 = Nernstian = 전하전달저항 → 0 = ideally **non**-polarizable (기준전극)
- **비가역** = 전하전달저항 → ∞ = ideally polarizable (슈퍼커패시터)
- 표준 전극 전위 표: **더 음(−)일수록 산화되기 쉬움** (강한 환원제)
- **혼합 전위**: 한 전극에서 산화·환원이 동시에, 환원 전류 = 산화 전류인 전위. Zn은 KOH(강염기)로 억제
- **확산 전위**: 비평형(정상상태)에서 생기고 결국 사라짐 / **Donnan 전위**: 고정 이온 때문에 **평형에서도** 유지
- **pH meter**: 막 전위 = Donnan + 확산 전위, alkali error는 Na⁺ 방해 → selectivity constant 작아야 함
- **전기이중층 (GCS)**: compact layer(IHP+OHP)에선 전위 **선형**, diffuse layer에선 **지수** 감소
- **Tafel plot**: 기울기 → 전달계수, 절편 → 교환 전류
- **지지 전해질**: 용액 저항 ↓ + migration 제거
- **Cottrell**: 전류 ∝ t^(−1/2) / **Anson plot**: Q vs t^(1/2) 직선, 기울기 → D, 절편 → 이중층 전하(+흡착량)
- **UME**: 구형 확산 → 빨리 정상상태 도달, 충전 문제 해결

---

## 📗 기말고사 범위 (Ch6 ~ Ch10)

### 목차
| Ch | 주제 | 핵심 |
|---|---|---|
| [6](chapters/ch06-potential-sweep.md) | Potential sweep (LSV/CV) | Randles–Ševčík, 가역 판정, EC 반응, 흡착종, mediator |
| [7](chapters/ch07-impedance.md) | AC impedance | Nyquist plot, Randles 회로, Warburg |
| [8](chapters/ch08-galvanic-cells.md) | Galvanic cells | 1차/2차 전지, Li-ion, 슈퍼커패시터, 연료전지 |
| [9](chapters/ch09-photoelectrochemistry.md) | Photo-electrochemistry | 밴드갭, 밴드 굽힘, 평탄대 전위, PEC, 태양전지 |
| [10](chapters/ch10-bulk-electrolysis.md) | Bulk electrolysis | 정전위/정전류 전해, coulometry, chronopotentiometry |

### 핵심 공식
| 내용 | 식 | Ch |
|---|---|---|
| Randles–Ševčík (가역, 25°C) | $`i_p = 2.69\times10^5\,n^{3/2}AD^{1/2}C^*v^{1/2}`$ | 6 |
| 가역 CV peak | $`\Delta E_p \approx 59/n\ \mathrm{mV},\ \ E_{pc} = E_{1/2} - 28.5/n\ \mathrm{mV}`$ | 6 |
| 흡착종 CV | $`i_p = \frac{n^2F^2}{4RT}vA\Gamma^*\ (\propto v)`$ | 6 |
| 충전 전류 (sweep) | $`i_{dl} = AC_dv`$ | 6 |
| 리액턴스 | $`X_C = 1/\omega C,\ \ X_L = \omega L`$ | 7 |
| R∥C Nyquist | 반원 지름 $`R_p`$, 꼭대기에서 $`\omega_{max}R_pC_p = 1`$ | 7 |
| Warburg | $`Z_W = \sigma\omega^{-1/2}(1 - j)`$ → 45° 직선 | 7 |
| 전지 에너지/출력 | 에너지 = $`Q\times E_{wk}`$ (Wh/kg), 출력 = $`I\times E_{wk}`$ (W/kg) | 8 |
| EDLC 용량 | $`C = I\,/\,(dV/dt)`$ | 8 |
| 광흡수 한계 파장 | $`\lambda_{bg}\,[\mathrm{nm}] = 1240/E_g\,[\mathrm{eV}]`$ | 9 |
| 태양전지 효율 | $`\eta = V_{oc}J_{sc}FF/P_{in}`$ | 9 |
| 정전위 벌크 전해 | $`i(t) = i(0)e^{-pt},\ \ p = m_OA/V`$ | 10 |
| 전량 분석 | $`Q = \int i\,dt = nFN`$ | 10 |

### 자주 헷갈리는 개념
- **peak 전류 ∝ v^(1/2) → 확산종**, **∝ v → 흡착종 / 커패시터**
- **가역 CV**: peak 비 = 1, peak 위치가 scan rate와 무관, ΔEp ≈ 59/n mV
- **비가역**: scan rate ↑ → 환원 peak가 더 음으로 이동, 산화 peak 작거나 없음
- **준가역**: 느린 scan에선 가역처럼, 빠른 scan에선 비가역처럼
- **EC 반응**: 생성물 R이 화학반응으로 사라져서 역주사 산화 peak 감소
- **EC' (mediator)**: 표면 고정 mediator가 과전압 ↓ (NADH 예: 1.0 → 0.7 V), 개질 전극
- **EIS: 고주파 → 용액저항(왼쪽 절편) + 전하전달저항(반원 지름)**, **저주파 → 확산 (45° Warburg)**
- 연료전지 분극 곡선: **활성화 → iR → 농도** 순서로 전압 손실
- **SEI**: 전자는 막고 Li⁺는 통과 → 자가방전 ↓, Li-ion 첫 사이클 **비가역 용량** 원인
- **Zn–Ag₂O**: 반응물/생성물이 고체라 전압 일정 / **납축전지**: 황산 소모 → 전압 감소
- **Ni–Cd**: 메모리 효과·Cd 오염 / **Ni–MH**: 음극만 수소저장합금
- **슈퍼커패시터**: 출력 밀도 ↑, 에너지 밀도 ↓ (Ragone plot)
- **SOFC**: O²⁻ 전도, 800~1000°C / **PEMFC**: H⁺ 전도(Nafion), MEA
- **n형 반도체**: 공핍 → (−)전위 → 평탄대 → 축적. 공핍층 기울기가 전자–정공 분리
- **광양극 전류**: 평탄대 전위보다 양의 전위에서, 금속보다 낮은 전위에서 산화 (광보조 반응)
- **광전해 셀**: 비자발 반응 구동 (물 분해) / **광촉매 셀**: 자발 반응 가속 (TiO₂ 수처리)
- **정전위 벌크 전해**: 전류 지수 감소, 적분해서 n 구함 / **정전류**: 한계 전류 < 설정 전류 되면 전위 급상승 → 부반응(물 산화)

---

## 공통 상수
- F = 96,485 C/mol, R = 8.314 J/(mol·K)
- RT/F = 25.7 mV, 2.303RT/F = 59.2 mV (25°C)
- SCE = +0.241 V, Ag/AgCl(포화 KCl) = +0.197 V vs NHE
