### 工程數學 期中報告
資工系1A 11424114 陳玟臻

## 題目四、化工工程案例：混合槽濃度
## 工程問題：水槽中污染物濃度如何隨時間變化？
### First-Order Differential Equations in Chemical Engineering
---

### 1. Problem Statement
水槽中污染物（或鹽分）的濃度如何隨著注水與排水的時間變化？

### 2. Mathematical Modeling
根據質量守恆定律（質量的變化率 = 流入質量速率 - 流出質量速率）：

$$\frac{dy}{dt} = Q \cdot C_{in} - Q \cdot \frac{y}{V}$$

Where:
* $y(t)$: 水槽內污染物總質量 (Mass of pollutant)
* $V$: 水槽體積 (Volume, assumed constant)
* $Q$: 進水與出水率 (Flow rate)
* $C_{in}$: 進水污染物濃度 (Inflow concentration)

---

### 3. Derivation (Integrating Factor Method)

#### Step 1: Rewrite in Standard Form
將方程式整理為標準的一階線性微分方程式，把含有 $y$ 的項移到左邊：
$$\frac{dy}{dt} + \frac{Q}{V}y = Q C_{in}$$

#### Step 2: Find the Integrating Factor (I.F.)
$$I.F. = e^{\int \frac{Q}{V} dt} = e^{\frac{Q}{V}t}$$

#### Step 3: Multiply and Integrate
將 Integrating Factor 乘上原式的每一項：
$$e^{\frac{Q}{V}t} \frac{dy}{dt} + e^{\frac{Q}{V}t} \frac{Q}{V} y = Q C_{in} e^{\frac{Q}{V}t}$$

利用連鎖律逆推，左側即為乘積的微分：
$$\frac{d}{dt} \left( y \cdot e^{\frac{Q}{V}t} \right) = Q C_{in} e^{\frac{Q}{V}t}$$

兩邊同時對時間 $t$ 積分：
$$\int \frac{d}{dt} \left( y \cdot e^{\frac{Q}{V}t} \right) dt = \int Q C_{in} e^{\frac{Q}{V}t} dt$$

$$y \cdot e^{\frac{Q}{V}t} = C_{in} V e^{\frac{Q}{V}t} + K$$

> **Note on Rigor:** 這裡的 $K$ 是由初始條件 $y(0)$ 所決定的積分常數。

#### Step 4: Solve for $y(t)$
將等號兩邊同除以 $e^{\frac{Q}{V}t}$ 即可得到 $y(t)$：
$$y(t) = C_{in}V + K e^{-\frac{Q}{V}t}$$

---

### 4. Final Solution
水槽內的污染物總量隨時間變化的函數為：
$$y(t) = C_{in}V + K e^{-\frac{Q}{V}t}$$

### 5. 工程意義 (Engineering Significance)

一階混合槽模型最核心的物理行為摘要：

#### 核心指標
* **穩態 (Steady State)**：當時間 $t \to \infty$ 時，指數衰減項 $e^{-\frac{Q}{V}t}$ 會趨近於 $0$。這代表不管一開始水槽有多髒，經過足夠長的時間後，水槽濃度會完全等於進水濃度 $C_{in}$。
* **暫態 (Transient State)**：公式後方的 $K e^{-\frac{Q}{V}t}$，代表系統適應新環境的過渡期衰減過程。

#### 濃度變化進度表 (Concentration Progress)
| 階段 (Phase) | 數學特徵 (Mathematical Trait) | 狀態 (Status) |
| :--- | :--- | :--- |
| **初始狀態** | $t=0, y(0) = C_{in}V + K$ | 尚未開始混合的原始濃度 |
| **過渡期** | 指數項 $e^{-\frac{Q}{V}t}$ 快速衰減 | 濃度朝進水濃度靠近 (Mixing in progress) |
| **最終穩態** | $t \to \infty, y \approx C_{in}V$ | 達到完全平衡 (Steady State) |

#### 實際應用 (Quick Applications)
1. **廢水處理 (Wastewater Treatment)**：計算需要多少時間才能將有毒廢水稀釋到安全標準。
2. **藥物動力學 (Pharmacokinetics)**：模擬藥物在人體血液中的代謝與濃度變化。
3. **化學反應槽 (Chemical Reactors)**：控制反應物在連續攪拌槽中的穩定濃度。

