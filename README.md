# AROS Robotics

A native robotics framework for AROS, exploring robot modeling, perception, navigation, manipulation, autonomous behavior, and AI agent integration.

## Status
Research only. No architecture, implementation roadmap, ABI, library name, dependency or project license has been selected. No hardware or platform qualification is claimed.

## Scope
Robot identity and capabilities, communication, perception, localization, mapping, navigation, kinematics, manipulation, task execution, semantic knowledge, simulation, multi-robot coordination and safety. Evaluate local, embedded and remote execution, including interoperability with existing robotic systems rather than assuming a full ROS 2 port.

## Related projects
[AROS Home Automation](https://github.com/JJDSNT/aros-homeautomation) owns its proposed residential inventory and spatial semantics; robotics may consume shared environment knowledge without requiring either project to depend on the other. [AROS Sapience](https://github.com/JJDSNT/aros-sapience) and its Agents, MCP, Flow and Inference components are potential integration partners, not mandatory dependencies. Matter Express is unaffected.

## Research
See [initial research inventory](docs/research/initial-landscape.md). Compare existing implementations before choosing architecture; preserve pinned revisions, licenses, dependency closures, resource measurements, negative results and qualification evidence. Safety-critical control must not rely solely on a language model.
