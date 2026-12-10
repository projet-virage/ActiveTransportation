# Cross platform implementation comparison

In order to compare the three ABM platforms (NetLogo, mesa and repast4py), we want to assert that the three scripts implement the same model. 

- The mesa model was first developed by Navid in Colab, as a pure ABM approach where the calibration is done within the same ABM as the simulation steps. It is now split into three notebooks, one per model configuration (socio-economic / built environment / social interaction): `Configuration{1,2,3}_*.ipynb`. These are the ones compared here. The `_SyntheticPop` copies, which run on the repast synthetic population, are not part of this comparison.
- The NetLogo model (`NetLogo\TransportModeChoice.nlogox`) has been developed by Claude, based on Navid's reference model `SocialInteractionGraph_MostEfficientVersion.ipynb`
- The repast4py model is stored in a separate repo (`VIRAGE_proto_ActiveTransportation_repast`), split over two branches: `main` generates the synthetic population and calibrates the MNL coefficients (notebooks), `wsl_main`, run under WSL, simulates the agents' relocation (one script per configuration).

## Mesa vs. repast4py

*Review date: 2026-12-07 (previous review: 2026-11-12). Files reviewed:*

| Configuration | Mesa notebook | repast4py ABM script | repast4py coefficients |
|---|---|---|---|
| 1. Socio-economic | [Configuration1_SocioEconomic.ipynb](Configuration1_SocioEconomic.ipynb) | `abm_ta.py` | `UC_mode_choice_model100_20261127T122358.pt` |
| 2. Built environment | [Configuration2_EnvBuilt.ipynb](Configuration2_EnvBuilt.ipynb) | `abm_ta_env2.py` | `UCenv_mode_choice_model100_20261127T122358.pt` |
| 3. Social interaction | [Configuration3_SocialInteraction.ipynb](Configuration3_SocialInteraction.ipynb) | `abm_ta_soc.py` | `UCsoc_mode_choice_model100_20261127T122358.pt` |

- **Mesa**: the three notebooks on branch `main` (commit `7148bcb`), with their saved outputs (run on 2026-12-02). Population, network nodes, social network, coefficients and simulation are all built in the same notebook, from the files in [data/Transportation_UrbanHealth](data/Transportation_UrbanHealth).
- **repast4py, data preparation and calibration**: [GeneratePop.ipynb](../VIRAGE_proto_ActiveTransportation_repast/GeneratePop.ipynb) (population, workplaces, linkage) and [ComputeUtilityFunctions.ipynb](../VIRAGE_proto_ActiveTransportation_repast/ComputeUtilityFunctions.ipynb) (routing, environmental variables, social network, PyTorch calibration), branch `main` (`f76611d`, which includes the stop density fix).
- **repast4py, ABM**: `\\wsl.localhost\Ubuntu\home\benoit\abm_ta`, branch `wsl_main` (`efc1dd7`), run with `abm_ta_navid.yaml` (5 ticks, `moving_rate: 0.1`, `change_job_rate: 0.05`). Results: `output/abm_ta/navid_counts{,_env2,_soc}.csv` and `navid_agents{,_env2,_soc}.csv` (runs of 2026-12-07, 14:15–14:29). `abm_ta_env.py` (agents split across ranks by location) is not used. `abm_ta_env2.py` is used instead: it spreads agents across ranks like `abm_ta_soc.py` does and computes density from all ranks' agents.
- **repast data**: synthetic population run `100_20261127T122358` (1 agent = 100 persons, 13,425 agents).
- **Shared files**: the network (`Nodes`, `Edges_{car,walk,bike,transit}`; Mesa's `Edges_transit` is repast's `edges_transit_walk`) and `VQ_bikelanes.shp` are byte-identical on both platforms. Everything else is produced separately.

### What changed since the 2026-11-12 review

- **Mesa**:
  - The single notebook is now three notebooks, one per configuration.
  - Modes are drawn at random from the MNL probabilities (no more `argmax`).
  - Travel times are standardized per mode, and the statistics are no longer recomputed after relocation.
  - Walk is a proper reference (time only). Education replaces income, stop density is added, and the age × time and income × time interactions are gone. The utility structure is now the same as in repast.
