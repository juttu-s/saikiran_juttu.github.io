---
title: Scout Mini — Perception, Safety and Navigation on Real Hardware
date: 2026-11-20
tags:
  - ROS
  - Jetson
  - TensorRT
  - DeepStream
  - Safety Monitoring
  - Navigation
  - Docker
  - CI/CD
  - C++
  - Python
categories:
  - Robot Autonomy and Deployment
summary: A full ROS Noetic autonomy stack for an AgileX Scout Mini — GPU person detection on a Jetson Orin, a speed-and-separation safety monitor that owns the only /cmd_vel publisher, lidar-map navigation, and a containerised release pipeline that refuses to deploy unless the scenarios pass.
featured: true
url_code: 'https://github.com/juttu-s/scout-mini-autonomy'
image:
  filename: featured.jpg
  preview_only: true
---

A complete autonomy stack running on an **AgileX Scout Mini** with a **Jetson AGX Orin**, a **RealSense D455** and a **Livox MID360** — perception, a safety monitor, lidar-map navigation, a SLAM comparison harness, and the Docker and CI machinery that gets a tested release onto the robot.

The part I care most about is the safety layer, because it is the one component where being wrong has a physical consequence. Everything else in the stack is arranged around the constraint that **one node owns `/cmd_vel` and nothing else is allowed to write to it**.

![The Scout Mini in the lab: Livox MID360 on the mast, RealSense D455 facing forward, Jetson AGX Orin on the deck](featured.jpg)
*The platform. MID360 on top, D455 behind the green baffles, Orin and the Scout base underneath.*

![Stack architecture: sensors feeding the detector, the safety monitor as sole cmd_vel publisher, and the navigation path](architecture.png)

---

## The safety monitor

`scout_safety` sits between every command source and the wheels. It publishes `/cmd_vel` at a fixed 20 Hz and emits zeros whenever nothing is allowed to move. Command inputs are prioritised — `/teleop/cmd_vel` at 10 beats `/nav/cmd_vel` at 5, so a human always overrides autonomy — and an input has to be newer than 0.5 s to count at all.

People come from the detector as 3-D positions, get transformed into `base_link`, and drive a state:

| State | Trigger | Effect |
|---|---|---|
| **OK** | nobody constrains motion | command passed through, capped at `max_speed` |
| **SLOW** | person in the corridor within `slow_distance`, or seen without depth | forward speed scaled down toward the stop distance, floored at `min_slow_speed` |
| **STOP** | person closer than the stop distance, or a track whose path enters the safety circle within `ttc_stop` | forward motion zero; reversing and turning still allowed so the robot can back away |
| **STOP (full)** | anyone inside `footprint_radius + turn_margin` | all motion zero, turning included |
| **FAULT** | no detector output, detections older than 0.3 s, or missing camera TF | all motion zero; needs 1 s of healthy input to recover |

![Live safety output: the monitor shows SAFETY SLOW holding at a person 1.73 m ahead, capping speed at 0.39 m/s, with per-object distances on the detections](safety-live.jpg)
*The monitor is the live annotated feed. The banner is the safety node's own state — SLOW, holding for a person 1.73 m ahead, forward speed capped at 0.39 m/s — and the right-hand screen is the per-cycle telemetry it publishes.*

### The stop distance is a function of speed

$$d_{stop} = d_0 + v \cdot t_{reaction} + \frac{v^2}{2a_{decel}}$$

At 0.5 m/s with the shipped defaults that is 0.8 + 0.15 + 0.125 = **1.08 m**. Braking distance is not a constant, and treating it as one is how you get a robot that is safe at 0.2 m/s and not at 0.5.

![The three zones drawn to scale: STOP, SLOW and OK bands ahead of the robot with the 1.08 m stop line marked](safety-zones.png)

### Time-to-collision, not just distance

Distance alone can't tell a person walking *past* the robot from one walking *into* it. The TTC check uses `/rs_detector/tracks`, which carry velocity fitted in `odom` so the robot's own motion is removed, follows the person's relative velocity in a straight line, and computes when that line enters the robot's circle. Someone crossing outside the circle never triggers it.

