# OPERA DISP-S1 Cal/Val dashboard

Secular-requirement validation of OPERA L3 DISP-S1 frames:

- **VA1 · Direct GNSS comparison**: double-differenced GNSS and DISP-S1 LOS velocities over station pairs.
- **VA2 · InSAR residual analysis**: random DISP-S1 pixel pairs.
- **GNSS vs DISP-S1 time series** at each GNSS station.

A distance bin passes when more than 68.3% of pairs are under 5 mm/yr over 0.1–50 km.

The viewer is `assets/disp_calval_dashboard.html`, regenerated when new DISP-S1 products are published:
https://gracebato.github.io/opera-disp-calval-dashboard/assets/disp_calval_dashboard.html

Basemap: Esri, HERE, Garmin, © OpenStreetMap contributors.
