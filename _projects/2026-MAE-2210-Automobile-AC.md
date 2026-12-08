---
layout: project
title: 2026 Automobile Air-Conditioning System
description: MAE 2210 - Thermodynamics Project. An automobile air-conditioning system is to be redesigned to use R-1234yf instead of R-134a. The redesigned system must provide the same evaporator cooling capacity while operating at the same evaporator temperature. Redesign the system using R-1234yf instead of R-134a
featured: True   # change to true to always show this project on your home page
image: /assets/images/air_conditioning.jpg
imagealt: Automobile air-conditioning system
---

For MAE 2210, I analyzed the conversion of an automobile air-conditioning system from R-134a to R-1234yf. The R-134a baseline was supplied with the assignment; I calculated the R-1234yf system and compared the two.

## System Schematic

![Vapor-compression cycle schematic with states 1 to 4]({{ "/assets/images/ac_schematic.png" | relative_url }})

## Design Requirements

- Evaporator cooling capacity: 6.50 kW
- Evaporator saturation temperature: 5 °C
- Condenser saturation temperature: 50 °C
- Compressor inlet superheat: 0 K
- Condenser outlet subcooling: 0 K
- Compressor isentropic efficiency: 0.75
- Expansion valve: isenthalpic

## Assumptions

- Steady-state operation.
- Pressure losses in the evaporator, condenser and connecting lines are negligible.
- Saturated vapor enters the compressor.
- Saturated liquid leaves the condenser.
- The expansion valve is isenthalpic (h₄ = h₃).
- Compressor isentropic efficiency is 75% for both refrigerants.
- Changes in kinetic and potential energy are negligible.

## 1. R-1234yf Pressure Calculations

$$P_1 = P_4 = P_{sat}(5^\circ\text{C}) = 3.73\ \text{bar}$$

$$P_2 = P_3 = P_{sat}(50^\circ\text{C}) = 13.02\ \text{bar}$$

$$r_p = \frac{P_2}{P_1} = \frac{13.02}{3.73} = 3.49$$

## 2. R-1234yf State Table

| State | P (bar abs) | Temperature / phase | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|---|---|---|---|---|---|
| 1 | 3.73 | 5 °C, saturated vapor | 366.52 | 1.5987 | 0.0482 |
| 2s | 13.02 | 50 °C, mixture (x = 0.972) | 388.59 | 1.5987 | – |
| 2 | 13.02 | Superheated vapor | 395.95 | – | – |
| 3 | 13.02 | 50 °C, saturated liquid | 269.85 | – | – |
| 4 | 3.73 | 5 °C, mixture (x = 0.396) | 269.85 | – | – |

### Property-table steps

**State 4** (isenthalpic expansion, with saturation values at 5 °C):

$$h_4 = h_3 = 269.85\ \text{kJ/kg}$$

$$x_4 = \frac{h_4 - h_f}{h_g - h_f} = \frac{269.85 - 206.51}{366.52 - 206.51} = 0.396$$

**State 2s** is inside the saturation dome at 50 °C:

$$x_{2s} = \frac{s_{2s} - s_f}{s_g - s_f} = \frac{1.5987 - 1.2312}{1.6092 - 1.2312} = 0.972$$

$$h_{2s} = h_f + x_{2s}(h_g - h_f) = 388.59\ \text{kJ/kg}$$

**State 2**

$$\eta_c = \frac{h_{2s} - h_1}{h_2 - h_1}$$

$$h_2 = h_1 + \frac{h_{2s} - h_1}{\eta_c} = 366.52 + \frac{388.59 - 366.52}{0.75} = 395.95\ \text{kJ/kg}$$

## 3. R-1234yf Performance Calculations

$$q_e = h_1 - h_4 = 366.52 - 269.85 = 96.67\ \text{kJ/kg}$$

$$\dot{m} = \frac{\dot{Q}_e}{q_e} = \frac{6.50\ \text{kW}}{96.67\ \text{kJ/kg}} = 0.0672\ \text{kg/s}$$

$$\dot{W}_c = \dot{m}(h_2 - h_1) = (0.0672)(395.95 - 366.52) = 1.98\ \text{kW}$$

$$\text{COP}_R = \frac{\dot{Q}_e}{\dot{W}_c} = \frac{6.50}{1.98} = 3.29$$

$$\dot{Q}_c = \dot{Q}_e + \dot{W}_c = 6.50 + 1.98 = 8.48\ \text{kW}$$

$$\dot{V}_1 = \dot{m}v_1 = (0.0672)(0.0482) = 0.00324\ \text{m}^3/\text{s} = 11.66\ \text{m}^3/\text{h}$$

## 4. R-134a vs. R-1234yf Comparison

$$\%\,\text{difference} = \frac{|A - B|}{(A + B)/2} \times 100\%$$

$$\%\,\text{change} = \frac{\text{R-1234yf} - \text{R-134a}}{\text{R-134a}} \times 100\%$$

| Quantity | R-134a | R-1234yf | % difference | % change |
|---|---|---|---|---|
| Evaporator pressure (bar abs) | 3.63 | 3.73 | 2.83% | +2.87% |
| Condenser pressure (bar abs) | 13.2 | 13.02 | 1.29% | −1.28% |
| Refrigeration effect (kJ/kg) | 129 | 96.67 | 28.8% | −25.2% |
| Mass flow rate (kg/s) | 0.0503 | 0.0672 | 28.7% | +33.6% |
| Compressor discharge enthalpy (kJ/kg) | 286 | 396 | 32.2% | +38.3% |
| Compressor power (kW) | 1.79 | 1.98 | 10.1% | +10.6% |
| Cooling COP | 3.63 | 3.29 | 9.83% | −9.37% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | 2.27% | +2.29% |
| Inlet volume flow (m³/h) | 10.2 | 11.67 | 13.5% | +14.5% |
| Pressure ratio | 3.64 | 3.49 | 4.21% | −4.12% |


**Required displacement** (same speed and volumetric efficiency):

$$\frac{V_{d,yf}}{V_{d,134a}} = \frac{\dot{V}_{1,yf}}{\dot{V}_{1,134a}} = \frac{11.66}{10.19} = 1.144$$

$$(1.144 - 1) \times 100\% = 14.4\%$$

## 5. Engineering Discussion

To convert the system, a few components must be taken into consideration. The refrigeration effect of R-1234yf, as calculated above, is lower than that of R-134a, a 28.8% difference. This means a higher mass flow rate of R-1234yf is needed to provide the same 6.50 kW of cooling. This affects the compressor as the inlet volume flow is also higher, so at the same speed and volumetric efficiency, the compressor would need about 14.4% more displacement. As for the expansion valve, it must pass a greater mass flow rate, so an expansion valve with a larger opening may be needed to accommodate this difference. R-1234yf cooling COP is 9.83% difference and 9.37% change lower so it requires more compressor power for the same cooling capacity.

<script src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-mml-chtml.js"></script>
