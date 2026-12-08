---
layout: project
title: "Automotive A/C Refrigerant Conversion: R-134a to R-1234yf"
description: Thermodynamic redesign of a vapor-compression A/C cycle for a lower-GWP refrigerant (MAE 2210)
technologies:
- Thermodynamics
- Vapor-compression cycle analysis
- Property-table interpolation
- Python
featured: true
image: /assets/images/r1234yf-ts-diagram.svg
imagealt: Temperature-entropy diagram of the R-1234yf refrigeration cycle showing the saturation dome and states 1, 2s, 2, 3 and 4, with state 2s just inside the dome
---

<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
<style>
.project table { font-size: 0.9em; }
.project th, .project td { overflow-wrap: normal; word-break: normal; }
.project td { white-space: nowrap; }
.project td:nth-child(-n+2) { white-space: normal; }
.project img { display: block; margin-left: auto; margin-right: auto; max-width: 100%; }
.project mjx-container[display="true"] { overflow-x: auto; overflow-y: hidden; max-width: 100%; }
</style>

## Objective

An automobile air-conditioning system designed for R-134a is converted to R-1234yf, a refrigerant with a much lower global warming potential. The redesigned system must deliver the **same evaporator cooling capacity** at the **same evaporator and condenser saturation temperatures**. Starting from the R-134a baseline given in the project handout, I used R-1234yf property tables to determine the new operating pressures, all four thermodynamic states, and the system performance, then evaluated what hardware has to change when only the refrigerant changes.

*The temperature-entropy diagram at the top of this page was developed in Python: the saturation dome is plotted from the Temperature Table in the course workbook, and states 1, 2s, 2, 3 and 4 are the values calculated below.*

**Contents of this submission**

