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
| **PASS** (green) | more than 68.3 % of all pairs (all distance bins together) are under 5 mm/yr |
| **FAIL** (red) | 68.3 % or fewer of the pairs are under 5 mm/yr |
| **SPARSE GNSS** | VA1 had fewer than 20 GNSS station pairs: too few to judge, so no PASS or FAIL |
| **NO GNSS** | VA1 had no usable GNSS station pairs |
| **NA** | VA2 had fewer than 20 pixel pairs, or none: too few to judge |
| **NO RUN** | no validation result for this frame yet (its Period reads "no run4 result yet") |
| bars (VA1 · GNSS station pairs, VA2 · pixel pairs) | share of pairs under 5 mm/yr, with the number of pairs; the tick marks the 68.3 % needed to pass |
| **UPDATED · date** | the frame was reprocessed by the near-real-time (NRT) pipeline on that date with the newest products |
| Period | first and last acquisition of the time series that was tested |
| GNSS reference | the frame's reference GNSS station (section 3.2) |
| Time series | shown only when the frame's products form more than one series: the number of breaks and product groups (section 9) |
| **PIECE i OF n** | the frame's time series is broken, and each product group is tested on its own (section 3.0); this card is one group |
| Note | why part of a result is missing, e.g. no GNSS time series because the reference station is masked out in that period |

A frame can pass VA2 and still show SPARSE GNSS for VA1: there are simply not enough GNSS stations in that frame.

Cards without the UPDATED badge show older results from the original Cal/Val notebooks, drawn with the notebooks' own
figures. Those runs were made with the notebooks' settings, which can differ from the NRT settings described below
(for example, the notebooks also removed outliers before VA1).

---

## 3. Steps shared by both checks

### 3.0 Time series and sampling pre-check

**In short:** each frame's full displacement history is rebuilt first, and its sampling is checked.

- The DISP-S1 products of a frame are connected into one time series, referenced to the earliest acquisition. If the
  products form several separate series (section 9), the longest one is used, unless the frame is evaluated
  **piecewise**: then every series is tested on its own and gets its own card ("PIECE 1 OF 2", "PIECE 2 OF 2"), with
  its own VA1, VA2 and GNSS time series. A piece shorter than four years still gets PASS / FAIL; the sampling
  pre-check below records that it is short.
- **Sampling pre-check:** the requirement asks for at least 80 % of acquisitions 12 days apart or less, over at least
  four years. Both are computed and saved with every run. They do not change the PASS / FAIL on the card and are not
  shown on the dashboard.

### 3.1 Velocity

**In short:** for every pixel, a straight line is fitted through the displacement time series. Its slope is the
velocity.

$$
d(t) \approx v \cdot t + c \quad\Rightarrow\quad v = \text{slope, in mm/yr}
$$

- All motion is along the **line of sight (LOS)**, the direction from the ground to the satellite.
- **Positive** means the ground moves **toward** the satellite (for example uplift); negative means away (for
  example subsidence).

### 3.2 Reference point

**In short:** every velocity is measured relative to one GNSS station, the frame's reference station (for example
SACR for F11114).

- Both GNSS and DISP-S1 velocities are set to **zero at the reference station**, so every other velocity is relative to
  it.
- DISP-S1 velocity at a station is the **median of a small box of pixels** around it. A pixel radius $r$ gives a
  $(2r+1)\times(2r+1)$ box: a single pixel for $r = 0$ (most frames), 7 × 7 for $r = 3$ (for example F11114). The
  median makes the reference, and each station's value, less sensitive to one noisy pixel.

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
   z_i = 0.6745 \cdot \frac{|v_i - \tilde v|}{\mathrm{MAD}}, \qquad \text{removed if } z_i > 2
   $$

   where $\tilde v$ is the median velocity and MAD is the median absolute deviation (a robust "spread"). The
   NRT pipeline does **not** apply this before VA1: real, fast motion at a GNSS station (for example subsidence)
   would otherwise be removed.

### 3.4 GNSS station screening (VA1 and time series)

GNSS stations (daily solutions from the Nevada Geodetic Laboratory, UNR) in and around the frame are listed and
pre-screened when the station list is built. A listed station is then used only if:

- it lies inside the DISP-S1 grid;
- it has data on at least **80 %** of the days in the DISP-S1 time span;
- it passes a scatter test: the spread of its line-of-sight series after removing a linear trend. The threshold,
  carried over from the Cal/Val notebooks, is 10 compared against the series in metres, so in practice the test only
  rejects stations with extreme jumps; and
