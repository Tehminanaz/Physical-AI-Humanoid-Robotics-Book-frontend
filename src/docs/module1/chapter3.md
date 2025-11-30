---
sidebar_position: 3
title: "Chapter 3: Introduction to ROS 2 - Architecture and Core Concepts"
description: "Understanding the ROS 2 ecosystem, nodes, topics, services, and actions"
---

# Chapter 3: Introduction to ROS 2 - Architecture and Core Concepts

## Overview

**Robot Operating System 2 (ROS 2)** is the next-generation robotics middleware framework designed to support the development of complex robot applications. Unlike its predecessor ROS 1, ROS 2 is built from the ground up to address the needs of production robotics systems, including:

- **Real-time performance**: Deterministic behavior for safety-critical applications
- **Multi-robot systems**: Native support for distributed robot fleets
- **Security**: Authentication, encryption, and access control
- **Cross-platform compatibility**: Linux, Windows, macOS support
- **Industrial-grade reliability**: Suitable for commercial deployment

ROS 2 provides a rich ecosystem of tools, libraries, and conventions that enable developers to build modular, reusable robotics software. Understanding its architecture and core concepts is essential for modern robotics development.

## Key Concepts

### The ROS 2 Ecosystem

ROS 2 is more than just a software library—it's a comprehensive ecosystem consisting of:

#### Core Components
- **rclcpp**: C++ client library for ROS 2
- **rclpy**: Python client library for ROS 2
- **rmw (ROS Middleware)**: Abstraction layer over DDS implementations
- **rcl (ROS Client Library)**: Language-agnostic core functionality
- **rosidl**: Interface definition and code generation

#### Build System
- **ament**: Build system based on CMake and Python setuptools
- **colcon**: Command-line tool for building multiple packages
- **Package structure**: Standardized organization for ROS 2 code

#### Tools and Utilities
- **ros2 CLI**: Command-line interface for introspection and debugging
- **rviz2**: 3D visualization tool for robot state and sensor data
- **rqt**: Qt-based GUI tools for monitoring and debugging
- **rosbag2**: Data recording and playback for testing and analysis

### Data Distribution Service (DDS)

ROS 2 is built on top of **DDS (Data Distribution Service)**, a proven middleware standard for real-time, distributed systems.

#### DDS Architecture
- **Publish-Subscribe model**: Decoupled communication between nodes
- **Discovery**: Automatic detection of publishers and subscribers
- **Quality of Service (QoS)**: Configurable reliability, durability, and latency
- **Data-centric**: Focus on data types rather than endpoints

#### DDS Implementations
ROS 2 supports multiple DDS vendors through the rmw abstraction:
- **Fast DDS (eProsima)**: Default DDS implementation, high performance
- **Cyclone DDS (Eclipse)**: Lightweight, efficient, open-source
- **Connext DDS (RTI)**: Commercial-grade, certified for safety-critical systems
- **GurumDDS**: Optimized for embedded systems

#### Advantages of DDS
- **Interoperability**: Standard protocol enables cross-vendor communication
- **Scalability**: Supports thousands of nodes and topics
- **Reliability**: Configurable QoS policies for different use cases
- **Real-time**: Deterministic communication for time-critical applications

### Nodes

**Nodes** are the fundamental building blocks of ROS 2 applications—independent processes that perform specific computations.

#### Node Characteristics
- **Modularity**: Each node has a single, well-defined responsibility
- **Independence**: Nodes run in separate processes for fault isolation
- **Communication**: Nodes interact via topics, services, and actions
- **Lifecycle**: Managed lifecycle states for controlled startup/shutdown

#### Node Design Principles
- **Single Responsibility**: One node, one purpose (e.g., camera driver, path planner)
- **Reusability**: Generic nodes can be reused across different robots
- **Composability**: Nodes can be combined to create complex behaviors
- **Testability**: Independent nodes are easier to test in isolation

#### Example Nodes in a Mobile Robot
- **Camera driver node**: Publishes image data from camera sensor
- **Laser scanner node**: Publishes laser scan data
- **Localization node**: Estimates robot position using sensor data
- **Path planning node**: Computes collision-free paths to goals
- **Motor controller node**: Sends velocity commands to robot wheels

### Topics

**Topics** implement the publish-subscribe communication pattern, enabling asynchronous, many-to-many data flow.

#### Topic Characteristics
- **Asynchronous**: Publishers and subscribers operate independently
- **Decoupled**: Publishers don't know about subscribers and vice versa
- **Many-to-many**: Multiple publishers and subscribers per topic
- **Typed**: Each topic has a specific message type

#### Message Types
ROS 2 uses strongly-typed messages defined in `.msg` files:

