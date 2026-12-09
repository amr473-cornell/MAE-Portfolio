---
layout: project
title: 2026 Bridge Design Project
description: MAE 2020 - Statics and Mechanics of Solids Project. The goal of this project was to design a lightweight pedestrian bridge for the Ithaca community that fit the required criteria. The bridge must be able to support the given loads, have a factor of safety of 2, and have a maximum deflection of 25mm.
featured: true   # change to true to always show this project on your home page
image: /assets/images/bridge_image.jpg
imagealt: Warren truss pedestrian bridge
---


## Executive Summary

In this portfolio project, the task was to design a lightweight pedestrian bridge to be used by the Ithaca community across a narrow gorge. This bridge must be able to support the load of the pedestrians while being lightweight and meeting the factor of safety requirement of 2.


## Design Objectives

- Choose a suitable truss configuration
- Select an appropriate material, cross sectional geometry and dimensions for each member
- Verify the truss meets the minimum requirement of a factor of safety of 2
- Minimize total weight of the structure
- Support a distributed pedestrian load equivalent to a 30 kN vertical load symmetrically across the longitudinal trusses

*Note: summary and objectives were based on provided handout.


## Design Requirements

| Parameter | Design specification |
|---|---|
| Bridge span | 12 m |
| Truss height | 2.0 – 3.0 m |
| Bridge width | 2.0 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum allowable vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |


## Proposed Truss Geometry

In order to maintain simplicity and meet the requirements of the design, the chosen proposed truss geometry is a Warren bridge pictured below. 

![Sketch of the Warren bridge truss]({{ "/assets/images/sketch_2.png" | relative_url }})

Sketch of Warren Bridge Geometry to be Used

The Warren bridge meets the following requirements:

- A pinned support (located on the left) and a roller support (located on the right).
- Being constructed entirely of straight members connected by pin joints
- Symmetrical about the centerline of the bridge

