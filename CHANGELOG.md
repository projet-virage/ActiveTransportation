# Claude's Changelog

## 2026-12-22

### `Configuration2_EnvBuilt_30_FourScenarios.ipynb`: diagnostics of the car-share drop

Branch: `fourscenarios-diagnostics`. New "Diagnostics" section. It replaces the "Spatial states" section, whose scatter maps said little about the moves, and helps explain why the car share drops in the relocation scenarios.

**Recording (cell 21):**
- `commute_snapshot(model)` records each agent's car and transit travel times (NaN when the mode is not available) and the straight-line home–job distance. `summarize_snapshot` gives mean, median, quartiles and % available.
- `run_transport_simulation(..., snapshots=list)` takes one snapshot before the first step (step 0) and one at each step, after the moves.
- `run_replications` keeps:
  - the summaries of every replication and step, in `commute_stats` (key "Baseline" or the scenario name);
  - the snapshots and mode choices of the last replication, in `last_rep_snapshots` and `last_rep_mode_history`.
- Only attributes are read, so the results do not change.

**New cells:**
- **Commute travel times:** mean car and transit times, and % of agents with each mode available, by step (mean ± sd over the replications). Then a table of mean / median / IQR / % available per scenario and step.
- **Home–job distance:** mean by step, and histograms before vs after the moves (last replication).
- **Mode transitions:** a Sankey drawn with matplotlib (plotly is not installed) of each agent's mode at the last step, baseline → scenario (last replication; common random numbers, so the transitions come from the moves). Then a table of the car share of the agents who moved vs the others, and their contribution to the total change.
- **Change in home and job density:** hexagon maps (1 km) of agents after the last step minus before the moves, with a diverging scale capped at the 99th percentile of |Δ|. The DA boundaries are drawn for context.

**Checked:** the notebook run as a script with 2 replications (pip and calibration cells skipped):
- The mode shares are identical to those of the notebook before the change: baseline and the 4 scenarios.
- Each Sankey's flows add up to the number of agents, and the net change of each map is 0.
- All the figures were looked at.

The outputs of the new cells are empty: re-run cells 21 to the end (about 25 min with 30 replications).

**Update:**
- The notebook now holds the outputs of a full run (30 replications), from cell 21 to the end.
- The hexagon-map cell now drops the empty (masked) hexagons with `np.ma.compressed` before taking the percentile. This removes a NumPy `UserWarning` about masked arrays. The colour scale does not change, because the empty hexagons are NaN and were already left out. The warning is still in the saved output until that cell is re-run.

### New `Configuration2_EnvBuilt_30_FourScenarios.ipynb` and `Configuration3_SocialInteraction_30_FourScenarios.ipynb`: the four relocation scenarios of Configuration 1

Branch: `fourscenarios-replicate`. New notebooks, as for Configuration 1 (its `_30_FourScenarios` notebook is a copy of `_30_IndependentRuns`): the `_30_IndependentRuns` notebooks of Config2 and Config3 are unchanged. Each new notebook was built from its config's `_30_IndependentRuns` notebook, so the data, calibration and coefficient cells (and their outputs) are the config's own. The rest follows `Configuration1_SocioEconomic_30_FourScenarios.ipynb` (see 2026-12-21). Both notebooks hold the outputs of a full run in Jupyter (30 replications): Config2 in about 22 min (baseline 1.4 min, scenarios 4.6 to 5.4 min each), Config3 in about 46 min (baseline 6.3 min, scenarios 8.5 to 10.6 min each); mode shares in `modeshares_cfg2_S<k>_MediumComplexity_20261222T100914.csv` and `modeshares_cfg3_S<k>_HighComplexity_20261222T104128.csv`.

**Same as Config1:** `!pip install numba` and the progress imports (cells 1, 2); model cell 12 (Numba Dijkstra, spatial data shared by the replications in `_static_data`, homes drawn as points uniformly or by DA population, vectorized mode choice); agent cell 13 (`relocate_residence`, `relocate_workplace` with the two strategies each); the description of the scenarios (cell 20); the parameters and functions (cell 21), the baseline cell, one cell per scenario, the comparison cell (zoomed y-axis) and the spatial-states cell. There are three random streams (agent selection, home moves, workplace moves), so the scenarios use common random numbers. Mode shares are saved as `modeshares_cfg2_S<k>_MediumComplexity_...csv` and `modeshares_cfg3_S<k>_HighComplexity_...csv`.

**Specific to Config2 (built environment), kept from its model:**
- The 25 coefficients: population density (auto, transit, bike), transit stop density (transit, bike) and distance to the nearest bike lane (bike). The vectorized mode choice uses them, in the same order as `compute_mode_choice`.
- Population density (agents within 1 km) and transit stop density (stops within 1 km) are set before activation, as before. After the moves of a step, the population density of every agent and the transit stop density of the agents who moved are updated (`relocate_agents`), as before.
- Distance to the nearest bike lane: computed once per residential polygon in `_static_data` (same `sindex.nearest` and distance as before), and for each new home point in `relocate_residence`.
- The "population density" home strategy draws a DA by its population (agents living in it), as in Config1. The local density variable of the mode choice is a different thing (agents within 1 km).
- The agent states saved also hold `pop_dens`, `transit_stop_density` and `proximity_to_bikelane`.

**Specific to Config3 (social interaction):** the same as Config2, plus:
- The social network is built once when the model is built (after activation), as before, and kept after the moves. Its peers are now also stored as arrays, so `fast_peer_share` is vectorized: same shares.
- A step is a year: moves at the start of the year, then 12 monthly mode choices. The first month of the first year uses the step-1 coefficients (without social interaction), the other months the step-2 ones (with the bike share of the peers). The choices of the last month are recorded, as before. `model_step(calibration_step)` keeps its signature, so the calibration cells are unchanged. The progress bar counts one tick per month.
- A commute disc without any workplace gives no workplace (the old Config3 behaviour) instead of an error. With the "commute time" strategy, the agent then keeps its workplace.

**Changes compared with the `_30_IndependentRuns` notebooks:** the old single relocation scenario of Config2 (new home near the workplace, workplace near the home) and of Config3 (home: any residential polygon; workplace: near the home) is replaced by the four scenarios S1 to S4. Each cell rebuilds its models from the seeds (about 2 s per model) instead of restoring a saved state.

**Checked** (on the real data, cells run as a script, except the pip, Drive, model-initialization and calibration cells):
- Old vs new model, seed 42: same agents (26 attributes: homes, workplaces, network nodes, densities, distance to bike lanes, travel times, availability, demography; and the peers in Config3), same standardization statistics. The baseline gives the same choices at every step and leaves `np.random` in the same state: Config2, 5 steps; Config3, 13 months (the first without social interaction, then 12 with it). Building a model: 27 s instead of 283 s (Config2) and 32 s instead of 257 s (Config3); the first model also builds the shared data, later ones take about 2 s.
- Both notebooks with 2 replications: the baseline, the four scenarios, the comparison and the spatial-states cells run, and the mode-share files are written. Per replication: about 7 s (Config2) and 15 s (Config3) per scenario, so with 30 replications about 4 min (Config2) and 8 min (Config3) per scenario cell.

## 2026-12-21

### `Configuration1_SocioEconomic_30_FourScenarios.ipynb`: review of the four relocation scenarios, homes drawn as points, one cell per scenario, about 16 min instead of about 2.4 h

Branch: `relocation-scenarios-review`. Cells 2 (`!pip install numba`), 13 (model), 14 (agent), 21 (description of the scenarios); the old scenario cell 22 is split into cells 22 to 34 (see below); spatial states (now cell 36). Outputs of the new and changed simulation cells are empty; the other outputs were kept. The notebook was not re-run in Jupyter: its cells (except the pip, Drive and calibration cells) were run as a script on the real data, with 30 replications, outputs in a temporary folder.

**Review of the scenarios.** The four combinations are wired correctly (S1 uniform / uniform, S2 population density / uniform, S3 uniform / commute time, S4 population density / commute time). Homes move before workplaces in a step, so a commute-time workplace is drawn around the new home. Fixed:
- Cell 24 used `final_agent_state`, which does not exist (cell 22 saves `final_agent_states`, one per scenario): `NameError`. It now plots original vs final locations for each scenario (2 × 2 panels, homes then workplaces), the final ones only for the agents that moved.
- Common random numbers: the new homes and workplaces were drawn from the global `random` (uniform, commute time) or `np.random` (population density), and `np.random` also draws the mode choices. So in S2 and S4 the density draws shifted all later mode-choice draws, and S1 and S3 shared one stream for home and workplace moves. Now `run_transport_simulation` gives each run three `random.Random` streams: agent selection (`relocation_seed`, as before), new homes (`"{seed}:home"`) and new workplaces (`"{seed}:job"`). Within a replication, the agents picked are the same in the four scenarios, S1 and S3 make the same home moves, S1 and S2 the same workplace moves, and the mode-choice draws are the same in the baseline and all scenarios. Differences between scenarios then come from the relocation strategies, not from sampling noise. This changes the S2 and S4 results compared with the old code. S1 and S3 are unchanged (see below).
- The mode-share files were named `modeshares_cfg_1_...` to `cfg_4`, which could be confused with configurations 1 to 4. Now `modeshares_cfg1_S1_...` to `cfg1_S4`.
- The progress bar total missed the model initialization tick (750 for 780 ticks).

