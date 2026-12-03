# Reading the OPERA DISP-S1 Cal/Val dashboard

This guide explains every number, label and chart on the
[DISP-S1 Cal/Val dashboard](https://gracebato.github.io/opera-disp-calval-dashboard/assets/disp_calval_dashboard.html).
Each section starts with a short **In short** line, followed by the details and, where useful, the equation.

---

## 1. What is being tested

**In short:** OPERA DISP-S1 measures how fast the ground moves toward or away from the satellite (in millimetres per
year). The dashboard checks, frame by frame, that these speeds are accurate enough.

The OPERA requirement for DISP-S1 is:

> *The Sentinel-1 DISP product (DISP-S1) shall measure surface displacement rates from a single LOS geometry with an
> uncertainty of 5 mm per year or better over spatial scales between 0.1 and 50 km, based on four years of regularly
> sampled Sentinel-1 A/B data. This requirement applies to at least 80% of Sentinel-1 acquisitions with a 12-day
> repeat or better, using VV-polarization imagery in IW mode, in regions where the interferometric signal is
> maintained (i.e., coherence > 0.5).*

In practice: for two points between **0.1 km and 50 km apart**, the error in their **relative velocity** must be
under **5 mm/yr** for at least **68.3 %** of point pairs. Over the whole programme, at least 80 % of the validation
sites must meet it.

- **Relative velocity**: InSAR measures motion of one point *compared with another*, never the absolute motion of a
  single point. So the test is always run on **pairs of points**.
- **68.3 %**: the share of a normal (bell-curve) distribution within one standard deviation of the mean. It amounts
  to saying "the typical (1-sigma) error is below 5 mm/yr".

Two independent checks are run:

| Check | Compares | Needs GNSS? |
|---|---|---|
| **VA1 · Direct GNSS comparison** | DISP-S1 against GNSS stations on the ground | yes |
| **VA2 · InSAR residual analysis** | DISP-S1 against itself, over ground assumed to be stable | no |

Both approaches, and the results for the first set of validation frames, are described in Section V of:

> S. Staniewicz, S. Mirzaee, H. Fattahi, T. Oliver-Cabrera, E. Havazli, G. Gunter, S.-Y. Jeon, M. G. Bato, J. Kim,
> S. S. Sangha, B. D. Chapman, A. L. Handwerger, M. Govorcin, P. Agram, and D. P. S. Bekaert, "Near-Real-Time InSAR
> Phase Estimation for Large-Scale Surface Displacement Monitoring," *IEEE Transactions on Geoscience and Remote
> Sensing*, vol. 64, art. 5207116, 2026. [doi:10.1109/TGRS.2026.3685947](https://doi.org/10.1109/TGRS.2026.3685947)
> (open access).

Because DISP-S1 is a frame-based product, the validation is done frame by frame.

---

## 2. The frame cards

Each card is one DISP-S1 frame (`F` + frame number) with its location and reference GNSS station.

| On the card | Meaning |
|---|---|
| **PASS** (green) | more than 68.3 % of all pairs, over every distance, are under 5 mm/yr |
| **FAIL** (red) | 68.3 % or fewer of the pairs are under 5 mm/yr |
| **SPARSE GNSS** | VA1 had fewer than 20 GNSS station pairs: too few to judge, so no PASS or FAIL |
| **NO GNSS** | VA1 had no usable GNSS station pairs |
| **NA** | VA2 had too few pixel pairs to judge |
| bar under each check | share of pairs under 5 mm/yr; the tick marks the 68.3 % needed to pass |
| **UPDATED · date** | the frame was reprocessed by the near-real-time (NRT) pipeline on that date with the newest products |
| data dates | first and last acquisition in the time series that was tested |

A frame can pass VA2 and still show SPARSE GNSS for VA1: there are simply not enough GNSS stations in that frame.

Cards without the UPDATED badge show older results from the original Cal/Val notebooks. Those are shown with the
notebooks' own figures.

---

## 3. Steps shared by both checks

### 3.0 Time series and sampling pre-check

**In short:** each frame's full displacement history is rebuilt first, and checked to be long and dense enough.

- The DISP-S1 products of a frame are connected into one time series, referenced to the earliest acquisition.
- **Pre-check:** at least 80 % of the acquisitions must be 12 days apart or less, and the series must span at least
  four years, as the requirement asks.

### 3.1 Velocity

**In short:** for every pixel, a straight line is fitted through the displacement time series. Its slope is the
velocity.

$$
d(t) \approx v \, t + c \quad\Rightarrow\quad v = \text{slope, in mm/yr}
$$

- All motion is along the **line of sight (LOS)**, the direction from the ground to the satellite.
- **Positive** means the ground moves **toward** the satellite (for example uplift); negative means away (for
  example subsidence).

### 3.2 Reference point

**In short:** every velocity is measured relative to one GNSS station, the frame's reference station (for example
SACR for F11114).

- DISP-S1 is shifted so it equals the GNSS velocity at that station.
- Some frames use the **median of a small box of pixels** around the station instead of a single pixel, which makes
  the reference less sensitive to one noisy pixel. A pixel radius $r$ gives a $(2r+1)\times(2r+1)$ box, for example
  7 × 7 for $r = 3$.

### 3.3 Masks: which pixels are used

**In short:** pixels that are unreliable are removed before testing. In order:

1. **Temporal coherence ≥ 0.6.** Coherence (0 to 1) measures how consistent the radar signal is over time. Low
   values (water, dense vegetation, fast-changing surfaces) mean noisy measurements.
2. **No-data pixels** (exactly zero) are removed.
3. **Reliability ≥ 90 %.** Each DISP-S1 product has a *recommended mask*, which combines the water mask, temporal
   coherence (< 0.6 flagged) and phase similarity (< 0.5 flagged) to mark stable, coherent pixels. A pixel is kept
   only if it was recommended in at least 90 % of the processing periods (ministacks).
4. **Outlier removal (VA2 only).** Pixels whose velocity is far from the rest of the frame are removed using the
   *modified z-score*:

   $$
   z_i = 0.6745 \, \frac{|v_i - \tilde v|}{\mathrm{MAD}}, \qquad \text{removed if } z_i > 2
   $$

   where $\tilde v$ is the median velocity and MAD is the median absolute deviation (a robust "spread"). The
   NRT pipeline does **not** apply this before VA1: real, fast motion at a GNSS station (for example subsidence)
   would otherwise be removed.

### 3.4 GNSS station screening (VA1 and time series)

GNSS stations (from the Nevada Geodetic Laboratory, UNR) inside the frame are used only if they:

- have data on at least **80 %** of the days in the DISP-S1 time span; and
- after removing a linear trend, scatter by less than **10 mm**.

The GNSS east/north/up motion is projected onto the satellite's line of sight, so it can be compared with DISP-S1.

---

## 4. VA1 · Direct GNSS comparison

**In short:** for every pair of GNSS stations, compare *how much faster one moves than the other* according to GNSS
and according to DISP-S1. If both agree, the difference is close to zero.

For stations $i$ and $j$:

$$
\Delta_{ij} \;=\; \big(v^{\text{GNSS}}_i - v^{\text{GNSS}}_j\big) \;-\; \big(v^{\text{DISP}}_i - v^{\text{DISP}}_j\big)
$$

This is called a **double difference**: one difference between stations, one between the two techniques. Subtracting
between stations removes anything common to both (such as the choice of reference). This follows the NISAR
validation approach for secular deformation.

The GNSS LOS velocities are computed over the same time span as the DISP-S1 velocities, so both describe the same
period. Assuming the residuals follow a Gaussian (bell-curve) distribution, the frame meets the requirement when about
68 % of them (one standard deviation, $1\sigma$) fall below 5 mm/yr.

A pair **passes** when $|\Delta_{ij}| < 5$ mm/yr. With $N$ stations there are $N(N-1)/2$ pairs, for example 13
stations give 78 pairs. Only pairs 0.1–50 km apart are counted.

---

## 5. VA2 · InSAR residual analysis

**In short:** pick one million random pairs of pixels and compare their velocities. Over stable ground the two should
match, so any difference is measurement noise.

For a random pixel pair $a, b$:

$$
\Delta_{ab} \;=\; \big|\,v^{\text{DISP}}_a - v^{\text{DISP}}_b\,\big|
$$

A pair passes when $\Delta_{ab} < 5$ mm/yr, again only for pairs 0.1–50 km apart.

- VA2 measures the **noise** of DISP-S1 over *negligibly deforming* ground: high-coherence pixels kept by the
  reliability mask, with strongly deforming areas removed by the z-score test (section 3.3). Areas known to deform
  can also be left out with a fixed mask.
- If the frame has real deformation (volcanoes, subsidence, landslides), it shows up as larger differences, so a
  low VA2 score can mean *real motion* as well as *noise*.
- The random draw is the same each time it is run (fixed seed), so results can be reproduced.

---

## 6. The validation table and the charts

Both checks sort their pairs into **10 distance bins** between 0.1 and 50 km (about 5 km wide each).

| Column | Meaning |
|---|---|
| distance [km] | the distance bin, e.g. (5.09, 10.08] = more than 5.09 km and up to 10.08 km |
| total count [#] | number of pairs in the bin |
| passed req. [#] | pairs with a difference under 5 mm/yr |
| passed pc | passed ÷ total, as a percentage |
| passed req [>68.3 %] | **True** if more than 68.3 % of the bin's pairs pass |
| **Total** | all bins together; this row decides the PASS / FAIL on the card |

$$
\text{passed pc} = \frac{\#\{\text{pairs with } |\Delta| < 5\ \text{mm/yr}\}}{\#\{\text{pairs}\}},
\qquad
\text{PASS if } \text{passed pc}_{\text{Total}} > 68.3\,\%
$$

**Residual vs distance chart:** each dot is a pair (for VA2, a density shading of the million pairs). The dashed line
is the 5 mm/yr requirement.

**68.3 % quantile bars:** for each bin, the value below which 68.3 % of the pairs fall. A bar under the 5 mm/yr line
(green) means the bin passes.

A single bin can fail while the total still passes, and the reverse. The total is what counts for the card.

---

## 7. Map and velocity panels

- **LOS velocity map:** DISP-S1 velocity after masking, in mm/yr (colour scale shown with the map). Grey or empty areas
  were masked out.
- **GNSS stations:** coloured by how well DISP-S1 matches GNSS at that station. Green means within ±5 mm/yr. The
  reference station is drawn separately; stations rejected by the screening (section 3.4) are shown as rejected.
- **Velocity at GNSS stations:** GNSS velocity against DISP-S1 velocity, one point per station. Points on the
  diagonal agree perfectly. The header counts how many stations are within ±5 mm/yr. The **residual** of a station is

  $$
  r_i = v^{\text{DISP}}_i - v^{\text{GNSS}}_i \quad\text{(mm/yr)}
  $$

---

## 8. GNSS vs DISP-S1 time-series plots

**In short:** at every GNSS station, the full history of ground motion from GNSS (orange) is drawn next to DISP-S1
(blue), so you can see whether they follow the same path, not only the same average speed.

How the two series are lined up:

1. **GNSS:** line-of-sight displacement relative to the reference station, shifted so its median is zero. GNSS is
   drawn every 3rd day for readability.
2. **DISP-S1:** the pixel at the station minus the reference (the median of the box around the reference station),
   then shifted by the median difference to GNSS over the dates both have:

$$
d^{\text{DISP}}(t) \;\leftarrow\; d^{\text{DISP}}(t) - \operatorname{median}_t\!\big(d^{\text{DISP}}(t) - d^{\text{GNSS}}(t)\big)
$$

Statistics, computed over the dates both have ($n$ dates), **in millimetres**:

| Statistic | Formula | Meaning |
|---|---|---|
| **RMSE** | $\sqrt{\frac{1}{n}\sum_t \big(d^{\text{GNSS}}(t) - d^{\text{DISP}}(t)\big)^2}$ | typical size of the difference; large single misses weigh heavily |
| **MAD** | $\operatorname{median}_t\big\lvert e(t) - \operatorname{median}(e)\big\rvert$, with $e = d^{\text{GNSS}} - d^{\text{DISP}}$ | spread of the difference, insensitive to a few outliers |
| **r** | Pearson correlation of the two series | 1 = they rise and fall together, 0 = unrelated |

Things to keep in mind:

- The time-series RMSE is in **mm** (a displacement). The velocity numbers elsewhere are in **mm/yr** (a rate).
- The **reference station** itself shows a small non-zero RMSE when a box median is used: GNSS there is exactly zero
  by definition, while the single pixel differs slightly from its box's median.
- RMSE usually grows with distance from the reference station. Atmospheric delays and other effects that vary over
  tens of kilometres affect each date differently and largely average out in the velocity, but not in the
  date-by-date displacement.
- Clicking a station opens four panels: both time series, GNSS against DISP-S1 on common dates, the histogram of
  their differences, and the differences over time.

---

## 9. The Products panel (reference vs secondary dates)

**In short:** shows which DISP-S1 products the time series is built from, and whether it is one continuous series.

- Each DISP-S1 product measures displacement between a **reference date** and a **secondary date**. A dot on the
  chart is one product.
- Products that share dates link together into a **product group**: a continuous time series.
- A **time series break** is a gap where no product links the dates before to the dates after (for example, after a
  long pause in acquisitions). The label shows the gap length, e.g. `time series break · 1332 d (3.6 years)`.
- After a break, a new group starts (**time series restart**). Displacement in the new group is not tied to the
  previous one, so the two cannot be joined directly. The tests use the longest group.

---

## 10. Units and sign at a glance

| Quantity | Unit |
|---|---|
| Velocity, velocity residual, VA1 / VA2 differences, 5 mm/yr requirement | mm/yr |
| Time-series displacement, time-series RMSE, MAD | mm |
| Distance between points | km |
| Coherence, reliability, correlation | unitless (0 to 1) |
| Sign | positive = toward the satellite |

---

*OPERA DISP-S1: Displacement from Sentinel-1, produced by NASA JPL's OPERA project. GNSS data: Nevada Geodetic
Laboratory (UNR).*