```
# Example: geometry_msgs/msg/Twist.msg
Vector3 linear
  float64 x
  float64 y
  float64 z
Vector3 angular
  float64 x
  float64 y
  float64 z
```

#### Common Standard Messages
- **sensor_msgs**: Camera images, laser scans, IMU data, point clouds
- **geometry_msgs**: Poses, twists, transforms, polygons
- **nav_msgs**: Odometry, paths, occupancy grids
- **std_msgs**: Basic types (Int32, String, Bool, etc.)

#### Topic Best Practices
- **Descriptive names**: Use clear, hierarchical naming (e.g., `/robot1/camera/image_raw`)
- **Appropriate frequency**: Match publishing rate to application needs
- **Message design**: Keep messages focused and avoid unnecessary data
- **Namespacing**: Use namespaces to organize topics logically

### Services

**Services** provide synchronous, request-response communication for operations that require immediate feedback.

#### Service Characteristics
- **Synchronous**: Client waits for server response
- **One-to-one**: Single client communicates with single server
- **Typed**: Request and response have specific message types
- **Blocking**: Client execution pauses until response received

#### Service vs. Topic
Use **services** when:
- You need confirmation that an operation completed
- The operation is infrequent or event-driven
- You require a response with specific data

Use **topics** when:
- Data flows continuously (sensor streams)
- Multiple nodes need the same data
- Asynchronous communication is acceptable

#### Example Services
- **Set parameters**: Configure node behavior at runtime
- **Trigger actions**: Start/stop recording, reset odometry
- **Query state**: Get current robot pose, battery level
- **Compute results**: Inverse kinematics, path planning

#### Service Definition Example
```
# Example: std_srvs/srv/SetBool.srv
bool data  # Request
---
bool success  # Response
string message
```

### Actions

**Actions** are designed for long-running tasks that require feedback and can be preempted (cancelled).

#### Action Characteristics
- **Asynchronous**: Client doesn't block while action executes
- **Feedback**: Server provides periodic progress updates
- **Preemptable**: Client can cancel action mid-execution
- **Result**: Final outcome returned when action completes

#### Action Components
1. **Goal**: Desired outcome (e.g., "navigate to position X, Y")
2. **Feedback**: Periodic updates (e.g., "50% complete, current position...")
3. **Result**: Final status (e.g., "success" or "failed: obstacle detected")

#### Example Actions
- **Navigation**: Move robot to goal pose with obstacle avoidance
- **Manipulation**: Grasp object and place it at target location
- **Trajectory execution**: Follow joint trajectory with progress feedback
- **Mapping**: Build map of environment with incremental updates

#### Action Definition Example
```
# Example: nav2_msgs/action/NavigateToPose.action
geometry_msgs/PoseStamped pose  # Goal
---
std_msgs/Empty result  # Result
---
geometry_msgs/PoseStamped current_pose  # Feedback
builtin_interfaces/Duration navigation_time
```

### Quality of Service (QoS)

**QoS policies** allow fine-grained control over communication behavior, enabling ROS 2 to meet diverse application requirements.

#### Key QoS Policies

**Reliability**:
- **Best Effort**: Fast, lossy communication (suitable for sensor data)
- **Reliable**: Guaranteed delivery with retransmission (suitable for commands)

**Durability**:
- **Volatile**: New subscribers only receive future messages
- **Transient Local**: New subscribers receive recent historical messages

**History**:
- **Keep Last N**: Store only the N most recent messages
- **Keep All**: Store all messages (limited by resource constraints)

**Deadline**:
- Specifies maximum time between messages
- Triggers callback if deadline missed

**Lifespan**:
- Messages expire after specified duration
- Prevents stale data from being processed

#### QoS Profiles
ROS 2 provides predefined QoS profiles for common scenarios:
- **Sensor Data**: Best effort, volatile, keep last 10
- **Parameters**: Reliable, transient local, keep last 1000
- **Services**: Reliable, volatile, keep last 10
- **System Default**: Reliable, volatile, keep last 10

#### Choosing QoS Policies
Consider:
- **Data criticality**: Commands need reliability, sensor data can tolerate loss
- **Network conditions**: Wireless networks may require different settings
- **Latency requirements**: Best effort reduces latency at cost of reliability
- **Resource constraints**: History depth affects memory usage

### Client Libraries (rclcpp/rclpy)

ROS 2 provides client libraries for multiple programming languages, with C++ and Python being the most widely used.

#### rclcpp (C++)
**Advantages**:
- High performance, low latency
- Suitable for real-time control loops
- Direct access to hardware interfaces
- Efficient memory management

**Use cases**:
- Motor controllers and low-level drivers
- High-frequency sensor processing
- Time-critical perception and control
- Resource-constrained embedded systems

