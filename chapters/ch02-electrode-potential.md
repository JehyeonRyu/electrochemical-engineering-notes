# Ch 2. Electrode Potential — 전극 전위

[← Ch 1](ch01-introduction.md) · [목차](../README.md) · [Ch 3 →](ch03-electrolytes.md)

## 1. 전위차는 어떻게 생기나
- 전위는 **상대값** (예: 220 V는 접지 대비 전압)
- 두 상의 계면 전위차는 **전하의 양과 종류(+/−)** 로 결정
- 정확한 전위차 측정 → 계면 반응이 **평형(equilibrium)** 또는 **정상상태(steady state)** 여야 함

### 전하 분리에 의한 전위차 (예시 계산)
- 단위 전하 $`q`$ 1개가 물($`\varepsilon_r \approx 78`$) 속에서 거리 $`d`$ = 1 nm 분리되면
  $`\Delta\phi = \dfrac{q}{4\pi\varepsilon_r\varepsilon_0 d} \approx`$ **20 mV**
- → 전기이중층의 nm 수준 전하 분리만으로도 **의미 있는 전기장/전위차** 형성

## 2. 평형에서의 전위차 (Ag/Ag⁺ 예)
- Ag 전극을 Ag⁺ 용액에 담그기 전: 전위차 0
- 담그면 $`Ag \rightleftharpoons Ag^+ + e^-`$ 진행 → 전하 분리 → 전위차 형성
- 형성된 전위차가 반응을 억제 → **동적 평형 (dynamic equilibrium)**: 정·역반응 속도 동일 → 전위차가 정의됨
- **Potential-determining equilibrium (PDE)**: 전극/전해질 계면 전위차를 결정하는 반응
- **Half-cell (반쪽 전지)**: 한 전극에서의 전기화학 계

## 3. 반쪽 전지의 종류
| 유형 | 예 | PDE |
|---|---|---|
| (1) 금속/금속이온 | Ag/Ag⁺ | $`Ag^+ + e^- \rightleftharpoons Ag`$ |
| (2) 금속/난용성 염/음이온 | Ag/AgCl(s)/Cl⁻ | $`AgCl + e^- \rightleftharpoons Ag + Cl^-`$ |
| (3) 비활성 전극/산화환원쌍 | Pt/Fe²⁺,Fe³⁺ | $`Fe^{3+} + e^- \rightleftharpoons Fe^{2+}`$ |
| (4) 비활성 전극/기체/이온 | Pt/H₂/H⁺ | $`2H^+ + 2e^- \rightleftharpoons H_2`$ |

## 4. 표준 전극 전위와 Nernst 식
- 단일 계면 전위차는 직접 측정 불가 → **기준전극 대비** 값으로 정의
- 기준: **NHE/SHE** (Pt/H₂(1 atm)/H⁺(a=1)) = 0 V
- **Nernst 식** — $`O + ne^- \rightleftharpoons R`$:

$$E_{eq} = E^0 + \frac{RT}{nF}\ln\frac{a_O}{a_R} = E^0 + \frac{0.0592}{n}\log\frac{a_O}{a_R}\ (25^\circ C)$$

- 일반형 $`aA + bB + ne^- \rightleftharpoons cC + dD`$:

$$E_{eq} = E^0 + \frac{RT}{nF}\ln\frac{a_A^a a_B^b}{a_C^c a_D^d}$$

- $`E^0`$: activity(용액) 또는 fugacity(기체)가 1일 때
- **형식 전위(formal potential) $`E^{0'}`$**: 활동도 대신 **농도**로 쓴 Nernst 식의 상수. 보통 $`E^{0'} \approx E^0`$