- a GNSS velocity can be computed for it.

The GNSS east/north/up motion is projected onto the satellite's line of sight, so it can be compared with DISP-S1.

---

## 4. VA1 · Direct GNSS comparison

**In short:** for every pair of GNSS stations, compare *how much faster one moves than the other* according to GNSS
and according to DISP-S1. If both agree, the difference is close to zero.

For stations $i$ and $j$:

$$
\Delta_{ij} = \big(v^{\text{GNSS}}_i - v^{\text{GNSS}}_j\big) - \big(v^{\text{DISP}}_i - v^{\text{DISP}}_j\big)
$$

This is called a **double difference**: one difference between stations, one between the two techniques. Subtracting
between stations removes anything common to both (such as the choice of reference). This follows the NISAR
validation approach for secular deformation.

The GNSS LOS velocities are computed over the same time span as the DISP-S1 velocities, so both describe the same
period. Assuming the residuals follow a Gaussian (bell-curve) distribution, the frame meets the requirement when about
68 % of them (one standard deviation, $1\sigma$) fall below 5 mm/yr.

A pair **passes** when $|\Delta_{ij}| < 5$ mm/yr. With $N$ stations there are $N(N-1)/2$ pairs, for example 13
stations give 78 pairs. Only pairs 0.1–50 km apart are counted, and the reference station takes part like any other.

---

## 5. VA2 · InSAR residual analysis

**In short:** pick one million random pixels, pair them up, and compare the velocities in each pair. Over stable ground
the two should match, so any difference is measurement noise.

For a random pixel pair $a, b$:

$$
\Delta_{ab} = \big| v^{\text{DISP}}_a - v^{\text{DISP}}_b \big|
$$

The one million pixels make 500,000 pairs. Only pairs 0.1–50 km apart are counted, so the total in the table is
smaller (for example about 96,000 for F11114). A pair passes when $\Delta_{ab} < 5$ mm/yr.

- VA2 measures the **noise** of DISP-S1 over *negligibly deforming* ground: high-coherence pixels kept by the
  reliability mask, with strongly deforming areas removed by the z-score test (section 3.3). Some notebook-era runs
  also left out a fixed area known to deform; the NRT runs do not.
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
\text{PASS if } \text{passed pc}_{\text{Total}} > 0.683
$$

**Residual vs distance chart:** green and red backgrounds split at the 5 mm/yr requirement (dashed line).

- **VA1:** each dot is a station pair. For each bin, an outlined bar reaches the **68.3 % quantile**, the value below
  which 68.3 % of the pairs fall (the $1\sigma$ level for Gaussian errors): green when the bin passes, red when it fails.
- **VA2:** each bin shows a **violin**, the shape of the distribution of its pixel-pair residuals: wide where many
  pairs fall, narrow where few do (width grows with the square root of the count, so the tails stay visible). The dot
  is the median, the bold line is the bin's 68.3 % level (green = bin passes, red = fails), and the number on top is
  the share of the bin's pairs under 5 mm/yr.

### How to read a VA2 violin

**In short:** each violin is one distance bin, holding all the random pixel pairs whose two pixels are that far
apart. A short violin, wide at the bottom, means low noise. The bin passes when its bold line is below the dashed line.

**Axes**

- **Horizontal:** distance between the two pixels, in 5 km bins from 0.1 to 50 km. One violin per bin.
- **Vertical:** how different the two pixels' velocities are, $|v_a - v_b|$ in mm/yr. It is never negative, so every
  violin sits on 0.

**The marks**

| Mark | Meaning |
|---|---|
| **Width** | how many pairs have that difference: wide = many, narrow = few. The left and right halves are mirror images; the sides mean nothing |
| **Dot** | the median: half of the pairs differ by less than this |
| **Bold line** | the 68.3 % level: 68.3 % of the pairs differ by less than this. Green = bin passes, red = fails |
| **Number on top** | share of the bin's pairs that differ by less than 5 mm/yr |
| **Dashed line** | the 5 mm/yr requirement |

**Does the bin pass?** Check where the bold line sits. Below the dashed line means more than 68.3 % of the pairs are
under 5 mm/yr, so the bin passes. That is the same as the number on top being above 68.3 %.

**Reading the shape.** VA2 assumes the ground is mostly stable, so the differences are measurement noise.