### Hysteresis, because the first live test flickered

The node applies the most restrictive result of the last 0.5 s, for SLOW as well as STOP. This exists because the first time it ran on the robot, a person standing at the corridor edge made it toggle OK ↔ SLOW **every 50–100 ms**. A detector that drops one box for one frame shouldn't produce a speed step.

### Anything that bypasses it

The layer is only as good as its monopoly on `/cmd_vel`, and plenty of ROS software publishes there by default — `teleop_twist_keyboard` does. So the node queries the master every 2 s and logs an ERROR naming any other publisher, exposing it as `bypass` in its state topic. Confirming that `scout_base_node` was the *only* subscriber and nothing else was publishing was a documented bring-up step, not an assumption.

**This is not a certified safety function.** It is perception-based monitoring in Python, the hardware e-stop stays within reach, and the limitations section below is not boilerplate.

---

## Perception

YOLO11s as a **TensorRT FP16** engine on the Orin, with 3-D positions taken as the median depth over the central region of each box, deprojected through the colour intrinsics. ByteTrack supplies stable ids, trails and 3-D velocity.

Two inference backends exist, and the move to DeepStream is the single biggest performance change in the project:

| Live, 848×480 @ 30 Hz | ultralytics | DeepStream |
|---|---|---|
| FPS | ~21 | **~29 (every frame)** |
| Image → detections, p50 / p95 | 104 / 118 ms | **69 / 94 ms** |
| CPU, mean of 12 cores | 70% | **15%** |

The DeepStream path runs `appsrc → nvvideoconvert → nvstreammux → nvinfer (YOLO11s FP16) → nvtracker`. Depth registration, 3-D positions, re-ID and every published topic are the same code either way, so the backend is a swap rather than a fork.

### Not using the driver's aligned depth

`realsense-ros` here links the apt `librealsense2` 2.50 from `/opt/ros/noetic`, which is CPU-only. Its alignment drops aligned depth to **~5 Hz** and delivers colour in bursts at ~200 ms latency — unusable for a safety loop. Running the camera with `align_depth:=false` keeps colour and depth at a steady 30 Hz, and the detector reprojects raw depth into the colour image on the GPU instead, matching the driver's own aligned output to **~5 mm median**. That registered depth is then republished for the navigation costmaps, so it gets computed once and used twice.

### Re-identification

ByteTrack matches on predicted position alone, so turning the camera away and back gave a person a brand-new id. New tracks now appear as `#?` while a TensorRT appearance embedding is compared against people who have gone out of view; a cosine match ≥ 0.6 restores the old id, and people are remembered for 300 s. The tracker is class-gated so a person's track cannot jump onto a chair.

---

## Navigation

DLIO builds a 3-D point-cloud map while driving under teleop; that map becomes both the localisation reference and, projected down, the 2-D grid for `move_base`. `hdl_localization` matches each MID360 scan to the 3-D map with NDT. The costmaps take a static layer, a **3-D voxel layer** fed by both the lidar and the camera depth cloud, and inflation.

### What the stand test actually broke

Everything below came out of one afternoon of testing, and each row is a real failure with a real cause:

| Symptom | Cause | Fix |
|---|---|---|
| "sensor origin out of map bounds" | voxel grid sat below the lidar; `origin_z` clamps to ≥ 0 | floor-level frames, floor-relative heights |
| lethal cells on the robot itself | the Livox driver emits (0,0,0) for no-return beams — **~18% of a scan** | `CropBox` drops ±0.4 m around the lidar |
| DWA "could not transform the global plan" | `map → odom` stamped with scan time, 0.3–0.7 s stale | local patch post-dating the transform, like AMCL's `transform_tolerance` |
| localisation 0.56 s behind at **415% CPU** | NDT_OMP on 10 cm scans using every core | 25 cm scans, 4 threads → **0.17 s, 148% CPU**, still 98.8% inliers |

A separate frame bug is worth naming because it was silent: until late October, `base_link` *was* the lidar rather than the Scout's turning centre. Every turn in place swung the robot's origin around a 0.18 m circle and the footprint sat 0.18 m too far forward — a geometry error that produces plausible-looking behaviour right up until it clips something.

