
---
title: Saikiran Juttu
first_name: Saikiran
last_name: Juttu
status:
  icon: 🤖
superuser: true
highlight_name: true
role: Robotics Software Engineer
avatar:
  size: 10000  # You can increase this to 180 or 200 if you'd like
  shape: rectangle # Or use "rectangle" for a square image

organizations:
  - name: Northeastern University
    url: https://www.northeastern.edu/

profiles:
  - icon: at-symbol
    url: 'mailto:juttu.s@northeastern.edu'
    label: E-mail
  - icon: brands/github
    url: https://github.com/juttu-s
  - icon: brands/linkedin
    url: https://www.linkedin.com/in/saikiran-juttu/

interests:
  - Real-Hardware Deployment
  - SLAM & State Estimation
  - Multi-Robot Planning
  - Perception on Embedded GPUs
  - Safety-Critical Autonomy

education:
  - area: MS Robotics
    institution: Northeastern University, Boston
    date_start: 2023-01-01
    date_end: 2025-12-31
    summary: |
      GPA: 3.99/4.0  
      Courses: Pattern Recognition and Computer Vision, Control Systems, Robotics Sensing and Navigation, Mobile Robotics,Autonomous Field Robotics, Robot Mechanics and Control, Reinforcement Learning
  - area: BTech Mechanical Engineering
    institution: NIT Jalandhar, India
    date_start: 2016-01-01
    date_end: 2020-05-31
    summary: |
      Courses: Mechatronics, CAD, Material Science, Industrial Automation, Machine Design, Operations Research, Electronics

