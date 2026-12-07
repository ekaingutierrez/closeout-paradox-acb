# The Closeout Paradox: Quantifying Closing-Velocity Pressure on ACB Perimeter Shooting

**Analytics Cup 2.0 (PySport x SkillCorner)** — **Video Presentation:** [Watch Video Presentation](https://youtu.be/xU2cK-ncgbA)

## The Problem: Why Static Separation Misses Defensive Pressure

Standard shot-quality models estimate contest intensity from static geometry—mainly defender distance at release. Yet identical separation does not mean identical pressure: a flat-footed defender at 8 feet poses far less threat than one sprinting downhill at 12 ft/s during the final quarter-second.

Using SkillCorner's 25 fps tracking and dynamic events across 10 Liga ACB matches (2025–2026; `N = 1,286` clean shots, actual FG% `43.78%` vs. mean `shotQuality` `43.95%`), we uncover **The Closeout Paradox**: holding static shot quality constant, faster final-moment closing velocity systematically suppresses make probability beyond static separation.

![The Closeout Paradox and Perimeter Suppression Map](figures/fig1_closeout_paradox_and_map.png)

## Methodology & Leakage-Free Validation

Rather than rebuilding expected-FG from scratch on 10 games, we use SkillCorner's `shotQuality` as a fixed log-odds offset and model only its **kinetic residual**. Specifically, `defender_closing_velocity_025s` measures radial closing rate toward the shooter over the final `0.25 s` before release, isolating downhill contest pressure from parallel movement.

* **Fixed-Offset Hypothesis Screening (`N = 1,286`):** Across 10 engineered tracking, gravity, and out-of-sample Bayesian shooter-prior features, `defender_closing_velocity_025s` is the strongest residual predictor (`beta_std = -0.1708`, `z = -2.75`, `p = 0.0059`), outperforming wider windows (`0.50 s`, `1.00 s`) and static gravity metrics. On Catch & Shoot attempts (`N = 571`), `relative_closing_speed_025s` (`z = -2.77`, `p = 0.0057`) and `has_official_closeout` (`z = -2.72`, `p = 0.0066`) confirm the same mechanism.
* **10-Match Leave-One-Game-Out CV Ablation:** Evaluated strictly out-of-fold across all 10 games to eliminate match and temporal leakage:
  * *SkillCorner Raw Baseline:* Log-Loss `0.6047`, Brier `0.2098`, ROC-AUC `0.7140`.
  * *Kitchen-Sink Residual GLM (14 features):* Log-Loss `0.6072`, Brier `0.2108` (overfits immediately).
  * *Zero-Intercept Residual GLM (3 features):* Log-Loss `0.6031`, Brier `0.2090`.
  * *Parsimonious Residual XGBoost (3 features):* Log-Loss `0.6037`, Brier `0.2094`, ROC-AUC `0.7103`.
* **Parsimonious Model Choice:** Both models use three physical inputs: `defender_closing_velocity_025s` (mean GLM weight `-0.1125` log-odds/SD), `has_official_closeout` (`-0.0572`), and `catch_and_shoot_x_closing_025s` (`-0.0171`). The zero-intercept GLM delivers the lowest global Log-Loss and linear attribution; Residual XGBoost is used for subgroup auditing and scouting to capture non-linear velocity thresholds without overfitting.
* **Subgroup Audit:** Paired bootstrap testing (Residual XGBoost vs. Baseline) shows calibration gains concentrate where closeout physics operates—Perimeter shots (`N = 715`, `ΔLL = -0.0027`, `83.7%` probability of improvement), Three-Pointers (`N = 508`, `ΔLL = -0.0031`, `82.0%`), and Official Closeouts (`N = 365`, `ΔLL = -0.0038`, `78.5%`)—improving Log-Loss in `6/10` unseen matches.
* **Distance-Gating Sensitivity:** Uncapped closeout features maximize predictive gain (`+3.76 × 10⁻³` Log-Loss on closeouts), a `<= 3.0 m` (`9.84 ft`) cap preserves perimeter signal (`+2.22 × 10⁻³`), while tighter caps (`<= 2.5 m`) or smooth decay degrade performance. We keep uncapped features for modeling and apply `<= 3.0 m` in scouting to separate true closeouts (`N = 298`) from `23` remote rotations (`> 3.0 m`).

## Tactical Scouting & Coaching Implications

Notebook `04` converts out-of-fold kinetic residuals into a scouting workflow with `100%` entity resolution across all 10 matches:

![Tactical Court-Zone Closeout Breakdown](figures/scouting/scouting_court_zone_closeouts.png)

* **Corner Threes Carry the Kinetic Load (`N = 1,277` half-court shots, excluding 9 heaves `> 35 ft`):** Left Corner 3PT (`N = 65`) faces true closeouts (`<= 3.0 m`) on `75.4%` of attempts at `8.10 ft/s`; our residual layer adjusts SkillCorner's `38.47%` baseline to `35.52%`, matching the observed `35.38%` (`8.84` kinetic xPts saved/100). Right Corner 3PT (`N = 78`) shows `74.4%` true closeouts at `8.42 ft/s` (`8.00` xPts/100), versus `42.4%–49.1%` on 45° wings (`2.37–4.54` xPts/100).
* **Team Benchmarking & Automated Film Room:** Staffs can quantify closeout discipline (e.g., Leche Río Breogán saving `5.55` kinetic xPts/100 perimeter shots across two games; FC Barcelona contesting `57.9%` within `3.0 m` for `5.23` xPts/100) and flag teaching clips—including `figures/scouting/scouting_closeout_paradox_play_114099.png`, featured in our video.

## Limitations & Open-Source Potential

* **Sample-Size & Ranking Trade-Off:** Across 10 games (`N = 1,286`), 95% paired bootstrap intervals cross zero and overall ROC-AUC dips slightly (`0.7140` to `0.7103`)—global ranking is driven by paint-vs-perimeter geometry, whereas closing velocity acts as a perimeter calibration layer. This motivated our 3-feature parsimonious design.
* **2D Kinematics Only:** Horizontal optical tracking captures closing velocity (`x, y`) but omits vertical contest reach, defender wingspan, and release height (`z`-axis).
* **Open-Source Package Roadmap (MIT, `LICENSE.md`):** As a lightweight 3-feature residual layer atop any baseline `xFG`, the method translates directly into a standalone Python package or contribution to existing open-source tracking libraries: (1) a 25 fps radial closeout-kinematics extractor, (2) a fixed-offset LOGO-CV residual auditor, and (3) FIBA court and film-room visualizers, extensible to multi-season data, positional archetypes, and `z`-axis contest reach.

## Repository Structure & Reproducibility

* `notebooks/01_data_pipeline.ipynb` — 25 fps tracking ingestion, vector closing-velocity engineering, and clean shot dataset export.
* `notebooks/02_modeling_and_audit.ipynb` — Fixed-offset screening, 10-match LOGO-CV ablation, paired bootstrap audit, and distance-gating sensitivity.
* `notebooks/03_visualizations.ipynb` — Generates `figures/fig1_closeout_paradox_and_map.png` and `figures/fig2_residual_audit_results.png`.
* `notebooks/04_tactical_scouting.ipynb` — Entity resolution, team/zone scouting exports, and 25 fps film-room reconstruction.

**Run in a clean environment (no external data required):**
1. Clone this repository and place the official SkillCorner `opendata-basketball` `data/` folder (`matches/`, `matches.json`, `aggregates/`, `player_id_aliases.csv`) at the repository root.
2. Install dependencies: `pip install -r requirements.txt`.
3. Execute notebooks `01` through `04` sequentially in Jupyter.
