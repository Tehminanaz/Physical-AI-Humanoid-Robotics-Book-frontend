---
sidebar_position: 2
title: "Chapter 2: Robotics Fundamentals - Kinematics and Dynamics"
description: "Understanding robot motion, forces, and inverse/forward kinematics"
---

# Chapter 2: Robotics Fundamentals - Kinematics and Dynamics

## Overview

Kinematics and dynamics form the mathematical foundation for understanding and controlling robot motion. **Kinematics** studies the geometry of motion without considering the forces that cause it, while **dynamics** analyzes the relationship between forces, torques, and resulting motion. Together, these disciplines enable us to:

- Predict where a robot's end-effector will be given joint angles (forward kinematics)
- Calculate required joint angles to reach a desired position (inverse kinematics)
- Determine the forces and torques needed to execute desired motions (inverse dynamics)
- Understand how robots respond to external forces and disturbances

Mastering these concepts is essential for designing robot controllers, planning trajectories, and ensuring safe and precise robot operation.

## Key Concepts

### Degrees of Freedom (DOF)

**Degrees of Freedom** represent the number of independent parameters needed to fully specify a robot's configuration.

#### Spatial DOF
In 3D space, a rigid body has **6 DOF**:
- **3 translational DOF**: Movement along X, Y, Z axes
- **3 rotational DOF**: Rotation about X, Y, Z axes (roll, pitch, yaw)

#### Robot DOF
A robot manipulator's DOF equals the number of independent joint variables:
- **Planar 2-DOF arm**: Two revolute joints, operates in a plane
- **SCARA robot**: 4 DOF (3 revolute + 1 prismatic), specialized for pick-and-place
- **6-DOF industrial arm**: Can reach any position and orientation in its workspace
- **7-DOF collaborative robot**: Redundant DOF allows obstacle avoidance while maintaining end-effector pose

#### Redundancy and Underactuation
- **Redundant robots** (DOF > 6): Multiple joint configurations can achieve the same end-effector pose, enabling obstacle avoidance and singularity avoidance
- **Underactuated robots** (DOF < 6): Cannot reach all possible poses, but may be simpler and more cost-effective for specific tasks

### Joint Types

Robots use various joint types, each with distinct kinematic properties:

#### Revolute Joint (R)
- **Motion**: Rotation about a fixed axis
- **Range**: Typically ±180° or continuous rotation
- **Examples**: Shoulder, elbow, wrist joints
- **Advantages**: Compact, high precision, common in industrial robots
- **Parameter**: Joint angle θ

#### Prismatic Joint (P)
- **Motion**: Linear translation along an axis
- **Range**: Limited by physical stroke length
- **Examples**: Cartesian robots, telescoping arms
- **Advantages**: Simple kinematics, high stiffness
- **Parameter**: Linear displacement d

#### Spherical Joint (S)
- **Motion**: 3-DOF rotation (like a ball-and-socket)
- **Examples**: Human shoulder, some humanoid robots
- **Advantages**: Large workspace, natural motion
- **Challenges**: Complex mechanics, difficult to actuate precisely

#### Other Joint Types
- **Cylindrical**: Combined rotation and translation
- **Screw (helical)**: Coupled rotation and translation
- **Universal joint**: 2-DOF rotation

### Forward Kinematics

**Forward kinematics** computes the end-effector position and orientation given joint angles.

#### Denavit-Hartenberg (DH) Parameters
The DH convention provides a systematic method for describing robot kinematics using 4 parameters per link:

1. **θ (theta)**: Joint angle (rotation about z-axis)
2. **d**: Link offset (translation along z-axis)
3. **a (alpha)**: Link length (translation along x-axis)
4. **α (alpha)**: Link twist (rotation about x-axis)

#### Homogeneous Transformation Matrices
Each joint's transformation is represented as a 4×4 matrix:

```
T = [R  p]
    [0  1]
```

Where:
- **R**: 3×3 rotation matrix
- **p**: 3×1 position vector