**Example Node Structure**:
```cpp
class MyNode : public rclcpp::Node {
public:
  MyNode() : Node("my_node") {
    publisher_ = create_publisher<std_msgs::msg::String>("topic", 10);
    timer_ = create_wall_timer(
      std::chrono::milliseconds(500),
      std::bind(&MyNode::timer_callback, this));
  }
private:
  void timer_callback() {
    auto message = std_msgs::msg::String();
    message.data = "Hello, ROS 2!";
    publisher_->publish(message);
  }
  rclcpp::Publisher<std_msgs::msg::String>::SharedPtr publisher_;
  rclcpp::TimerBase::SharedPtr timer_;
};
```

#### rclpy (Python)
**Advantages**:
- Rapid prototyping and development
- Extensive scientific libraries (NumPy, SciPy, OpenCV)
- Easier to learn and debug
- Ideal for high-level logic and coordination

**Use cases**:
- Behavior coordination and state machines
- Data analysis and visualization
- Machine learning integration
- Rapid algorithm prototyping

**Example Node Structure**:
```python
class MyNode(Node):
    def __init__(self):
        super().__init__('my_node')
        self.publisher_ = self.create_publisher(String, 'topic', 10)
        self.timer = self.create_timer(0.5, self.timer_callback)
    
    def timer_callback(self):
        msg = String()
        msg.data = 'Hello, ROS 2!'
        self.publisher_.publish(msg)
```

## Real Robotics Examples

### Mobile Robot Using ROS 2 for Navigation

#### TurtleBot 4
**Platform**: Differential drive mobile robot with ROS 2 Humble
**Sensors**:
- **Oak-D Pro camera**: RGB-D perception
- **RPLIDAR A1**: 2D laser scanning
- **IMU**: Orientation and acceleration

**ROS 2 Nodes**:
- **`/oakd_camera`**: Publishes camera images and depth data
- **`/rplidar_node`**: Publishes laser scan data
- **`/robot_state_publisher`**: Publishes robot URDF and transforms
- **`/amcl`**: Adaptive Monte Carlo Localization for pose estimation
- **`/bt_navigator`**: Behavior tree-based navigation
- **`/controller_server`**: Local trajectory planning and control

**Topics**:
- `/camera/color/image_raw` (sensor_msgs/Image)
- `/scan` (sensor_msgs/LaserScan)
- `/odom` (nav_msgs/Odometry)
- `/cmd_vel` (geometry_msgs/Twist)
- `/map` (nav_msgs/OccupancyGrid)

**Services**:
- `/global_costmap/clear_entirely_global_costmap`
- `/reinitialize_global_localization`

**Actions**:
- `/navigate_to_pose` (nav2_msgs/action/NavigateToPose)
- `/follow_path` (nav2_msgs/action/FollowPath)

### Industrial Manipulator with ROS 2

#### Universal Robots UR10e with MoveIt 2
**Control Architecture**:
- **Hardware interface**: Communicates with robot controller via Ethernet
- **Joint state publisher**: Publishes current joint positions
- **MoveIt 2**: Motion planning and execution
- **Gripper controller**: Manages end-effector

**Key Nodes**:
- `/ur_robot_driver`: Hardware interface to UR controller
- `/move_group`: MoveIt 2 motion planning node
- `/robotiq_gripper_controller`: Gripper control node

**Communication Patterns**:
- **Topics**: Joint states, robot status, sensor data
- **Services**: Set I/O, query robot state
- **Actions**: Execute trajectory, move to pose

## Hands-on Tasks

### Task 1: Study ROS 2 Architecture

**Objective**: Develop a comprehensive understanding of ROS 2's architectural design and components.

**Instructions**:
1. Create a detailed diagram showing the ROS 2 software stack:
   - Application layer (nodes, topics, services, actions)
   - Client library layer (rclcpp, rclpy)
   - ROS middleware layer (rmw)
   - DDS layer
   - Operating system and network layer

2. Research and document:
   - How DDS discovery works
   - The role of the rmw abstraction layer
   - Differences between ROS 1 and ROS 2 architecture
   - Security features in ROS 2 (SROS2)

3. Analyze the trade-offs:
   - DDS overhead vs. flexibility
   - Multiple DDS implementations: pros and cons
   - When to use ROS 2 vs. other robotics frameworks

**Deliverable**: Architecture diagram with detailed annotations and 800-1000 word analysis

### Task 2: Analyze Node Communication Patterns

**Objective**: Understand how different communication mechanisms are used in real robot systems.

**Instructions**:
1. Study the TurtleBot 4 or another ROS 2 robot's node graph
2. Identify and categorize all communication patterns:
   - Which nodes use topics? For what data?
   - Which nodes provide services? What operations?
   - Which nodes implement actions? What long-running tasks?

