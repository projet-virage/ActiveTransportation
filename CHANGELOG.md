# Changelog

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