**Home draws as points (as specified by the user).** Both home strategies drew a residential **polygon**, not a place in the residential area: a DA has 1 to 112 polygons (median 16), unrelated to its residential area (r = 0.02), so "uniform" favoured DAs cut into many polygons, and "population density" gave a DA the probability density × number of its polygons (830 polygons on 2 DAs also appear twice in `residential`). Now a relocated home is a point (`TransportModel.sample_home_point`):
- **Uniform**: a point drawn uniformly in the whole residential area, taken as a single polygon.
- **Population density**: a DA drawn with probability proportional to its population (agents living in it × `Each_agent_represents`, updated after each step's moves; a DA without residential area gets 0), then a point drawn uniformly in the residential area of that DA. The point is then drawn with probability proportional to the population density where it falls. A DA that loses all its agents can no longer be drawn.
- How: `_static_data` clips the residential polygons (each once) to each DA and triangulates them (`shapely.constrained_delaunay_triangles`, 1.9 million triangles, about 15 s once per session). A draw picks a triangle by area (over all DAs, or within the drawn DA), then a uniform point in it: 4 draws per move, so the common random numbers still hold. The home is then that point, its DA, the nearest walk-network node (same as `osmnx.distance.nearest_nodes`) and the STM stop nearest to that node; `res_id` becomes `None`.
- The initial homes are unchanged (centroid of a polygon of the agent's DA), so the calibration still holds.
- `update_residential_population_density` was called before agent activation, which can move an agent to the DA of its home polygon (polygons on 2 DAs): now after it.
- **Checked:** over 300,000 draws, P(DA) matches the residential area (uniform) or the population (density) of each DA (χ²/df = 1.01 and 1.00), every point lies in its DA and in a residential polygon, and the moved agents keep about the same mode availability as the initial ones (car 97-98% vs 98.4%).

**One cell per scenario.** The old cell 22 ran the baseline and the four scenarios in one loop over the replications, restoring the model's initial state between scenarios. Now: cell 22 defines the parameters and functions (`run_replications`, `run_scenario`, `print_mean_shares`), then one cell for the baseline and one per scenario (30 replications each, its mean shares printed and its `modeshares_cfg1_S<k>_...csv` saved with the baseline), and a comparison cell that plots the baseline and the scenarios already run. Each replication rebuilds its model from its seed (same 30 populations in every cell) instead of keeping 30 models in memory or restoring states: about 2.5 s per model, so each cell can be re-run on its own. `restore_agent_state` and `reset_model_state` were removed. The spatial-states cell plots the scenarios already run.

**Comparison plot: zoomed y-axis.** In the comparison cell, each mode's panel went from 0 to 100%, which flattened the lines (bike is below 1%). Now each panel spans the lowest mean − sd to the highest mean + sd of that mode (baseline and scenarios run), ± `Y_MARGIN` (5 percentage points), kept within 0-100. Checked on synthetic results; the cell was not re-run.

**Speed.** Profile of one replication with the old code (283 s; 30 replications ≈ 2.4 h): routing 130 s, `relocate_workplace` 52 s (`np.arange` over the 1.3 million workplaces for each relocating agent), mode choice 35 s, `create_agents` 31 s (one `intersects` over the 65,000 polygons per DA), `relocate_residence` 11 s. With the speed changes below and the old single cell, 30 replications took 6.4 min. With homes drawn as points and one cell per scenario (models rebuilt in each cell): baseline 1.4 min, each scenario 3.3-4.0 min, **about 16 min in all**.
- Routing: SciPy's `dijkstra` holds the GIL and computes the whole tree of each source, run in joblib processes. Replaced by a Numba Dijkstra (`_pair_costs`) that stops once the targets of a source are settled, with the sources in parallel threads (`N_JOBS_ROUTING` sets the number of threads). Same costs as SciPy on the four networks. 2,000 random pairs: 0.2-0.8 s instead of about 22 s of serial SciPy.
- Data that depend only on the input layers are built once and shared by the 30 models (`_static_data`): nearest network nodes of the residences, workplaces and stops, KD-trees, lookups, network matrices, the polygons of each DA, and the nearest stop of each polygon and workplace. Before, each replication rebuilt them.
- Relocation draws are O(1): an index among n − 1 shifted past the current one (uniform, same result as `random.choice` of the indices without the current one), and inverse-CDF lookups in cumulative sums for the home points (see above).
- Vectorized mode choice (`TransportModel.mode_choice_vectorized`, used by `model_step`): the same utilities and probabilities, and the same `np.random` draws in the same order as `PersonAgent.compute_mode_choice` on each agent, so the same choices. This includes agents without any available mode, and the stream ends at the same position. `VECTORIZED_MODE_CHOICE = False` switches back to the per-agent loop. This also speeds up the calibration (cell 19).
- `save_agent_state` no longer `deepcopy`s the values (all immutable).
- **Checked:** before the home draws became points, with the home and workplace moves drawn from the global `random` as before, the new code gave exactly the same per-step shares as the old code for the baseline, S1 and S3, at all 5 steps (same agents, travel times, moves and choices). The baseline is still identical after all changes.

## 2026-12-18

### `Configuration2_EnvBuilt_30_IndependentRuns.ipynb`: one progress bar for the 30 replications

Branch: `progress-bar-replications`. Cell 21 only (baseline vs relocation replications). The notebook was not re-run.

- Before, each replication printed about 20 lines in the output: the loop's own messages, the model's travel-time messages, and its inner tqdm bars (agent creation, agent activation). With 30 replications this gave a very long output (see the matching cell of Config1).
- Now there is one bar (`tqdm.auto`, a widget in Jupyter). The description shows the replication (`Replication 3/30`), the postfix shows the current activity (`initializing model`, `baseline: step 2/5`, `restoring original state`, `relocation: step 4/5`). The bar counts 1 + 2 × `n_steps` ticks per replication (model initialization, then each baseline and relocation step).
- Model output is swallowed by a new `silenced()` context manager, which redirects stdout and stderr. If an exception is raised inside it, the swallowed output is written to stderr before the traceback, so errors stay readable.
- `run_transport_simulation` has two new optional arguments, `progress` (the bar) and `phase` (the label), and no longer prints. Results are not changed.
- At the end, the cell prints the number of replications and of agents per model, then the total time (as before).
- **Checked:** the cell parses. `silenced()` was tested outside the notebook with a nested tqdm bar and `print`: nothing leaked, the outer bar updated, and output came back on an exception.

### `Configuration1_SocioEconomic_30_IndependentRuns.ipynb` and `Configuration3_SocialInteraction_30_IndependentRuns.ipynb`: same progress bar

Branch: `progress-bar-replications`. Cell 21 only. The notebooks were not re-run.

- **Config1:** same change as Config2 above (the loop code was identical). The old cluttered output of the cell (61 output blocks) was kept: it is replaced at the next run.
- **Config3:** same change. A simulation step there is one year of 12 monthly model steps, so the bar counts one tick per month: 1 + 2 × `n_steps` × 12 ticks per replication. The postfix shows `baseline: year 2/5, month 7/12`. The two monthly loops (first year: one month with calibration step 1, then 11 with step 2; later years: 12 with step 2) became a single 12-month loop with a `first_month` test. The model calls and `betas` are the same, in the same order.
- **Checked:** both cells parse, and only the two final summary prints are left.

### `Configuration1_SocioEconomic_30_IndependentRuns.ipynb`: optimized coefficients printed as a table

Branch: `coef-table-config1-30runs`. Cell 20 only (after the Optuna cell). Outputs were not re-run.

- The 22 coefficients were printed one per line (`time_auto : -1.357294`, ...). They are now one table: modes as rows (auto, transit, bike, walk), variables as columns (time, age, gender, educ_hs, educ_bb, educ_ba, ASC), rounded to 4 decimals. A blank cell is a variable that is not in that mode's utility (walk has only time, and no ASC because it is the reference).
- Same `COEF_LAYOUT` and `coef_table` as in `Configuration1_SocioEconomic_SyntheticPop.ipynb`. `coef_table` checks that the number of coefficients matches the layout.
- **Checked:** the new cell, run on the 22 values of the previous output, puts each value in the right cell.

### `Configuration2_EnvBuilt_30_IndependentRuns.ipynb` and `Configuration3_SocialInteraction_30_IndependentRuns.ipynb`: optimized coefficients printed as a table

Branch: `coef-table-config1-30runs`. Cell 20 only. Its old output (one coefficient per line) was cleared: re-run the cell to see the table.

- Same change as Config1 above. The cell is copied from the matching `_SyntheticPop` notebook, with the `.npy` names of the 30-runs notebook (no `_SynthPop`).
- Config2: 28 coefficients. Extra columns `pop_dens` (population density), `stop_dens` (transit stop density) and `prx_bike` (distance to the nearest bike lane).
- Config3: two tables, calibration step 1 (`Betas_HighComplexity_calibration_step_1.npy`, 28 coefficients) and step 2 (`..._step_2.npy`, 29 coefficients, with `peer_bike` = γ_bike in the bike row). Before, only step 2 was printed.
- **Checked:** the new cells, run on the values of the cleared outputs (28 for Config2, 29 for Config3), put each value in the right cell. Config3's step-1 table was tested with the step-2 values minus γ_bike, so this checks only the layout.

### `Configuration3_SocialInteraction_30_IndependentRuns.ipynb`: 200 trials for calibration step 1, warm start for step 2

Branch: `calibration-reproducible`. Optuna cell only. Outputs were not re-run.

- **Step 1:** 200 trials instead of 30, as in Config1 and Config2. A step-1 trial takes about 1.3 s, so about 4-5 min.
- **Step 2:** still 100 trials (about 14 s each, 12 monthly steps). Its first trial is now the best of step 1, with `γ_bike` at the middle of its range (`study_2.enqueue_trial({**best_params, "γ_bike": (0.45 + 1.10) / 2})`). Before, step 2 searched all 29 coefficients from scratch and did not use step 1's result. Both steps have the same search ranges, so the enqueued values are valid.
- **Why** (convergence test, 2026-12-18, Config2 with TPE, 3 seeds × 1,000 trials, files in `data/output/calibration_convergence/`). Step 1 has the same 28-coefficient utility as Config2. Compared with the best value after 1,000 trials, the best after 30 trials was 32-48% higher, after 75 trials 14-29% higher, and after 200 trials 10-13% higher. CMA-ES did a bit better at 1,000 trials, but TPE was kept. In all runs, the best coefficients of different seeds spread over about 65% of their search range on average (only the ASCs and a few coefficients agree), so more trials do not make individual coefficients identifiable.
- **Checked:** with the notebook's ranges, the enqueued trial 0 of step 2 has exactly the step-1 best values and `γ_bike` = 0.775 (29 parameters).

### The three `_30_IndependentRuns` notebooks: reproducible calibration, fitted to mode shares by DA group

Branch: `calibration-reproducible`, from `main`. Calibration cell (`calibration_error`) and printouts of the Optuna cell. Outputs were not re-run: the saved calibration outputs and coefficients come from the old objective.

- **Why:** the calibration gave quite different coefficients whenever anything upstream changed.
  - `calibration_error` drew the mode choices from the global `np.random` without reseeding, so each trial's error depended on the draws of all earlier trials. Sampling noise alone (about 12,400 agents) gives a global-share MSE of about 1e-5, more than the best MSE Optuna found (1.09e-6 in Config1, 2.61e-6 in Config2). Re-evaluating the best coefficients gave 1.79e-5 and 2.13e-5: the best trial was mostly the one with the luckiest draws.
  - Config1 and Config2 fitted 22 and 28 coefficients to the 4 global shares only (3 independent numbers), so many very different coefficient sets fitted equally well.
- **Common random numbers:** `calibration_error` calls `np.random.seed(CALIBRATION_SEED)` (42) before the mode choices. Every trial uses the same draws, so the error depends only on the coefficients, and re-evaluating the best coefficients gives back Optuna's best value exactly. The Optuna cell now prints both. In Config3 this covers both calibration steps (the 12 monthly steps of step 2 included).
- **Mode shares by DA group:** new `calibration_da_groups(montreal_da)` puts the DAs in `CALIBRATION_N_GROUPS` (10) quantile bins of their observed commuter density (Car + Transit + Bike + Walk commuters per km² of the DA polygon). Census data only, so every trial, replication and configuration uses the same groups. Agent density (`pop_dens`) was not used because Config1 does not compute it.
  - The objective is `CALIBRATION_W_GLOBAL` (0.5) × global-share MSE + 0.5 × group-share MSE. The group-share MSE is the mean squared share difference in each group, averaged over the groups weighted by their observed commuters (`calibration_share_errors`). That is about 40 targets with a gradient from the suburbs to the centre, instead of 4.
  - Config3 used 0.2 × per-DA share MSE + 0.8 × global-share MSE. The per-DA term (about 4 agents per DA, mostly noise) is replaced by the group term, so the three configurations use the same objective.
  - `save_results=True` also prints and plots the observed and simulated shares of each group. `DA_calibration_results.csv` has a new `Group` column; Config3's per-DA `Error` column is kept.
  - Age, gender and education coefficients are still weakly identified: the census gives no mode shares by person group.
- **Checked** on the real data, for each notebook (Config3: both steps), with 6 Optuna trials: re-evaluating the best coefficients gives Optuna's best value exactly, twice, also after other use of `np.random`. The 10 groups hold 321 or 322 DAs. Observed auto share goes from 84% (least dense group) to 49% (most dense). In this short test Config1's simulated auto share stays flat around 66-70% in every group, which the global shares alone could not reveal.
- **Helpers:** `da_counts` (observed and simulated counts of a DA), `calibration_share_errors` and `print_and_plot_group_shares` are shared by the three notebooks. Search ranges, numbers of trials and saved `.npy` files are unchanged.

## 2026-12-17

### `Configuration1_SocioEconomic.ipynb`, `Configuration2_EnvBuilt.ipynb` and `Configuration3_SocialInteraction.ipynb` moved to `Archive/`

Branch: `config3-independent-runs`. Moved by the user; content unchanged. The `_30_IndependentRuns` notebooks replace them. The links to them in `Cross_platform_comparison.md` were not updated.

### `Configuration3_SocialInteraction_30_IndependentRuns.ipynb`: full run

Branch: `config3-independent-runs`. Run by the user; no code change, outputs only.

- 30 replications in 149.1 min (simulation cell). Step shares saved to `modeshares_cfg3_indep_HighComplexity_20261217T141516.csv` in the output folder.

### New `Configuration3_SocialInteraction_30_IndependentRuns.ipynb`

Branch: `config3-independent-runs`, from `recompute-independent-runs`. Built from `Configuration3_SocialInteraction.ipynb` with the changes of the Config1 and Config2 `_30_IndependentRuns` notebooks. Outputs were not re-run: cells 1 to 20 keep the old outputs of the source notebook, the simulation cells have none.

- **New population for each replication (simulation cell):** new `initialize_model(seed)` seeds `random` and `np.random` and builds a new `TransportModel` (with `bikelanes=Bikelanes`, so a new population and a new social network), with seed `MODEL_SEED + rep`. Then: save the state, `reset_random_generators` (baseline paired with relocation), baseline, `reset_model_state`, relocation. `run_transport_simulation` no longer resets the model itself; the caller does. It keeps Config3's year of 12 months (month 1 with `betas_1` and `calibration_step=1`, then `betas_2`) and prints each step, as in Config1 and Config2.
- **Kept from Config3:** `AGENT_STATE_ATTRS` with the 3 environment variables, `relocate_agents` (new home among all residences), and `model.reset_trial_state()` in `reset_model_state`. Config1 and Config2 indep dropped that call; Config3 needs it because it also resets `peer_bike_share`, which the baseline leaves set.
- **Faster agent activation:** `RADIUS_SAMPLE_TRIES` and `TransportModel.random_index_within_radius`, copied from Config1 indep, plus `wrk_xs` / `wrk_ys` and `closest_candidate_node` with `.iat`. Config3 differences:
  - `random_index_within_radius` returns `None` when the disc holds no workplace, because Config3's `workplaces_within_radius` returned `None` in that case (Config1 raises `IndexError`).
  - The current workplace is not excluded (no `exclude`), as in Config3 before: a relocated worker can draw the same workplace. Config1 and Config2 exclude it.
  - No residential change: Config3 draws new homes among all residences, not within a radius.
- **Outputs:** `save_step_shares("cfg3_indep", "HighComplexity", ...)`. New cell 22 (summaries, mean ± SD plot, difference table) copied from Config1 indep: SD bands clipped to `[0, 100]`, y-axis from 0 to 100. The location plots move to cell 23.
- **Other:** Colab badge, `# Considering` heading.
- **Checked:**
  - Every code cell parses. Cells 1 to 11 and 15 to 20, and the location plot cell, are identical to the source notebook.
  - `random_index_within_radius` on random points: every draw is in the disc (dense, sparse and fallback cases), and an empty disc gives `None`.
  - The simulation cell run on a mock model (constructor with draws, peer-dependent mode choice): with 0% relocation, baseline and relocation shares are identical in each of 3 replications, and the replications differ. With relocation, two runs with the same seeds match, and the baselines do not depend on the relocation fractions. `save_step_shares` gets `cfg3_indep` and seeds `42, 43`.

### `Configuration1_SocioEconomic_30_IndependentRuns.ipynb` and `Configuration2_EnvBuilt_30_IndependentRuns.ipynb`: re-run with the current code

Branch: `recompute-independent-runs`, from `fix-independent-runs`. No code change; outputs only.

- Full runs (30 replications each). Simulation cell: 53.9 min (Config1) and 55.8 min (Config2). Step shares saved to `modeshares_cfg1_indep_LowComplexity_20261217T112209.csv` and `modeshares_cfg2_indep_MediumComplexity_20261217T125645.csv` in the output folder.
- **Calibration coefficients differ from the previous outputs (run of 2026-12-13).** That is expected: the faster agent activation (`efe1f66`) uses other `random` draws for the same seed, so the population (workplaces, travel times) differs. The calibration is still deterministic for a given code version: nothing outside the seeded `random` / `np.random` is used. joblib and Optuna do not touch the global generators, and `model.random` / `model.rng` (seeded by Mesa from the OS) are never used.
- **Known weakness of the calibration (not fixed):** `calibration_error` draws the mode choices from the global `np.random` without reseeding, so each trial's MSE depends on the draws of all previous trials. With about 12,400 agents, sampling noise alone gives an MSE of about 1e-5, above the best MSE that Optuna reports (1.09e-6 in Config1, 2.61e-6 in Config2). The final re-evaluation of the best coefficients gives 1.79e-5 and 2.13e-5. Fitting 22 (Config1) or 28 (Config2) coefficients against 4 global shares is also underdetermined. So any upstream change gives quite different coefficients. A possible fix is to reseed `np.random` with a fixed calibration seed at the start of `calibration_error`.

### `Configuration1_SocioEconomic_30_IndependentRuns.ipynb` and `Configuration2_EnvBuilt_30_IndependentRuns.ipynb`: faster agent activation

Branch: `fix-independent-runs`. Outputs were not re-run.

- **Why:** these notebooks build a new model for every replication, and agent activation (`PersonAgent.step()`) took about 270 s of the 336 s that building a model took (profiled on the real data, 12,372 agents). For each agent, `workplaces_within_radius` listed every workplace within the commute distance with `KDTree.query_ball_point`, often hundreds of thousands of the 1.3 M workplaces (4 to 18 km discs), only to pick one. About 21 ms per agent went into building, converting and freeing that list.
- **Model cell:** new `TransportModel.random_index_within_radius(x, y, radius, xs, ys, tree, exclude)` and constant `RADIUS_SAMPLE_TRIES = 2000`.
  - It uses rejection sampling: draw any point and keep it if it is in the disc and is not `exclude`. If all `RADIUS_SAMPLE_TRIES` draws miss (sparse area), it lists the disc with the KDTree and picks one, as before. Every point of the disc is equally likely either way.
  - It draws with the `random` module, as the old code did. The mode-choice stream (`np.random`) is not affected, so the baseline and relocation runs stay paired.
  - New coordinate lists `res_xs`, `res_ys`, `wrk_xs` and `wrk_ys`, the same coordinates as the KDTrees.
  - `closest_candidate_node`: `candidate_gdf['network_node'].iat[idx]` instead of `candidate_gdf.iloc[idx]['network_node']`. Same value, without building a whole row.
- **Agent cell:** `workplaces_within_radius` and `residences_within_radius` call `random_index_within_radius`, excluding the current workplace or home as before. The `.iloc[idx]["wrk_id"]` and `.iloc[idx]["res_id"]` lookups are gone, because both ids equal the row position.
- **Results:** the same distribution as before, but not the same draws for a given seed: a seed now gives other workplaces (and other homes on relocation) than before this change.
- **Checked:**
  - Real data: agent activation takes 3.0 s in Config1 and 5.1 s in Config2, instead of about 270 s. Building a model takes 68 s instead of 336 s in Config1, and 70 s in Config2.
  - The remaining time is in `create_agents` (35 s) and `compute_all_travel_times` (22 s).
  - Every agent's workplace is within its commute distance.
  - On real discs (workplaces and residences, 4 and 18 km), every draw is in the disc and the excluded index is never drawn.
  - Chi-square test on random points: uniform for a dense disc (p = 0.23), a sparse disc (p = 0.64) and the KDTree fallback path (p = 0.17).
  - Every code cell parses.

### `Configuration1_SocioEconomic_30_IndependentRuns.ipynb` and `Configuration2_EnvBuilt_30_IndependentRuns.ipynb`: fixes, and port of `save-step-shares-configx`

Branch: `fix-independent-runs`, from `main` after Navid's commits `8d0c4ad` to `50d7baf` (a new population for each replication). It also merges `save-step-shares-configx`. Outputs were not re-run.

- **Random state of the baseline run (both notebooks, simulation cell):** `reset_random_generators(Transport_model, current_model_seed)` is now called just before the baseline run.
  - **Why:** `initialize_model` seeds the generators *before* it builds the model, and the constructor uses draws (`np.random.randint`, `random.shuffle`, …). So the baseline started from the post-construction state, while the relocation run is reseeded with `reset_model_state` first. The mode-choice draws (`np.random.choice`) were therefore not paired between the two scenarios, which is the baseline/relocation misalignment fixed in `534d5a9`.
  - **Checked:** the simulation cell was run on a mock model whose constructor uses draws, with 0% relocation and 3 replications. Before the fix, baseline and relocation shares differed by up to 9.5 points. After the fix they are identical.
- **SD bands of the mean ± SD plot:** clipped to `[0, 100]` instead of `[0, 1]`, and the y-axis is labelled "Modal share (%)" again.
  - **Why:** shares are in %, so clipping to `[0, 1]` squashed every band into a strip at the bottom of the plot.
  - Also fixed in `Configuration2_EnvBuilt.ipynb`, which had the same clipping since `384e939`.
- **Port of the `save-step-shares-configx` changes (2026-12-16 entries below)** to the two new notebooks. Cells 1 to 20 were identical to the original notebooks, so their source was copied from the merged `Configuration1_SocioEconomic.ipynb` and `Configuration2_EnvBuilt.ipynb`: imports, `save_step_shares` and `output_path` (data cell), parallel Dijkstra routing (model cell), quieter Optuna (calibration cell). Old outputs were kept, as in the originals.
  - Simulation cell: `save_step_shares("cfg1_indep", "LowComplexity", ...)` and `save_step_shares("cfg2_indep", "MediumComplexity", ...)` after the replications, with seeds `MODEL_SEED + rep`. The `_indep` tag tells these CSVs apart from those of the original notebooks.
  - Not ported: Config2's extra `AGENT_STATE_ATTRS` (`pop_dens`, `transit_stop_density`, `proximity_to_bikelane`). Here each replication builds a new model and the baseline runs before any relocation, so no relocation state can leak into a baseline.
- **Checked:** every code cell parses. Cells 1 to 20 match the merged originals; only the Colab badge cell differs. The mock run of the simulation cell writes the long CSV with the real `save_step_shares`.

## 2026-12-16

### `Configuration1_SocioEconomic.ipynb` and `Configuration2_EnvBuilt.ipynb`: replication fixes

Branch: `save-step-shares-configx`. Outputs were not re-run. Only the lines below change.

- **Config2, `AGENT_STATE_ATTRS`:** the list now also holds `pop_dens`, `transit_stop_density` and `proximity_to_bikelane`, so `reset_model_state` restores them before each run.
  - **Why:** relocation changes these attributes: `assign_local_population_density` recomputes `pop_dens` for every agent, and the other two change for relocated agents. `compute_mode_choice` reads all three. Until now they were not restored, so every run after the first relocation run started with the values left by the previous relocation run. Baselines were not clean, and replications were not independent.
  - The original vs final location plots (cell 24) build their DataFrames from these states, so the DataFrames now have 3 more columns. The plots do not change.
- **Config1:** no state change needed. Its agents do not have these attributes, and its `compute_mode_choice` does not read them.
- **Config1 and Config2, relocation SD:** `np.std(relocation_results, axis=0, ddof=1)`, as for the baseline SD. It used to be the default `ddof=0`, which made the relocation SD slightly smaller than the baseline SD for the same spread.
- **Checked:** the same mock test as for Config3 (below). With the old attribute list, a baseline run gives different shares after a relocation run. With the new list, it gives the same shares.

### `Configuration3_SocialInteraction.ipynb`: 30 replications, as in Config1 and Config2

Branch: `save-step-shares-configx`. Outputs were not re-run. The outputs of the old simulation cell were cleared.

- **Why:** Config1 and Config2 compare baseline and relocation over 30 replications, and restore the original agent state before each run (commits `534d5a9` to `384e939`). Config3 still ran one baseline and one relocation, back to back, on the same model and random state.
- **Simulation cell (cell 22) rewritten on the Config1 and Config2 model:**
  - New settings `N_REPLICATIONS = 30`, `MODEL_SEED = 42` and `RELOCATION_SEED = 123`. Replication `rep` uses the seeds `MODEL_SEED + rep` and `RELOCATION_SEED + rep`.
  - New helpers `save_agent_state`, `restore_agent_state`, `reset_random_generators` and `reset_model_state`. Each run restores the original state, calls `reset_trial_state` (which also resets `peer_bike_share`) and reseeds the generators.
  - `relocate_agents` keeps Config3's own logic: the new home is any other residence, and the workplace is reset before being reassigned. Agents are now selected with a separate `relocation_rng`, as in Config1 and Config2.
  - `run_transport_simulation(model, betas_1, betas_2, original_state, n_steps, relocate, ..., model_seed, relocation_seed)` returns the per-step shares. It keeps the yearly step of 12 months: month 1 uses `betas_1` with `calibration_step=1`, and the 11 other months use `betas_2`. Each later year runs 12 months with `betas_2`. `first_month` is now set inside the function. The per-step prints are removed, as in Config1 and Config2; each replication still prints a line.
  - After the replications: `save_step_shares("cfg3", "HighComplexity", baseline_results, relocation_results, ...)` with one seed per replication. Then the mean ± SD tables, the mean ± SD plot and the baseline vs relocation difference table, copied from Config1.
  - Removed, because they compare two single runs: the final-count comparison, the relocation summary, the mode transition table, the relocated vs non-relocated counts, the bar plot and the single-run line plot.
- **Differences from Config1 and Config2:**
  - `AGENT_STATE_ATTRS` also holds `pop_dens`, `transit_stop_density` and `proximity_to_bikelane`. Relocation changes them and `compute_mode_choice` reads them, so without them a run would start with the densities left by the previous relocation run.
  - The relocation SD uses `ddof=1`, as the baseline SD does. Config1 and Config2 use `ddof=1` for baseline and the default `ddof=0` for relocation.
- **New cell 23:** the original vs final home and workplace location plots, copied from Config1 (uses `final_agent_state` from the last replication).
- **Imports cell:** `import copy`.
- **Checked:**
  - Every code cell parses.
  - The new helpers and `run_transport_simulation` were run on a small mock model. A baseline run gives the same shares before and after a relocation run, and two relocation runs with the same seeds match.
  - With Config2's shorter `AGENT_STATE_ATTRS`, the same test gives a different baseline after a relocation run.

### Original `Configuration*.ipynb` notebooks: per-step mode shares saved to CSV

Branch: `save-step-shares-configx`. Notebooks: `Configuration1_SocioEconomic.ipynb`, `Configuration2_EnvBuilt.ipynb` and `Configuration3_SocialInteraction.ipynb`. This adapts `save_step_shares` from the `_SyntheticPop` notebooks (2026-12-11). Lines are only added: the imports cell, the data cell and the simulation cell change. Outputs were not re-run.

- **Imports cell:** `from datetime import datetime`.
- **Data cell:** new `output_path` (env var `OUTPUT_FOLDER`; default: the `output` folder next to `data_path`, as in the `_SyntheticPop` notebooks), `RUN_TS`, and the helper `save_step_shares(config, calibration, baseline_step_shares, relocation_step_shares, mode_labels, seeds)`. The helper creates `output_path` if it is missing (`os.makedirs(..., exist_ok=True)`), for example on Colab.
- **Differences from the `_SyntheticPop` helper:**
  - It takes the shares of a single run, shape (steps, modes), or of replications, shape (reps, steps, modes). Config1 and Config2 now run `N_REPLICATIONS = 30`.
  - The `seeds` argument is the seed of the single run, or the list of seeds of the replications.
  - Columns: `config, calibration, run_ts, rep, seed, scenario, step, mode, share` (share in %). There is a new `rep` column (1 for a single run). There is no `synth_id` column.
- **Calls** (file `data/output/modeshares_<cfgN>_<calibration>_<RUN_TS>.csv`):
  - Config1: `save_step_shares("cfg1", "LowComplexity", baseline_results, relocation_results, ...)`, run after the replication loop. Seeds are `MODEL_SEED + rep`. The relocation seed of each replication is `RELOCATION_SEED + rep` and is not saved.
  - Config2: the same call, with `"cfg2", "MediumComplexity"`.
  - Config3: `save_step_shares("cfg3", "HighComplexity", baseline_step_shares, relocation_step_shares, ..., seeds=SEED)`, a single run.
  - The calibration label is the name of the `Betas_*.npy` file that is loaded.
- **Checked:** every code cell still parses. The helper was copied from each notebook and run on random arrays of 30 × 5 × 4 and 5 × 4, writing to a nested output folder that did not exist. It wrote 1,200 and 40 rows. The rows read back with the right shares and seeds.

### All six `Configuration*` notebooks: Dijkstra runs in parallel processes

Branch: `speedup-quiet-calib-configx`. The three original `Configuration*.ipynb` notebooks and the three `_SyntheticPop` copies. `Configuration2_EnvBuilt_volvic.ipynb` is not changed. Only the imports cell and the `TransportModel` cell change. Outputs were not re-run.

- **Why:** after the SciPy Dijkstra patch, routing still took about 12 s per mode for the ~1,950 agents relocated each step, so about 50 s per relocation step. Each unique origin needs a full search of the ~95,000-node network, and scipy's `dijkstra` holds the GIL, so threads don't help.
- **`TransportModel` cell:**
  - New module-level `N_JOBS_ROUTING = int(os.environ.get("N_JOBS_ROUTING", -1))`. `-1` uses all cores and `1` turns parallelism off.
  - New helper `_dijkstra_pair_costs(graph, sources, rows, cols)`, defined at module level so that joblib workers can run it.
  - `_batch_shortest` splits the unique sources into blocks of 64 (was 256 per serial call) and runs the blocks with `joblib.Parallel(n_jobs=N_JOBS_ROUTING)` in worker processes. With fewer than 128 sources, or with `N_JOBS_ROUTING = 1`, it runs in the main process. Results and cache are unchanged.
  - Imports cell: `from joblib import Parallel, delayed`.
- **Memory:** about 50 MB per worker (64 sources × ~95,000 nodes × 8 bytes), so about 1.2 GB with 24 workers.
- **Checked:** the code from the edited Config2 and Config2 `_SyntheticPop` notebooks was run with `N_JOBS_ROUTING=1` and `-1` on 1,950 random OD pairs per network. The pairs included unreachable pairs, same-node pairs, repeated origins and one node not in the network. Results are identical on all 4 networks. On this 24-core machine, routing takes 2.5–3 s per network instead of 27–33 s. The first parallel call takes about 5.6 s, including worker startup.

### Original `Configuration*.ipynb` notebooks: faster travel times and quieter calibration

Branch: `speedup-quiet-calib-configx`. Notebooks: `Configuration1_SocioEconomic.ipynb`, `Configuration2_EnvBuilt.ipynb` and `Configuration3_SocialInteraction.ipynb`. These are the same changes as in the `_SyntheticPop` copies (2026-12-11). Only cells 2, 12 and 18 change. Outputs were not re-run.

- **Travel times (cell 12, `TransportModel`):** `_batch_shortest` and the new `_graph_csr` are copied as they are from the `_SyntheticPop` notebooks. They use SciPy Dijkstra on a cached sparse matrix of each network. `__init__` adds `self._csr_cache = {}`. Imports cell: `import scipy.sparse as sp` and `from scipy.sparse.csgraph import dijkstra`. `compute_all_travel_times` is not changed: transit still uses the three STM legs, and the "Computing … / Done" lines still print. An OD pair with a node that is not in the network, for example a missing STM node, now gives NaN instead of an error.
- **Calibration (cell 18):** `optuna.logging.set_verbosity(optuna.logging.WARNING)` is set before `objective`. The per-trial print (`Trial`, `MSE`, `Betas` array) is removed. `n_jobs=1, show_progress_bar=True` is added to `study.optimize` (Config1 and Config2) and to `study_1.optimize` / `study_2.optimize` (Config3). Search ranges, trial counts and the final summary prints are not changed.
- **Checked:**
  - Every code cell still parses.
  - On the original notebooks' networks, the old code (from `main`) and the new `_batch_shortest` give the same times for 200 random OD pairs per test. The tests cover car, walk and bike, and the three STM legs (home → stop on walk, stop → stop on transit, stop → work on walk). They include unreachable pairs, same-node pairs and repeated origins.
  - Time per 200 pairs: 6–18 s with the old code, 2–3 s with the new code, including the one-time build of each network's matrix.

## 2026-12-11

### `_SyntheticPop` notebooks: per-step mode shares saved to CSV

Branch: `sync-verbosity-config2-3`. All three `Configuration*_SyntheticPop.ipynb`. Outputs not re-run.

- Data cell: new `output_path` (env var `OUTPUT_FOLDER`, default: sibling `output` folder of `data_path`, i.e. `data/output`), `RUN_TS` (run timestamp, `%Y%m%dT%H%M%S`), and helper `save_step_shares(config, calibration, baseline_step_shares, relocation_step_shares, mode_labels)`. Imports cell: `from datetime import datetime`.
- The TPE and CMA-ES relocation scenarios call it once the per-step shares are computed. Each writes `data/output/modeshares_<cfgN>_<tpe|cmaes>_<RUN_TS>.csv`, in long format: one row per scenario × step × mode, with columns `config, calibration, run_ts, synth_id, seed, scenario, step, mode, share` (share in %). The files are meant for a later mean / sd plot over several runs.
- `SEED = int(os.environ.get("SEED", 42))`: the default run is unchanged; set `SEED` to get different runs.
- Checked: the helper alone on dummy arrays writes 40 rows that read back the same with pandas.

### `_SyntheticPop` notebooks: quieter Optuna and travel-time output (Config2 and Config3)

Branch: `sync-verbosity-config2-3`. Copies the user's Config1 edits to `Configuration2_EnvBuilt_SyntheticPop.ipynb` and `Configuration3_SocialInteraction_SyntheticPop.ipynb`. Outputs not re-run.

- `TransportModel.compute_all_travel_times(agents, verbose=False)`: the per-mode "Computing … travel times" / "Done (… s)" lines print only when `verbose=True`. The existing calls don't pass it, so these lines are now hidden.
- TPE calibration: `optuna.logging.set_verbosity(optuna.logging.WARNING)` added before `objective`, and `n_jobs=1, show_progress_bar=True` added to `study.optimize` (Config2) and to `study_1.optimize` / `study_2.optimize` (Config3).
- Relocation scenarios: the "Agents relocated in step …" print is commented out (2 places per notebook).

### `_SyntheticPop` notebooks: faster travel-time computation after relocation

Branch: `speedup-travel-times`. Only the three `Configuration*_SyntheticPop.ipynb` notebooks. The non-synthetic `Configuration*.ipynb` are not changed.

- `TransportModel._batch_shortest` (same signature, cache and output) now uses `scipy.sparse.csgraph.dijkstra` on a sparse matrix of each network. Before, it used `osmnx.routing.shortest_path`, one NetworkX search per OD pair, followed by `nx.path_weight`. It runs one Dijkstra per unique origin, or per unique destination on the reversed network when there are fewer of those, with at most 256 sources per call to limit memory.
- New helper `TransportModel._graph_csr`: it builds the sparse matrix of a network on first use and caches it in `self._csr_cache`. Parallel edges keep their minimum `trv_time`, as with osmnx/`nx.path_weight`. Imports cell: added `from scipy.sparse.csgraph import dijkstra`.
- OD pairs whose node is not in the network now return NaN instead of raising an error.
- Checked: same times as the old code on all 4 networks (≈190 OD pairs per network, including unreachable pairs, same-node pairs and 1,486 zero-weight transit edges). In one relocation step of Config1 (1,952 agents), routing takes ≈49 s instead of ≈230 s (12–13 s per network instead of 40–70 s). Notebook outputs were not re-run.

## 2026-12-09

### `_SyntheticPop` notebooks: Optuna TPE vs. CMA-ES relocation scenarios

Branch: `syntheticpop-optuna-scenarios`. Commits the user's notebook edits.

- `Configuration1_SocioEconomic_SyntheticPop.ipynb`: synthetic population switched to `SYNTH_FACTOR = 50`, `SYNTH_TS = "20261208T112120"`; calibration re-run.
- All three `Configuration*_SyntheticPop.ipynb`: the 10% home / 5% job relocation scenario is now run twice, with the Optuna-TPE parameters and with the Optuna-CMA-ES parameters (Config1 and Config3); simulation steps show a `tqdm` progress bar instead of per-step prints; before/after bar plots show mode shares in % instead of counts. Outputs re-saved.
- Added `config_and_run_comparison.pptx` (configuration and run comparison slides).
- `.claude/settings.json`: `defaultMode` set to `auto`.

## 2026-12-07

### `Cross_platform_comparison.md`: Mesa vs. repast4py review updated

Branch: `update-cross-platform-comparison`. Documentation only, no code changed.

**Reviewed:**
- Mesa: the three original notebooks `Configuration1_SocioEconomic.ipynb`, `Configuration2_EnvBuilt.ipynb` and `Configuration3_SocialInteraction.ipynb` (saved outputs of 2026-12-02). They replace `SocialInteractionGraph_MostEfficientVersion.ipynb` as the Mesa side of the comparison. The `_SyntheticPop` copies are not compared.
- repast4py notebooks: `GeneratePop.ipynb` / `ComputeUtilityFunctions.ipynb`, branch `main` (`f76611d`, stop density fix merged).
- repast4py ABM: `abm_ta.py`, `abm_ta_env2.py` and `abm_ta_soc.py` (WSL, branch `wsl_main`, `efc1dd7`). Run with `abm_ta_navid.yaml` (5 ticks, 10% home moves and 5% job changes per tick); results in `output/abm_ta/navid_*.csv` (re-run 2026-12-07 14:15–14:29). This version keeps movers on the island residential DAs in `abm_ta.py`, and always accepts a job change (any synthetic workplace) in all three scripts.

**Changes to the document:**
- A table maps each configuration to its Mesa notebook, its repast script and its `.pt` coefficients.
- New section "What changed since the 2026-11-12 review".
- Population, travel time / environment and social network tables rewritten for the original notebooks, which build their own population.
- Utility, calibration, choice rule and scenario tables updated. New table of calibration targets and fits.
- New table of scenario results for both platforms: Mesa from the notebooks' saved outputs, repast from the `navid` runs.
- Issues list updated: fixed issues removed (Mesa argmax, re-standardization, walk coefficients; repast NaN times, `ratio_bike`, outdated dataset, unmerged branches) and new ones added.

**Checked:**
- The network and bike-lane files have the same MD5 on both platforms.
- Mesa's allocation of education and commute classes, and its calibration targets, recomputed from `Census2021_EducationIncluded.csv`.
- repast initial modes and travel times (`agent2workplace*.csv`), and movers' travel times in the `navid` agent logs.

**New issues found:**
- Mesa: with about 4 agents per DA, the `floor()` allocation gives 54% of agents no diploma (census 15%) and 84% a commute under 30 min (census 55%). The rounded targets lower bike to 1.3% (census 2.8%).
- Mesa: after relocation, transit share falls by 7–9 pp and walk share rises by 5–15 pp in all three configurations. repast stays within noise. The cause is not established.
- Mesa: in Config3, the step-1 range for β24 (distance to bike lane) is positive.
- repast: with the latest scripts, shares at tick 5 move by at most 1.7 pp (car −0.4 to −1.2 pp, transit +0.2 to +1.7 pp), although median car time rises from 11.2 to 12.4 min.
- Removed from the issues list, now fixed in repast: the `abm_ta.py` DA layer (off-island homes), the stale car time in the job-change test, the uncommitted run settings.

### Config3 synthetic-population notebook: coefficient tables and mode-share chart re-applied

Branch: `synthpop-coef-tables`. A save from the editor on 2026-12-07 overwrote the 2026-12-04 edits to `Configuration3_SocialInteraction_SyntheticPop.ipynb` (entry below). They have been put back in cell 19 (Optuna coefficient tables) and cell 23 (`variable` column + `plot_mode_shares()`), with the same code as Config1/2. The user's newer changes are kept: the run outputs, and the plots moved out of cell 25 into a new cell 26. Cells 19 and 23 still show outputs from the old code until they are re-run.

## 2026-12-04

### Synthetic-population notebooks: coefficient tables and mode-share chart

Branch: `synthpop-coef-tables`. Notebooks: `Configuration1_SocioEconomic_SyntheticPop.ipynb`, `Configuration2_EnvBuilt_SyntheticPop.ipynb`, `Configuration3_SocialInteraction_SyntheticPop.ipynb`. Outputs were not re-run.

- **Optuna coefficients cell** (the one that loads the saved `.npy`): the long list of names is gone. The coefficients now print as one table with modes as rows and variables as columns, like `SocialInteraction_Relocation_Scenarios_10_20_and_30%_SyntheticPop.ipynb`. A blank cell means the variable is not in that mode's utility. Walk is the reference, so it has no ASC. New helpers: `COEF_LAYOUT` gives the (mode, variable) of each array position, and `coef_table(betas, layout)` builds the table. Config3 prints both calibration steps (`COEF_LAYOUT_1`, and `COEF_LAYOUT_2` = step 1 + `peer_bike`). Before, it printed only step 2.
- **Optuna vs CMA-ES comparison cell:**
  - The coefficient table has a new `variable` column after the β name (e.g. `β2` → `age_auto`). The names come from `UTILITY_TERMS`, through `SHORT_NAMES`.
  - New `plot_mode_shares()`: a grouped bar chart of the global modal shares (%) for census, Optuna TPE and CMA-ES. `compare()` calls it, so Config3 draws one chart per calibration step.

### New notebooks: synthetic-population copies of the three Configuration notebooks

Branch: `synthpop-configurations`.

**What:** Three new notebooks run each configuration on the synthetic population from `VIRAGE_proto_ActiveTransportation_repast` (run `100_20261127T122358`, in `data/synthetic_population/`). They no longer create agents inside the notebook. The original notebooks are unchanged.

| New notebook | Copy of | Agent attribute file |
|---|---|---|
| `Configuration1_SocioEconomic_SyntheticPop.ipynb` | `Configuration1_SocioEconomic.ipynb` | `agent2workplace100_*_smpl.csv` |
| `Configuration2_EnvBuilt_SyntheticPop.ipynb` | `Configuration2_EnvBuilt.ipynb` | `agent2workplace100_*_env.csv` |
| `Configuration3_SocialInteraction_SyntheticPop.ipynb` | `Configuration3_SocialInteraction.ipynb` | `agent2workplace100_*_soc.csv` |

The `_smpl`, `_env` and `_soc` files hold the same agents, attributes, nodes and travel times. Only the repast-simulated `mode` column differs, and it is not used here. Most of the code is reused from `SocialInteraction_Relocation_Scenarios_10_20_and_30%_SyntheticPop.ipynb`.

**Decisions taken with the user:**
- Calibration keeps **each notebook's own Optuna setup** (TPE, search ranges, number of trials, Config3's two-step calibration). Its coefficients are the ones used by the relocation scenario.
- A separate **CMA-ES section** recalibrates the same model for comparison only (see below).
- Relocation keeps **each notebook's original rule**, not the repast one.
- Config3 takes its peers from the synthetic social network (`socnet100_*.csv`). The Gower-based `initialize_social_network()` is no longer used.

**Changed cells** (numbers refer to the original notebooks). The copies have 5 extra cells: the intro at position 1, and the 4 CMA-ES cells after cell 20. All other cells are byte-identical to the originals, and all outputs are cleared.
- **Cell 0 + new intro cell:** the Colab badge points to the new file. A new markdown cell describes:
  - the data, the gender flip, the education mapping and transit time;
  - peers (Config3);
  - the CMA-ES section and the relocation rule.
- **Cells 1, 2:** add `!pip install cmaes` (needed by Optuna's CMA-ES sampler) and `import scipy.sparse as sp`.
- **Cell 5 (data):**
  - Synthetic loading code: `synth_path` / `SYNTHPOP_FOLDER`, `SYNTH_FACTOR = 100`, agents and `snap_nodes`.
  - The agents' `ctime` (commute time category, from `agent2workplace100_*.csv`).
  - `stops` and `Bikelanes` (Configs 2 and 3), and `socnet` (Config3).
  - `Residential_MTM.shp` and `workplaces.shp` are still loaded, but only as candidate new homes and jobs for the relocation. `STM_MTM.shp` and `Gender.csv` are no longer loaded.
- **Cell 13 (`TransportModel`):**
  - `load_agents` gives each agent:
    - gender flipped to 1 = female, and `educ` 0–3 mapped to the 4 education categories;
    - the synthetic network nodes and travel times (minutes);
    - `res_id = None`;
    - `commute_distance` from `ctime`, using the categories of the original agent creation: <30 min → 4 km, 30–45 → 8 km, 45–60 → 13 km, >60 → 18 km.
  - The residential lookup (`res_lookup`) and workplace KD-tree are kept, as in the original. Their network nodes are snapped to `snap_nodes_allmodes` (nodes reachable by all modes, as the synthetic homes and jobs), not to the nearest walk node.
  - `compute_all_travel_times` computes transit as a single fastest path on `Edges_transit` (walk + transit), not the three STM legs.
  - Removed: `create_agents`, the agent activation loop and the STM node lookups.
  - Each notebook keeps its own `compute_mode_shares`, `reset_trial_state` and `model_step`. Config3 also keeps `fast_peer_share` and `model_step(calibration_step)`.
  - Config1 has no bike lane, density or stop code. Configs 2 and 3 load `pop_density`, `closest_bikelane` and `stop_density` from the synthetic file.
- **Cell 14 (`PersonAgent`):**
  - Each notebook's own `compute_mode_choice` is kept (22 / 28 / 28+29 betas). Only change: transit time is standardized from `time_transit`, not from the sum of the three legs.
  - `workplaces_within_radius`, `assign_home_node` (with the bike-lane distance in Configs 2 and 3) and `assign_workplace_node` are kept from the original, minus the STM stop nodes. `step` is removed.
- **Cells 15, 16:** each agent represents 100 people. The constructor uses the synthetic inputs.
- **Cell 18 (`calibration_error`):** observed DA counts = census shares × number of agents in the DA, as in the SynthPop notebook. Results go to `DA_calibration_results_SynthPop.csv`.
- **Cells 19, 20, 22:** coefficient files get a `_SynthPop` suffix: `Betas_LowComplexity_SynthPop.npy`, `Betas_MediumComplexity_SynthPop.npy`, `Betas_HighComplexity_calibration_step_{1,2}_SynthPop.npy`. No other change.
  - The scenario cell (22) is **identical to the original** apart from these file names, including `relocate_agents` (original rule).
  - The original rule moves a home to the centroid of a random residential polygon and draws a random workplace within the commute distance. Configs 2 and 3 then recompute population density for all agents and stop density for the relocated ones.
  - As in the original, a relocated agent keeps its DA (`DA_ID` is not updated).
- **New CMA-ES section** (markdown + 3 code cells after cell 20), adapted from the SynthPop notebook:
  - **Definitions:**
    - `UTILITY_TERMS` lists the coefficients of each mode, in the order of the notebook's betas array.
    - `PARAM_BOUNDS` (`_1` / `_2` for Config3) holds wide, sign-constrained bounds. Travel times and bike-lane distance are in [-1.5, 0]; transit stop density for transit and `γ_bike` are in [0, 1.5]; ASCs are in [-5, 5]; everything else is in [-1, 1]. No coefficient is pinned: walk only has its time term in these configurations.
    - `build_calibration_arrays` precomputes the inputs, with common random numbers (`seed=42`).
    - `simulate_choices` and `fast_calibration_error` are vectorized versions of `reset_trial_state` + `model_step` + `calibration_error`.
    - Configs 1 and 2 run 1 model step. Config3 runs 1 step for calibration step 1, and 12 steps for step 2, with the peers' bike share from the previous step.
  - **Run:** `CmaEsSampler(seed=42, n_startup_trials=50)` with `N_TRIALS_CMA = 10000` (twice for Config3). Saves `Betas_*_SynthPop_CMAES.npy`.
  - **Comparison:** loads the Optuna `_SynthPop.npy` coefficients and prints side by side:
    - both coefficient sets, with the CMA-ES bounds and a flag for Optuna values outside them or CMA-ES values within 2% of a bound;
    - the fast objective of both sets;
    - the Mesa `calibration_error`, averaged over 5 seeds (`save_results=False`, so the CSV is not overwritten);
    - the global modal shares against the census shares.
  - The relocation scenario still uses the Optuna coefficients.

**How it was built:** a script edited the JSON of the original notebooks cell by cell. It checked that only the cells listed above differ, that the scenario cell matches the original apart from file names, and that every code cell parses.

**How it was checked:** shortened copies of all three notebooks were run end to end in a scratch folder, so no `.npy` / `.csv` was written to the data folder. The copies used 2 Optuna trials per study, 80 CMA-ES trials, 2 scenario steps, and no plot cell.
- All 13,425 agents load. In Config3 every agent has peers (7.51 on average). In every calibration, observed and simulated totals are both 13,425.
- **The fast objective matches the Mesa objective.** On the same coefficients, the Mesa objective (5 seeds) and the fast objective (5 different random draws) agree to within one standard deviation: 0.01640 vs 0.01667 (Config1), 0.00892 vs 0.00886 (Config2), and 0.00925 vs 0.00912 (Config3, step 2). This settles the open caveat of the 2026-12-02 entry for these configurations. One evaluation takes about 3 ms (1 step) or 20 ms (12 steps).
- The comparison cell runs in all three notebooks. Its numbers come from 2 / 80-trial searches and are not meaningful yet.
- **Relocation:**
  - About 1,950 agents are relocated per step: 1,342 home moves plus 671 job changes, which can overlap.
  - Every relocated home is a residential-polygon centroid, and every agent keeps a workplace node.
  - All agents have finite travel times for all four modes. In Configs 2 and 3, the relocated agents' environment variables are also finite.
  - 1,256 of 1,305 new jobs are within the commute distance of the agent's current home. The others belong to agents who moved home after changing job.

**Caveats:**
- The Optuna ranges are the original hand-tuned ones, fitted on the old population. Several of them lie outside the CMA-ES sign/width bounds (flagged in the comparison table), and some parameters may end up at a bound.
- The notebooks have no outputs until they are run. Neither the full Optuna runs (100 trials) nor the full CMA-ES runs (10,000 trials) have been done.

## 2026-12-02

### `SocialInteraction_Relocation_Scenarios_10_20_and_30%_SyntheticPop.ipynb`: faster, better-identified calibration

**Setup (cells 2, 3):** adds `!pip install cmaes` (needed by Optuna's CMA-ES sampler) and `import scipy.sparse as sp`.

**New cell 20, "Calibration parameters and fast (vectorized) objective":**
- **Search space is now defined once** in `PARAM_BOUNDS`, not as hard-coded `trial.suggest_float` ranges:
  - Walk is the reference alternative. Its socio-demographic coefficients β26–β31 are **pinned to 0** (`PINNED`), because they are not identified otherwise. 29 parameters are left free.
  - Sign constraints: travel times (β1, β8, β16, β25) and bike-lane distance (β24) take values in [-1.5, 0]. Transit stop density for transit (β15) and `γ_bike` take values in [0, 1.5].
  - ASCs take values in [-5, 5], and all other betas in [-1, 1].
  - The old narrow ranges around the previous solution are removed.
- `params_to_betas()` turns an Optuna parameter dict into the 35-value betas array, with the pinned values filled in. The array keeps the same order as `PersonAgent.compute_mode_choice`.
- `build_calibration_arrays()` computes once all the inputs the calibration needs:
  - standardized attributes and mode availability;
  - a sparse, row-normalized peer matrix;
  - the DA rows and observed counts, using the same skipping rules as `calibration_error`;
  - a fixed set of random draws (`seed=42`). These are common random numbers, so the objective is deterministic.
- `simulate_choices()` and `fast_calibration_error()` are vectorized NumPy versions of `reset_trial_state()` + 5 × `model_step()` + `calibration_error()`. They use the same 0.2 local + 0.8 global share error.

**Cell 21, Optuna:**
- `objective()` uses `PARAM_BOUNDS` and `fast_calibration_error` instead of `calibration_error` on the Mesa model.
- The sampler is `CmaEsSampler(seed=42, n_startup_trials=50)` instead of `TPESampler(seed=42)`.
- `N_TRIALS = 10000` (was 100), with `n_jobs=1` (was 4). The study is kept in memory.
- A callback prints the best objective every 50 trials. Optuna logging is set to WARNING.

**Cells 22, 23, results:**
- `optimized_betas = params_to_betas(best_params)` replaces the 35-line manual array.
- The final `calibration_error(..., save_results=True)` on the Mesa model is kept. A new line also prints the deterministic objective for comparison.
- The coefficient tables read from `all_params = {**best_params, **PINNED}`, so the walk row shows the pinned zeros.

**Status / caveats:**
- Cells 20 and 21 **have not been run** and have no outputs.
- The outputs still shown in cells 22–27 (best MSE 0.00907, β15 at its bound, non-zero walk coefficients, relocation scenarios) come from the **earlier** TPE / 100-trial run. They are stale. Re-run from cell 20 down, which also regenerates `Betas_HighComplexity_SynthPop.npy` for the scenarios.
- Nobody has checked yet that `fast_calibration_error` gives the same result as `calibration_error` (up to random draws). Compare them on the same betas after the first run.

## 2026-12-01

### `SocialInteraction_Relocation_Scenarios_10_20_and_30%.ipynb`: optimized-coefficient display

**Cell:** "Extract best parameters" (the calibration-results cell that saves `Betas_HighComplexity.npy`).

**Change:** The raw array print (`print("\nOptimized coefficients:")` / `print(optimized_betas)`) is replaced by labelled pandas tables. They follow the layout of `VIRAGE_proto_ActiveTransportation_repast/ComputeUtilityFunctions.ipynb` ("Inspect fitted coefficients" cells):

| Block | Content | Source parameters |
|---|---|---|
| `beta_demo` (DataFrame) | rows = auto, transit, bike, walk; cols = gender, age, educ_highschool, educ_belowbachelor, educ_bachelor+, pop_density | β2–β7, β9–β14, β17–β22, β26–β31 |
| `beta_time` | one own-time coefficient per mode | β1, β8, β16, β25 |
| `beta_bikelane` | bike only | β24 |
| `beta_stopdensity` | bike and transit | β23, β15 |
| `gamma_bike` | peer bike share, bike only | γ_bike |
| `ASC` | auto, transit, bike (ref = walk) | ASC_auto, ASC_transit, ASC_bike |

**Notes:**
- Values are read by name from `study.best_params`, not by position in `optimized_betas`.
- The demo table is printed with `.to_string()` so no columns get truncated.
- Differences from the reference notebook, which come from this model's own specification:
  - Modes are named auto/transit/bike/walk, not car/bus/bike/walk.
  - `beta_demo` has a **walk** row. In this model, walk has its own demographic terms (β26–β31), and walk serves as the reference only for the ASCs.
  - Education is split into three dummy variables (high school / below bachelor / bachelor+), not educ_sec / educ_cegep / educ_bacc.
  - Transit stop density applies to bike and transit (the reference has bike and bus).
  - There is an extra `gamma_bike` block for the social-interaction term (the equivalent of `beta_bikeratio` in the reference).
- What is computed and saved has not changed: `optimized_betas`, the convergence check, `calibration_error`, and `np.save(...Betas_HighComplexity.npy)` are all untouched.
- The display code was checked by running it on the coefficients from the last stored run. The notebook itself has not been re-run.

### Same notebook: restored uncommitted edits lost during the change above

**What happened:** While applying the display change, Claude ran `git checkout --` on the notebook to undo a badly formatted rewrite. This also threw away uncommitted edits the user had saved but not committed. VS Code local history had no copy of the notebook.

**Restored (rebuilt by hand):**
1. The calibration cell is split again in two:
   - an **Optuna optimization** cell: `mse_history`/`beta_history`, `objective()`, `create_study`, `study.optimize`;
   - an **"Extract best parameters"** cell: `best_params` → `optimized_betas`, convergence check, final `calibration_error`, coefficient display, `np.save`.
2. `objective()` is cleaned again: the per-trial print block (`Trial: …`, `MSE: …`, `Betas:` + array) is removed. The `mse_history`/`beta_history` appends and `return mse` are kept.

**How it was checked:**
- The other cells kept from before the checkout (cell 14 `PersonAgent`, `calibration_error`, the two relocation-scenario cells) are byte-identical to the committed version.
- The committed extraction code is identical to the user's split "Extract best parameters" cell (compared against a copy of that cell).
- So the only differences were the split and the objective cleanup.

**Caveats:**
- Both restored cells have **no outputs**. The committed outputs came from an older Optuna run (best MSE 0.00879), and the user's latest outputs (best MSE 0.00874) could not be recovered. Re-run both cells to regenerate them.
- The cleanup of `objective()` was rebuilt from the user's description. If other lines had also been removed, they need to be removed again.

### New notebook: `SocialInteraction_Relocation_Scenarios_10_20_and_30%_SyntheticPop.ipynb`

**What:** A copy of `SocialInteraction_Relocation_Scenarios_10_20_and_30%.ipynb` that uses the synthetic population from `VIRAGE_proto_ActiveTransportation_repast` (run `100_20261127T122358`, in `data/synthetic_population/`) instead of agents created in the notebook. Calibration is done on this population. The original notebook is unchanged.

**Data added to `data/synthetic_population/`** (copied from `VIRAGE_proto_ActiveTransportation_repast/data/`):
- `stops.txt` (GTFS): gives transit stop density that matches the synthetic values exactly.
- `snap_nodes_allmodes.*`: network nodes reachable by all four modes, used to snap new homes and jobs.
- `AOI_DA_data_w_resid.*`: DA residential areas and population (`COL3`), used to draw new homes.

**Agents (cells 5, 13, 14, 16):**
- The agents are loaded from `agents100_*.shp` and `agent2workplace100_*_soc.csv`. These provide attributes, home and job, network nodes, travel times (minutes), `pop_density`, `closest_bikelane` and `stop_density`.
- `create_agents()` and the init-time routing / density steps are replaced by `load_agents()`.
- `n_rep = 100`, the synthetic factor.
- **Gender is flipped** (`1 - gender`). The synthetic files code 1 = male, but the model uses 1 = female.
- `educ` 0/1/2/3 maps to no certificate / high school / below bachelor / bachelor+.
- Peers come from `socnet100_*.csv`, which is directed with 5–10 links per agent. It replaces `initialize_social_network()`.
- Transit time is now a single fastest path on `Edges_transit.shp`, the combined walk + transit network. This is the same as the synthetic `bus_time`, and it replaces the three STM legs.
- `Residential_MTM.shp`, `workplaces.shp` and `STM_MTM.shp` are no longer used.

**Calibration (cells 18–21):**
- The objective and the Optuna search space are unchanged. Targets are still the census DA mode shares.
- Observed DA counts are now the census shares times the number of agents in the DA, so observed and simulated totals are both 13,425.
- A new printout lists the parameters within 2% of a search bound.
- Results are saved to `Betas_HighComplexity_SynthPop.npy` and `DA_calibration_results_SynthPop.csv`, so the original results are not overwritten.

**Relocation (cells 23, 25), aligned with the repast ABM (`abm_ta_soc.py`, branch `wsl_main`):**
- At each step, two independent random subsets are drawn: agents who move home (`relocation_fraction` = 10/20/30%; 30% in the standalone cell) and agents who look for a new job (`change_job_rate` = 5%).
- **Home move:** the number of new homes per DA is a multinomial draw weighted by `COL3`. Each new home is a random point in the DA's residential area. The agent's DA, home node and bike-lane distance are updated. Population density and stop density are recomputed for movers only.
- **Job change:** the agent draws a random job among all synthetic workplaces. It takes the job only if a car path exists and the new car time is ≤ its current car time. Otherwise it keeps its job. As in repast, an agent who also moved in the same step is compared with its car time from before the move.
- Travel times are recomputed for agents who moved or actually changed job.
- Differences from repast:
  - New locations snap to `snap_nodes_allmodes`, not `snap_nodes`.
  - Stop density is also updated for movers, because this model uses it.

**How it was checked:** A shortened copy of the notebook was run (3 Optuna trials, 10% scenario only, 2 steps).
- All 13,425 agents load, and every one has peers.
- Recomputed car / walk / transit / bike times match the synthetic files to within rounding for 50 sampled agents.
- Every accepted job change kept the car time equal or shorter, and agents who rejected the job kept their old one.
- All new homes lie inside their DA's residential area, and all relocated agents have finite travel times.

The full notebook (100 trials, all scenarios) has not been run yet.

**Caveats:**
- The Optuna bounds were tuned on the old population. β1 already reached its bound in the short test, so some ranges may need widening.
- In the short tests, the simulated bike share (0.3–1.1%) was below the observed one (3.0%).