### The map you record is not the map you want

DLIO's saved map is sparse because its keyframes are voxelised at 25 cm for odometry. Re-placing every full-resolution scan at DLIO's pose and merging at 5 cm turned **5,891 scans / 107 M points into 1.67 M voxels**, against DLIO's own 57 k — the grid went from 1,541 occupied cells to 44,438, which is the difference between dotted lines and actual walls.

Then the floor test found the obvious-in-hindsight problem: the people walking behind the robot during mapping had been **stamped into the map as walls, occupying 51% of the driven path**. Ignoring returns closer than 1.2 m and clearing the swept volume along the trajectory took that to 0%.

### First successful goal

After fixing localisation initialisation, ghost obstacles in the global costmap, and a recovery spin running at twice the intended rate: **79.8 s, 8.4 m driven, 0.14 m final position error, zero transform errors**, inliers ≥ 0.997.

It is not graceful yet — average speed 0.12 m/s with 19 turn-direction reversals over the drive. DWA tuning is the open item.

---

## Shipping it

Four containers split by **failure domain** rather than one per process: `master` never restarts because ROS 1 nodes don't re-register with a new master, while `safety`, `perception` and `base` restart on failure independently.

CI runs on every push: ruff and shellcheck, a `catkin_make` of all four packages in `ros:noetic`, unit tests, and — the useful part — **each of the 15 safety scenarios as its own job** against a freshly started node with the shipped config. A failing scenario on master opens an issue listing every failed assertion with its measured value against its threshold, and attaches the bag and logs. The scenario that matters most: kill the detector mid-run and every `/cmd_vel` must be exactly zero within the staleness budget of 0.39 s — **measured 0.31–0.32 s**.

Tagged releases build arm64 images to GHCR. `deploy.sh` then pulls them onto the robot and gates the rollout — it verifies the images are arm64 and carry the tag's commit, **refuses to deploy unless the robot is idle**, runs the safety scenarios on the Orin itself, restarts the stack, smoke-tests it, and rolls back on failure. Perception is never built in CI because it needs CUDA and TensorRT on JetPack, so a deploy keeps whichever perception image is already running.

Nothing requiring the robot, the sensors or the GPU is tested in CI, and the README says so rather than implying coverage it doesn't have.

---

## SLAM comparison

`slam_eval` replays one recorded session through **DLIO, FAST-LIO, LIO-SAM and RTAB-Map** and scores them with `evo`. The fiddly part is not running them, it is making the comparison fair: each method wants a different input format and stamps its output differently. FAST-LIO stamps the *end* of a scan where DLIO stamps the header, so the harness carries a per-method `stamp_offset`; the MID360 IMU reports acceleration in **g** rather than m/s², which LIO-SAM needs converted; and each method's body frame sits at a different offset from the lidar, so trajectories have to be moved into a common frame before any number means anything.

---

## Known limitations

Stated plainly, because a safety-adjacent system that advertises only its successes is worse than useless:

- **Forward view only.** The D455 sees ~87° × 58°. Sides and rear are blind — hence the reverse speed cap. The MID360 sees 360° but isn't used for people yet.
- **Close range.** The D455's minimum depth is ~0.4–0.5 m. Someone closer than that has no depth at all, handled by a box-size rule rather than a measurement.
- **Missed detections.** The stop logic only knows what YOLO reports. Poor light, occlusion, unusual poses and partial views all cost detections.
- **People only.** COCO class 0 is protected; every other obstacle needs the lidar or depth path.
- **Python, not real-time.** A scheduling hiccup surfaces as stale detections and is handled as FAULT — fail-safe, but it is a fault, not protection.
- **Navigation is bench- and lab-tested**, not deployed. No global relocalisation; losing localisation means setting the pose by hand.

## Stack

ROS Noetic, C++, Python. Jetson AGX Orin (JetPack, CUDA, TensorRT, DeepStream 6.3), AgileX Scout Mini over CAN, RealSense D455, Livox MID360. YOLO11, ByteTrack, DLIO, hdl_localization, NDT-OMP, move_base, PCL, Docker Compose, GitHub Actions, GHCR, Foxglove.
