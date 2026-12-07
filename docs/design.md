# Technical Design

## System context
The research system will maintain persistent 3D object state in a robot workspace from RGB-D observations. Simulation enables controlled tests; the physical ZED 2i camera is intended for later validation.

## Current system (December 6, 2026)
The default branch contains a minimal Python world-state scaffold and a known-result pytest test. `src/world_state.py` provides `update_object(state, object_id, position)`, returning a shallow copy with the supplied ID's position replaced. `tests/test_world_state.py` asserts one existing ID remains and its position changes. It does not perform perception, association, localization, visibility tracking or ROS messaging.

```text
Supplied ID + 3D position -> update_object -> dictionary -> pytest assertion
```

The team has reported successful headless digital-twin data generation on HPC, including 70 initial labeled test images, 500 training images and three continuous sequences (reported 566 frames at 30 FPS; confirm exact per-sequence counts). The ZED 2i has arrived. A YOLO perception prototype and a benchmark scaffold exist outside the verified main implementation; no reproducible full-pipeline run is established. Draft PR #10 contains ROS 2 package skeletons and message definitions; it is not merged. RFCs on the default branch document proposed approaches, not implemented or accepted decisions.

## Planned architecture (not implemented)
```text
Isaac Sim / ZED 2i -> synchronized RGB-D + calibration + timestamps
                       |                         |
                       v                         v
                  RTAB-Map / SLAM          perception / tracking
                  camera pose + map        instance masks + IDs
                       |                         |
                       +------> 3D localization <-+
                                  |
                                  v
                      persistent world-state store
                                  |
                                  v
                       ROS 2 queries / visualization
```

## Interfaces and contracts
| Component | Planned input | Planned output / validation |
| --- | --- | --- |
| Sensor source | Approved simulation or live camera | Paired stamped RGB/depth, camera intrinsics, TF/pose if available; confirm alignment and units |
| SLAM | RGB-D, intrinsics, transforms, odometry as required | Map-frame pose/TF and map; replay a calibrated sequence |
| Perception | RGB sequence, model configuration, prompts as needed | Per-instance mask, track ID, timestamp, class/confidence if available |
| Localizer | Mask, aligned depth, calibration, camera-to-map transform | Map-frame 3D observation with track ID and timestamp |
| World state | Localized object observations | Stable ID, label, last-known pose, visibility, last seen time, optional relationships |
| Output | World-state snapshot and map/TF | Inspectable ROS 2 message/query or visualization |

Exact message/topic names, QoS, calibration, timestamps, frame conventions and units must be agreed before integration. Depth should be interpreted in documented units and positions represented in meters in an agreed common frame. SAM 2 masks alone do not provide class or 3D identity.

## Data model
The current dictionary maps a supplied string ID to `{"position": (x, y, z)}`. It is a tested baseline, not the final representation. The persistent world-state RFC (finalized November 25, still Proposed) compares a graph approach with simpler alternatives. Validate identity updates, occlusion/reappearance, relationship changes and query latency before committing to the final model.

## Deployment and production target
The Checkpoint 1 research target remains Isaac Sim / OSU HPC with an approved simulated scene observation through perception and world-state update to inspectable output. Simulation data generation is working per team reports, but the complete walking skeleton has not been deployed from a named commit. Do not substitute a passing scaffold test for a deployed research pipeline.

Next steps: agree exact software versions; validate one replayable RGB-D sample; test each component and shared interface separately; integrate a thin replay-to-state path on HPC; save the job log, configuration, input manifest and output tied to the commit. Proposed coordination owner: CJ Chavez, with Wade (simulation/HPC), Arstanbek (SLAM/ROS), Carter (evaluation), CJ (perception/camera), and Haddy (world state). Confirm the revised milestone with PNNL and instruction team; any alternative target needs documented agreement.

## Staging and rollback
Use approved recorded or synthetic fixtures locally and in CI before testing on HPC. Schema/interface and environment changes require reviewed PRs and relevant tests. Keep the previous working config and input manifest; revert a merged PR to restore the last known-good commit. Do not force-push main. Save run logs separately from source control.

## Deferred decisions and open technical questions
- Compatible Isaac Sim / ROS 2 / Ubuntu / CUDA / driver versions, SAM 2 and ZED SDK; Jazzy is a candidate, not confirmed.
- Required depth/calibration/pose metadata and RTAB-Map odometry mode; how to validate the sequence.
- Model variant, prompting, tracking and semantic labels; fixed evaluation subset.
- 3D localization owner and interface; graph versus dictionary, persistence policy, occlusion behavior and ROS 2 contract.
- Partner-approved metrics, detection range, objects per frame and real-camera validation scope.