$$E_{eq} = E^{0'} + \frac{RT}{nF}\ln\frac{C_O}{C_R}$$

### 표준 전극 전위 표 읽기
- 모든 반응은 **환원 방향**으로 표기
- **더 음(−)** 일수록 역반응(**산화**)이 우세 → 강한 환원제 (Li, K, Zn…)
- **더 양(+)** 일수록 정반응(**환원**)이 우세 → 강한 산화제 (F₂, Au³⁺…)
- 금속의 **이온화 경향**을 설명

## 5. 기준전극 (Reference electrode)
- NHE는 H₂ 기체 사용으로 비실용적 → NHE 대비 전위를 아는 대체 전극 사용
  - **SCE (포화 칼로멜 전극)**: Hg/Hg₂Cl₂(s), KCl(포화, 4.2 M) → **+0.241 V vs NHE**
  - **Ag/AgCl**, KCl(포화) → **+0.197 V vs NHE**

## 6. 표준 전극 전위로부터 열역학 값
- $`K_{eq}`$는 상태함수 → 화학적/전기화학적 경로 무관
- **Full cell 표기법**: 전극 계면 `|`, 분리막(염다리) `||`, 이온 활동도 명시
  - **왼쪽(LHS)**: 더 산화적인(anode) 전극, **오른쪽(RHS)**: 환원(cathode) 전극
  - 예) $`Zn\,|\,Zn^{2+}(a)\,||\,Cu^{2+}(a)\,|\,Cu`$

$$E_{cell} = E_{RHS} - E_{LHS}, \qquad \Delta G = -nFE_{cell}, \qquad \Delta G^0 = -nFE^0_{cell}$$

- $`E^0_{cell} > 0 \Leftrightarrow \Delta G^0 < 0`$ → **자발적**
- 스위치 open (개방회로, $`i = 0`$): 반응 없음, 측정 전압 = OCV
- 스위치 close: 전류 흐르며 반응 → 농도 변화 → $`E_{LHS}`$ ↑, $`E_{RHS}`$ ↓ → 결국 **$`E_{LHS} = E_{RHS}`$ (평형)**, $`E_{cell} = 0`$
- 평형에서

$$0 = E^0_{cell} - \frac{RT}{nF}\ln K_{eq} \ \Rightarrow\ \boxed{\ln K_{eq} = \frac{nFE^0_{cell}}{RT}}, \quad \Delta G^0 = -RT\ln K_{eq}$$

→ **두 전극의 표준 전위 차로 $`K_{eq}`$, $`\Delta G^0`$ 계산 가능**

## 7. 혼합 전위 (Mixed potential)
- Zn/Zn²⁺의 $`E^0`$ = −0.76 V 인데, 산성 용액의 Zn 전극의 실제 전위는 **더 양(+)**
- 이유: 한 전극에서 두 반응이 동시에 일어남
  - Anode: $`Zn \rightarrow Zn^{2+} + 2e^-`$
  - Cathode: $`2H^+ + 2e^- \rightarrow H_2`$
  - Overall: $`Zn + 2H^+ \rightarrow Zn^{2+} + H_2`$ (자발적)
- Zn 전극 하나만으로 닫힌 회로 형성 (= 자체 단락된 full cell)
- 두 반응의 I–V 곡선에서 **$`i_c = |i_a|`$ 인 전위** = **혼합 전위**
- **알칼리 전지**에서 Zn 분말이 (−) 전극 → 산성 전해질이면
  1) Zn 자가 용해 → **자가 방전**
  2) H₂ 발생 → 폭발·누액 위험
  → **강염기(KOH) 전해질** 사용
- H₂ 발생 반쪽 전지의 pH 의존성 ($`f_{H_2}`$ 일정):

$$E_{eq}(H^+/H_2) = -0.0592\,\text{pH}\ \ (\text{V vs NHE})$$

- pH ↑ → $`E_{eq}(H_2)`$ ↓ → Zn 용해 전위와의 차이 ↓ → **혼합 전위에 의한 전압 손실 ↓**
- 참고: $`E_{eq}(O_2/H_2O) = 1.23 - 0.0592\,\text{pH}`$ → 두 선은 평행 (간격 1.23 V)

## ✅ 핵심 키워드
평형/정상상태/동적 평형, 화학 퍼텐셜·전기화학 퍼텐셜, PDE, half-cell 4종류, NHE/SHE, Nernst 식, $`E_{eq}`$·$`E^0`$·$`E^{0'}`$, SCE·Ag/AgCl, 착물, $`K_{eq}`$–$`E^0_{cell}`$, full cell 표기, 기전력, open-circuit, 혼합 전위, 알칼리 전지
