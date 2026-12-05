# The Closeout Paradox: Quantifying Closing-Velocity Pressure on ACB Perimeter Shooting

**Analytics Cup 2.0 (PySport x SkillCorner)** — **Video Presentation:** [Watch Video Presentation](https://youtu.be/xU2cK-ncgbA)

## The Problem: Why Static Separation Misses Defensive Pressure

Standard shot-quality models estimate contest intensity largely from static geometry—primarily defender distance at release. On the court, coaches know that identical separation does not mean identical pressure: a defender standing flat-footed at 8 feet poses far less threat than one sprinting downhill at 12 ft/s across the final quarter-second before release.

Using SkillCorner's 25 fps optical tracking and dynamic events across 10 Liga ACB matches (2025–2026 season; `N = 1,286` clean shots, actual FG% `43.78%` vs. mean `shotQuality` `43.95%`), we uncover **The Closeout Paradox**: holding static shot quality constant, faster final-moment closing velocity systematically suppresses make probability beyond what static separation captures.

![The Closeout Paradox and Perimeter Suppression Map](figures/fig1_closeout_paradox_and_map.png)

## Methodology & Leakage-Free Validation

Rather than rebuilding an expected-FG model from scratch on 10 games, we treat SkillCorner's `shotQuality` as a fixed log-odds offset and model only the **kinetic residual** it leaves behind. Specifically, `defender_closing_velocity_025s` measures the defender's radial closing rate toward the shooter over the final `0.25 s` before release, isolating downhill contest pressure from parallel movement.

* **Fixed-Offset Hypothesis Screening (`N = 1,286`):** Across 10 engineered tracking, gravity, and out-of-sample Bayesian shooter-prior features, `defender_closing_velocity_025s` is the strongest residual predictor (`beta_std = -0.1708`, `z = -2.75`, `p = 0.0059`), outperforming wider windows (`0.50 s`, `1.00 s`) and static gravity metrics. On Catch & Shoot attempts (`N = 571`), `relative_closing_speed_025s` (`z = -2.77`, `p = 0.0057`) and `has_official_closeout` (`z = -2.72`, `p = 0.0066`) confirm the same mechanism.
* **10-Match Leave-One-Game-Out CV Ablation:** Evaluated strictly out-of-fold across all 10 games to eliminate match and temporal leakage:
  * *SkillCorner Raw Baseline:* Log-Loss `0.6047`, Brier `0.2098`, ROC-AUC `0.7140`.
  * *Kitchen-Sink Residual GLM (14 features):* Log-Loss `0.6072`, Brier `0.2108` (overfits immediately).
  * *Zero-Intercept Residual GLM (3 features):* Log-Loss `0.6031`, Brier `0.2090`.
  * *Parsimonious Residual XGBoost (3 features):* Log-Loss `0.6037`, Brier `0.2094`, ROC-AUC `0.7103`.
* **Parsimonious Feature Set:** Both winning models use only three physically grounded inputs: `defender_closing_velocity_025s` (mean GLM weight `-0.1125` log-odds per SD), `has_official_closeout` (`-0.0572`), and `catch_and_shoot_x_closing_025s` (`-0.0171`).
* **Subgroup Audit:** Paired bootstrap testing (Residual XGBoost vs. Baseline) shows out-of-fold calibration gains concentrate where closeout physics operates—Perimeter shots (`N = 715`, `ΔLL = -0.0027`, `83.7%` probability of improvement), Three-Pointers (`N = 508`, `ΔLL = -0.0031`, `82.0%`), and Official Closeouts (`N = 365`, `ΔLL = -0.0038`, `78.5%`)—improving Log-Loss in `6/10` unseen matches.
* **Distance-Gating Sensitivity Audit:** Uncapped official closeout features maximize predictive gain (`+3.76 × 10⁻³` Log-Loss on closeouts), while a hard `<= 3.0 m` (`9.84 ft`) cap preserves perimeter signal (`+2.22 × 10⁻³`), whereas tighter caps (`<= 2.5 m`) or smooth decay degrade performance. We therefore keep uncapped features for modeling and apply the domain-validated `<= 3.0 m` filter in scouting to separate true perimeter closeouts (`N = 298`) from `23` remote rotations (`> 3.0 m`).

## Tactical Scouting & Coaching Implications

Notebook `04` converts out-of-fold kinetic residuals into a scouting workflow with `100%` entity resolution (teams, shooters, defenders) across all 10 matches:

![Tactical Court-Zone Closeout Breakdown](figures/scouting/scouting_court_zone_closeouts.png)

* **Corner Threes Carry the Kinetic Load (`N = 1,277` half-court shots, excluding 9 heaves `> 35 ft`):** Left Corner 3PT shots (`N = 65`) face true closeouts (`<= 3.0 m`) on `75.4%` of attempts at `8.10 ft/s`. Our residual layer adjusts SkillCorner's `38.47%` baseline to `35.52%`, matching the observed `35.38%` (`8.84` kinetic xPts saved per 100 shots). Right Corner 3PT (`N = 78`) shows `74.4%` true closeouts at `8.42 ft/s` (`8.00` xPts saved/100), versus `42.4%–49.1%` on 45° wings (`2.37–4.54` xPts saved/100).
* **Team Benchmarking & Automated Film Room:** Staffs can quantify defensive closeout discipline (e.g., Leche Río Breogán saving `5.55` kinetic xPts/100 perimeter shots across two games; BC Barcelona contesting `57.9%` of perimeter attempts within `3.0 m` for `5.23` xPts/100) and automatically flag top teaching clips—including the 25 fps play reconstruction in `figures/scouting/scouting_closeout_paradox_play_114099.png` featured in our video presentation.

## Limitations & Open-Source Potential

* **Sample-Size Uncertainty:** Across 10 games (`N = 1,286`), 95% paired bootstrap intervals cross zero and overall ROC-AUC dips slightly (`0.7140` to `0.7103`) despite better Log-Loss and Brier calibration. This explicitly motivated our 3-feature parsimonious design over complex models.
* **2D Kinematics Only:** Horizontal optical tracking captures closing velocity (`x, y`) but omits vertical contest reach, defender wingspan, and release height (`z`-axis).
* **Open-Source Plug-in & Phase 2 Roadmap:** Because the model acts as a lightweight 3-feature residual layer atop any baseline shot-quality probability, clubs and analysts can integrate it directly into existing 25 fps pipelines. Future multi-season extensions can add positional closeout archetypes and height-adjusted contests without altering the core architecture. Released under an open-source license (`LICENSE.md`).

## Repository Structure & Reproducibility

* `notebooks/01_data_pipeline.ipynb` — 25 fps tracking ingestion, vector closing-velocity engineering, and clean shot dataset export.
* `notebooks/02_modeling_and_audit.ipynb` — Fixed-offset screening, 10-match LOGO-CV ablation, paired bootstrap audit, and distance-gating sensitivity.
* `notebooks/03_visualizations.ipynb` — Generates `figures/fig1_closeout_paradox_and_map.png` and `figures/fig2_residual_audit_results.png`.
* `notebooks/04_tactical_scouting.ipynb` — Entity resolution, team/zone scouting exports, and 25 fps film-room reconstruction.

**Run in a clean environment (no external data required):**
1. Clone this repository and place the official SkillCorner `opendata-basketball` `data/` folder (`matches/`, `matches.json`, `aggregates/`, `player_id_aliases.csv`) at the repository root.
2. Install dependencies: `pip install -r requirements.txt`.
3. Execute notebooks `01` through `04` sequentially in Jupyter.