- **Short and wide at the bottom:** most pairs agree closely, so the noise is low.
- **A long thin tail upward:** a few pairs differ a lot. That can be noisy pixels or areas that really move.
- **Violins rising as distance grows:** the noise grows with distance. This is normal: atmospheric effects make
  faraway pixels differ more. If any bins fail, the longest distances usually fail first.
- **A bulge or second lump higher up:** often real deformation, such as a volcano or subsidence, that the masks did
  not remove. A low VA2 score can therefore mean real motion, not only noise.

Each violin is scaled to the same maximum width, so compare their **shapes**, not their sizes. The number of pairs in
each bin is in the table.

**Example: F11114 (data to 2026-11-29).**

- Medians are about 1 mm/yr, and the 68.3 % lines sit around 1.6–2 mm/yr, well under 5.
- The lines rise slightly from 0 km to 50 km, which is the normal distance effect.
- The tails thin out by about 7 mm/yr.
- 96–98 % of the pairs are under 5 mm/yr in every bin, so the frame passes comfortably.

A single bin can fail while the total still passes, and the reverse. The total is what counts for the card.

---

## 7. Map and velocity panels

- **LOS velocity map:** DISP-S1 velocity relative to the reference station, after all masks including outlier removal
  (the VA2 velocity), in mm/yr. Empty areas were masked out.
- **GNSS stations:** green when the station's residual is under 5 mm/yr in size, red when it is 5 mm/yr or more;
  outlined when the station was rejected by the screening (section 3.4).
- **Velocity at GNSS stations:** GNSS velocity against DISP-S1 velocity, one point per station. Points on the
  dashed diagonal agree perfectly; the shaded band is ±5 mm/yr around it. The header counts how many stations are
  within ±5 mm/yr. The **residual** of a station is

  $$
  r_i = v^{\text{GNSS}}_i - v^{\text{DISP}}_i \quad\text{(mm/yr)}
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
d^{\text{DISP}}(t) \leftarrow d^{\text{DISP}}(t) - \mathrm{median}_t \big(d^{\text{DISP}}(t) - d^{\text{GNSS}}(t)\big)
$$

Statistics, computed over the dates both have ($n$ dates), **in millimetres**:

| Statistic | Formula | Meaning |
|---|---|---|
| **RMSE** | $\sqrt{\frac{1}{n}\sum_t \big(d^{\text{GNSS}}(t) - d^{\text{DISP}}(t)\big)^2}$ | typical size of the difference; large single misses weigh heavily |
| **MAD** | $\mathrm{median}_t \big\lvert e(t) - \mathrm{median}(e) \big\rvert$, with $e = d^{\text{DISP}} - d^{\text{GNSS}}$ | spread of the difference, insensitive to a few outliers |
| **r** | Pearson correlation of the two series | 1 = they rise and fall together, 0 = unrelated |

Things to keep in mind:

- The time-series RMSE is in **mm** (a displacement). The velocity numbers elsewhere are in **mm/yr** (a rate).
- The **reference station** itself shows a small non-zero RMSE when a box median is used: GNSS there is exactly zero
  by definition, while the single pixel differs slightly from its box's median.
- RMSE often grows with distance from the reference station. Atmospheric delays and other effects that vary over
  tens of kilometres affect each date differently and largely average out in the velocity, but not in the
  date-by-date displacement.
- Clicking a station opens four panels: **LOS displacement** (both series), **DISP − GNSS on common dates** (the
  difference over time), **GNSS vs DISP** (one against the other, with the RMSE) and **Differences** (histogram of
  DISP − GNSS, in mm).

---

## 9. The Products panel (reference vs secondary dates)

**In short:** shows which DISP-S1 products the time series is built from, and whether it is one continuous series.

- Each DISP-S1 product measures displacement between a **reference date** and a **secondary date**. Each row of the
  chart is one reference date (small square); each tick on the row is one product, placed at its secondary date and
  coloured by product group.
- The lightly shaded band is the period tested by the selected run.
- Products that share dates link together into a **product group**: a continuous time series.
- A **time series break** (shaded yellow) is a gap where no product links the dates before to the dates after (for
  example, after a long pause in acquisitions). The label shows the gap length, e.g. `time series break · 1332 d (3.6 years)`.
- After a break, a new group starts (**time series restart**). Displacement in the new group is not tied to the
  previous one, so the two cannot be joined directly. The tests use the longest group, or every group separately for
  a frame evaluated piecewise (section 3.0).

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

<sub><i>OPERA DISP-S1: Displacement from Sentinel-1, produced by NASA JPL's OPERA project. GNSS data: Nevada
Geodetic Laboratory (UNR).</i></sub>