work:
  - position: Robotics Researcher
    company_name: Northeastern University, Mechanical & Industrial Engineering
    date_start: 2026-05-01
    date_end: ''
    summary: |
      - Developing perception, planning and control for heterogeneous multi-robot exploration in C++ and Python, under Prof. Yasin Yazicioglu.
      - Diagnosed a silent failure at the software-to-actuator boundary in a vision-language-action pipeline: validated the harness by reproducing a published baseline at 88.8%, then isolated four faults in how observations and commands were represented, reaching 51.6% over 250 benchmark episodes with no change to the model.
      - Ported a research autonomy stack to ROS 2 and restructured task execution around behavior trees (BT.CPP) with explicit fault-recovery branches, so a failed subtask degrades to a defined fallback instead of stalling the run.
      - Validating algorithms across simulation benchmarks and hardware experiments to close the sim-to-real gap on field platforms.
  - position: Robotics Engineer
    company_name: Barn Owl AG
    date_start: 2026-03-01
    date_end: 2026-04-30
    summary: |
      - Deployed and commissioned an autonomous agricultural vehicle at a customer site: site survey, assembly and bench testing, actuator and rail calibration, pre-deployment checks against defined acceptance criteria, and on-site handover with operator training.
      - Built a supervisory mode-switching layer over the platform's trajectory controller to add in-place rotation and reverse driving for headland turns in narrow rows, containerized in Docker and validated in simulation before field tuning.
      - Traced a fleet-wide calibration fault from recorded data rather than from the machine: the robot detected its targets but the actuators missed them by a constant lateral offset, which meant a translation error rather than a scale error. The calibration tool had no residual check, so every unit carried the same error; wrote the procedure that replaced it.
      - Integrated a battery management system over CAN bus on ESP32-S3 + MCP2515 through four stacked faults, and designed the electrical system for IPC auto-ignition and Wake-on-LAN remote compute bring-up on Jetson AGX.
  - position: Graduate Research Assistant
    company_name: Multi-Agent Robotics Laboratory
    date_start: 2024-04-01
    date_end: 2025-12-31
    summary: |
      - Architected a heterogeneous UAV–AGV system in ROS 1 / C++, implementing a centralized finite state machine to coordinate autonomous exploration, precise docking and failure-recovery triggers. Second author on research accepted at IEEE/RSJ IROS 2026.
      - Built a dynamic exploration planner that formulates next-goal selection as an Orienteering Problem solved with GRASP metaheuristics, computing obstacle-aware traversal costs via Dijkstra over the occupancy grid.
      - Implemented battery-aware planning that adjusts solver constraints from live flight metrics, ensuring safe UAV return while maximizing information gain.
      - Designed and tested custom FPV drone hardware and tuned ArduPilot/PX4 flight controllers; maintained a shared fleet of ground robots, UAVs and arms, and trained 6 incoming researchers.
      - [Click here for more details](/saikiran_juttu.github.io/details/grad-research-assistant)
  - position: Robotics Engineer Co-op
    company_name: Northeastern University
    date_start: 2025-01-15
    date_end: 2025-06-01
    summary: |
      - Engineered an autonomy stack for the Scout Mini rover in ROS 2 on an NVIDIA Jetson Orin, fusing 3D LiDAR and Intel RealSense RGB-D data with camera-IMU calibration in Kalibr and LiDAR-camera extrinsic calibration.
      - Implemented and tuned LiDAR-inertial and visual-inertial SLAM (Fast-LIO, LIO-SAM, RTAB-Map, ORB-SLAM2) in C++, comparing backend parameterizations on recorded datasets.
      - Configured Nav2 behavior trees and costmaps for dynamic obstacle avoidance and autonomous waypoint navigation in cluttered environments.
      - Wrote sensor drivers from scratch over serial for RTK-GPS and a VectorNav IMU, characterized the IMU with Allan variance before trusting it, and validated an I2C driver on Zephyr RTOS with fault detection and safe-state transitions on a hardware-in-the-loop rig.
      - Built a Dockerized deployment pipeline to standardize build environments and make the same configuration reproducible across development and field units.
      - Developed waypoint navigation pipelines for UAVs using an OptiTrack motion capture system, achieving automated takeoff, trajectory execution and precision landing.
      - [Click here for more details](/saikiran_juttu.github.io/details/robotics-coop)
  - position: Teaching Assistant
    company_name: Northeastern University
    date_start: 2024-09-01
    date_end: 2025-04-30
    summary: |
      - Architected a remote sim-to-real workflow: a Simscape model students must use to validate kinematic safety and control logic before their code unlocks execution on physical hardware.
      - Engineered a modular perception-and-control stack for the PincherX-100 with a custom analytical inverse kinematics solver and ArUco-based extrinsic calibration, achieving ±2.5 mm placement precision.
      - Established the standard laboratory framework for a MathWorks-funded, cost-optimized curriculum, deploying a structured software repository students worked from.
      - [Click here for more details](/saikiran_juttu.github.io/details/teaching-assistant)
  - position: Field Engineer
    company_name: Technip Energies
    date_start: 2021-02-01
    date_end: 2023-07-31
    summary: |
      - On-site technical contact for clients, vendors and third-party contractors on multi-year industrial installations; trained site crews and wrote the installation and inspection procedures they executed without engineering present.
      - Designed and optimized large-scale piping systems in Smart3D, Navisworks, SolidWorks and CATIA, working to safety-compliant mechanical design standards.
      - Engineered a predictive load monitoring system using signal processing on sensor data to estimate equipment fatigue life and reduce unplanned downtime.
      - Raised schedule and technical risks early with proposed workarounds, and kept structured records so work could be handed over without restarting.
  - position: Computer Vision Intern
    company_name: Robic Rufarm
    date_start: 2019-06-01
    date_end: 2019-08-01
    summary: |
      - Built a real-time defect detection pipeline using Python and OpenCV, applying morphological operations and contour detection to classify manufacturing defects.
      - Optimized image processing algorithms for an edge device, increasing throughput by 75% while maintaining 90% detection accuracy.
      - Built an automated edge-length measuring device and designed a pH sensing solution for aquaculture.
  - position: Brakes and Testing Head
    company_name: Off-Road Racing Team (NIT Jalandhar)
    date_start: 2017-01-01
    date_end: 2019-05-01
    summary: |
      - Built the lightest ATV ever built in the country for BAJA SAE INDIA 2019, achieved 4th fastest ATV in BAJA SAE Illinois 2017.
      - Designed Floating Brake Caliper in Catia V5 using the parameters measured from hydraulic pressure sensors and tested it on ATV
      - Employed FEA to optimize brake rotor structure, integrating aluminum with SS420 coating to enhance cooling capacity and hardness, reducing brake fading and achieving a remarkable 40% weight reduction through compact assembly.
      - Validated braking pedal force using a load cell & developed a setup to measure acceleration using an LDR sensor and Arduino Uno.
      - [Click here for more details](/saikiran_juttu.github.io/details/brakes_testing_head)

skills:
  - name: Languages & Middleware
    items:
      - name: C++ (14/17)
        percent: 88
      - name: Python
        percent: 90
      - name: ROS 1 / ROS 2 (Nav2, Gazebo, TF2)
        percent: 85
      - name: MATLAB / Simulink
        percent: 75
  - name: Algorithms & Math
    items:
      - name: Graph SLAM (GTSAM)
        percent: 85
      - name: Kalman Filtering (EKF/UKF)
        percent: 80
      - name: Motion Planning (A*, RRT*)
        percent: 82
      - name: Projective Geometry (ICP, PnP)
        percent: 80
  - name: Libraries & Tools
    items:
      - name: OpenCV, PCL, Eigen, Ceres
        percent: 85
      - name: PyTorch, NumPy, SciPy
        percent: 82
      - name: Linux, Docker, Git
        percent: 85
  - name: Hardware
    items:
      - name: NVIDIA Jetson, Intel RealSense
        percent: 85
      - name: 3D LiDAR (Velodyne/Ouster), IMU
        percent: 80
      - name: CAN Bus, ODrive Motor Controllers
        percent: 78
---
I build autonomy that runs on real robots: perception, state estimation and planning, deployed on embedded hardware rather than left in simulation. Lately that has meant a person-aware safety and navigation stack on a Jetson-powered Scout Mini, heterogeneous UAV–UGV exploration at Northeastern's Multi-Agent Robotics Lab, and field robotics in Colorado. I care most about the part where it has to work outside the lab.
