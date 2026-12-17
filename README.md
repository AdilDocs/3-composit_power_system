#DCL-RA source code

This folder has the code, input data and raw results for the paper "Duality-Certified Learning for Fast and Exact Composite Power System Reliability Assessment".

#Setup

1- Use Python 3.11 or newer (we tested on 3.13), then run `pip install -r requirements.txt`. No GPU is needed; everything runs on the CPU in double precision.

2- The three test networks (IEEE RTS-79, IEEE 118 and IEEE 300 bus) are the PGLib-OPF case files in `data/`, taken from https://github.com/power-grid-lib/pglib-opf. The congested RTS-79-C case is built from RTS-79 in the code by scaling all line ratings to 70%. The hourly load comes from the RTS-GMLC day-ahead load in `data/load_da.csv`, and `data/hourly_profile_lf614.npy` is that profile reshaped to the RTS-79 load factor of 0.614. `python3 data/make_profile.py` rebuilds the `.npy` from the CSV, so nothing else has to be downloaded.

3- Run every script from `dclra/exp/`. Raw outputs, trained networks and the cached LP ground truth go to `dclra/exp/out/`, and figures and tables go to `dclra/exp/figs/`.

4- `python3 smoke_test.py` is a one-minute check. It trains a small network on RTS-79-C, evaluates 2,000 states, and confirms that the lower bound, the LP curtailment and the upper bound are in the right order for every state. It should end with "bound violations: 0" and "OK".

#Quick check without re-running anything

1- The `results_paper/` folder already holds the raw JSON outputs behind every table and figure in the paper.

2- From `dclra/exp/`, copy them into place with `cp ../../results_paper/*.json out/`.

3- `python3 figs.py` then redraws Figs. 2 to 9 (PDF and PNG) into `figs/` and writes Tables I to VIII into `figs/tables.md`, in a few seconds.

4- Table IX can be read directly from `results_paper/cis_*.json`.

5- The trained networks and the LP caches are not included because they are large, so anything that needs a network has to be run as below.

#Running the experiments

1- `python3 run_all.py e1:rts e1:rts_c e1:118 e1:300`: the main comparison of DCL-RA with the six baselines on the four systems (100,000 states for the RTS systems, 50,000 for IEEE 118 and 20,000 for IEEE 300). Each distinct state is first solved once with HiGHS to get the exact curtailment, and that ground truth is cached in `out/gt_*.npz`. It also trains and saves the DCL-RA networks `out/net_*_s0.pt`. It takes about 1.5 hours on four cores, most of it for the LP ground truth and the supervised baselines.

2- `python3 run_all.py e3`: ablation on RTS-79-C (no primal head, nominal-only training, no hinge term, small network, fixed multipliers). About 2 minutes once E1 has run.

3- `python3 run_all.py e4`: training budget of DCL-RA against the number of OPF labels of the supervised DNN (RTS-79-C). About 10 minutes.

4- `python3 run_all.py e5`: EENS tolerance sweep on IEEE 118. About 2 minutes.

5- `python3 run_all.py e6`: IEEE 118 models applied without retraining to load growth, tripled outage rates, derated lines and severe N-k conditions. About 12 minutes, mostly for the new LP ground truth.

6- `python3 run_all.py e7`: LOLP estimate and confidence interval against computing time on RTS-79-C. About 1 minute.

7- `python3 run_all.py e8`: five training seeds on RTS-79-C and three on IEEE 118, for DCL-RA and the DNN. About 20 minutes.

8- `python3 run_all.py e10`: learned nodal prices against the LP prices for 300 failure states of IEEE 118. A few minutes.

9- `python3 e1_300_long.py`: IEEE 300 retrained for 3,000 steps instead of 1,000 (the 12,409 against 12,553 LPs in Section V-B). About 30 minutes.

10- `python3 cis.py rts rts_c 118 300`: cross-entropy importance sampling with LPs and with DCL-RA, and the time to reach a 5% coefficient of variation. It needs the E1 networks. About 25 minutes for the four systems.

