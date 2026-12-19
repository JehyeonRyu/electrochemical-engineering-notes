# Ch 10. Bulk Electrolysis — 벌크 전해

[← Ch 9](ch09-photoelectrochemistry.md) · [목차](../README.md)

## 1. 개요
- 셀 안의 반응물 **전부**를 전기화학적으로 산화/환원 (분석법들과 달리 bulk 농도가 변함)
- 반응 속도를 높이기 위해 **넓은 면적 전극** (거즈, 포일) + **교반**
- 두 가지 방식
  - **정전위 전해 (controlled-potential)**: 전압 제어, 전류 측정
  - **정전류 전해 (controlled-current)**: 전류 제어, 전압 측정
    1. **정전류 chronopotentiometry**: 전류 일정
    2. **Cyclic chronopotentiometry**: 환원 ↔ 산화 전류 번갈아 → **이차전지 충방전 평가**에 사용

## 2. 정전위 전해
- 환원 $`O + ne^- \rightarrow R`$, **교반 조건**
- (−) 방향으로 전위 이동 → 표면 O 농도 감소 → 확산층(두께 $`\delta`$, 교반으로 일정) 내 기울기 ↑ → 결국 $`C_O(0) = 0`$ → **한계 전류**

$$i_l = nFAm_OC_O^*,\qquad m_O = \frac{D_O}{\delta_O}\ (\text{물질전달계수})$$

- 전해가 계속되면
  1. bulk 농도 $`C_O^*`$ 감소 → **한계 전류 감소**
  2. 평형 전위 (Nernst, $`C_O^*/C_R^*`$ ↓) → **음(−)의 방향으로 이동**

### 고정 전위에서 전류의 시간 변화
용액 부피 $`V`$, O 소모 속도 = 전류:

$$-V\frac{dC_O^*(t)}{dt} = \frac{i(t)}{nF} = Am_OC_O^*(t)$$

$$\Rightarrow\ C_O^*(t) = C_O^*(0)e^{-pt},\qquad \boxed{i(t) = i(0)\,e^{-pt}},\quad p = \frac{m_OA}{V}$$

- 전류가 **지수적으로 감소** → 효율적 전해: $`A/V`$ ↑, $`m_O`$ ↑ (강한 교반)
- 전류를 시간 적분 → 총 전하량 $`Q`$ → **Faraday 법칙** $`Q = nFN`$ 에 대입 → **반응 전자 수 $`n`$** 결정 (= **전량 분석, coulometry**)

## 3. 정전류 전해
- 예: 교반된 Fe²⁺ 수용액을 정전류로 산화 — 시간별 전류–전위 곡선
  1. Fe²⁺ 감소 → **한계 전류 감소**
  2. 1.4 V 이상에서 **물 산화 (O₂ 발생)** 부반응
- 고정 전류 $`i_{fixed}`$에서 전위 변화
  - $`t_1 \sim t_3`$: $`i_{fixed} < i_L`$ → 전위가 $`E_1 \rightarrow E_3`$로 **서서히** (+) 이동
  - $`t_4`$: $`i_L < i_{fixed}`$ → 반응물만으로 전류를 감당 못 함 → 전위가 $`E_4`$로 **급상승**, 물 산화 시작
- 부반응이 생기면 **전류 효율** ↓

$$\text{전류 효율} = \frac{\text{목적 반응에 쓰인 전하량}}{\text{총 통과 전하량}}\times100\%$$

- (참고) 부반응 없이 정전류로 끝까지 가려면 → **mediator** 활용 (다른 산화환원쌍이 전류를 받아 반응물을 간접적으로 산화/환원)

## 4. Chronopotentiometry
- 정전류 조건에서 **시간에 따른 전위** 측정
  - **정전류형**: 일정 전류 → 전위가 서서히 변하다가 반응물 고갈 시 급변 (전이시간)
  - **산화/환원 전류 교대형 (cyclic)**: 이차전지의 **galvanostatic charge–discharge test**와 동일
- 부반응이 없으면 각 과정의 시간 × 전류로 **충전 용량 / 방전 용량** 계산

$$Q = i \times t$$

## ✅ 핵심 키워드
bulk electrolysis, 정전위/정전류 전해, 한계 전류, 물질전달계수, $`i(t) = i(0)e^{-pt}`$, coulometry, 정전류/cyclic chronopotentiometry, galvanostatic charge–discharge, 전류 효율, mediator, 충전/방전 용량