- **repast**: the fixes are merged into `main` / `wsl_main`:
  - no more NaN travel times;
  - `ratio_bike_sn` is read instead of `ratio_bike`;
  - education variables are added;
  - stop density is added, not scaled by the factor;
  - the density of movers is in pers/km².
- **Scenario**: repast now runs Navid's rates and duration: 5 ticks, 10% home moves and 5% job changes per tick. A job change is now always accepted (the old "closer by car" rule is kept as `move_agent_new_job_old`, unused). `abm_ta.py` draws new homes from the island residential layer, like env2 and soc.

### Summary

The two platforms now share the network, the utility structure (22, 28 and 29 parameters in configurations 1, 2 and 3), random choice draws, the relocation rates and the number of steps. **They still differ in the population, the coefficients, the relocation rules and how the variables are updated.** The scenario results differ a lot:

- **Mesa**: after 5 steps with relocation, transit share falls by 7–9 pp in all three configurations and walk share rises by 5–15 pp.
- **repast**: shares stay within about 2 pp of their initial values. Car share falls slightly (−0.4 to −1.2 pp) and transit share rises slightly (+0.2 to +1.7 pp), the opposite direction of Mesa's transit drop.

This gap cannot be attributed to the platform yet. The differences most likely to explain it, in order:

1. **Population**: Mesa builds its own agents (12,372 commuters, 1 agent = 50 persons), with about 4 agents per DA. Its rounding rules distort the census: 54% of agents have no diploma (census: 15%) and 84% have a commute under 30 min (census: 55%). repast draws 13,425 agents aged 15–64 at random from the DA distributions.
2. **Relocation rules**:
   - Mesa draws new homes uniformly among residential polygons, and new jobs within the agent's commute distance.
   - repast draws new homes in proportion to DA population, and new jobs anywhere among the synthetic workplaces.
   - Both always accept the new job.
3. **Coefficients and calibration targets**:
   - Mesa calibrates to census counts rounded per DA, which halves the bike share (1.3% vs. 2.8%). It uses Optuna TPE on simulated choices.
   - repast fits expected probabilities by gradient descent.
4. **Standardization**: repast standardizes every variable with training-zone statistics. Mesa standardizes times, age and the environmental variables, with all-agent statistics.
5. **Updates after a move and peer shares**: Mesa recomputes population density for all agents, repast only for movers. Mesa updates peer shares synchronously over 12 monthly sub-steps, repast sequentially once per tick.

### Side-by-side comparison

#### Software architecture

| | Mesa | repast4py |
|---|---|---|
| Execution | Single process, notebook (Colab) | MPI (`mpirun -n N`). Agents spread across ranks by index (env2, simple) or by social network partition (soc, ghost synchronization) |
| Agents | `PersonAgent(mesa.Agent)` in a Python list. Mesa scheduler not used | `Commuter(core.Agent)` in a `SharedContext`. soc: social network loaded as a `SharedDirectedNetwork` projection |
| Pipeline | Each notebook builds the population, routes, builds the social network (Config3), calibrates (Optuna), runs the scenario | Preparation and calibration done offline in 2 notebooks. The ABM only loads files (`agents*.shp`, `workplaces_*.shp`, `agent2workplace*_{smpl,env,soc}.csv`, `socnet*.csv`, `UC*_mode_choice_model*.pt`) |
| Scheduling | Manual loop: 5 baseline steps, then 5 relocation steps (Config3: each step = 12 monthly sub-steps) | `schedule_repeating_event(1, 1, step)`, `stop_at: 5.5` (ticks 1–5; agents logged at every tick) |
| Routing | `osmnx.routing.shortest_path` + `nx.path_weight`, batched, with a cache. Initial routing: about 7 min | `nx.shortest_path_length`, agent by agent, inside each agent's `step()` |
| Outputs | Counts, shares per step, transition matrix baseline vs. relocation | Mode counts per tick (`ReducingDataSet`, summed across ranks) + agent logs |
| Random seeds | `random` and `np.random` seeded with 42 | `repast4py.random.init(123)`, **but** `sample_agent_modes` uses `np.random.default_rng()` with no seed, so mode draws cannot be reproduced |

#### Synthetic population