The complete forward kinematics is the product of individual transformations:

```
T_base_to_end = T₁ × T₂ × T₃ × ... × Tₙ
```

#### Example: 2-DOF Planar Arm
For a simple 2-link planar arm:
- Link 1 length: L₁, joint angle: θ₁
- Link 2 length: L₂, joint angle: θ₂

End-effector position:
```
x = L₁cos(θ₁) + L₂cos(θ₁ + θ₂)
y = L₁sin(θ₁) + L₂sin(θ₁ + θ₂)
```

### Inverse Kinematics

**Inverse kinematics** (IK) solves for joint angles that achieve a desired end-effector pose—a more challenging problem than forward kinematics.

#### Analytical Solutions
For simple robots (e.g., 6-DOF arms with spherical wrists), closed-form solutions exist:
- **Advantages**: Fast computation, exact solutions
- **Limitations**: Only available for specific robot geometries
- **Example**: PUMA robot has well-known analytical IK solution

#### Numerical Methods
For complex robots, iterative numerical methods are used:

**Jacobian-based methods**:
- Compute the Jacobian matrix J relating joint velocities to end-effector velocities
- Iteratively update joint angles: Δθ = J⁻¹ Δx
- **Challenges**: Singularities (where J becomes non-invertible), local minima

**Optimization-based methods**:
- Formulate IK as an optimization problem minimizing position/orientation error
- Can incorporate constraints (joint limits, obstacle avoidance)
- **Examples**: Gradient descent, Levenberg-Marquardt, CCD (Cyclic Coordinate Descent)

#### Multiple Solutions
IK often has multiple valid solutions (e.g., "elbow up" vs. "elbow down"):
- Selection criteria: Minimize joint motion, avoid singularities, respect joint limits
- Continuity: Choose solution closest to current configuration

### The Jacobian Matrix

The **Jacobian** J is a fundamental tool relating joint space to task space:

```
ẋ = J(θ) θ̇
```

Where:
- **ẋ**: End-effector velocity (linear and angular)
- **θ̇**: Joint velocities
- **J(θ)**: Jacobian matrix (configuration-dependent)

#### Applications
- **Velocity kinematics**: Convert joint velocities to end-effector velocities
- **Inverse kinematics**: Compute required joint velocities for desired end-effector motion
- **Singularity analysis**: Identify configurations where the robot loses DOF
- **Force mapping**: Relate joint torques to end-effector forces

#### Singularities
**Kinematic singularities** occur when J loses rank (becomes non-invertible):
- **Workspace boundary singularities**: Robot fully extended or retracted
- **Internal singularities**: Specific configurations where DOF are lost
- **Consequences**: Infinite joint velocities required, loss of controllability
- **Avoidance**: Trajectory planning to stay away from singular configurations

### Robot Dynamics

**Dynamics** describes how forces and torques produce motion, governed by the **Euler-Lagrange equations**:

```
τ = M(θ)θ̈ + C(θ,θ̇)θ̇ + G(θ)
```

Where:
- **τ**: Joint torques
- **M(θ)**: Mass/inertia matrix (configuration-dependent)
- **C(θ,θ̇)**: Coriolis and centrifugal forces
- **G(θ)**: Gravity forces

#### Components of Robot Dynamics

**Inertia Matrix M(θ)**:
- Represents the robot's resistance to acceleration
- Symmetric, positive-definite matrix
- Configuration-dependent (changes with joint angles)

**Coriolis and Centrifugal Terms C(θ,θ̇)**:
- Velocity-dependent forces
- Arise from motion in rotating reference frames
- Important at high speeds

**Gravity Terms G(θ)**:
- Forces due to gravitational acceleration
- Configuration-dependent
- Must be compensated for precise control

#### Forward vs. Inverse Dynamics

**Forward Dynamics**: Given torques τ, compute resulting accelerations θ̈
- Used in simulation to predict robot motion
- Computationally intensive (requires inverting M(θ))

