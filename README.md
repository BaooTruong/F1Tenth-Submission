# F1TENTH Reactive Controller Competition

## 1. Author Information

| Information | Details |
|---|---|
| Full Name | Truong Pham Gia Bao |
| University | Tongmyong University |
| Country | South Korea |
| Course | Autonomous Vehicles |
| Project | Reactive Controller Competition in F1TENTH |
| Assigned Track | São Paulo |

## 2. Project Overview

This project focuses on developing an autonomous racing system using F1TENTH Gym and ROS 2 Humble.

The main objective is to implement a reactive Follow-the-Gap controller for autonomous navigation and obstacle avoidance.

The project also includes multi-vehicle racing, static and dynamic obstacle challenges, lap counting, lap-time monitoring, and ROS bag recording.

## 3. Development Environment

- **Operating System:** Ubuntu 22.04
- **ROS:** ROS 2 Humble
- **Simulator:** F1TENTH Gym
- **Visualization:** RViz2
- **Programming:** Python and C++
- **Racing Track:** São Paulo

## 4. Main Features

- **Reactive Controller:** Follow-the-Gap algorithm for autonomous driving.
- **LiDAR Obstacle Avoidance:** Detecting obstacles and selecting safe driving directions.
- **Static Obstacle Challenge:** Navigating around five static obstacles.
- **Dynamic Obstacle Challenge:** Multi-vehicle racing and overtaking.
- **Multi-Vehicle Simulation:** One Ego vehicle and three opponent vehicles.
- **Lap Counter:** Automatically monitoring completed laps.
- **Lap Time Monitoring:** Recording lap-time information.
- **ROS Bag Recording:** Recording and replaying simulation data.
- **Visualization:** Real-time simulation using RViz2.

## 5. Project Structure

| Directory | Description |
|---|---|
| `src/controllers/` | Autonomous driving controllers and race monitor |
| `src/f1tenth_gym_ros/` | Simulation package and maps |
| `src/path_planning/` | Path planning tools |
| `src/waypoints/` | Waypoint data |
| `Laboratories/` | Seven laboratory reports |
| `videos/` | Demonstration videos |
| `img/` | Project images |
| `runsim` | Simulation startup script |

## 6. How to Launch the Complete System

### Step 1 – Launch the Simulator

Open Terminal 1:

```bash
cd ~/F1Tenth-Repository
source /opt/ros/humble/setup.bash
source install/setup.bash
ros2 launch f1tenth_gym_ros gym_bridge_launch.py
```

### Step 2 – Start Car 1

Open Terminal 2:

```bash
cd ~/F1Tenth-Repository
source /opt/ros/humble/setup.bash
source install/setup.bash

ros2 run controllers opponent_node --ros-args \
-p scan_topic:=/opp_scan \
-p drive_topic:=/opp_drive
```

### Step 3 – Start Car 2

Open Terminal 3:

```bash
cd ~/F1Tenth-Repository
source /opt/ros/humble/setup.bash
source install/setup.bash

ros2 run controllers opponent_node --ros-args \
-p scan_topic:=/opp_scan_2 \
-p drive_topic:=/opp_drive_2
```

### Step 4 – Start Car 3

Open Terminal 4:

```bash
cd ~/F1Tenth-Repository
source /opt/ros/humble/setup.bash
source install/setup.bash

ros2 run controllers opponent_node --ros-args \
-p scan_topic:=/opp_scan_3 \
-p drive_topic:=/opp_drive_3
```

### Step 5 – Start Car 4

Open Terminal 5:

```bash
cd ~/F1Tenth-Repository
source /opt/ros/humble/setup.bash
source install/setup.bash

ros2 run controllers gap_node
```

### Step 6 – Start Race Monitor

Open Terminal 6:

```bash
cd ~/F1Tenth-Repository
source /opt/ros/humble/setup.bash
source install/setup.bash

ros2 run controllers race_monitor
```

### Race Monitoring Results

