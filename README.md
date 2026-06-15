# pairs_aloam_core

Metapackage that wires up LiDAR-based SLAM state estimation for the PAIRS UAV stack using the ALOAM (Advanced LOAM) algorithm. It pulls in the ALOAM SLAM backend and the matching estimator plugin, and provides the launch files, point-cloud filtering configs, RViz setup, and a ready-to-run simulation session that feed ALOAM odometry into the UAV state estimator.

## Contents

This package aggregates two repositories (managed via `gitman`):

- [aloam](https://github.com/pairs-lab/aloam) — the ALOAM LiDAR SLAM backend.
- [pairs_aloam_estimator_plugin](https://github.com/pairs-lab/pairs_aloam_estimator_plugin) — the state estimator plugin that feeds ALOAM corrections into the UAV estimation manager.

It also ships:

- `launch/slam_pipeline.launch` — full SLAM pipeline: Ouster LiDAR driver (on real UAVs), point-cloud filtration, and the ALOAM SLAM nodelet, with optional topic throttling.
- `launch/uav_os_filtration.launch` — loads the `pairs_pcl_tools/PCLFiltration` nodelet to pre-process the LiDAR cloud.
- `launch/rviz.launch` — RViz visualization for the SLAM output.
- `custom_configs/pairs_pcl_tools/` — filtration configs for simulation, real UAVs, and Ouster sensor variants (OS0-32/64/128).
- `tmux/simulation/` — a one-command simulation session running the UAV in Gazebo with ALOAM SLAM.

## Install (ROS 1 Noetic)

```bash
sudo apt install ros-noetic-pairs-aloam-core
```

## Usage

Run the LiDAR SLAM pipeline (expects `UAV_NAME`, `RUN_TYPE`, and `UAV_TYPE` to be set):

```bash
roslaunch pairs_aloam_core slam_pipeline.launch OUSTER_TYPE:=OS0-32
```

Or launch the full Gazebo simulation session:

```bash
cd tmux/simulation && ./simulation.sh
```