1. [R-1234yf pressure calculations](#part-a) (Part A)
2. [Complete R-1234yf state table](#state-table) (Part B)
3. [Mass-flow, compressor-power, COP, condenser-heat-rejection and inlet-volume-flow calculations](#part-c) (Part C)
4. [Comparison table of all R-134a and R-1234yf performance quantities](#comparison) (Part D)
5. [Engineering discussion of the changes required to convert the system](#discussion) (Part D)

## System and assumptions

The system is a conventional vapor-compression cycle: compressor (1 → 2), condenser (2 → 3), expansion valve (3 → 4), and evaporator (4 → 1).

![Schematic of the R-1234yf vapor-compression cycle: compressor, condenser at 50 °C and 13.023 bar, expansion valve, and evaporator at 5 °C and 3.731 bar, with states 1 to 4 and the heat and work flows]({{ "/assets/images/r1234yf-cycle-diagram.png" | relative_url }})

- Steady-state operation; kinetic and potential energy changes negligible
- No pressure losses in the evaporator, condenser, or connecting lines
- Saturated vapor at the compressor inlet (zero superheat)
- Saturated liquid at the condenser outlet (zero subcooling)
- Isenthalpic expansion valve, $$h_4 = h_3$$
- Compressor isentropic efficiency $$\eta_c = 0.75$$ for both refrigerants

| Design requirement | Value |
|---|---|
| Evaporator cooling capacity, $$\dot Q_e$$ | 6.50 kW |
| Evaporator saturation temperature, $$T_e$$ | 5 °C |
| Condenser saturation temperature, $$T_c$$ | 50 °C |
| Compressor isentropic efficiency, $$\eta_c$$ | 0.75 |

## Property data sources

All R-1234yf properties come from the course-provided workbook *R1234yf_Property_Tables_MAE2210*:

- **Saturated properties** (Temperature Table and Pressure Table sheets): 2025 ASHRAE Handbook, Fundamentals (SI). The workbook notes that intermediate entries are linearly interpolated from the ASHRAE data.
- **Superheated properties** (Superheated Vapor sheet): Chemours Opteon™ YF tables.

Every value below lists the sheet and the temperature or pressure it was read at. **All pressures are absolute.** Where interpolation is needed, I use linear interpolation between the two bracketing table rows $$a$$ and $$b$$:

$$
y = y_a + \frac{x - x_a}{x_b - x_a}\,(y_b - y_a)
$$

---

## Part A: R-1234yf pressure calculations {#part-a}

The evaporator and condenser each contain a saturated liquid-vapor mixture, so pressure and temperature are not independent: each pressure is the saturation pressure at the specified temperature, $$P = P_{sat}(T)$$. Both 5 °C and 50 °C are tabulated rows of the Temperature Table (5 °C increments), so the pressures are read directly and **no interpolation is required**.

**Source: Temperature Table sheet, $$P_{sat}$$ column**

$$
P_1 = P_4 = P_{sat}(5\ ^\circ\text{C}) = 3.731\ \text{bar abs}
\qquad (\text{table value } 3.73075\ \text{bar})
$$

$$
P_2 = P_3 = P_{sat}(50\ ^\circ\text{C}) = 13.023\ \text{bar abs}
$$

**Pressure ratio (absolute pressures):**

$$
r_p = \frac{P_2}{P_1} = \frac{13.023\ \text{bar}}{3.731\ \text{bar}} = 3.49
$$

Compared with R-134a ($$P_1 = 3.626$$ bar, $$P_2 = 13.189$$ bar, $$r_p = 3.64$$), the evaporator pressure is 2.9% higher, the condenser pressure is 1.3% lower, and the pressure ratio drops by **4.0%**. The operating pressures are close to R-134a, which is why R-1234yf is considered a near drop-in replacement.

---

## Part B: Thermodynamic states {#part-b}

### State 1: saturated vapor at the compressor inlet

**Source: Temperature Table, $$T = 5\ ^\circ\text{C}$$ row ($$P = 3.731$$ bar), saturated-vapor ($$g$$) columns. Direct read, no interpolation.**

$$
\begin{aligned}
h_1 &= h_g = 366.52\ \text{kJ/kg} \\
s_1 &= s_g = 1.5987\ \text{kJ/(kg·K)} \\
v_1 &= v_g = 0.048235\ \text{m}^3/\text{kg}
\end{aligned}
$$

### State 3: saturated liquid at the condenser outlet

**Source: Temperature Table, $$T = 50\ ^\circ\text{C}$$ row ($$P = 13.023$$ bar), saturated-liquid ($$f$$) column. Direct read, no interpolation.**

$$
h_3 = h_f = 269.85\ \text{kJ/kg}
$$

### State 4: expansion-valve outlet

The valve is isenthalpic, so $$h_4 = h_3 = 269.85$$ kJ/kg at $$P_4 = 3.731$$ bar ($$T = 5\ ^\circ$$C).

**Source: Temperature Table, $$T = 5\ ^\circ\text{C}$$ row:** $$h_f = 206.51$$ kJ/kg, $$h_g = 366.52$$ kJ/kg

$$
x_4 = \frac{h_4 - h_f}{h_g - h_f} = \frac{(269.85 - 206.51)\ \text{kJ/kg}}{(366.52 - 206.51)\ \text{kJ/kg}} = \frac{63.34}{160.01} = 0.396
$$

R-1234yf leaves the valve with more flash vapor than R-134a ($$x_4 = 0.329$$).

### State 2s: isentropic compressor outlet

Two independent properties are known: $$P_{2s} = 13.023$$ bar and $$s_{2s} = s_1 = 1.5987$$ kJ/(kg·K). Before using the superheated table, I checked which region this state is in.

**Phase check. Source: Temperature Table, $$T = 50\ ^\circ\text{C}$$ row (the row where $$P_{sat} = 13.023$$ bar):** $$s_f = 1.2312$$ kJ/(kg·K), $$s_g = 1.6092$$ kJ/(kg·K)

$$
s_f = 1.2312 \;<\; s_{2s} = 1.5987 \;<\; s_g = 1.6092\ \ \text{kJ/(kg·K)}
$$

**State 2s is a saturated mixture inside the vapor dome, not superheated vapor.** The Superheated Vapor sheet confirms this: the lowest entropy tabulated in the 13 bar block ($$T_{sat} = 49.93\ ^\circ$$C) is $$s = 1.609$$ kJ/(kg·K) at 50 °C, which is already above $$s_1$$, so there are no bracketing rows to interpolate between.

The reason is the shape of the R-1234yf saturated-vapor line: $$s_g$$ *increases* with temperature (1.5987 kJ/(kg·K) at 5 °C to 1.6092 kJ/(kg·K) at 50 °C), so an isentropic line starting at saturated vapor ends up slightly wet. For R-134a, $$s_g$$ decreases with temperature and the same process ends superheated.

**Quality and enthalpy. Source: Temperature Table, $$T = 50\ ^\circ\text{C}$$ row:** $$h_f = 269.85$$ kJ/kg, $$h_g = 391.98$$ kJ/kg

$$
x_{2s} = \frac{s_{2s} - s_f}{s_g - s_f} = \frac{(1.5987 - 1.2312)\ \text{kJ/(kg·K)}}{(1.6092 - 1.2312)\ \text{kJ/(kg·K)}} = \frac{0.3675}{0.3780} = 0.9722
$$

$$
\begin{aligned}
h_{2s} &= h_f + x_{2s}\,(h_g - h_f) \\
&= 269.85\ \text{kJ/kg} + 0.9722\,(391.98 - 269.85)\ \text{kJ/kg} \\
&= 388.585\ \text{kJ/kg}
\end{aligned}
$$

### State 2: actual compressor outlet

From the isentropic efficiency definition,

$$
\eta_c = \frac{h_{2s} - h_1}{h_2 - h_1}
\quad\Rightarrow\quad
h_2 = h_1 + \frac{h_{2s} - h_1}{\eta_c}
$$

$$
\begin{aligned}
h_2 &= 366.52\ \text{kJ/kg} + \frac{(388.585 - 366.52)\ \text{kJ/kg}}{0.75} \\
&= 366.52\ \text{kJ/kg} + 29.42\ \text{kJ/kg} \\
&= 395.94\ \text{kJ/kg}
\end{aligned}
$$

Since $$h_2 = 395.94$$ kJ/kg $$>$$ $$h_g(50\ ^\circ\text{C}) = 391.98$$ kJ/kg, the **actual** discharge state is superheated: compressor irreversibility adds enough energy to carry the refrigerant out of the dome.

**Discharge temperature: double interpolation. Source: Superheated Vapor sheet.** $$P_2 = 13.023$$ bar lies between the 13 bar and 14 bar blocks, so I first interpolate in enthalpy within each block, then in pressure.

*Step 1: 13 bar block* ($$T_{sat} = 49.93\ ^\circ$$C), rows bracketing $$h_2 = 395.94$$ kJ/kg:

| T (°C) | h (kJ/kg) |
|---|---|
| 50 | 392.0 |
| 55 | 398.3 |

$$
T_{13\ \text{bar}} = 50\ ^\circ\text{C} + \frac{(395.94 - 392.0)\ \text{kJ/kg}}{(398.3 - 392.0)\ \text{kJ/kg}}\,(55 - 50)\ ^\circ\text{C} = 53.13\ ^\circ\text{C}
$$

*Step 2: 14 bar block* ($$T_{sat} = 53.06\ ^\circ$$C), rows bracketing $$h_2 = 395.94$$ kJ/kg:

| T (°C) | h (kJ/kg) |
|---|---|
| 55 | 395.8 |
| 60 | 402.2 |

$$
T_{14\ \text{bar}} = 55\ ^\circ\text{C} + \frac{(395.94 - 395.8)\ \text{kJ/kg}}{(402.2 - 395.8)\ \text{kJ/kg}}\,(60 - 55)\ ^\circ\text{C} = 55.11\ ^\circ\text{C}
$$

*Step 3: interpolate in pressure* to $$P_2 = 13.023$$ bar:

$$
\begin{aligned}
T_2 &= 53.13\ ^\circ\text{C} + \frac{(13.023 - 13)\ \text{bar}}{(14 - 13)\ \text{bar}}\,(55.11 - 53.13)\ ^\circ\text{C} \\
&= 53.18\ ^\circ\text{C} \approx 53.2\ ^\circ\text{C}
\end{aligned}
$$

### R-1234yf state table {#state-table}

| State | Description | P<br>(bar abs) | T<br>(°C) | h<br>(kJ/kg) | s<br>(kJ/kg·K) | v<br>(m³/kg) | x |
|---|---|---|---|---|---|---|---|
| 1 | Compressor inlet: saturated vapor | 3.731 | 5 | 366.52 | 1.5987 | 0.048235 | 1 |
| 2s | Isentropic compressor outlet: liquid-vapor mixture | 13.023 | 50 | 388.59 | 1.5987 | – | 0.972 |
| 2 | Actual compressor outlet: superheated vapor | 13.023 | 53.2 | 395.94 | – | – | – |
| 3 | Condenser outlet: saturated liquid | 13.023 | 50 | 269.85 | – | – | 0 |
| 4 | Expansion-valve outlet: liquid-vapor mixture | 3.731 | 5 | 269.85 | – | – | 0.396 |

"–" marks values not required for the analysis. Sources: states 1, 3, 4 and the 2s phase check from the Temperature Table (5 °C and 50 °C rows); state 2 temperature from the Superheated Vapor sheet (13 and 14 bar blocks).

---

## Part C: R-1234yf system performance {#part-c}

Note that 1 kW = 1 kJ/s.

**Refrigeration effect**

$$
q_e = h_1 - h_4 = 366.52\ \text{kJ/kg} - 269.85\ \text{kJ/kg} = 96.67\ \text{kJ/kg}
$$

**Required mass flow rate**

$$
\dot m = \frac{\dot Q_e}{q_e} = \frac{6.50\ \text{kJ/s}}{96.67\ \text{kJ/kg}} = 0.06724\ \text{kg/s}
$$

**Compressor power**

$$
\begin{aligned}
\dot W_c &= \dot m\,(h_2 - h_1) \\
&= (0.06724\ \text{kg/s})(395.94 - 366.52)\ \text{kJ/kg} \\
&= (0.06724\ \text{kg/s})(29.42\ \text{kJ/kg}) \\
&= 1.978\ \text{kW} \approx 1.98\ \text{kW}
\end{aligned}
$$

**Cooling coefficient of performance**

$$
\text{COP}_R = \frac{\dot Q_e}{\dot W_c} = \frac{6.50\ \text{kW}}{1.978\ \text{kW}} = 3.29
$$

**Condenser heat rejection**

$$
\dot Q_c = \dot Q_e + \dot W_c = 6.50\ \text{kW} + 1.978\ \text{kW} = 8.48\ \text{kW}
$$

**Compressor inlet volumetric flow rate**

$$
\dot V_1 = \dot m\,v_1 = (0.06724\ \text{kg/s})(0.048235\ \text{m}^3/\text{kg}) = 0.0032433\ \text{m}^3/\text{s}
$$

$$
\dot V_1 = (0.0032433\ \text{m}^3/\text{s})(3600\ \text{s/h}) = 11.68\ \text{m}^3/\text{h}
$$

---

## Part D: Evaluating the conversion

### Comparison table: R-134a vs R-1234yf {#comparison}

Percent changes are relative to R-134a and were computed from unrounded values:

$$
\%\,\Delta = \frac{X_{\text{R-1234yf}} - X_{\text{R-134a}}}{X_{\text{R-134a}}} \times 100\%
$$

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure (bar abs) | 3.626 | 3.731 | +2.9% |
| Condenser pressure (bar abs) | 13.189 | 13.023 | −1.3% |
| Compressor pressure ratio (–) | 3.64 | 3.49 | −4.0% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.7% |
| Compressor work per unit mass, $$h_2 - h_1$$ (kJ/kg) | 35.56 | 29.42 | −17.2% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | not comparable\* |
| Compressor power (kW) | 1.79 | 1.98 | +10.6% |
| Cooling COP (–) | 3.63 | 3.29 | −9.6% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | +14.6% |
| Required compressor displacement ratio (–) | 1 | 1.146 | +14.6% |

\*Each refrigerant's tables use their own enthalpy reference state, so absolute enthalpies cannot be compared between refrigerants. Only enthalpy *differences* such as $$q_e$$ and $$h_2 - h_1$$ are meaningful across the two fluids.

### Engineering discussion: changes required to convert the system {#discussion}

**1. Mass flow rate.** The required mass flow increases by **33.7%**. R-1234yf absorbs about 25% less heat per kilogram in the evaporator ($$q_e$$ = 96.67 vs 129.20 kJ/kg), so more refrigerant must circulate to deliver the same 6.50 kW.

**2. Compressor inlet volume flow.** The volume flow increases by **14.6%**, much less than the mass flow, because saturated R-1234yf vapor at 5 °C is denser than R-134a ($$v_1$$ = 0.0482 vs 0.0563 m³/kg).

**3. Compressor displacement.** With equal speed and volumetric efficiency, $$\dot V_1 = \eta_v V_d N$$ gives

$$
\frac{V_{d,\text{yf}}}{V_{d,\text{134a}}} = \frac{\dot V_{1,\text{yf}}}{\dot V_{1,\text{134a}}} = \frac{11.68\ \text{m}^3/\text{h}}{10.19\ \text{m}^3/\text{h}} = 1.146
$$

so the compressor needs about **15% more displacement** to maintain the same cooling capacity.

**4. Compressor power.** Power increases by **10.6%** (1.79 → 1.98 kW). The work per kilogram actually falls by 17% (helped by the lower pressure ratio), but the 34% higher mass flow outweighs it.

**5. Cooling COP.** COP falls by **9.6%** (3.63 → 3.29): the same cooling now costs more compressor power.

**6. Condenser heat rejection.** Heat rejection rises by **2.3%** (8.29 → 8.48 kW). From the energy balance $$\dot Q_c = \dot Q_e + \dot W_c$$, it grows by exactly the additional compressor power.

**7. Operating pressures.** The evaporator pressure rises 2.9% (3.626 → 3.731 bar abs), the condenser pressure falls 1.3% (13.189 → 13.023 bar abs), and the pressure ratio falls 4.0% (3.64 → 3.49).

**8. Why the hardware must change.** Holding the cooling capacity and saturation temperatures fixed does not hold the refrigerant flow fixed:

- **Compressor.** It must sweep about 15% more volume per unit time and absorb about 11% more shaft power. Its discharge conditions also differ, and isentropic compression from saturated vapor would end slightly wet ($$x_{2s} = 0.972$$). Real R-1234yf systems typically run with some suction superheat to keep liquid out of the compressor.
- **Expansion valve.** It must pass about 34% more mass flow across a slightly smaller pressure drop and delivers a wetter outlet ($$x_4$$ = 0.396 vs 0.329). A thermostatic expansion valve is also calibrated to its refrigerant's pressure-temperature curve, so its orifice size and setting must be changed for R-1234yf.

## Takeaways

- Converting to R-1234yf at the same cooling load and saturation temperatures costs about **10% in COP** and requires about **15% more compressor displacement**.
- The pressures barely change, but the refrigeration effect drops by a quarter, which drives the large increase in mass flow.
- Checking the phase of every state matters: for R-1234yf the ideal compressor outlet falls inside the saturation dome, so treating it as superheated vapor would have given the wrong $$h_{2s}$$.

<!-- Hand calculations: add scanned images here once available, for example:
![Hand calculation of state 2s]({{ "/assets/images/r1234yf-state2s.jpg" | relative_url }})
[Download full hand calculations (PDF)]({{ "/assets/r1234yf-hand-calcs.pdf" | relative_url }})
-->