**Inverse Dynamics**: Given desired accelerations θ̈, compute required torques τ
- Used in model-based control (computed torque control)
- More efficient than forward dynamics

## Real Robotics Examples

### Industrial Robotic Arms

#### KUKA KR QUANTEC
- **Configuration**: 6-DOF articulated arm
- **Payload**: Up to 300 kg
- **Reach**: Up to 3.9 m
- **Applications**: Automotive assembly, material handling, welding
- **Kinematics**: Spherical wrist design enables analytical IK solution
- **Control**: Advanced dynamics compensation for high-speed operation

#### ABB IRB 6700
- **Configuration**: 6-DOF with various reach/payload options
- **Payload**: 150-300 kg
- **Applications**: Heavy material handling, machine tending
- **Features**: Optimized kinematics for large work envelope
- **Dynamics**: Robust design handles high accelerations and payloads

### Collaborative Robots (Cobots)

#### Universal Robots UR10e
- **DOF**: 6 revolute joints
- **Payload**: 12.5 kg
- **Reach**: 1300 mm
- **Safety**: Force/torque sensing, compliant joints
- **Kinematics**: Designed for easy programming and redeployment
- **Dynamics**: Lightweight design with low inertia for safe human interaction

### Humanoid Robots

#### Boston Dynamics Atlas
- **Total DOF**: 28 (including legs, arms, torso, head)
- **Height**: 1.5 m, Weight: 89 kg
- **Locomotion**: 12 DOF in legs for dynamic walking, running, jumping
- **Manipulation**: 7 DOF per arm for dexterous tasks
- **Dynamics**: Whole-body dynamics for balance and agile motion
- **Control**: Model predictive control with real-time dynamics computation

## Hands-on Tasks

### Task 1: Calculate Forward Kinematics for a 2-DOF Arm

**Objective**: Develop proficiency in forward kinematics calculations.

**Given**:
- Link 1 length: L₁ = 1.0 m
- Link 2 length: L₂ = 0.8 m
- Joint angles: θ₁ = 30°, θ₂ = 45°

**Instructions**:
1. Draw a diagram of the 2-DOF planar arm showing links, joints, and coordinate frames
2. Derive the forward kinematics equations from first principles
3. Calculate the end-effector position (x, y) for the given joint angles
4. Verify your calculation using geometric reasoning
5. Compute the end-effector position for 5 additional joint angle combinations
6. Plot the workspace (reachable positions) by varying θ₁ and θ₂ over their full range

**Deliverable**: Mathematical derivation, numerical calculations, and workspace plot

### Task 2: Derive Equations of Motion for a Simple Pendulum

**Objective**: Understand the fundamentals of robot dynamics through a simple system.

**System**: A simple pendulum with:
- Mass m at the end of a massless rod of length L
- Pivot point at the origin
- Angle θ from vertical

**Instructions**:
1. Define the system's kinetic and potential energy
2. Apply the Euler-Lagrange equation to derive the equation of motion
3. Identify the inertia, Coriolis, and gravity terms
4. Analyze the linearized dynamics for small angles
5. Discuss how this relates to a 1-DOF robot joint

**Expected Equation of Motion**:
```
τ = mL²θ̈ + mgL sin(θ)
```

**Extension**: Consider a double pendulum (2-DOF) and derive its equations of motion

### Task 3: Inverse Kinematics Analysis

**Objective**: Understand the challenges and solutions for inverse kinematics.

**Instructions**:
1. For the 2-DOF planar arm from Task 1, derive the analytical inverse kinematics solution
2. Identify conditions where multiple solutions exist (e.g., "elbow up" vs. "elbow down")
3. Determine the workspace boundaries where no solution exists
4. Implement a simple numerical IK solver using the Jacobian pseudo-inverse method
5. Compare the analytical and numerical solutions in terms of:
   - Computational efficiency
   - Accuracy
   - Handling of singularities

