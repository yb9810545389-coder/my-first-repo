Exam ko lagi **Chapter 4: Discrete Filter Structures** ekdam scoring chapter ho. Yesbata mostly **Numerical** nai auncha (Block diagram draw garne).

Yo chapter lai simple Neplish ma 3 parts ma divide garera bujhum:

---

### Basic Concept: Filter Structure vaneko k ho?
Simple bhasa ma, Filter Structure vaneko **Difference Equation** ($y(n) = \dots$) lai **Block Diagram** ma convert garne tarika ho.
Yesma 3 wota main blocks hunchan:
1.  **Adder (+):** Dui wota signal jodne.
2.  **Multiplier ($\blacktriangleright$ or constant):** Signal lai kunai number (coefficient) le multiply garne.
3.  **Delay ($z^{-1}$):** Memory element, jasle signal lai ek step delay garcha ($x(n)$ lai $x(n-1)$ banaucha).

---

### Part 1: FIR Filter Structures (Finite Impulse Response)
FIR filter ma **Feedback hudaina**. Yaniki, Output $y(n)$ farkera input tira audaina. Equation ma khali $x(n), x(n-1), \dots$ matra hunchan.

#### 1. Direct Form (FIR)
Yo sab bhanda sajilo ho. Equation jasto cha, testai draw garne.
*   **Numerical Trick:**
    *   Timilai $H(z)$ deko huncha. Example: $H(z) = 1 + 2z^{-1} - 3z^{-2}$.
    *   Yeslai equation banau: $y(n) = x(n) + 2x(n-1) - 3x(n-2)$.
    *   **Kasari banaune:** Euta sidha line ma delay ($z^{-1}$) rakhdai jane. Pratek delay ko output lai coefficient ($b_k$) le multiply garera last ma sabai lai Add garne.

#### 2. Cascade Form (FIR)
Yesma thulo equation lai sano-sano tukra (factors) ma divide garincha.
*   **Concept:** $H(z) = H_1(z) \cdot H_2(z)$
*   **Numerical Trick:**
    *   Question ma $H(z)$ polynomial huncha. First, teslai factorize gara (calculator use garera roots nikalne).
    *   Dui wota section banau (Series ma).
    *   Pahilo block ko output, dosro ko input huncha.
    *   Example: $(1 + 0.5z^{-1}) \cdot (1 - 2z^{-1})$. Pahila first bracket ko diagram banaune, tesko output second bracket ko diagram ma pathaune.

#### 3. Lattice Structure (FIR)
Yo ali unique huncha. Yesma **Reflection Coefficients ($k$)** use huncha.
*   **Numerical Trick:**
    *   Exam ma system function $H(z)$ dincha ra bhanchan "Realize in Lattice structure".
    *   Taba timile **Recursive Algorithm** use garera $k$-parameters nikalnu parcha (output bata input tira jada).
    *   Structure draw garda "Cross connection" (X shape) huncha jasma $k$ values multiply hunchan.

---

### Part 2: IIR Filter Structures (Infinite Impulse Response)
IIR filter ma **Feedback huncha**. Yaniki, paila ko output ($y(n-1)$) feri farkera calculation ma use huncha. Isma denominator (poles) pani huncha.

#### 1. Direct Form I (IIR)
Yesma Zeros (numerator parts) ra Poles (denominator parts) lai chuttyai-chuttyai rakhiye ko huncha.
*   **Structure:** Dui wota delay chain huncha.
    *   Left side ma Input delays ($x$).
    *   Right side ma Output delays ($y$).
*   **Disadvantage:** Memory dherai use huncha (Dherai $z^{-1}$ blocks chahincha).

#### 2. Direct Form II (Canonic Form) - *Most Important for Exam*
Yo sab bhanda efficient structure ho. Yesma delay elements share garincha.
*   **Numerical Trick:**
    *   Equation: $Y(z)/X(z) = (\sum b_k z^{-k}) / (1 - \sum a_k z^{-k})$
    *   **Kasari banaune:**
        1.  Bich ma euta matra delay line ($z^{-1}$) draw gara (Vertical).
        2.  Left side bata Feedback coefficients ($a_k$) connect gara (Signs change garnu parcha! Equation ma minus cha vane diagram ma plus huncha).
        3.  Right side bata Feedforward coefficients ($b_k$) connect gara.
        4.  Sabai lai mathi Add garera Output nikalne.
*   *Note:* DF-II ma number of delays = Order of the system (Maximum power of $z^{-1}$).

#### 3. Cascade Form (IIR)
FIR jastai ho, tara yesma $H(z)$ lai 2nd order sections ma break garincha.
*   $H(z) = H_1(z) \cdot H_2(z) \dots$
*   Pratek section lai **Direct Form II** ma draw garne ani series ma jodne.

#### 4. Lattice-Ladder (IIR)
Yo FIR Lattice jastai ho tara yesma Ladder part (additional coefficients $v_k$) thapincha. Yo ali complex huncha, step-by-step derivation hernu parcha.

---

### Part 3: Quantization Effects (Theory Concepts)
Numerical garda dherai chainna, tara concept bujhi rakhnu parcha.

1.  **Quantization Effect:** Computer ma infinite digits store garna mildaina (e.g., 1/3 = 0.3333... lai cut garnu parcha). Tesaile rounding garda aaune error lai quantization error vanincha.
2.  **Limit Cycles:**
    *   Kहिले kathi input $0$ huda pani, rounding error le garda filter ko output $0$ nahudai "oscillate" (hali rakhne) huna sakcha. Yeslai Limit Cycle oscillation vanincha. Yo unstable filter ko symptom ho.
3.  **Scaling:** Limit cycle hatauna ra overflow rokna signal lai scale (multiply by small number) garincha.

---

### Numerical Kasari Solve Garne? (Step-by-Step Strategy)

**Step 1:** Question ma diyeko $H(z)$ lai herne.
*   Yedi denominator ma $1$ matra cha ($1 + \dots$) vane -> **FIR**.
*   Yedi denominator ma terms chan ($1 - 0.5z^{-1} \dots$) vane -> **IIR**.

**Step 2:** Kun form ma draw garne?
*   **Direct Form II** vanyo vane:
    *   Numerator ($b$ values) jasta ko testai.
    *   Denominator ($a$ values) ko **Sign Change** garne (Positive lai Negative, Negative lai Positive).
    *   Center ma delay line banaune. Left ma 'a' (feedback), Right ma 'b' (feedforward).

**Step 3:** **Cascade** vanyo vane:
*   Quadratic equation solver (Calculator) use garera factors nikalne.
*   Example: $\frac{1}{(1-0.2z^{-1})(1+0.5z^{-1})}$.
*   Dui wota alag alag block banaune ani wire le jodne.

**Summary for Exam:**
*   **DF-II (IIR)** ra **Cascade (IIR)** sab bhanda important chan.
*   **Lattice (FIR)** ko coefficient nikalne algorithm practice garnu parcha.

Yeti concept clear vayo vane timile book ko kunai pani numerical easily start garna sakchau. Kahi specific numerical ma confused chau vane sodha hai!
