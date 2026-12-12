# youBot Navigation 2026

Improved omnidirectional navigation for the KUKA youBot using ROS 2 Humble, Nav2, MPPI, Cartographer SLAM, and Gazebo.

## Improvements over the original project

Based on the [original youBot Nav2 SLAM project](https://github.com/y2421932143-netizen/youbot-nav2-slam), this version introduces:

- **MPPI Omni Controller:** Replaces DWB with predictive omnidirectional motion control.
- **Corridor Centering:** Improves navigation through narrow passages.
- **Adaptive Wall Clearance:** Encourages lateral movement away from nearby walls, especially after turning.
- **Adaptive Strafe Recovery:** Enables sideways movement to escape difficult situations.
- **Improved Maneuverability:** Designed to reduce oscillations and improve movement through corners and doorways.
- **Project Cleanup:** Removes obsolete experimental configurations and simplifies the build and launch process.

## Validation

- Successfully built all four ROS 2 packages in a fresh Docker container.
- Verified MPPI Omni and the custom corridor critic at runtime.
- Tested the simulation using Gazebo and RViz.

---

# NAV-C — SLAM and Omni Navigation for KUKA youBot

Task 2 sharing release for team NAV-C ([issue #34](https://github.com/rp-course-2026-2027/brain/issues/34)). This release preserves the final simulation configuration tested by the project contributor, with experimental DWB configurations and backup files removed.

## Navigation stack

- ROS 2 Humble, Gazebo Classic, KUKA youBot with omnidirectional base.
- Front and rear laser scans (`/front_scan`, `/rear_scan`) and wheel odometry; Cartographer 2D is the default live SLAM backend. SLAM Toolbox is retained as an alternative using the front scan.
- NavFn A* global planner, with planning through unknown cells enabled.
- MPPI Omni local controller and rectangular footprint collision evaluation.
- `CorridorCenteringCritic`: centers the robot in eligible narrow corridors and favors clearance from a nearby wall when space permits. It is a trajectory cost, not a separate velocity publisher.
- Adaptive strafe recovery, velocity smoother and collision monitor.

Velocity command chain: controller / recovery behavior -> `/cmd_vel_nav` -> velocity smoother -> `/cmd_vel_smoothed` -> collision monitor -> `/cmd_vel` -> simulated base.

## Quick start (Docker)

Requirements: Docker Engine or Docker Desktop with Compose v2, sufficient CPU/RAM, and access to the ROS Humble image and apt repositories. The supplied Compose file uses Linux host networking; GUI display and image architecture support depend on the host. On Apple Silicon, an amd64 image may require emulation. This archive does not include the contributor's separate Mac VNC/X server setup.

Extract the ZIP and open a terminal in `NAV-C-final`. Use a separate Docker environment or stop any existing container with the name `nav-c-sim-headless` before starting this project. The container mounts this extracted directory at `/nav-c`.

```bash
cd docker
docker compose build
docker compose up -d sim
docker exec -it nav-c-sim-headless bash -ic 'cd /nav-c && colcon build --symlink-install --base-paths sim nav_c_navigation nav_c_corridor_centering'
```

**Do not run `scripts/setup_sim.sh` for this release.** The modified simulation packages are already included in `sim/`, including the rear lidar and footprint changes. That script and `patches/` are retained for upstream provenance only; restoring the upstream model would lose the final modifications.

### Run the final configuration (headless)

```bash
docker exec -it nav-c-sim-headless bash -ic 'source /nav-c/install/setup.bash && ros2 launch nav_c_navigation demo_slam_nav2.launch.py gui:=false use_rviz:=false slam:=true slam_backend:=cartographer nav_start_delay:=20.0'
```

Both main launch entry points default to `nav2_params_mppi_corridor.yaml`. The 20-second startup delay matches the contributor's final launch command. The Behavior Tree path assumes the `/nav-c` Docker mount.

### GUI and RViz

On a Linux host with X11 and `/dev/dri` available, from `docker/`:

```bash
xhost +SI:localuser:root
docker compose --profile gui up -d gui
docker exec -it nav-c-sim-gui bash -ic 'source /nav-c/install/setup.bash && ros2 launch nav_c_navigation demo_slam_nav2.launch.py gui:=true use_rviz:=true slam:=true slam_backend:=cartographer nav_start_delay:=20.0'
```

Stop the headless launch before launching the GUI instance; do not run two simulations in the same ROS domain. For an existing Mac container with an independently configured display server at `:1`, use the previously tested display arguments:

```bash
docker exec -it -e DISPLAY=:1 -e LIBGL_ALWAYS_SOFTWARE=1 -e QT_X11_NO_MITSHM=1 nav-c-sim-headless bash -ic 'source /nav-c/install/setup.bash && ros2 launch nav_c_navigation demo_slam_nav2.launch.py gui:=true use_rviz:=true slam:=true slam_backend:=cartographer nav_start_delay:=20.0'
```

The Mac command assumes the display server already exists; it does not install or start VNC. In RViz, use `map` as Fixed Frame and set a Nav2 Goal after the navigation lifecycle becomes active.

### Check the running stack

From another terminal (replace the container name with `nav-c-sim-gui` if using the Linux GUI service):

```bash
docker exec -it nav-c-sim-headless bash -ic 'ros2 lifecycle get /controller_server; ros2 param get /controller_server FollowPath.plugin; ros2 param get /controller_server FollowPath.motion_model; ros2 param get /controller_server FollowPath.critics'
docker exec -it nav-c-sim-headless bash -ic 'ros2 lifecycle get /collision_monitor; ros2 topic list'
docker exec -it nav-c-sim-headless bash -ic 'ros2 run nav_c_navigation verify_stack.py'
```

Expect controller state `active [3]`, plugin `nav2_mppi_controller::MPPIController`, model `Omni`, and `CorridorCenteringCritic` in the critic list. Check `/front_scan`, `/rear_scan`, `/odom` and `/map`. The existing `verify_stack.py` is a basic smoke test, not a complete rear-lidar or collision-monitor test.

### Send a goal without RViz

Choose a reachable position in the current map. For example:

```bash
docker exec -it nav-c-sim-headless bash -ic 'ros2 run nav_c_navigation send_nav_goal.py --x 1.5 --y 0.5 --yaw 0.0'
```

To compare against stock MPPI Omni, stop the launch and pass `nav2_params_file:=/nav-c/nav_c_navigation/config/nav2_params_mppi_omni.yaml`. This optional reference excludes the custom corridor critic; the default remains the final configuration.

### Save maps and alternate SLAM

```bash
docker exec -it nav-c-sim-headless bash -ic 'scripts/save_map.sh test_zone --pbstream'
```

For SLAM Toolbox, restart with `slam_backend:=slam_toolbox` and omit `--pbstream` when saving maps. To use AMCL with a saved map, start the demo with `slam:=false map:=/nav-c/maps/cartographer_map.yaml` and provide an appropriate initial pose. These alternate modes have not been retested after packaging.

## Repository layout

```text
NAV-C-final/
  docker/                    Dockerfile and Compose
  nav_c_navigation/          Nav2, SLAM, adaptive strafe, launch and tools
  nav_c_corridor_centering/   MPPI corridor and wall clearance critic
  sim/                       Bundled modified youBot simulation packages
  maps/                      Saved map artifacts
  scripts/                   Map saving and historical upstream setup
  patches/                   Original upstream patch history
  tests/unit/                Offline configuration tests
  docs/                      Historical research report and cleanup notes
```

## Tests

```bash
python3 -m pytest -q tests/unit
# Standalone geometry test (C++17 compiler required)
g++ -std=c++17 -I nav_c_corridor_centering/src nav_c_corridor_centering/test/test_geometry.cpp -o /tmp/nav_c_geometry_test
/tmp/nav_c_geometry_test
```

The cleanup was checked with offline tests and byte comparisons against the supplied archive. A new Docker image build, full ROS plugin compilation, and live Gazebo regression test are still required on the recipient's host. The wall-clearance critic is advisory and does not guarantee clearance in unobserved areas; keep the collision monitor enabled. This release is intended for simulation, not deployment on physical hardware without additional validation.

See `docs/nav2-slam-report.md` for the earlier research experiments; its historical DWB and single-lidar descriptions are not instructions for this final release.
