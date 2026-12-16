# Initial robotics research landscape

2026-12-16. Unranked candidates; no architecture or roadmap approved.

## Initial verified references
- ROS 2 architecture: https://github.com/ros2/ros_core_documentation/blob/master/source/developer_overview.rst ; rcl provides common C client support above rmw middleware abstraction. DDS/RTPS implementations handle communication/discovery. Review paper https://pubmed.ncbi.nlm.nih.gov/35544605/ .
- micro-ROS: https://github.com/micro-ROS/micro-ros.github.io/blob/master/_docs/concepts/client_library/introduction/index.md ; rcl+rclc C API and executor. https://index.ros.org/p/rclc/ reports Apache-2.0 and ament_cmake for Humble package. https://github.com/micro-ROS/micro-ros.github.io/blob/master/_docs/overview/ROS_2_feature_comparison/index.md documents supported actions, graph, discovery and limitations. Micro XRCE-DDS client/agent topology described at https://micro.ros.org/download/2021-04-13-ERF-bosch.pdf .
- Open-RMF: https://github.com/open-rmf/rmf and https://osrf.github.io/ros2multirobotbook/ ; heterogeneous fleet coordination and shared infrastructure including doors and lifts. Not a lightweight native port claim.

## Candidates for source audits (not yet verified in detail)
ROS 2 rcl/rmw/rclc, eProsima Micro-XRCE-DDS-Client and Micro-CDR, Cyclone DDS, Zenoh and rosbridge; URDF/SDF and tf2 for models/frames; Nav2, MoveIt 2, Orocos KDL, ros2_control, BehaviorTree.CPP; OpenCV, SLAM and sensor fusion; Gazebo/Webots simulation; KnowRob, IEEE 1872 CORA, SAREF4ROBO (status to verify), Open-RMF and Matter RVC. Audit native C/C++ source size, licenses, dependency closure, build assumptions, networking, memory and execution models. Links for follow-up: https://github.com/eProsima/Micro-XRCE-DDS-Client ; https://github.com/eProsima/Micro-CDR ; https://github.com/eclipse-cyclonedds/cyclonedds ; https://github.com/ros2/rcl ; https://github.com/ros2/rclc ; https://github.com/RobotWebTools/rosbridge_suite ; https://github.com/ros-navigation/navigation2 ; https://github.com/moveit/moveit2 ; https://github.com/BehaviorTree/BehaviorTree.CPP ; https://github.com/knowrob/knowrob .

## Alternatives to compare
Native ROS participant, embedded-style client via external agent, remote gateway, protocol-independent native adapter, selective algorithm port, or hybrid. No full ROS port presumed. Separate robot-side low-level control from high-level task requests, telemetry and semantic context. Owner clarification: AROS is the integration host for external robots, not a target for a complete robot execution platform. Evaluate native communication participants, gateways and adapters for that purpose; low-level physical control remains external. Algorithm ports are only relevant where justified by integration requirements. Shared room identifiers and robot coordinate frames require explicit mapping, not conflation. Home automation robot appliances need not depend on robotics runtime.

## Safety and qualification
Investigate authorization, local safety interlocks, watchdogs, stale telemetry, lost connectivity, cancellation, safe stop and human override. No hard real-time or safety certification claims. Simulation before physical testing; hardware availability and targets unknown. Record source hashes, licenses, dependency closures, resource budgets and positive/negative tests. No builds performed and no architecture selected.

## Owner scope clarification
The repository exists to bridge the existing AROS ecosystem and external robots. Prioritize discovery, capability mapping, task commands, telemetry, cancellation, connectivity, authorization and interoperability. Navigation, perception, manipulation and simulation are external-system interfaces or qualification references, not commitments to implement those stacks on AROS. No protocol or architecture selected.
