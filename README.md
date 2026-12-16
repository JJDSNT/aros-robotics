# AROS Robotics

A native integration layer connecting the AROS ecosystem to external robotic systems.

## Status
Research only. No architecture, implementation roadmap, ABI, library name, dependency or project license has been selected. No hardware or platform qualification is claimed.

## Scope
Robot discovery, identity, capability descriptions, commands, task requests, telemetry, events, spatial context and integration with AROS applications and agents. External robots retain responsibility for physical control, navigation, perception and safety mechanisms. Research these domains only as needed to interoperate with external systems. A native robotics execution platform or full ROS 2 port is not the project objective.

## Related projects
[AROS Home Automation](https://github.com/JJDSNT/aros-homeautomation) owns its proposed residential inventory and spatial semantics; robotics may consume shared environment knowledge without requiring either project to depend on the other. [AROS Sapience](https://github.com/JJDSNT/aros-sapience) and its Agents, MCP, Flow and Inference components are potential integration partners, not mandatory dependencies. Matter Express is unaffected.

## Research
See [initial research inventory](docs/research/initial-landscape.md). Compare existing implementations before choosing architecture; preserve pinned revisions, licenses, dependency closures, resource measurements, negative results and qualification evidence. Safety-critical control must not rely solely on a language model.