**1. Race Monitor**

![Race Monitor](img/race_monitor.png)

**2. Race Monitor Summary**

![Race Monitor Summary](img/race_monitor_summary.png)

**3. Race Monitor Summary – Additional Results**

![Race Monitor Summary 2](img/race_monitor_summary2.png)

**4. Lap Counter Output**

![Lap Counter Output](img/lap_counts_output.png)

**5. Lap Time Output**

![Lap Time Output](img/lap_times_output.png)

## 7. Lap Counter and Lap Time Monitoring

Check completed laps:

```bash
ros2 topic echo /competition/lap_counts
```

Check lap times:

```bash
ros2 topic echo /competition/lap_times
```

Get the latest lap-count message once:

```bash
ros2 topic echo /competition/lap_counts --once
```

## 8. ROS Bag Recording and Results

### 8.1 ROS Bag Overview

ROS 2 bag was used to record simulation data during the F1TENTH competition.

The recorded data allows the simulation results to be reviewed and analyzed after the race.

**Recording Information**

| Information | Result |
|---|---|
| Bag Name | `F1TENTH_Final_Bag` |
| Storage Format | SQLite3 |
| Bag Size | 15.8 GiB |
| Recording Duration | 44 min 15 sec |
| Total Messages | 17,089,706 |

### 8.2 Recorded Topics

The following topics were recorded during the simulation:

| ROS Topic | Number of Messages | Description |
|---|---:|---|
| `/drive` | 614,877 | Vehicle driving commands |
| `/scan` | 614,959 | LiDAR sensor measurements |
| `/competition/lap_counts` | 265,174 | Completed lap information |
| `/competition/lap_times` | 265,173 | Lap-time information |
| `/competition/collisions` | 265,174 | Collision monitoring data |

### 8.3 Inspect ROS Bag Information

To inspect the recorded bag:

```bash
cd ~/F1Tenth-Repository
ros2 bag info F1TENTH_Final_Bag
```

This command displays the bag duration, storage information, total messages, and recorded topics.

### 8.4 Replay ROS Bag Data

Replay the competition monitoring data:

```bash
ros2 bag play F1TENTH_Final_Bag --topics \
/competition/lap_counts \
/competition/lap_times \
/competition/collisions
```

This allows the recorded lap counts, lap times, and collision information to be reviewed without running the simulation again.

### 8.5 Monitor Recorded Competition Results

During playback, open another terminal and use:

**Lap Counts**

```bash
ros2 topic echo /competition/lap_counts
```

**Lap Times**

```bash
ros2 topic echo /competition/lap_times
```

**Collision Information**

```bash
ros2 topic echo /competition/collisions
```

ROS Bag provides recorded simulation data that can be used to verify and analyze the competition results.

## 9. Laboratory Reports

The project includes seven laboratory exercises:

Lab 1 | Lab 2 | Lab 3 | Lab 4 | Lab 5 | Lab 6 | Lab 7

## 10. Demonstration Videos

**Main Project Demonstration**

[Watch Main Project Video](https://www.youtube.com/watch?v=Zsa4oP5Zw2A)

**Lap Counter and Lap Time Update**

[Watch Lap Monitoring Update](https://www.youtube.com/watch?v=cHzKhxgB9Jk)

## 11. Conclusion

This project demonstrates the implementation of a reactive Follow-the-Gap controller using ROS 2 and the F1TENTH simulation environment.

It combines autonomous driving, LiDAR-based obstacle avoidance, multi-vehicle racing, lap counting, and lap-time monitoring.

Additionally, ROS Bag recording and playback provide a way to preserve and review competition data, including driving commands, LiDAR measurements, lap counts, lap times, and collision information.

The project provides practical experience in autonomous vehicle development, reactive racing algorithms, multi-vehicle simulation, and ROS 2 data analysis.

---

**Author:** Truong Pham Gia Bao

**University:** Tongmyong University

**Project:** F1TENTH Reactive Controller Competition
