### 3.1 Flash material balances

A feed of F mol with mole fractions zi enters a drum held at temperature T and pressure P. It leaves as V mol of vapour (yi) and L mol of liquid (xi) in equilibrium. The total and component balances are [1–3]

(1)

For an ideal mixture at low pressure the equilibrium ratio follows from Raoult’s law (Experiment 1), with  from the Antoine equation:

(2)

Table 1 lists the Antoine constants. They reproduce the reference equations of state for benzene [5], toluene [6] and o-xylene [7] within 0.21 % over 80–140 °C.

Table 1. Antoine constants (ln P/kPa = A − B/(T/°C + C)) [4] and agreement with reference equations of state [5–8].

| Component | A | B | C | Tb (°C) | Max. deviation, 80–140 °C |

| --- | --- | --- | --- | --- | --- |

| Benzene (1) | 13.7819 | 2726.81 | 217.572 | 80.1 | 0.21 % |

| Toluene (2) | 13.9320 | 3056.96 | 217.625 | 110.6 | 0.10 % |

| o-Xylene (3) | 14.0415 | 3358.79 | 212.041 | 144.4 | 0.06 % |

### 3.2 The Rachford–Rice equation

Let ψ = V/F be the vapour fraction. Combining the two equations above with  gives a single equation in ψ, the Rachford–Rice equation [9]:

(3)

Once ψ is known, the product compositions follow directly:

(4)

The derivative of f is always negative,

(5)

so f falls monotonically and has exactly one physical root between 0 and 1 (Figure 2). This makes the equation robust to solve by Newton’s method or bisection [10].

### 3.3 When does a feed split into two phases?

A root with 0 < ψ < 1 exists only between the bubble and dew points of the feed, that is, when

(6)

If  the feed is at or below its bubble point and stays liquid (ψ = 0). If  it is at or above its dew point and is all vapour (ψ = 1). For the feed studied here, z = (0.40, 0.35, 0.25) at 101.325 kPa, the bubble point is 98.8 °C and the dew point is 116.5 °C. In this range benzene has K > 1 and is enriched in the vapour, o-xylene has K < 1 and stays in the liquid, and toluene’s K passes through 1 near 110.6 °C (Figure 1).

| Figure 1. K-values of benzene, toluene and o-xylene at 101.325 kPa (Raoult’s law with Antoine constants). Dotted lines mark the bubble and dew points of the feed. | Figure 2. Rachford–Rice function for the feed z = (0.40, 0.35, 0.25) at 101.325 kPa. Each curve crosses zero once; the circles are the vapour fractions at 100, 105, 110 and 115 °C. |

| --- | --- |

### 3.4 Worked flash at 105 °C and effect of T and P

At 105 °C and 101.325 kPa, the K-values are 2.034, 0.851 and 0.310. Solving Rachford–Rice gives ψ = 0.398 (Table 2). The fraction of component i recovered in the vapour is

(7)

so 57.3 % of the benzene but only 17.0 % of the o-xylene leaves in the vapour. A single flash gives only a partial separation, which is why multistage distillation is needed for high purity. As a check, a binary benzene–toluene feed with z₁ = 0.40 flashed at 98.25 °C gives ψ = 0.451, matching the lever-rule result of Experiment 1.

Table 2. Flash of z = (0.40, 0.35, 0.25) at 105 °C and 101.325 kPa: ψ = V/F = 0.398.

| Component | zi | Ki | xi | yi | Recovery in vapour |

| --- | --- | --- | --- | --- | --- |

| Benzene | 0.40 | 2.034 | 0.283 | 0.577 | 57.3 % |

| Toluene | 0.35 | 0.851 | 0.372 | 0.317 | 36.0 % |

| o-Xylene | 0.25 | 0.310 | 0.345 | 0.107 | 17.0 % |

| Sum | 1.00 | – | 1.000 | 1.000 | – |

Raising the flash temperature increases every Ki and therefore ψ. Raising the pressure lowers every Ki and ψ falls (Figure 3a). At 110 °C, for example, ψ is 0.87 at 90 kPa, 0.67 at 101.3 kPa and 0.34 at 120 kPa. As ψ increases, both the vapour and the liquid become poorer in benzene (Figure 3b).

Figure 3. (a) Vapour fraction against flash temperature at 80, 101.325 and 150 kPa. (b) Vapour (solid) and liquid (dashed) compositions against flash temperature at 101.325 kPa, between the bubble and dew points.
