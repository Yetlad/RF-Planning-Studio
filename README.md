

---

#  RF Planning Studio – Wireless Link Evaluation

##  Objective

In this task, we evaluate a wireless link as an RF engineer by modifying key design parameters and observing their impact on:

* Coverage distance
* Received power
* Fresnel clearance
* Overall link feasibility

The focus of this assignment is **interpretation of RF behavior**, not lengthy calculations.

---

##  Baseline Parameters

| Parameter            | Value    |
| -------------------- | -------- |
| Frequency            | 868 MHz  |
| Link Distance        | 4 km     |
| Tx Power             | 14 dBm   |
| Antenna Gains        | 2 dBi    |
| Gateway Height       | 20 m     |
| Sensor Height        | 2 m      |
| Environment Exponent | n = 2.7  |
| Receiver Sensitivity | −120 dBm |
| Fade Margin          | 10 dB    |


---

#  Experiments & Answers

---

## 1️ Increase Gateway Height (+5 m)

```matlab
htx_1 = htx + 5;
```

###  Does maximum LOS distance change?

Yes. The LOS distance increases slightly because it depends on antenna heights.

###  Does link feasibility improve significantly?

Not significantly in the power plot.

###  Why?

Increasing height improves:

* Line-of-sight distance
* Fresnel clearance

But it does **not directly change path loss** in the log-distance model.

 Height mainly improves geometry and obstacle tolerance.

---

## 2️ Increase Antenna Gain to 5 dBi

```matlab
Gtx_2 = 5;
Grx_2 = 5;
```

###  How does the received power curve change?

The curve shifts upward by approximately **+6 dB**.

(Original total gain = 4 dB, new total gain = 10 dB)

###  How much additional range is achieved?

Roughly **30–50% more coverage**, depending on environment.

###  Why does antenna gain extend coverage?

Antenna gain increases:

* Effective radiated power (EIRP)
* Received signal strength

 Gain improves link budget directly.

---

## 3️ Change Environment Exponent

Tested:

```matlab
n_3 = 2.0
n_3 = 3.5
n_3 = 4.0
```

###  How does increasing n affect coverage?

Higher n causes faster signal decay.
Coverage distance decreases significantly.

* n = 2.0 → Long range
* n = 3.5 → Shorter range
* n = 4.0 → Very limited range

###  Which has stronger impact: gain increase or environment change?

Environment change has a stronger impact.

###  Physical explanation

Higher n represents:

* More obstacles
* More reflections
* More absorption
* More scattering

Signal weakens much faster.

 Environment dominates RF performance.

---

## 4️ Move Gateway Location (Fresnel Study)

```matlab
xObs_4 = 0.1*D
xObs_4 = 0.3*D
xObs_4 = 0.5*D
xObs_4 = 0.9*D
```

###  Where is Fresnel radius largest?

At the midpoint (0.5D).

###  Why is midpoint critical?

The Fresnel zone bulges most at the center of the link.

###  What happens if 60% clearance rule is violated?

If obstacle height exceeds 60% of Fresnel radius:

* Diffraction loss increases
* Signal strength drops
* Link may fail

 Even with sufficient power, poor Fresnel clearance can break the link.

---

#  Key Findings Summary

| Modification  | Impact on Power | Impact on Range     | Overall Effect           |
| ------------- | --------------- | ------------------- | ------------------------ |
| +5 m Height   | Minimal         | Slight              | Improves geometry        |
| Gain to 5 dBi | +6 dB           | Moderate increase   | Strong improvement       |
| Increase n    | Strong loss     | Large reduction     | Very strong impact       |
| Move obstacle | No power change | Affects feasibility | Critical for reliability |

---

#  Final Conclusion

Small RF design changes affect link performance differently. Increasing antenna gain directly improves received power and moderately extends coverage. Increasing gateway height improves line-of-sight and Fresnel clearance but has limited effect on signal strength in simplified models. The environment exponent has the strongest influence on range because it determines how fast signal power decays. Fresnel clearance is critical at the midpoint of a link, and violating the 60% rule can cause failure even when the power budget seems adequate. Effective RF planning requires balancing antenna gain, geometry, environment, and clearance conditions.



