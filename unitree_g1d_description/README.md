# Unitree G1-D Description

This package contains the description files for Unitree G1-D: a wheeled dual-arm
humanoid with a Slamtec differential-drive AGV chassis, 3-stage lift, pitch/yaw waist
and dual 7-DoF Unitree G1 arms. Origin models: [unitree_ros / robots/g1_d_description](https://github.com/unitreerobotics/unitree_ros/tree/master/robots/g1_d_description).

<details>
<summary>Topology, EEF &amp; WBC</summary>

- **Topology**: full wheeled platform — chassis + lift + waist + dual arms (no leg joints).
- **EEF**: reuses `unitree_g1_description/xacro/eefs.xacro`; default **Dex1** (`type:=dex1`).
  Link inertials follow the official `g1_d_with_dex1_1.urdf`.
- **WBC**: `config/ocs2/mobile_base_tcp.info` (`manipulatorModelType 1`, 18 DOF;
  Pinocchio order `LZ_mt | LZ_it | waist_pitch | waist_yaw | left×7 | right×7`)
  with a virtual differential base; default mode `HM_DUAL_RELATIVE_MOBILE_BASE`.
- **Split-body**: `config/ocs2/task.info` (14 DOF arms); fixed-base fallback
  `config/ocs2/fixed_base_tcp.info`.

</details>

## 1. Build

```bash
cd ~/ros2_ws
colcon build --packages-up-to unitree_g1d_description --symlink-install
```

## 2. Visualize

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch humanoid.launch.py robot:=unitree_g1d
```

| Argument | Description |
|----------|-------------|
| `type:=dex1` | Dex1 parallel jaw + wrist camera (**default**) |
| `type:=dex3` | Dex3 7-DoF hand |
| `type:=revo2` | BrainCo Revo2 hand |
| `type:=rubber_hand` | Unitree rubber hand |
| `type:=none` | Bare wrist / flange only |
| `left_type:=…` / `right_type:=…` | Per-side EEF override (same keys as `type`) |

### Component

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch robot_common_launch component.launch.py robot:=unitree_g1d type:=chassis
```

| `type` | Description |
|--------|-------------|
| `chassis` | Slamtec AGV chassis + drive wheels / support casters |
| `lift` | Lift column (`LZ_ot` / `LZ_mt` / `LZ_it`) + waist pitch stage |
| `body` | Waist yaw + G1 torso / head |

## 3. Control

* Split-body

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller split_body.launch.py robot:=unitree_g1d
```

* Full-body WBC

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=unitree_g1d
```

* Full-body WBC + Isaac

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=unitree_g1d hardware:=isaac
```