3. Analyze design decisions:
   - Why is sensor data published on topics?
   - Why are certain operations implemented as services vs. actions?
   - How does QoS configuration affect system behavior?

4. Design a node graph for a hypothetical robot application:
   - Define 5-7 nodes with clear responsibilities
   - Specify topics, services, and actions
   - Choose appropriate message types and QoS policies
   - Justify your design choices

**Deliverable**: Node graph diagram, communication analysis (600-800 words), and design justification

### Task 3: Design a ROS 2 System

**Objective**: Apply ROS 2 concepts to design a complete robot system architecture.

**Scenario**: Design a ROS 2 system for an autonomous delivery robot that:
- Navigates indoor environments
- Detects and avoids obstacles
- Delivers packages to specified locations
- Provides status updates to a remote operator

**Instructions**:
1. **Node Design**:
   - Identify required nodes (minimum 8)
   - Define each node's responsibility
   - Specify programming language (C++ or Python) with justification

2. **Communication Design**:
   - Define all topics with message types and QoS policies
   - Specify services for configuration and queries
   - Design actions for long-running tasks (navigation, delivery)

3. **Data Flow**:
   - Create a data flow diagram showing information flow
   - Identify critical paths and potential bottlenecks
   - Specify update rates for each topic

4. **Failure Handling**:
   - How does the system handle node failures?
   - What happens if communication is lost?
   - How are errors reported and recovered?

**Deliverable**: Complete system design document (1200-1500 words) with diagrams

## Expected Output

### ROS 2 System Architecture Diagram and Design Document

Your submission should include:

#### 1. Architecture Analysis (800-1000 words)
- Layered architecture diagram of ROS 2 stack
- Explanation of each layer's role and responsibilities
- DDS integration and discovery mechanism
- Comparison with ROS 1 architecture
- Security and real-time capabilities
- Trade-off analysis

#### 2. Communication Pattern Analysis (600-800 words)
- Node graph for chosen robot system
- Categorization of communication patterns
- Analysis of design decisions
- QoS policy implications
- Your own robot system design with justification

#### 3. Complete System Design (1200-1500 words)
- System overview and requirements
- Node architecture with 8+ nodes
- Complete topic/service/action specifications
- Data flow diagrams
- QoS policy selections with rationale
- Failure handling and recovery strategies
- Performance considerations
- Scalability analysis

### Formatting Requirements
- Use standard ROS 2 diagram conventions
- Include UML or similar notation for node graphs
- Provide clear legends for all diagrams
- Use tables to organize topic/service/action specifications
- Total length: 2600-3300 words

### Assessment Criteria
- **Architectural understanding**: Depth of ROS 2 knowledge
- **Design quality**: Appropriate use of ROS 2 patterns
- **Justification**: Clear reasoning for design choices
- **Completeness**: All required components specified
- **Practicality**: Feasibility of proposed design

## Key Takeaways

1. **ROS 2 is built on DDS** - Provides real-time, reliable, distributed communication

2. **Nodes are independent processes** - Modularity and fault isolation are core design principles

3. **Topics enable asynchronous data flow** - Ideal for sensor streams and continuous data

4. **Services provide synchronous request-response** - Used for infrequent operations requiring confirmation

5. **Actions support long-running tasks** - Enable feedback and cancellation for complex operations

6. **QoS policies are crucial** - Configure reliability, durability, and history for different use cases

7. **Client libraries support multiple languages** - C++ for performance, Python for rapid development

8. **ROS 2 is production-ready** - Designed for commercial robotics with security and real-time support

## Further Reading

### Official Documentation
- ROS 2 Documentation: https://docs.ros.org/
- ROS 2 Design Documents: https://design.ros2.org/
- DDS Specification: https://www.omg.org/spec/DDS/

### Books
- Newbury, R., & Cosgun, A. (2021). *ROS 2 Robotics Developer Guide*. Packt Publishing.
- Goebel, P. (2020). *ROS Robot Programming*. ROBOTIS.

### Tutorials
- ROS 2 Tutorials: https://docs.ros.org/en/humble/Tutorials.html
- The Construct ROS 2 Courses
- ROS 2 Navigation (Nav2) documentation

### Community
- ROS Discourse: https://discourse.ros.org/
- ROS Answers: https://answers.ros.org/
- GitHub: https://github.com/ros2

---

**Previous Chapter**: [Chapter 2: Robotics Fundamentals - Kinematics and Dynamics](./chapter2.md)

**Next Chapter**: [Chapter 4: Gazebo Simulation for Robotics Development](./chapter4.md)