| | Mesa | repast4py |
|---|---|---|
| Study area | `DA_MTL_MTM.shp` (Montréal island), 3,212 DAs with census data | `AOI_DA_data.shp` filtered on Montréal |
| Census source | `Census2021_EducationIncluded.csv` (mode, commute time, sex, education) | `AOI_DA_data.shp` (Census 2021 via pycancensus) |
| Scaling | 1 agent = 50 persons (`n_rep=50`): **12,372 agents**, 3.85 per DA on average | 1 agent = 100 persons (`factor=100`): **13,425 agents** |
| Agents per DA | Commuters: Σ round(Car, Transit, Bike, Walk / 50) | 15–64 population: round((M15–64 + F15–64) / 100) |
| Gender | Male count = round(male share × n); coded 1 = female | Drawn from the DA's joint age × sex distribution; coded 1 = male. No effect on fit (the sign of the coefficient flips) |
| Age | Uniform 15–64, independent of the DA | Drawn from the DA's 5-year age groups (15–64), plus uniform jitter of 0–4 |
| Education (4 classes) | floor(share × n) for the 3 diploma classes, remainder to "no diploma". With ~4 agents per DA, most floors are 0: **54% no diploma** (census 15%), 7% high school (19%), 17% below bachelor (29%), 22% bachelor+ (37%) | Random draw from the DA distribution (15+ in private households) |
| Income | Not used | Household income class (only used for the social network) |
| Home location | Centroid of a random residential polygon intersecting the DA (`Residential_MTM.shp`, 64,425 polygons, median area 600 m²). The centroid can fall outside the DA | Random point inside residential land (CMM 2020) ∩ DA |
| Workplaces | `workplaces.shp` (1,303,891 points, REQ fields) | REQ businesses geocoded by postal code (DMTI), one point per job |
| Commute class | floor(share × n) for 30–45, 45–60 and >60 min, remainder to <30 min (<15 and 15–30 merged): **84% under 30 min** (census 55%) | 5 classes, from the DA distribution |
| Agent ↔ workplace link | <30 min → 4 km, 30–45 → 8 km, 45–60 → 13 km, >60 → 18 km. Workplace drawn uniformly **within a disc** of that radius around home. **Not exclusive** | <15 → 0–4 km, 15–30 → 4–8, 30–45 → 8–13, 45–60 → 13–18, >60 → >18 km. Workplace drawn **within a ring** measured from the DA polygon, without replacement (**exclusive**) |
| Network nodes | Nearest node of the walk network, for homes, workplaces and STM stops | Nearest node of `snap_nodes_allmodes.shp` (nodes reachable by all modes) |

The commute rules add up. Mesa puts more agents in the short class, maps "15–30 min" to 0–4 km instead of 4–8 km, and draws in a disc rather than a ring. Mesa commutes are therefore shorter at the start.

#### Travel times and environmental variables

| | Mesa | repast4py |
|---|---|---|
| Car / walk / bike | Shortest `trv_time` path home → work, same networks | Same |
| Transit | **3 legs**: walk home → STM stop nearest to the home node (Euclidean KDTree), then stop → stop on the transit + walk network, then walk stop → work | **One** shortest path on the transit + walk network |
| No path found | Mode unavailable (U = −∞). If no mode is available, uniform random mode | Penalty time: 3 × 99th percentile in calibration, mean + 3σ in the ABM |
| Pop. density | Agents within 1 km × 50 / π, pers/km², ego included | Agents within 1 km × 100 / π, pers/km², ego included |
| Stop density | `STM_MTM.shp` (8,643 STM stops) within 1 km / π | GTFS `stops.txt` (9,188 rows) within 1 km / π |
| Distance to bike lane | Nearest feature of `VQ_bikelanes.shp` from home | Same layer |

#### Social network (Config3)

| | Mesa | repast4py |
|---|---|---|
| Candidates | Agents within 1 km of ego's home **(home–home)** or of ego's work **(work–work)** | home–home, work–work **and home–work**, within 1 km |
| Similarity | Gower distance on **age, gender, education** | Gower distance on **age, gender, income** |
| Tie selection | N ~ U{5..10}; pool = the 2N most similar; **N drawn at random from the pool** | N ~ U{5..10}; **the N most similar** |
| Size | 0 agents without peers | 100,802 ties, 5 to 10 per agent (mean 7.51) |
| Dynamics | Static, built once; not updated after moves | Static (`socnet100_*.csv`); not updated after moves |

[Common_playground.md](../VIRAGE_proto_ActiveTransportation_repast/Common_playground.md) specifies education in the Gower distance, as in Mesa.

