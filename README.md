# AutoDRIVE Follow the Gap (`gap_follow`)

A **ROS 2 (C++) Follow-the-Gap reactive navigation package** for the **F1TENTH** vehicle in the **AutoDRIVE Simulator**.

This package subscribes to LiDAR scan data, filters the frontal field of view, places a safety bubble around the nearest obstacle, finds the widest navigable gap, and publishes real-time throttle and steering commands along with RViz2 debug visualizations.

---

## Repository Structure

```text
AutoDRIVE_follow_gap/
├── gap_follow/
│   ├── CMakeLists.txt
│   ├── package.xml
│   └── src/
│       └── reactive_node.cpp
├── LICENSE
└── README.md
```

---

## Installation Procedure

Choose the option that matches your workspace:
- **[Option A: Existing AutoDRIVE Project (Recommended)](#option-a-installing-into-an-existing-autodrive-project-already-has-most-files)** — your workspace already has ROS 2, the AutoDRIVE Simulator, and `autodrive_ros2` / `autodrive_f1tenth` set up.
- **[Option B: Fresh or Non-AutoDRIVE ROS 2 Project](#option-b-installing-into-a-fresh-or-custom-ros-2-project)** — you are adding `gap_follow` to a minimal ROS 2 workspace or a different robot/simulator.

---

## Option A: Installing into an Existing AutoDRIVE Project (Already Has Most Files)

If your project already contains the AutoDRIVE ROS 2 workspace (e.g., `autodrive_ws` with `autodrive_ros2` / `autodrive_f1tenth`, `venv`, `env.sh`, and the AutoDRIVE Unity Simulator), you do **not** need to reinstall AutoDRIVE or rebuild the whole workspace.

### 1. Clone `AutoDRIVE_follow_gap` into Your Existing Workspace's `src/` Folder

```bash
cd ~/autodrive_ws/src
git clone https://github.com/Bishal-yeti/AutoDRIVE_follow_gap.git
```

> **If your workspace is already a Git repository** and you prefer to track it as a submodule:
> ```bash
> cd ~/autodrive_ws
> git submodule add https://github.com/Bishal-yeti/AutoDRIVE_follow_gap.git src/AutoDRIVE_follow_gap
> ```

> **Important:** Make sure there isn't already another package named `gap_follow` inside `src/` (duplicate ROS 2 package names cause `colcon build` to fail). If one exists, remove it or add a `COLCON_IGNORE` file inside the older copy.

### 2. Verify the `ackermann_msgs` Dependency

Most existing AutoDRIVE workspaces already have `rclcpp`, `sensor_msgs`, `std_msgs`, `geometry_msgs`, `nav_msgs`, and `visualization_msgs`. `CMakeLists.txt` also requires `ackermann_msgs` — install it if it is not already present:

```bash
sudo apt update && sudo apt install -y ros-${ROS_DISTRO:-humble}-ackermann-msgs
```

### 3. Build Only `gap_follow`

From the root of your existing AutoDRIVE workspace, build just this package without touching your other packages:

```bash
cd ~/autodrive_ws
source /opt/ros/${ROS_DISTRO:-humble}/setup.bash
colcon build --packages-select gap_follow --symlink-install
```

### 4. Run Alongside Your Existing AutoDRIVE Bridge & Simulator

Make sure all terminals share the same `ROS_DOMAIN_ID` (if you use one, e.g., `export ROS_DOMAIN_ID=42`).

- **Terminal 1 — Start the AutoDRIVE ROS 2 Bridge** (choose RViz2 or headless):
  ```bash
  cd ~/autodrive_ws
  source /opt/ros/${ROS_DISTRO:-humble}/setup.bash
  source install/setup.bash          # or: source env.sh
  ros2 launch autodrive_f1tenth simulator_bringup_rviz.launch.py
  # Headless alternative:
  # ros2 launch autodrive_f1tenth simulator_bringup_headless.launch.py
  ```

- **Terminal 2 — Launch the AutoDRIVE Unity Simulator:**
  Start your existing `AutoDRIVE Simulator.x86_64` binary and ensure the vehicle is connected to the ROS 2 bridge.

- **Terminal 3 — Run the Follow-the-Gap Node:**
  ```bash
  cd ~/autodrive_ws
  source /opt/ros/${ROS_DISTRO:-humble}/setup.bash
  source install/setup.bash          # or: source env.sh
  ros2 run gap_follow reactive_node
  ```

- **Optional — Visualize in RViz2:**
  Add the following displays in RViz2 to inspect the controller live:
  - `/processed_scan` (`sensor_msgs/msg/LaserScan`) — shows the ±70° filtered scan with the safety bubble zeroed out.
  - `/visualization_marker` (`visualization_msgs/msg/Marker`) — shows the red arrow pointing toward the chosen gap direction.

- **Optional — Run on a Second Car (`f1tenth_2`) in a Multi-Agent Workspace:**
  ```bash
  ros2 run gap_follow reactive_node --ros-args \
    -r /autodrive/f1tenth_1/lidar:=/autodrive/f1tenth_2/lidar \
    -r /autodrive/f1tenth_1/throttle_command:=/autodrive/f1tenth_2/throttle_command \
    -r /autodrive/f1tenth_1/steering_command:=/autodrive/f1tenth_2/steering_command
  ```

---

## Option B: Installing into a Fresh or Custom ROS 2 Project

Use these steps if you are integrating `gap_follow` into a brand-new ROS 2 workspace (`~/your_ros2_ws`) or a non-AutoDRIVE robot/simulator.

### 1. Clone into `src/`

```bash
mkdir -p ~/your_ros2_ws/src
cd ~/your_ros2_ws/src
git clone https://github.com/Bishal-yeti/AutoDRIVE_follow_gap.git
```

### 2. Install All Required ROS 2 Dependencies

```bash
source /opt/ros/${ROS_DISTRO:-humble}/setup.bash
cd ~/your_ros2_ws

# Using rosdep (recommended)
rosdep update
rosdep install --from-paths src/AutoDRIVE_follow_gap --ignore-src -r -y

# Or directly via apt (ROS 2 Humble)
sudo apt update && sudo apt install -y \
  ros-humble-rclcpp \
  ros-humble-geometry-msgs \
  ros-humble-nav-msgs \
  ros-humble-ackermann-msgs \
  ros-humble-sensor-msgs \
  ros-humble-std-msgs \
  ros-humble-visualization-msgs \
  python3-colcon-common-extensions
```

### 3. Build and Source

```bash
cd ~/your_ros2_ws
source /opt/ros/${ROS_DISTRO:-humble}/setup.bash
colcon build --packages-select gap_follow --symlink-install
source install/setup.bash
```

### 4. Run with Topic Remapping for Custom Robots

If your project uses different topic names than AutoDRIVE's `f1tenth_1` topics, remap them at runtime:

```bash
ros2 run gap_follow reactive_node --ros-args \
  -r /autodrive/f1tenth_1/lidar:=/your_robot/scan \
  -r /autodrive/f1tenth_1/throttle_command:=/your_robot/throttle \
  -r /autodrive/f1tenth_1/steering_command:=/your_robot/steering
```

Or permanently edit the topic names in `gap_follow/src/reactive_node.cpp` (lines 19–35) and rebuild with `colcon build --packages-select gap_follow`.

---

## ROS 2 Interface

### Subscribed Topics

| Topic | Type | Description |
| :--- | :--- | :--- |
| `/autodrive/f1tenth_1/lidar` | `sensor_msgs/msg/LaserScan` | Raw 2D LiDAR scan from the vehicle |

### Published Topics

| Topic | Type | Description |
| :--- | :--- | :--- |
| `/autodrive/f1tenth_1/throttle_command` | `std_msgs/msg/Float32` | Throttle command (`0.25` when `\|angle\| < 0.1 rad`, else `0.12`) |
| `/autodrive/f1tenth_1/steering_command` | `std_msgs/msg/Float32` | Target steering angle (radians) toward the center of the widest gap |
| `/processed_scan` | `sensor_msgs/msg/LaserScan` | Filtered LiDAR scan (±70° FOV, clamped to 10 m, safety bubble zeroed) for RViz2 |
| `/visualization_marker` | `visualization_msgs/msg/Marker` | Red arrow marker showing the selected heading direction in RViz2 |

---

## Algorithm Parameters (`gap_follow/src/reactive_node.cpp`)

| Parameter | Default Value | Description |
| :--- | :---: | :--- |
| Frontal FOV (`view_angle`) | `±70°` | Restricts scan processing to the forward field of view |
| Max Range Clamp | `10.0 m` | Caps LiDAR readings beyond 10 m |
| Safety Bubble (`bubble_radius`) | `18` beams | Zeroes out ±18 LiDAR rays around the closest obstacle (`> 0.1 m`) |
| Free-Space Threshold | `1.2 m` | Minimum distance considered part of a navigable gap |
| Straight / Turn Throttle | `0.25` / `0.12` | Applied based on `\|steering_angle\| < 0.1 rad` |

---

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
