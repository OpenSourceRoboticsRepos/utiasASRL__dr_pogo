# CLAUDE.md

Guidance for working in this repository.

## What it is

Dr-PoGO (ICRA 2026, arXiv 2605.04806): 2D SLAM with one spinning FMCW radar and a yaw gyroscope. Direct radar odometry (DRO)
builds a local map per scan; RaPlace proposes loop closures between local maps; SIFT + RANSAC (coarse) and direct
cross-correlation (fine) register them; a pose graph (Ceres) gives the trajectory. No neural network: torch is only used for
arrays on the GPU.

- Branch `main`: ROS 2 package `dr_pogo` for online use (nodes `boreas_player`, `dro_node`, `raplace_node`,
  `registration_node`, `pogo_node`).
- Branch `offline`: the standalone scripts that produced the numbers of the paper. The Docker demo uses this branch
  (commit 8655e0f).

## Build and run (main, ROS 2)

`colcon build --packages-select dr_pogo --symlink-install`, copy `config/config_dro_boreas_rt.yaml` to
`config/config_dro.yaml`, then `ros2 launch dr_pogo dr_pogo.launch.py` and
`ros2 run dr_pogo boreas_player -p <sequence> -r 1.0`. Not covered by the Docker files.

## Offline pipeline (branch offline)

All scripts run from the root of the repository, read `dro/config.yaml` and write to `output/<sequence>/`:

1. `dro/radar_gp_state_estimation.py`: odometry (`odometry_2d/`, `odometry_result/`) and `local_maps/*.png`
2. `raplace/raplace.py`: `raplace_loops.csv` (keyframes are chosen by the time the Radon transform takes, as if online)
3. `coarse_registration/coarse_registrations.py`: `coarse_registrations.csv`
4. `dro/fine_registration.py`: `fine_registrations.csv` (the README does not mention this step; PoGO needs it)
5. `pogo/pogo.py` (calls `pogo/build/pogo`): `pose_graph_traj.txt`
6. `script_for_paper/eval.py`: ATE and EPE

Configurations: `dro/config_dro_g.yaml` (Boreas, gyro, no Doppler), `dro/config_dro_dg.yaml` (Boreas-RT, gyro + Doppler).
They lack `log.save_scans` and `log.max_scan_range`, which the code reads, and have `save_local_maps: false`, but RaPlace needs
the maps. `docker/demo/run_demo.py` sets the three.

## Docker

- `Dockerfile`: Ubuntu 24.04, torch 2.8 (CUDA 12.6), Ceres, pyboreas; clones the branch `offline` and builds PoGO.
- `docker/demo/fetch_boreas.py`: downloads sequences from the public S3 bucket (radar, calibration, gyro, ground truth).
- `docker/demo/run_demo.py`: configuration, the six steps, limits against the paper. `--frames N` for a short test,
  `--stages ...` to repeat single steps (keep the maps with `--keep-maps`).
- `docker/demo/evaluate.py`: ATE, EPE, KITTI odometry error and loop inliers without the authors' code or pyboreas.
- `docker/demo/run_eval.py`: runs the authors' `eval.py` without a display.

A GPU is needed in practice: about 0.2 s per frame on a shared RTX 3090, 5.6 s on three CPU cores.