**Guiding Questions**:
- What happens when the target position is outside the workspace?
- How do you choose between multiple valid solutions?
- What are the advantages and limitations of each approach?

## Expected Output

### Mathematical Analysis Document

Your document should include:

#### 1. Forward Kinematics Analysis (400-500 words)
- Detailed derivation of FK equations for 2-DOF arm
- Step-by-step calculations for given joint angles
- Table showing end-effector positions for 6 different configurations
- Workspace plot with clear labeling and annotations
- Discussion of workspace shape and limitations

#### 2. Dynamics Derivation (500-600 words)
- Energy formulations (kinetic and potential)
- Application of Euler-Lagrange equation
- Final equation of motion with all terms identified
- Linearization analysis for small angles
- Comparison with 1-DOF robot joint dynamics
- Physical interpretation of each term

#### 3. Inverse Kinematics Study (600-700 words)
- Analytical IK derivation with geometric reasoning
- Identification of multiple solution scenarios
- Workspace boundary analysis
- Description of numerical IK algorithm
- Comparison table: analytical vs. numerical methods
- Discussion of singularities and their implications
- Recommendations for practical IK implementation

#### 4. Computational Implementation (300-400 words)
- Pseudocode or actual code for FK and IK solvers
- Test cases and validation results
- Performance analysis (computation time, accuracy)
- Discussion of numerical stability and edge cases

### Formatting Requirements
- Include all mathematical derivations with clear notation
- Use diagrams to illustrate robot configurations and coordinate frames
- Provide plots generated from calculations (workspace, trajectories)
- Include code snippets or pseudocode where relevant
- Total length: 1800-2200 words

### Assessment Criteria
- **Mathematical rigor**: Correctness and clarity of derivations
- **Computational accuracy**: Correct numerical results
- **Visualization**: Quality of diagrams and plots
- **Analysis depth**: Understanding of concepts beyond calculation
- **Practical insights**: Discussion of real-world implications

## Key Takeaways

1. **Degrees of freedom determine a robot's capabilities** - More DOF enables greater flexibility but increases complexity

2. **Forward kinematics is straightforward; inverse kinematics is challenging** - FK has a unique solution, IK may have multiple or no solutions

3. **The Jacobian is a powerful tool** - It connects joint space and task space, enabling velocity control and singularity analysis

4. **Dynamics are essential for accurate control** - Understanding forces and torques is crucial for high-performance robot operation

5. **Analytical solutions are preferred when available** - They are faster and more reliable than numerical methods

6. **Singularities must be avoided or handled carefully** - They represent configurations where the robot loses controllability

7. **Real robots have complex kinematics and dynamics** - Industrial arms like KUKA and ABB demonstrate sophisticated designs optimized for specific applications

## Further Reading

### Textbooks
- Craig, J. J. (2017). *Introduction to Robotics: Mechanics and Control* (4th ed.). Pearson.
- Spong, M. W., Hutchinson, S., & Vidyasagar, M. (2020). *Robot Modeling and Control* (2nd ed.). Wiley.
- Murray, R. M., Li, Z., & Sastry, S. S. (1994). *A Mathematical Introduction to Robotic Manipulation*. CRC Press.

### Papers
- Denavit, J., & Hartenberg, R. S. (1955). "A kinematic notation for lower-pair mechanisms." *Journal of Applied Mechanics*, 22, 215-221.
- Whitney, D. E. (1969). "Resolved motion rate control of manipulators and human prostheses." *IEEE Transactions on Man-Machine Systems*, 10(2), 47-53.

### Online Resources
- Peter Corke's Robotics Toolbox for MATLAB/Python
- Modern Robotics textbook and video series (Northwestern University)
- ROS 2 MoveIt motion planning framework documentation

---

**Previous Chapter**: [Chapter 1: Overview of Embodied AI and Physical Intelligence](./chapter1.md)

**Next Chapter**: [Chapter 3: Introduction to ROS 2 - Architecture and Core Concepts](./chapter3.md)