#### Utility function

Walk is the reference on both platforms (no ASC, time term only). Each mode gets its own time coefficient, including walk.

| Configuration | Terms (car, transit, bike) | Bike only | Transit only | Parameters |
|---|---|---|---|---|
| 1 | ASC, time, age, gender, 3 education dummies | | | 22 |
| 2 | + population density | + stop density, distance to bike lane | + stop density | 28 |
| 3 | same as 2 | + peers' bike share | | 29 |

This is the same on both platforms. What still differs is how the variables are standardized:

| | Mesa | repast4py |
|---|---|---|
| Standardized variables | Times (each mode separately), age, pop. density, stop density, distance to bike lane | All of them: gender, age, education dummies, pop. density, times (each mode separately), stop density, distance to bike lane, peers' bike share |
| Not standardized | Gender (0/1), education dummies, peers' bike share | — |
| Statistics | Mean/std over all 12,372 agents, computed once at start | Mean/std over the training zones (80% of DAs), stored in the `.pt` file |

Because of the standardization, the coefficients of the two platforms cannot be swapped without converting them.

#### Calibration

| | Mesa | repast4py |
|---|---|---|
| Where | Inside each notebook, on the Mesa model | Offline, PyTorch, on a vectorized MNL (no ABM) |
| Optimizer | Optuna TPE, 100 trials (Config3: 30 for step 1, 100 for step 2), narrow hand-tuned ranges | Adam, 2,000 steps, StepLR, L2 penalty (1e-3) on demographic and time coefficients |
| Quantity fitted | Counts of **simulated random choices**: 1 step (Config1, Config2, Config3 step 1); 12 monthly steps with peers (Config3 step 2). Each trial uses new random draws, so the objective is noisy | **Expected probabilities** summed per DA |
| Loss | 0.2 × agent-weighted mean of per-DA share MSE + 0.8 × global share MSE | Zone-level multinomial NLL weighted by census counts |
| Targets | **round(census count / 50)** per mode and DA | Census commuter counts per mode and DA |
| Validation | None (fit on all DAs) | 80/20 split by DA; checkpoint with the best validation loss is kept |
| Peer share used (Config3) | Produced by the model itself during the 12 steps, synchronous | `ratio_bike_sn`: one random draw of modes from the **environmental** model, applied to the social network, then held fixed |

Rounding to 1 agent = 50 persons per DA removes most bike and walk commuters from small DAs. Mesa's targets are therefore biased:

| | Car | Transit | Bike | Walk |
|---|---|---|---|---|
| Census, all Montréal DAs (`Census2021_EducationIncluded.csv`) | 60.8% | 27.3% | 2.8% | 9.1% |
| Mesa targets (rounded counts) | 63.9% | 28.2% | 1.3% | 6.6% |
| Mesa fit, Config1 | 66.1% | 27.1% | 0.9% | 5.9% |
| Mesa fit, Config2 | 65.2% | 26.6% | 0.7% | 7.6% |
| Mesa fit, Config3 (step 1 / step 2) | 65.2 / 66.2% | 26.9 / 27.4% | 0.8 / 0.9% | 7.2 / 5.4% |
| repast census target (its agents) | 59.4% | 27.6% | 3.0% | 10.0% |
| repast initial modes, Config1 / 2 / 3 (one draw, all agents) | 61.3 / 59.9 / 59.0% | 26.4 / 27.3 / 28.4% | 2.8 / 3.2 / 3.0% | 9.5 / 9.6 / 9.7% |

The two platforms start from different bike shares: under 1% in Mesa, about 3% in repast.

#### Choice rule and update scheme

