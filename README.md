# 전기화학공학 (Electrochemical Engineering) 복습 노트

강의자료(Ch1 ~ Ch10)를 챕터별로 정리한 복습용 노트.
슬라이드의 수식은 이미지라서 교재(Bard & Faulkner 계열) 표준 형태로 다시 썼음.

## 📚 목차
| Ch | 주제 | 핵심 |
|---|---|---|
| [1](chapters/ch01-introduction.md) | Introduction | 전극 전위, 물질/전하 전달, 과전압, 전해셀 vs 갈바니셀 |
| [2](chapters/ch02-electrode-potential.md) | Electrode potential | Nernst 식, 기준전극, $K_{eq}$–$E^0$, 혼합 전위 |
| [3](chapters/ch03-electrolytes.md) | Electrolytes & ion conduction | 이온 전도도, Kohlrausch, 확산/Donnan 전위, pH meter, 전기이중층 |
| [4](chapters/ch04-kinetics.md) | Electrochemical kinetics | Butler–Volmer, 교환 전류, 가역성, $R_{ct}$, Tafel, 지지 전해질 |
| [5](chapters/ch05-potential-step.md) | Potential step | Cottrell, Anson plot, 충전 시간, UME |
| [6](chapters/ch06-potential-sweep.md) | Potential sweep (LSV/CV) | Randles–Ševčík, 가역 판정, EC, 흡착종, mediator |
| [7](chapters/ch07-impedance.md) | AC impedance | Nyquist plot, Randles 회로, Warburg |
| [8](chapters/ch08-galvanic-cells.md) | Galvanic cells | 1차/2차 전지, Li-ion, 슈퍼커패시터, 연료전지 |
| [9](chapters/ch09-photoelectrochemistry.md) | Photo-electrochemistry | 밴드갭, 밴드 굽힘, 평탄대 전위, PEC, 태양전지 |
| [10](chapters/ch10-bulk-electrolysis.md) | Bulk electrolysis | 정전위/정전류 전해, coulometry, chronopotentiometry |

---

## 🧾 핵심 공식 모음 (Cheat sheet)

| 내용 | 식 | Ch |
|---|---|---|
| Faraday 법칙 | $N = \dfrac{Q}{nF}$, $\ \dfrac{dN}{dt} = \dfrac{i}{nF}$ | 1 |
| Nernst 식 | $E = E^{0'} + \dfrac{RT}{nF}\ln\dfrac{C_O}{C_R}$ | 2 |
| 자유에너지 / 평형상수 | $\Delta G = -nFE$, $\ \ln K = \dfrac{nFE^0_{cell}}{RT}$ | 2 |
| 수소 전극 pH 의존 | $E = -0.0592\,\text{pH}$ | 2 |
| 이온 전도도 | $\kappa = F\sum\|z_i\|u_iC_i$, $\ \kappa = \dfrac{1}{R}\dfrac{l}{A}$ | 3 |
| 수송수 | $t_i = \dfrac{\|z_i\|u_iC_i}{\sum\|z_j\|u_jC_j}$ | 3 |
| Einstein 관계 | $u_i = \dfrac{\|z_i\|FD_i}{RT}$ | 3 |
| Kohlrausch | $\Lambda_m = \Lambda_m^0 - K\sqrt C$ | 3 |
| Butler–Volmer | $i = i_0\left[e^{-\alpha nf\eta} - e^{(1-\alpha)nf\eta}\right]$, $f = F/RT$ | 4 |
| 교환 전류 | $i_0 = nFAk^0C_O^{*(1-\alpha)}C_R^{*\alpha}$ | 4 |
| 전하 전달 저항 | $R_{ct} = \dfrac{RT}{nFi_0}$ | 4 |
| Tafel | $\eta = a + b\log\|i\|$, $\ b = \dfrac{2.303RT}{\alpha nF}$ | 4 |
| Nernst–Planck | $J = -D\dfrac{\partial C}{\partial x} - \dfrac{zF}{RT}DC\dfrac{\partial\phi}{\partial x} + Cv$ | 4 |
| Cottrell | $i = \dfrac{nFAD^{1/2}C^*}{\pi^{1/2}t^{1/2}}$ | 5 |
| Anson | $Q = \dfrac{2nFAD^{1/2}C^*}{\pi^{1/2}}t^{1/2} + Q_{dl} + nFA\Gamma$ | 5 |
| 충전 시정수 | $i_{dl} = \dfrac{\Delta E}{R_u}e^{-t/R_uC_{dl}}$, $\ \tau = R_uC_{dl}$ | 5 |
| UME 정상상태 | 구형: $\dfrac{nFADC^*}{r_0}$, 원판: $4nFDC^*r_0$ | 5 |
| Randles–Ševčík | $i_p = 2.69\times10^5\,n^{3/2}AD^{1/2}C^*v^{1/2}$ | 6 |
| 가역 CV | $\Delta E_p \approx 59/n$ mV, $\ E_p = E_{1/2} \mp 28.5/n$ mV | 6 |
| 흡착종 CV | $i_p = \dfrac{n^2F^2}{4RT}vA\Gamma^*$ ($\propto v$) | 6 |
| 충전 전류 (sweep) | $i_{dl} = AC_dv$ | 6 |
| R∥C Nyquist | 반원 지름 $R_p$, $\ \omega_{max}R_pC_p = 1$ | 7 |
| Warburg | $Z_W = \sigma\omega^{-1/2}(1 - j)$ → 45° 직선 | 7 |
| EDLC 용량 | $C = \dfrac{I}{dV/dt}$ | 8 |
| 광흡수 한계 파장 | $\lambda_{bg}[\text{nm}] = 1240/E_g[\text{eV}]$ | 9 |
| 태양전지 효율 | $\eta = \dfrac{V_{oc}J_{sc}FF}{P_{in}}$ | 9 |
| 정전위 벌크 전해 | $i(t) = i(0)e^{-pt}$, $\ p = \dfrac{m_OA}{V}$ | 10 |

### 상수
- $F$ = 96,485 C/mol, $R$ = 8.314 J/(mol·K), $RT/F$ = 25.7 mV (25°C), $2.303RT/F$ = 59.2 mV
- SCE = +0.241 V, Ag/AgCl(sat. KCl) = +0.197 V vs NHE

---

## 🔑 자주 헷갈리는 개념
- **전위 ↓ = 전자 에너지 ↑** → 환원 쪽 (전기화학은 전자 기준)
- **Anode = 산화, Cathode = 환원** (정의). 이차전지에선 그래서 **양극(+)/음극(−)** 으로 부름
- **가역(reversible)** = $k^0$ 큼 = Nernstian = $R_{ct} \to 0$ = ideally *non*-polarizable
- **$i_p \propto v^{1/2}$ → 확산종**, **$i_p \propto v$ → 흡착종 / 커패시터**
- **EIS: 고주파 → $R_\Omega$, $R_{ct}$ (반원)**, **저주파 → 확산 (45° Warburg)**
- **확산 전위**: 비평형(정상상태)에서 생김, 결국 사라짐 / **Donnan 전위**: 고정 이온 때문에 **평형에서도** 유지
- **활성화 과전압** (전하 전달, $R_{ct}$) vs **농도 과전압** (물질 전달)
- 연료전지 분극 곡선: **활성화 → iR → 농도** 순서로 전압 손실