11- `python3 run_all.py` with no arguments runs steps 1 to 8 in order (about 2.5 hours). Each stage is skipped if its JSON file already exists in `out/`, so a stopped run can simply be started again.

#Which script makes which figure and table

1- Fig. 1 (framework diagram) is drawn in TikZ inside the LaTeX file, so no code makes it.

2- Fig. 2, learned bounds against the exact curtailment: `run_all.py` E1 then `figs.py`, which writes `fig_validity`.

3- Fig. 3, online computing time: `run_all.py` E1 then `figs.py`, which writes `fig_time`.

4- Fig. 4, LPs against training steps and DNN error against OPF labels: `run_all.py e4` then `figs.py`, which writes `fig_budget`.

5- Fig. 5, robustness over seeds: `run_all.py e8` then `figs.py`, which writes `fig_seeds`.

6- Fig. 6, convergence: `run_all.py e7` then `figs.py`, which writes `fig_convergence`.

7- Fig. 7, learned against LP nodal prices: `run_all.py e10` then `figs.py`, which writes `fig_prices`.

8- Fig. 8, time per state against system size: `run_all.py` E1 then `figs.py`, which writes `fig_scaling`.

9- Fig. 9, bound gap during training: `run_all.py` E1 then `figs.py`, which writes `fig_training`.

10- Table I, test systems and reference indices, and Table III, main comparison: `run_all.py` E1 then `figs.py` (`tables.md`).

11- Table II, settings and hyperparameters: `figs.py` (`tables.md`). The values themselves are set in `lib.py` and in `MAIN` of `run_all.py`.

12- Table IV, ablation: `run_all.py e3` then `figs.py`.

13- Table V, EENS tolerance: `run_all.py e5` then `figs.py`.

14- Table VI, unseen conditions: `run_all.py e6` then `figs.py`.

15- Table VII, random seeds: `run_all.py e8` then `figs.py`.

16- Table VIII, computational breakdown: `run_all.py` E1 then `figs.py`.

17- Table IX, combination with CE-IS: `cis.py` (`out/cis_*.json`).

#Notes

1- The method itself is in `dclra/`. `case.py` reads the PGLib case files and sets the outage data. `core.py` holds the system model: state sampling, islands, the PTDF of each topology (computed once and cached) and the curtailment LP in B-theta form solved by HiGHS. `dclra.py` has the network and its output heads (Eq. 8), the dual lower bound (Eqs. 4, 5 and 9), the exact lambda* of Proposition 1, the island balance and gauge step (Eq. 10), the zero-shedding certificate, the certification rule (Eq. 12) and the EENS bracketing (Eq. 13). `exp/lib.py` has the label-free training loss (Eq. 14), the LP ground truth, the multiplier-reuse baseline and the DNN and CNN baselines.

2- The exact lambda* of Proposition 1 is used only in the CE-IS study of Table IX. `cis.py` switches it on by itself, and all other experiments use the predicted lambda directly, as stated in Section III-B. To use it everywhere, set `DCLRA_POLISH=1` before running. The bounds stay valid either way, because any multipliers give a valid lower bound.

3- Every method is charged the mean LP time measured on that system for each LP it needs, so online times are comparable between methods.

4- The sampling uses fixed seeds, so the sampled states and the LP ground truth reproduce exactly. Network training is also seeded, but the last digits of PyTorch training can differ between machines, so LP counts may differ slightly from the paper. The LOLP stays exact in every case. CPU times depend on the machine. The times in the paper were measured on a 4-core cloud CPU without a GPU.

5- The outage data for IEEE 118 and 300 are assumed (RTS-79 size-class rates for units, 0.40 failures/yr and 11 h for lines, 0.02 failures/yr and 768 h for transformers), as stated in the paper.

6- `figs.py` also writes one extra figure that the paper does not use, `fig_eps`.