| | Mesa | repast4py |
|---|---|---|
| Choice | Random categorical draw from the MNL probabilities, every step | Same, every tick |
| Initial modes | None: the first step (Config3: the first month) runs without peers | Modes saved by the calibration notebook (one draw from the configuration's model). Only used by the soc model, for the peer shares at tick 1 |
| Peer share update | **Synchronous**: every agent chooses, then all peer shares are updated (`fast_peer_share`) | **Sequential**: each agent recomputes its share from its neighbours' current modes just before choosing. Neighbours that already acted this tick give their new mode; ghosts on other ranks give the mode from the last synchronization |
| Coefficients (Config3) | Step-1 coefficients (no peers) for the first month, then step-2 coefficients | One set (`UCsoc`) |

#### Simulation scenario

| | Mesa | repast4py (`abm_ta_navid.yaml`) |
|---|---|---|
| Time | Baseline: 5 steps without relocation. Scenario: 5 steps with relocation at each step, starting again from the initial homes and jobs. Config3: each step is a year of 12 monthly sub-steps, relocation once per year | 5 ticks, relocation at every tick, before the mode choice. No baseline run: the initial modes (above) are the reference |
| Home moves | 10% of agents per step. New home = centroid of a residential polygon drawn **uniformly among the 64,425 polygons** (not population-weighted). Job unchanged | 10% of agents per tick. Number of movers per DA ∝ DA population (multinomial), random point in the DA's residential area (`AOI_DA_data_w_resid.shp`: 3,221 Montréal DAs, residential land only), in all three scripts. Job unchanged |
| Job changes | 5% of agents per step (independent of movers). New job drawn uniformly among the `workplaces.shp` points **within the agent's commute distance** of its current home. Always accepted | 5% of agents per tick. New job drawn uniformly among **all** synthetic workplaces, whatever the distance. Always accepted. After 5 ticks, 22% of agents have a new job |
| Updates after a move | Travel times of relocated agents. Config2/3: pop. density of **all** agents, stop density of relocated agents, bike-lane distance of movers. **`DA_ID` is not updated** | Travel times of movers and switchers. env2/soc: bike-lane distance, stop density and pop. density of **movers only**. `dauid` updated |
| Standardization statistics | Fixed (computed at start) | Fixed (from the `.pt` file) |

Results at the last step (Mesa: relocation run vs. baseline run, step 5; repast: tick 5 vs. initial modes):

| | Car | Transit | Bike | Walk |
|---|---|---|---|---|
| Mesa Config1 | 66.6 → 71.3% (+4.7 pp) | 26.7 → 17.5% (−9.2 pp) | 0.9 → 0.8% | 5.8 → 10.5% (+4.8 pp) |
| Mesa Config2 | 65.4 → 56.9% (−8.6 pp) | 26.6 → 19.4% (−7.2 pp) | 0.8 → 1.9% | 7.2 → 21.8% (+14.6 pp) |
| Mesa Config3 | 66.1 → 66.4% (+0.2 pp) | 27.6 → 19.7% (−7.9 pp) | 0.8 → 2.7% | 5.5 → 11.3% (+5.8 pp) |
| repast Config1 (`abm_ta.py`) | 61.3 → 60.2% (−1.1 pp) | 26.4 → 28.1% (+1.7 pp) | 2.8 → 2.8% | 9.5 → 8.9% |
| repast Config2 (`abm_ta_env2.py`) | 59.9 → 58.6% (−1.2 pp) | 27.3 → 28.4% (+1.1 pp) | 3.2 → 3.3% | 9.6 → 9.7% |
| repast Config3 (`abm_ta_soc.py`) | 59.0 → 58.6% (−0.4 pp) | 28.4 → 28.5% (+0.2 pp) | 3.0 → 3.2% | 9.7 → 9.7% |

- In Mesa, the transit and walk shifts grow at almost every step: this is a trend, not noise. Over the 5 steps, 55% of agents are relocated at least once.
- In repast, car share varies over a 0.7–1.9 pp range across ticks 1–5, so these changes are at the noise level. Part of the shift is already there at tick 1.

Both platforms keep the job when the home moves, so movers' commutes get longer. In repast, new jobs are drawn anywhere, so job changers' commutes get longer too. In the repast agent logs at tick 5, 40% of agents have moved:

- Movers who kept their job: median car time 11.3 → 13.6 min, transit 29.1 → 34.8 min.
- Job changers who did not move: car time 10.9 → 12.8 min.
- All agents: car time 11.2 → 12.4 min, transit 29.3 → 31.8 min.

Yet the shares barely move. The relocation draws are seeded, so moves and travel times are identical in `abm_ta.py` and `abm_ta_env2.py`. Mesa does not log travel times after relocation.

### Issues found in each implementation

These are not cross-platform differences, but they affect the comparison and should be fixed or documented before running the comparison.

**Mesa**

- **Rounding with ~4 agents per DA.** The `floor()` allocation of education and commute classes sends most agents to the remainder class: 54% have no diploma (census 15%) and 84% commute under 30 min (census 55%). The calibration targets, round(count / 50) per DA, lower bike to 1.3% (census 2.8%) and walk to 6.6% (9.1%). A random draw from the DA distribution, or allocation over all DAs at once, would avoid both biases.
- **Large drift after relocation, not explained.** Transit falls by 7–9 pp and walk rises by 5–15 pp. More walking is unexpected when commutes get longer. Possible causes to check:
  - New homes are drawn uniformly among residential polygons anywhere on the island, while initial commutes are short (mostly ≤ 4 km, see above). Commutes may therefore lengthen much more than in repast.
  - Each time is standardized by its own mode's std. With the fitted coefficients (Config1: −0.89 per std of car time, −0.55 per std of walk time), a longer trip may lower the car and transit utilities more than the walk utility.
  - The 3-leg transit routing picks the nearest stop, so a new home far from a useful line makes transit very slow.

  Logging mean travel times before and after relocation would tell these apart.
- **Calibration quality.** TPE with 100 trials on a noisy objective, inside narrow hand-tuned ranges, underpredicts bike even against the biased targets (0.7–0.9% vs. 1.3%).
- **Wrong sign in Config3 step 1**: the search range of β24 (distance to bike lane) is [0.60, 1.10], so being further from a bike lane *increases* the bike utility (fitted value +1.06). In step 2 and in Config2 the range is [−1.10, −0.60].
- **`DA_ID` is not updated** for relocated agents, so DA-level outputs after relocation are wrong.
- If no workplace lies within the commute distance, the agent has no workplace node, all its times are NaN and it picks a uniformly random mode.

**repast4py**

- **Unseeded mode draws** (`rng=None` in `sample_agent_modes`).
- **Density update only for movers**: agents near a mover's old or new home keep stale densities.
- **Calibrated peer coefficient**: it is fitted on peer shares from a single draw of the environmental model, not on a share that has converged under the social model.
- **Inconsistent penalty for missing paths**: 3 × 99th percentile in calibration vs. mean + 3σ in the ABM. No NaN in the current data, so this only matters for new paths after a move.
- `abm_ta_env2.py` reads its initial data from the `_soc` file.
- The Gower distance uses income; [Common_playground.md](../VIRAGE_proto_ActiveTransportation_repast/Common_playground.md) says education.
- The docstrings say gender is male = 0; the data uses male = 1.

### Suggestions for a fair comparison

The comparison paper is about platforms, so the two implementations should be identical up to platform-specific mechanics. Rates, number of steps, utility structure, random draws and the network are now aligned. What remains:

1. **Use the same population.** The `_SyntheticPop` notebooks already run Mesa on the repast agents, workplaces, links, nodes, travel times, environmental variables and social network. Otherwise, fix the Mesa rounding (education, commute class, targets).
2. **Use the same coefficients on both platforms.** For example, load the repast `.pt` coefficients and standardization statistics into Mesa (or the reverse), and keep calibration out of the timed simulation.
3. **Agree on the relocation rules**:
   - how new homes are drawn: population-weighted points in residential areas, or uniform polygon centroids;
   - which workplace layer;
   - the job rule: a workplace within the agent's commute distance (Mesa), or any workplace (repast);
   - the reference: a baseline run (Mesa) or the initial state (repast).
4. **Agree on one standardization** (which variables, and which statistics), stored with the coefficients.
5. **Agree on the updates after a move**: density of all agents or of movers only, `DA_ID` update.
6. **Agree on one update scheme for peer shares** (synchronous or sequential), one time step for the social configuration (Mesa's 12 sub-steps), and one set of coefficients. Synchronous is easier to reproduce across platforms and with MPI.
7. **Seed every random generator** and compare distributions over replications rather than single runs.

## Simulation results

We ran several simulations with different test setups:

- Navid's ABM setup, agent population generated within ABM, 3 configurations (SES / SES + env / SES + env + soc), calibration with Optuna-TPE over 100 iterations
- Navid's simulation setup, synthetic population from repast, 3 configurations (SES / SES + env / SES + env + soc), calibration with Optuna-TPE over 100 iterations
- Navid's simulation setup, synthetic population from repast, 3 configurations (SES / SES + env / SES + env + soc), calibration with vectorized Optuna-CMA-ES over 10000 iterations
- Repast4py simulation (MPi over 8 cores), synthetic population, separate ML calibration step, 3 configurations (SES / SES + env / SES + env + soc)

### SES only

#### Navid's ABM | calibration: 100 iterations with Optuna-TPE

See [Configuration1_SocioEconomic.ipynb](Configuration1_SocioEconomic.ipynb)

![alt text](img/cfg1_navid.png)

#### Navid's simulation | sythetic pop | calibration: 100 iterations with Optuna-TPE

See [Configuration1_SocioEconomic_SyntheticPop.ipynb](Configuration1_SocioEconomic_SyntheticPop.ipynb)

![alt text](img/cfg1_synpop_tpe.png)

#### Navid's simulation | sythetic pop | calibration: 10000 iterations with vectorized Optuna-CMA-ES

See [Configuration1_SocioEconomic_SyntheticPop.ipynb](Configuration1_SocioEconomic_SyntheticPop.ipynb)

![alt text](img/cfg1_synpop_cmaes.png)

#### repast4py | synthetic pop | ML calibration

See [population generation](https://github.com/projet-virage/ActiveTransportation_prototype_repast/blob/main/GeneratePop.ipynb), [calibration](https://github.com/projet-virage/ActiveTransportation_prototype_repast/blob/main/ComputeUtilityFunctions.ipynb) and simulation ([abm_ta.py](https://github.com/projet-virage/ActiveTransportation_prototype_repast/blob/wsl_main/abm_ta.py))

![alt text](img/cfg1_repast.png)

### SES + env

#### Navid's ABM | calibration: 100 iterations with Optuna-TPE

See [Configuration2_EnvBuilt.ipynb](Configuration2_EnvBuilt.ipynb)

![alt text](img/cfg2_navid.png)

#### Navid's simulation | sythetic pop | calibration: 100 iterations with Optuna-TPE

See [Configuration2_SocioEconomic_SyntheticPop.ipynb](Configuration2_SocioEconomic_SyntheticPop.ipynb)

![alt text](img/cfg2_synpop_tpe.png)

#### Navid's simulation | sythetic pop | calibration: 10000 iterations with vectorized Optuna-CMA-ES

See [Configuration2_SocioEconomic_SyntheticPop.ipynb](Configuration2_SocioEconomic_SyntheticPop.ipynb)

![alt text](img/cfg2_synpop_cmaes.png)

#### repast4py | synthetic pop | ML calibration

See [population generation](https://github.com/projet-virage/ActiveTransportation_prototype_repast/blob/main/GeneratePop.ipynb), [calibration](https://github.com/projet-virage/ActiveTransportation_prototype_repast/blob/main/ComputeUtilityFunctions.ipynb) and simulation ([abm_ta_env2.py](https://github.com/projet-virage/ActiveTransportation_prototype_repast/blob/wsl_main/abm_ta_env2.py))

![alt text](img/cfg2_repast.png)

### SES + env + soc

#### Navid's ABM | calibration: 100 iterations with Optuna-TPE

See [Configuration3_SocialInteraction.ipynb](Configuration3_SocialInteraction.ipynb)

![alt text](img/cfg3_navid.png)

#### Navid's simulation | sythetic pop | calibration: 100 iterations with Optuna-TPE

See [Configuration3_SocioEconomic_SyntheticPop.ipynb](Configuration3_SocioEconomic_SyntheticPop.ipynb)

![alt text](img/cfg3_synpop_tpe.png)

#### Navid's simulation | sythetic pop | calibration: 10000 iterations with vectorized Optuna-CMA-ES

See [Configuration3_SocioEconomic_SyntheticPop.ipynb](Configuration3_SocioEconomic_SyntheticPop.ipynb)

![alt text](img/cfg3_synpop_cmaes.png)

#### repast4py | synthetic pop | ML calibration

See [population generation](https://github.com/projet-virage/ActiveTransportation_prototype_repast/blob/main/GeneratePop.ipynb), [calibration](https://github.com/projet-virage/ActiveTransportation_prototype_repast/blob/main/ComputeUtilityFunctions.ipynb) and simulation ([abm_ta_soc.py](https://github.com/projet-virage/ActiveTransportation_prototype_repast/blob/wsl_main/abm_ta_soc.py))

![alt text](img/cfg3_repast.png)

