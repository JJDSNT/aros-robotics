# AROS Robotics

A native robotics integration layer for AROS, connecting external robots and their sensory and actuation capabilities to the AROS Sapience ecosystem.

## Status
Research only. No architecture, implementation roadmap, ABI, library name, dependency or project license has been selected. No hardware or platform qualification is claimed.

## Scope
Robot discovery, identity, capability descriptions, commands, task requests, telemetry, events, spatial context and integration with AROS applications and agents. External robots retain responsibility for physical control, navigation and local safety mechanisms; Sapience may independently interpret sensor data and make higher-level decisions. Research these domains only as needed to interoperate with external systems. A native robotics execution platform or full ROS 2 port is not the project objective.

## Related projects
[AROS Home Automation](https://github.com/JJDSNT/aros-homeautomation) owns its proposed residential inventory and spatial semantics; robotics may consume shared environment knowledge without requiring either project to depend on the other. [AROS Sapience](https://github.com/JJDSNT/aros-sapience) and its Agents, MCP, Flow and Inference components are potential integration partners, not mandatory dependencies. Matter Express is unaffected.

## Research
See [initial research inventory](docs/research/initial-landscape.md). Compare existing implementations before choosing architecture; preserve pinned revisions, licenses, dependency closures, resource measurements, negative results and qualification evidence. Safety-critical control must not rely solely on a language model.

## Open Standards First

Prioritize open standards, publicly documented specifications, interoperable interfaces and reusable open-source implementations. Evaluate specification and implementation licenses separately, alongside portability, resource costs, security, maturity and conformance evidence. Isolate proprietary protocols behind adapters where practical. Introduce custom protocols or interfaces only when existing standards cannot adequately satisfy requirements, and document the rationale. This principle does not select a protocol, dependency or architecture, nor change existing implementation priorities.

## Bidirectional sensory integration (research)

Investigate discovery and access to camera/video, LiDAR/point clouds, depth, audio, IMU, odometry and other external sensors. Support research into raw, processed and semantic representations, streaming, timestamps, synchronization, coordinate frames, calibration, units, compression, provenance, freshness, bandwidth and bounded buffering. Investigate task requests, progress, cancellation, authorization and observed outcomes without bypassing robot-side safety controls. Home Automation semantic room identities may be associated with robot geometric maps through explicit mappings; neither project requires the other. Evaluate open standards and existing implementations before selecting interfaces. No implementation or conformance is claimed.