The hiehgt was selected to be 2 meters in order to keep the bridge lightweight and reduce cost. It is good to note that 2 memters is roughly 6.5 feet which is not very tall. This could propose a problem should something, or someone, over 6.5 feet need to pass over the bridge. In the concern of height, in looking at the average height of an Ithaca, NY resident, the height does not exceed 6.5 feet on average (instead roughly 5'9" -5'10" for men, 5'4"-5'5" for women).

![Dimensioned engineering drawing of the truss]({{ "/assets/images/dimensioned.jpeg" | relative_url }})


## Material Comparison

Many materials can be used for this problem. For this project, four materials were compared: steel, aluminum, titanium, and wood.

From the Statics and Mechanics of Materials textbook appendix, the following properties of these materials was collected:

| Property | Steel (Structural ASTM-A36) | Titanium (Alloy) | Aluminum (Alloy 1100-H14) |
|---|---|---|---|
| Density (kg/m³) | 7860 | 4730 | 2710 |
| Yield Strength: Tension (MPa) | 250 | 830 | 95 |
| Yield Strength: Compression (MPa) | 145 | – | 55 |
| Modulus of Elasticity (GPa) | 200 | 115 | 70 |
| Cost | $1.89 | $45 | $2.81 |

In comparing the materials above, we can look at the various yield strengths and the cost of each material. While titanium has the highest yield strength in tension, it also costs the most by a significant margin. Since cost is a major consideration of this bridge, titanium is being eliminated as an option. Now comparing steel and aluminum, steel has a higher yield strength than aluminum. Even with the higher density, meaning higher weight, the yield strength becomes the deciding factor. Thus, structural steel will be used for this design.


## Calculate Reactions

![Free-body diagram of the truss]({{ "/assets/images/dimensioned.jpeg" | relative_url }})


$$\sum F_x = 0 \;\Rightarrow\; R_{Ax} = 0$$

$$\sum F_y = 0 \;\Rightarrow\; R_{Ay} + R_{Ey} - 5\ \text{kN} - 5\ \text{kN} - 5\ \text{kN} = 0$$

$$R_{Ay} + R_{Ey} = 15\ \text{kN}$$

Since symmetrical bridge, $$R_{Ay} = R_{Ey}$$.

$$2R_{Ay} = 15\ \text{kN} \;\Rightarrow\; R_{Ay} = 7.5\ \text{kN} \quad \text{and} \quad R_{Ey} = 7.5\ \text{kN}$$


## Method of Joints

Length of AB:

$$L_{AB} = \sqrt{3^2 + 2^2} = \sqrt{13}\ \text{m} \;\Rightarrow\; F_{AB,y} = F_{AB}\left(\frac{2}{\sqrt{13}}\right)$$

![Joint A of the truss]({{ "/assets/images/joint_A.jpeg" | relative_url }})

**Joint A**

$$\sum F_y = 0:\quad 7.5\ \text{kN} - 5\ \text{kN} + F_{AB,y} = 0 \;\Rightarrow\; F_{AB,y} = -2.5\ \text{kN}$$

$$F_{AB} = -2.5\ \text{kN}\left(\frac{\sqrt{13}}{2}\right) = -4.51\ \text{kN, compression}$$

$$\sum F_x = 0:\quad F_{AB,x} + F_{AC} = 0 \;\Rightarrow\; F_{AC} = -F_{AB,x}$$

$$F_{AC} = 4.51\ \text{kN}\left(\frac{3}{\sqrt{13}}\right) = 3.75\ \text{kN, tension}$$

![Joint B of the truss]({{ "/assets/images/joint_B.jpeg" | relative_url }})

**Joint B**

$$\sum F_y = 0:\quad F_{AB,y} - F_{BC,y} = 0 \;\Rightarrow\; F_{AB,y} = F_{BC,y}$$

$$F_{BC} = 4.51\ \text{kN}\left(\frac{2}{\sqrt{13}}\right)\left(\frac{\sqrt{13}}{2}\right) = 4.51\ \text{kN, tension}$$

$$\sum F_x = 0:\quad F_{AB,x} + F_{BC,x} + F_{BD} = 0 \;\Rightarrow\; F_{BD} = -F_{AB,x} - F_{BC,x}$$

$$F_{BD} = -4.51\ \text{kN}\left(\frac{3}{\sqrt{13}}\right) - 4.51\ \text{kN}\left(\frac{3}{\sqrt{13}}\right) = -7.50\ \text{kN, compression}$$

By symmetry, $$F_{DE} = F_{AB}$$, $$F_{CD} = F_{BC}$$ and $$F_{CE} = F_{AC}$$.

| Member | Length (m) | Axial force (kN) | Tension / Compression |
|---|---|---|---|
| AB | 3.61 | 4.51 | Compression |
| DE | 3.61 | 4.51 | Compression |
| BC | 3.61 | 4.51 | Tension |
| CD | 3.61 | 4.51 | Tension |
| AC | 6.00 | 3.75 | Tension |
| CE | 6.00 | 3.75 | Tension |
| BD | 6.00 | 7.50 | Compression |


## Stress Analysis

$$\sigma_{max} = \frac{F}{A} \qquad FOS = \frac{\sigma_y}{\sigma_{max}}$$

$$FOS = \frac{\sigma_y}{F/A} \;\Rightarrow\; FOS = \frac{A\,\sigma_y}{F} \;\Rightarrow\; A = \frac{FOS\,(F)}{\sigma_y}$$

**Member AB**

$$A = \frac{(2)(4.51\ \text{kN})}{145\ \text{MPa}} = 6.22 \times 10^{-5}\ \text{m}^2$$

**Member AC**

$$A = \frac{(2)(3.75\ \text{kN})}{250\ \text{MPa}} = 3.00 \times 10^{-5}\ \text{m}^2$$

**Member BC**

$$A = \frac{(2)(4.51\ \text{kN})}{250\ \text{MPa}} = 3.61 \times 10^{-5}\ \text{m}^2$$

**Member BD**

$$A = \frac{(2)(7.50\ \text{kN})}{145\ \text{MPa}} = 1.03 \times 10^{-4}\ \text{m}^2$$


## Vertical Deflection Analysis

$$\Delta = \sum \frac{N\,n\,L}{EA}$$

Just analyzing C which would have the greatest deflection:

**Find virtual FBD**

Placing a 1 kN force downward at C.

![Virtual free-body diagram with a 1 kN load at C]({{ "/assets/images/deflection.jpeg" | relative_url }})

Because of symmetry: $$R_{Ay} = R_{Ey}$$

$$\sum F_y = 0 \;\Rightarrow\; 2R_{Ay} - 1\ \text{kN} = 0 \;\Rightarrow\; R_{Ay} = R_{Ey} = 0.5\ \text{kN}$$

![Joint A of the truss]({{ "/assets/images/joint_A.jpeg" | relative_url }})


**Joint A**

$$\sum F_y = 0:\quad R_{Ay} + F_{AB,y} = 0 \;\Rightarrow\; F_{AB,y} = -R_{Ay}$$

$$F_{AB} = -0.5\ \text{kN}\left(\frac{\sqrt{13}}{2}\right) = -0.901\ \text{kN, compression}$$

$$\sum F_x = 0:\quad -F_{AB,x} + F_{AC} = 0 \;\Rightarrow\; F_{AC} = 0.901\ \text{kN}\left(\frac{3}{\sqrt{13}}\right) = 0.75\ \text{kN, tension}$$

![Joint B of the truss]({{ "/assets/images/joint_B.jpeg" | relative_url }})


**Joint B**

$$F_{BC} = 0.901\ \text{kN}\left(\frac{2}{\sqrt{13}}\right)\left(\frac{\sqrt{13}}{2}\right) = 0.901\ \text{kN, tension}$$

$$F_{BD} = -0.901\ \text{kN}\left(\frac{3}{\sqrt{13}}\right) - 0.901\ \text{kN}\left(\frac{3}{\sqrt{13}}\right) = -1.50\ \text{kN, compression}$$

**Find the summation**

$$\Delta_C = \sum \frac{N\,n\,L}{EA} = \frac{1}{EA}\sum N\,n\,L$$

| Member | N (kN) | n | L (m) | N·n·L (kN·m) |
|---|---|---|---|---|
| AB | -4.51 | -0.901 | 3.61 | 14.65 |
| AC | 3.75 | 0.75 | 6.00 | 16.88 |
| BC | 4.51 | 0.901 | 3.61 | 14.65 |
| BD | -7.50 | -1.50 | 6.00 | 67.50 |
| CD | 4.51 | 0.901 | 3.61 | 14.65 |
| CE | 3.75 | 0.75 | 6.00 | 16.88 |
| DE | -4.51 | -0.901 | 3.61 | 14.65 |
| **Σ** | | | | **159.85** |

$$\Delta_C = \frac{1}{(1.03 \times 10^{-4}\ \text{m}^2)(200\ \text{GPa})}\left(159.85\ \text{kN}\cdot\text{m}\right) = 0.00776\ \text{m} = 7.76\ \text{mm}$$

Since the calculated deflection is less than the maximum allowable deflection (25 mm), this design fits the criteria of the project.

## Total Mass Calculation

Structural steel has a density of 7860 kg/m³.

Total length of bridge:

$$L_{total} = \sqrt{13} + 6 + \sqrt{13} + 6 + \sqrt{13} + 6 + \sqrt{13} = 32.42\ \text{m}$$

$$\text{mass} = (\text{length})(\text{density})(\text{area}) = (32.42\ \text{m})(7860\ \text{kg/m}^3)(0.000103\ \text{m}^2) = 26.2\ \text{kg}$$

This is for one truss so for the entire bridge the weight doubles to 52.5 kg (not accounting for a walkway).


## Total Cost Calculation
Given the above costs, the steel costs roughly $1.89(52.5 kg) = $99.22.

Yet the cost will likely be greater to account for excess material being bought and cut down to size appropriately.


## Final Design

![Final design drawing]({{ "/assets/images/dimensioned.jpeg" | relative_url }})


## Conclusion and Discussion

Under the provided loads, this bridge design does meet the requirements to be implemented. However, there are some important considerations to note. In the real-world application, this bridge would likely not work. The buckling of the steel beams was not taken into account and, due to the small cross-sectional area, would likely buckle. In addition, other factors such as the impact of wind on the bridge were not taken into account so the bridge could possibly not support those loads. Improvements that could be made would be increasing the height of the bridge from 2 meters to closer to the maximum of 3 meters and adding additional components to help distribute the load better.


<script src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-mml-chtml.js"></script>
