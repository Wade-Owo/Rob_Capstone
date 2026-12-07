# Requirements

## Problem statement
Build a persistent perception system for a robot workspace that uses RGB-D observations to identify relevant objects, estimate their 3D state, preserve that state over time and expose it through ROS 2. PNNL supplied a lab digital twin; headless simulation has produced test and training imagery. The ZED 2i camera arrived November 24, 2026, but live-camera integration is not yet verified.

## Functional requirements
- FR1: Receive synchronized RGB and depth observations from an approved simulated or physical source. Acceptance: replay one sample with timestamps, camera intrinsics and depth units without error.
- FR2: Detect or segment relevant workspace objects. Acceptance: produce at least one correctly associated instance mask or detection on an agreed labeled sample. A YOLO prototype was demonstrated outside main; SAM 2 integration is pending.
- FR3: Maintain persistent object identity as observations arrive. Partial evidence: `test_update_object_reuses_existing_identity` checks updating a supplied ID without duplicates; association across sensor frames remains unimplemented.
- FR4: Store and query 3D object position. Partial evidence: the same test verifies an updated supplied position. Estimating map-frame coordinates from RGB-D masks and poses remains unimplemented.
- FR5: Retain last-known state through temporary occlusion. Acceptance: a scripted absence and reappearance preserves the correct ID and last-known position without duplication.
- FR6: Expose world state through ROS 2. Acceptance: a subscriber receives the expected valid ID and updated state for each scripted observation change.
- FR7: Load the approved simulation scene. Acceptance: headless Isaac Sim loads the lab scene and produces inspectable outputs. Team-reported simulation imagery demonstrates this component; exact runtime versions still need documentation.
- FR8: Estimate camera pose and localize objects in a common map frame. Acceptance: RTAB-Map or an agreed alternative produces a pose/map from a calibrated sequence; an object observation is transformed into the map frame using aligned depth, calibration and pose.

## Non-functional requirements
- Keep components modular, with documented inputs, outputs, units, timestamps and frame conventions.
- Provide reproducible installation, sample-data tests and an inspectable output; record dependency versions and experiment settings.
- Preserve identity and last-known state over time; report failures and uncertainty rather than inventing detections.
- Never commit credentials, confidential material or partner-provided assets without explicit redistribution approval.

## Constraints
- Research capstone built from scratch for PNNL; the intended research compute target remains OSU HPC.
- Access to the partner scene, hardware and compute environment is subject to partner/institutional permissions.
- Isaac Sim, ROS 2, RTAB-Map, SAM 2 and ZED SDK must be compatible with available OS, GPU, driver and CUDA versions; exact installed versions are not yet verified together.
- The camera is available, but suitable synchronized sensor data and calibration must be verified. The 500 training images and three separate SLAM sequences are not yet proven sufficient for the integrated pipeline.
- Restricted datasets must remain in approved storage; public reproducibility uses an approved sample or independently generated fixture.

## Success metrics
Initial milestone: run one approved sample end to end on the intended compute target and save inspectable world-state output and a job log tied to the commit. CI must assert a known result and the quickstart must work from a clean clone. The present CI covers only supplied-ID position updates, not full sensor processing.

Proposed research targets (November 20, 2026 Workshop 5; confirm final metric wording with team): at least 80% correct annotated-object class and mask IoU >= 0.50 on a frozen evaluation subset; at least 18 of 20 scripted identity/occlusion transitions correct; 10 of 10 scripted ROS 2 state changes received correctly. These are targets, not measured results. Define the fixed sample, matching method and instrumentation before formal evaluation.

## Non-goals
Robot motion planning or control; production-ready general-purpose perception at the fall checkpoint; unapproved public distribution of partner data; selecting a final data model without prototype evidence.

## Open questions
Exact runtime versions and ROS 2 bridge; availability of metric depth, intrinsics, timestamps and transforms; SAM 2 prompting/association and model compatibility; RTAB-Map input requirements and odometry; ownership of 3D localization; final world-state schema and ROS interfaces; realistic detection range and object counts; evaluation split and partner-approved deployment criteria.
