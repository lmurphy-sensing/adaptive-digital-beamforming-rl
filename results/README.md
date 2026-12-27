# Simulation results

Run `python src/verify_results.py` from the project directory to check the main comparisons using the archived CSVs. The script uses only the Python standard library. Running the training scripts creates separate radar_results/ and study_results/ directories in the current working directory.

## Radar baseline

Seed 42, 300 episodes. training.csv logs training episodes, validation.csv summarizes 16 fixed trajectories at each checkpoint, and test.csv records one row per policy and test trajectory. Here seed identifies the trajectory.

## Mutation study

Ten training seeds, 100 episodes each. learning.csv logs monitoring scores. selection.csv records the parent (candidate 0) and 12 variants per seed on eight validation paths. In test.csv, seed identifies the training run, -1 denotes a reference policy, and trajectory identifies the path. Unselected denotes the first variant. Selected denotes the winner among all 13 candidates.

Both experiments use the same 64 test trajectories. Scores average measurements in dB. Compare mutation against its own parent within each seed. Training budgets and seeds differ between experiments.
