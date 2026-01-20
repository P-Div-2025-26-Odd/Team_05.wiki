##  Vertical Motor Torque Calculation

### Given:
- Force, F = m + m(ω) = 598.85 g = 0.598 kg
- Length, L = 0.2 m
- Radius, r = 0.25 m
- Angular acceleration, α = 0.28 rad/s²
- Acceleration, a = 2 cm/s
- Length for inertia, L = 33 cm = 0.33 m
- Diameter, D = 0.0027 m

---

### Torque Components:

**Load Torque (Tₗ):**


\[
Tₗ = \frac{F \cdot L}{2\pi \cdot r} = \frac{0.598 \cdot 0.2}{2\pi \cdot 0.25} = 0.341 \, \text{Kg·cm}
\]



**Acceleration Torque (Tₐcc):**


\[
I = \frac{\pi \cdot L \cdot D^4}{32} + 0.6 \cdot \left(\frac{L}{2\pi}\right)^2 = 16.2
\]




\[
Tₐcc = I \cdot α = 16.2 \cdot 0.28 = 4.536 \, \text{Kg·cm}
\]



---

### Total Torque:



\[
Tₜ = Tₗ + Tₐcc = 0.341 + 4.536 = 4.877 \, \text{Kg·cm}
\]




\[
T = Tₜ \cdot 1.5 = 7.315 \, \text{Kg·cm}
\]



**Final Output:**
- Torque = **7.315 Kg·cm**
- Speed = **10 RPM**
##  Horizontal Motor Torque Calculation

### Given:
- Mass, m = 0.2 kg
- Friction coefficient, μ = 0.23
- Radius, r = 12.5 cm
- Gear ratio factor, n = 0.9

---

### Force Calculation:

**Effective Force (F):**


\[
F = m + m \cdot μ = 0.2 + 0.2 \cdot 0.23 = 0.246 \, \text{kg}
\]



---

### Torque Calculation:

**Torque (T):**


\[
T = \frac{F \cdot r}{n} = \frac{0.246 \cdot 12.5}{0.9} = 3.41 \, \text{Kg·cm}
\]



**Total Torque (Tₜ):**


\[
Tₜ = T \cdot 1.5 = 3.41 \cdot 1.5 = 5.11 \, \text{Kg·cm}
\]



---

### Final Output:
- Torque = **5.11 Kg·cm**
- Speed = **30 RPM**


## **Adapter Selection**
Adapter Calculations:

POWER VALUE=2 * 5 * 1.2=12V

BASED ON THE POWER VALUE CALCULATIONS A 12V-2A ADAPTER IS SUITABLE TO RUN THE MOTORS