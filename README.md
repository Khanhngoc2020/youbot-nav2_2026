# youBot Navigation 2026

Omnidirectional navigation for the KUKA youBot using ROS 2 Humble, Nav2, Cartographer SLAM, and Gazebo Classic.

Based on the [original youBot navigation project](https://github.com/y2421932143-netizen/youbot-nav2-slam).

## Features

- MPPI controller with Omni motion model.
- Front and rear LiDAR integration.
- Cartographer SLAM and global path planning.
- Adaptive corridor centering and wall clearance.
- Adaptive sideways recovery for narrow passages.
- Velocity smoothing and collision monitoring.

## Updates

- Replaced absolute topic names with relative names.
- Added namespace-aware remapping for LiDAR and map topics.
- Added Collision Monitor to the composable launch configuration.
- Removed the redundant zero-retry FollowPath recovery wrapper.
- Preserved existing navigation algorithms and parameters.

## Requirements

- ROS 2 Humble
- Docker and Docker Compose
- Gazebo Classic
- RViz2

## Installation

Clone the updated branch:

```bash
git clone -b update https://github.com/Khanhngoc2020/youbot-nav2_2026.git
cd youbot-nav2_2026/docker

docker compose build
docker compose up -d sim
```

Build the ROS 2 packages:

```bash
docker exec -it nav-c-sim-headless bash -ic \
"cd /nav-c && colcon build --symlink-install --base-paths sim nav_c_navigation nav_c_corridor_centering"
```

## Running the simulation

### Headless mode

```bash
docker exec -it nav-c-sim-headless bash -ic \
"source /nav-c/install/setup.bash && ros2 launch nav_c_navigation demo_slam_nav2.launch.py gui:=false use_rviz:=false slam:=true slam_backend:=cartographer nav_start_delay:=20.0"
```

### Gazebo and RViz (existing Mac VNC setup)

With a running VNC display configured at `:1`:

```bash
docker exec -it \
-e DISPLAY=:1 \
-e LIBGL_ALWAYS_SOFTWARE=1 \
-e QT_X11_NO_MITSHM=1 \
nav-c-sim-headless bash -ic \
"source /nav-c/install/setup.bash && ros2 launch nav_c_navigation demo_slam_nav2.launch.py gui:=true use_rviz:=true slam:=true slam_backend:=cartographer nav_start_delay:=20.0"
```

The display server must be configured separately on macOS.
Use only one simulation instance at a time.

## Verification

In another terminal:

```bash
docker exec -it nav-c-sim-headless bash -ic \
"source /nav-c/install/setup.bash && ros2 run nav_c_navigation verify_stack.py"
```

Send a navigation goal:

```bash
docker exec -it nav-c-sim-headless bash -ic \
"source /nav-c/install/setup.bash && ros2 run nav_c_navigation send_nav_goal.py --x 1.5 --y 0.5 --yaw 0.0"
```

Navigation goals can also be set using RViz2.

## Validation

- All four ROS 2 packages built successfully in the original release.
- Updated navigation package built successfully.
- Local and global costmap topic connections verified.
- NAV-C stack checks passed.
- Non-empty namespace and composition testing are pending.

This project is intended for simulation. Additional validation is required before deployment on physical hardware.

