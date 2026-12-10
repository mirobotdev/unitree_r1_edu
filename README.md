# unitree_r1_edu

Unitree R1 EDU humanoid open-source code, curated by [MiRobot](https://www.mirobot.ai) for **ROKO**, MiRobot's robotics programming IDE.

This repository brings Unitree Robotics' publicly released code for the **Unitree R1** humanoid together in one place: SDKs, ROS 2, the R1 arm SDK, simulation, reinforcement learning, teleoperation and robot skills. It keeps everything in sync with the original repositories and is the base that ROKO integrates with.

> All code under `upstream/` is © Unitree Robotics (HangZhou YuShu Technology Co., Ltd) and is redistributed unmodified under its original licence. See [NOTICE.md](NOTICE.md).

## Which robots this is for

The R1 comes in **R1 AIR**, **R1** and **R1 EDU** versions. Unitree only opens its SDK ("secondary development") on the **R1 EDU**, so this code runs on the **R1 EDU** (U1, U2 and hand variants). It does **not** run on the R1 AIR or standard R1.

Unitree's public code also covers R1 variants with different arms and hands: **R1-A5** and **R1-A7** (arm variants), **R1-7A** (7-axis arm with low-level arm SDK) and **R1-D** (with Dex1-1 grippers). Robot descriptions for each are in `upstream/unitree_ros/robots`.

The R1 uses the same `unitree_hg` DDS messages as the G1 and H2. `unitree_ros2` provides those messages but has no R1-specific examples yet (untested).

## Getting the code

This repository links several large projects, so most users should clone the main repo and then fetch only what they need:

```bash
git clone https://github.com/mirobotdev/unitree_r1_edu.git
cd unitree_r1_edu
git submodule update --init --recursive upstream/unitree_mujoco upstream/unitree_rl_mjlab upstream/xr_teleoperate
```

To get everything:

```bash
git clone --recurse-submodules https://github.com/mirobotdev/unitree_r1_edu.git
```

Some linked projects store files in Git LFS. Install [Git LFS](https://git-lfs.com) (`git lfs install`) before cloning if you need them.

## What's inside

### Core SDK and ROS 2

| Folder | What it is | Licence | How it's included |
|---|---|---|---|
| `upstream/unitree_sdk2` | Official C++ SDK: R1 locomotion and arm actions, low-level control (ankle, A5/A7 wrist), audio (`example/r1`) | BSD-3-Clause | Copied (subtree) |
| `upstream/unitree_sdk2_python` | Python interface for unitree_sdk2, with the `unitree_sdk2py/r1` locomotion client | BSD-3-Clause | Copied (subtree) |
| `upstream/unitree_ros2` | ROS 2 messages (`unitree_hg`, used by the R1) over DDS; no R1 examples yet | BSD-3-Clause | Copied (subtree) |

### R1 arm and gripper

| Folder | What it is | Licence | How it's included |
|---|---|---|---|
| `upstream/r1-7a_sdk` | Low-level control SDK for the R1 7-axis arm, with URDF and STEP models | BSD-3-Clause | Copied (subtree) |
| `upstream/dex1_1_service` | Dex1-1 gripper serial-to-DDS service (used on the R1-D) | BSD-3-Clause | Copied (subtree) |
| `upstream/R1-7A` | Single/dual 7-axis arm teleoperation with PICO (XRoboToolkit), multi-camera recording and replay | Not yet declared upstream | Linked only (submodule) |

### Simulation and reinforcement learning

| Folder | What it is | Licence | How it's included |
|---|---|---|---|
| `upstream/unitree_rl_mjlab` | Reinforcement learning on MuJoCo, with R1 tasks and `deploy/robots/r1` | Apache-2.0 | Linked (submodule; ~270 MB) |
| `upstream/unitree_mujoco` | MuJoCo simulator that runs the same SDK code as the real robot (`unitree_robots/r1`) | BSD-3-Clause | Linked (submodule; ~330 MB) |
| `upstream/unitree_sim_isaaclab` | Isaac Lab simulation of R1 manipulation tasks (R1-A7-D, R1-7A) | Apache-2.0 | Linked (submodule) |

### Robot models

| Folder | What it is | Licence | How it's included |
|---|---|---|---|
| `upstream/unitree_ros` | ROS 1 descriptions: `r1_description`, `r1_air_description`, `r1_a5_description`, `r1_a7_description`, `r1_7a_description`, `r1d_description` | BSD-3-Clause | Linked (submodule; ~1.4 GB) |

### Teleoperation, tools and skills

| Folder | What it is | Licence | How it's included |
|---|---|---|---|
| `upstream/xr_teleoperate` | Teleoperate the R1 (A5/A7 arms) with Apple Vision Pro, PICO or Meta Quest | Apache-2.0 | Linked (submodule) |
| `upstream/uni_calib` | Head-camera calibration, including the R1-D | Apache-2.0 | Linked (submodule) |
| `upstream/unitree_robotskills` | Out-of-the-box skills for the R1-D and R1-7a (chess, drawing, sandwich-making, tidying, navigation) | Apache-2.0 | Linked (submodule; ~320 MB) |

`roko/` holds MiRobot's ROKO integration for the R1 EDU (Apache-2.0). `platform.yaml` is the machine-readable version of these tables that ROKO reads.

## Requirements (from Unitree's documentation)

- Ubuntu 20.04 or 22.04, x86_64 or aarch64
- ROS 2 Humble (recommended) or Foxy, with Cyclone DDS
- A wired Ethernet connection to the robot for SDK and ROS 2 control
- Individual projects (Isaac Lab, MuJoCo, XR teleoperation) have their own requirements; see each folder's README

## Keeping in sync with Unitree

A GitHub Action (`.github/workflows/sync-upstream.yml`) runs weekly. It pulls Unitree's latest changes into `upstream/` and opens a pull request for review, so nothing changes on `main` without a check. You can also run it by hand from the **Actions** tab, or locally:

```bash
./scripts/sync_upstream.sh
```

Files under `upstream/` are not edited in place. MiRobot fixes to Unitree code are offered back to Unitree as pull requests, and MiRobot's own work goes in `roko/`.

## Licence

MiRobot's own code in this repository is licensed under the [Apache License 2.0](LICENSE). Code under `upstream/` keeps the licence of its original repository. See [NOTICE.md](NOTICE.md).

"MiRobot" and "ROKO" are trademarks of MiRobot Global Pty Ltd. "Unitree" and "R1" belong to HangZhou YuShu Technology Co., Ltd. The Apache licence grants no trademark rights.
