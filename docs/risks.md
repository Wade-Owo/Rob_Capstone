# Risk Register

Single project risk register, updated December 6, 2026. Owners below are proposed based on current responsibilities; confirm at the next team meeting.

| Rank | Risk | Owner | Status / mitigation |
| --- | --- | --- | --- |
| High | Software versions across Isaac Sim, ROS 2, RTAB-Map, SAM 2 and ZED SDK may be incompatible. | Wade Owojori / Arstanbek Bulanbekov | Record exact installed versions and supported combinations; run independent smoke tests; agree a stack or bridge. |
| High | The end-to-end research walking skeleton has not been deployed. | CJ Chavez / team | Agree the smallest replay-to-state path, integration order and revised date; record an HPC job log and output. |
| High | Simulation sequences may lack synchronized metric depth, calibration, timestamps, pose or TF needed for SLAM and 3D localization. | Wade Owojori / Arstanbek Bulanbekov | Inventory and validate one sequence before integration; request missing outputs from the simulation owner. |
| High | Broad tasks and delayed handoffs can leave components untested until integration. | Haddy Alnasser / team | Use weekly deliverables with concrete evidence, pairwise handoffs and early blocker escalation. |
| Medium | The YOLO baseline or planned SAM 2 approach may not generalize to live camera data or maintain instance identity. | CJ Chavez / Carter Cripe | Freeze evaluation split, compare metrics and test recorded sequences; validate ZED data after simulation baseline. |
| Medium | World-state representation and localization contract are not finalized. | Haddy Alnasser | Test dictionary baseline against proposed graph; agree shared observation schema and localization ownership. |
| Medium | Direct commits and unmerged draft code weaken review traceability. | Team | Preserve history; use reviewed PRs and green CI for future changes, link issues/artifacts and review evidence. |
| Medium | Restricted partner data may be redistributed accidentally. | Wade Owojori / team | Keep archives outside public Git until explicit approval; document approved access, provenance and reproducibility. |

## External prerequisites
| Prerequisite | Requester / date | Status and next step |
| --- | --- | --- |
| PNNL USD twin and textures | Team; supplied before Checkpoint 1 | Available; headless image generation reported. Keep external. |
| HPC allocation / Isaac Sim | Wade; requested before Checkpoint 1 | Simulation used; exact GPU/driver/OS/Isaac Sim versions and full-pipeline run pending. |
| Compatible ROS 2 stack | Wade / Arstanbek; PNNL requested version matrix Dec 2 | Candidate distributions discussed; verify bridge and dependencies, then agree versions. |
| ZED 2i physical camera | CJ / team; requested before Checkpoint 1 | Received Nov 24; SDK/wrapper compatibility and calibrated stream pending. |
| Partner approval for data redistribution | Team; date of any formal request not recorded | Not established; obtain written permission before publishing archives. |
| Partner/instruction team milestone and evaluation agreement | CJ / team; target recorded at Checkpoint 1; PNNL feedback Dec 2 | Revised date, test ranges, data needs and shipping acceptance remain to be confirmed. |
