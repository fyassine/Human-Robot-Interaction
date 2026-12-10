# Human-Robot Interaction: Real-Time Safety Shield for Human-Robot Collaboration

**Vicon motion capture → UDP → ROS 2 Jazzy → [SaRA safety shield](https://gitlab.lrz.de/cps-robotics/sara-shield) (C++) → RViz, with RL-agent deployment on a real Schunk arm. <1 ms UDP latency and <10 ms safety response, validated on a real robot in cube-stacking and screwing tasks.**

![ROS 2 Jazzy](https://img.shields.io/badge/ROS%202-Jazzy-22314E?logo=ros)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)

![Reconstructed view: lab setup (left) and RViz (right), with the robot leaning away from the human](docs/demo.gif)

> **Reconstructed view, not real footage.** In both panels the robot's lean-away motion was added in post to illustrate the shield's response, because the original recording of the robot moving was lost. The human motion is from the real recording.
> Unedited 51 s recording (cube stacking + screwing, real robot next to RViz): [docs/demo.mp4](docs/demo.mp4) ·
> Project poster: [docs/poster.pdf](docs/poster.pdf)

---

## What it does

Collaborative robots must keep working while a person is in their workspace. This repo contains two parts built around a **speed-and-separation safety shield**:

| Part | Folder | What it does |
|---|---|---|
| **Safety demo** (ROS 2) | [`safety_demo/`](safety_demo) | Streams a 9-joint human skeleton from Vicon into ROS 2 at 100 Hz. A C++ node runs the SaRA safety shield at a 1 kHz tick and verifies the robot's next motion against the predicted human motion. |
| **RL deployment & mocap pipeline** | [`human-robot-gym-deployment/`](human-robot-gym-deployment) | Deploys an RL agent (trained in `human-robot-gym`) on a real Schunk arm over UDP, and converts Vicon CSV recordings to BVH and MuJoCo-ready `.pkl` human motions. |

## Key results

| Metric | Result | Notes |
|---|---|---|
| UDP latency, Speedgoat → ROS 2 | **< 1 ms** | dedicated Ethernet link |
| Safety response (human detected → shield active) | **< 10 ms** | measured on the lab setup |
| Human tracking | **9 body points** (27 values), Vicon @ 100 Hz | head, hands, elbows, shoulders, collar, torso |
| Shield update rate | 1 kHz tick | `sample_time = 0.001 s` in `safety_shield_node` |
| Robots supported | RobCo, Panda, Schunk | `config/robot_parameters_*.yaml` |
| Tasks recorded | cube stacking, puzzle solving, screwing | dataset generation for HRI |

Full write-up on the [poster](docs/poster.pdf). Not yet measured: collision-free run counts against a shield-OFF baseline.

## Architecture

```mermaid
flowchart LR
    V[Vicon cameras<br/>9 body markers] -->|ViconUDP.exe| U[communi_cat<br/>UDP client]
    U --> T[human_motion_tracker<br/>Python node, 100 Hz]
    T -->|/human_measurements<br/>Float32MultiArray| S
    G[simple_goal_publisher] -->|/goal_joint_states| S
    S[safety_shield_node<br/>C++ node, 1 kHz<br/>SaRA shield: PFL / SSM / OFF] -->|safe joint states +<br/>markers| R[RViz]
    S -.->|safe motion| ROB[(Schunk / Panda / RobCo)]
    RL[RL agent<br/>human-robot-gym] -->|UDP| ROB
```

Tracked points: head, both hands, elbows, shoulders, collar, torso. All are shifted to table level (+0.185 m) before reaching the shield.

## Quickstart (Docker, ROS 2 Jazzy)

The shield library `sara_shield` lives in a private LRZ GitLab repo, so the build needs your SSH key.

```bash
git clone --depth 1 https://github.com/fyassine/Human-Robot-Interaction.git && cd Human-Robot-Interaction/safety_demo
docker build --ssh default -f docker/Dockerfile -t safety-demo .
docker run --rm -it --net=host safety-demo ros2 launch safety_shield_node safety.launch.py
# second terminal (same image): human input and goals
docker run --rm -it --net=host safety-demo ros2 run simple_goal_publisher simple_goal_publisher
```

Native install (Ubuntu 24.04 + ROS 2 Jazzy): see [docs/native-install.md](docs/native-install.md).

Other launch files: `rviz.launch.py` (visualization), `safety.launch_panda.py`, `safety.launch_robco.py`.

## Design decisions & trade-offs

- **Plain UDP between Vicon and ROS 2, not a ROS bridge.** The Vicon PC is a Windows machine (`ViconUDP.exe`). A UDP packet is the lowest-overhead path and keeps ROS off that machine. The trade-off is no QoS or discovery, so the node drops short packets and the shield has a `human_measurement_timeout` (2 s default).
- **Receiver thread + timer publisher.** UDP receive blocks, so it runs in its own thread. The ROS timer publishes only new frames, which avoids reprocessing stale packets.
- **Shield in C++, tracking in Python.** The safety-critical loop (1 kHz) is C++. Tracking and glue are Python because they are I/O-bound and quick to iterate on.
- **Config-driven robots.** Robot, trajectory and mocap parameters are YAML (`config/`). Swapping Schunk for Panda or RobCo only changes the launch file.
- **Shield type is a parameter** (`PFL`, `SSM`, `OFF`), so you can compare against an unshielded baseline with the same code path.
- **Multi-stage Docker build** compiles `sara_shield` and the workspace in a builder image, then ships a slim runtime with CycloneDDS.

## Limitations & future work

- `sara_shield` is a private dependency, so the build can't be reproduced without LRZ GitLab access.
- Safety rests on the Vicon feed. If tracking drops out, the behaviour depends on the measurement timeout.
- Latency numbers come from the lab setup; a shield-ON vs. shield-OFF collision comparison is still to be done.
- Future work (from the poster): ML-based human motion prediction, multi-robot collaboration, redundant safety mechanisms for industrial deployment.
- Not yet done: pinned dependency versions, CI (build + `colcon test`), and an automated replay test using the recorded motions (`motion_replay.py`).
- Large binaries (model checkpoints, screencasts, logs, datasets) should move to Git LFS or releases.

## My role & context

- **Context:** HRI lab project, Technical University of Munich (TUM), summer semester 2025. Supervisor: Julian Balletshofer.
- **Team:** solo.
- **What I built:** the ROS 2 Jazzy pipeline from Vicon to the safety shield (UDP client, `human_motion_tracker`, coordinate transformation to the robot frame, table-level alignment), the `safety_shield_node` integration with launch and config for three robots, the Docker build, CSV logging, RViz visualization, and the recorded interaction dataset.
- **Built on:** [SaRA](https://gitlab.lrz.de/cps-robotics/sara-shield) (Schepp et al., ICRA 2024) and [human-robot-gym](https://gitlab.lrz.de/cps-rl/human-robot-gym), lab projects that are not mine.

## Repository layout

```
.
├── docs/                             # poster, demo video/GIF, native install guide
├── safety_demo/                      # ROS 2 Jazzy workspace
│   ├── docker/                       #   multi-stage Dockerfile + entrypoint
│   ├── src/human_motion_tracker/     #   Vicon UDP → /human_measurements
│   ├── src/safety_shield_node/       #   C++ shield node, launch files, robot/shield YAML configs
│   ├── src/simple_goal_publisher/    #   goal joint-state publisher
│   └── utils/plot_state.py           #   state plotting
└── human-robot-gym-deployment/       # real-robot RL deployment + mocap tools
    ├── communi_cat/                  #   UDP client/agent for the Speedgoat/Schunk
    ├── transformation_pipeline/      #   Vicon CSV → BVH → MuJoCo .pkl
    └── agent_ss23_hydra2.py          #   deploy a trained agent
```

## More docs

- Real-robot setup and RL agent deployment: [`human-robot-gym-deployment/README.md`](human-robot-gym-deployment/README.md)
- Motion-capture pipeline: [`human-robot-gym-deployment/transformation_pipeline/README.md`](human-robot-gym-deployment/transformation_pipeline/README.md)

## License

_TODO: add a LICENSE file (check with the lab first, since this builds on lab code)._
