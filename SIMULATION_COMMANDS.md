# Robot Autonomous Simulation Commands

## Prerequisites
```bash
cd /home/ayu/sim_ws1
colcon build --symlink-install
source install/setup.bash
```
> Run `source install/setup.bash` in EVERY new terminal you open.

---

## Phase 1: Create a Map (SLAM) — First Time Only

### Terminal 1 — Gazebo + Robot
```bash
cd /home/ayu/sim_ws1 && source install/setup.bash
ros2 launch articubot_one launch_sim.launch.py
```
> Wait ~10 seconds for Gazebo to fully load.

### Terminal 2 — SLAM (Map Building)
```bash
cd /home/ayu/sim_ws1 && source install/setup.bash
ros2 launch articubot_one online_async_launch.py use_sim_time:=true
```

### Terminal 3 — RViz (to see the map being built)
```bash
cd /home/ayu/sim_ws1 && source install/setup.bash
rviz2
```
> In RViz: Add → By topic → /map → Map. Set Fixed Frame to "map".

### Terminal 4 — Teleop (drive the robot to build the map)
```bash
cd /home/ayu/sim_ws1 && source install/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-topic cmd_vel_joy
```
> Drive SLOWLY around the entire world. Cover all areas.
> Keys: i=forward, j=left, l=right, k=stop, ,=backward

### Save the Map (after driving around)
```bash
cd /home/ayu/sim_ws1 && source install/setup.bash
ros2 run nav2_map_server map_saver_cli -f /home/ayu/sim_ws1/articubot_one_custom/maps/sim_world_map
```

### Rebuild after saving map
```bash
cd /home/ayu/sim_ws1
colcon build --symlink-install
```

> Now kill all terminals (Ctrl+C) and proceed to Phase 2.

---

## Phase 2: Autonomous Navigation (Using Saved Map)

### Terminal 1 — Gazebo + Robot
```bash
cd /home/ayu/sim_ws1 && source install/setup.bash
ros2 launch articubot_one launch_sim.launch.py
```
> Wait ~10 seconds for Gazebo to fully load.

### Terminal 2 — Localization (AMCL + Map Server)
```bash
cd /home/ayu/sim_ws1 && source install/setup.bash
ros2 launch articubot_one localization_launch.py use_sim_time:=true
```

### Terminal 3 — Navigation (Nav2)
```bash
cd /home/ayu/sim_ws1 && source install/setup.bash
ros2 launch articubot_one navigation_launch.py use_sim_time:=true
```

### Terminal 4 — RViz
```bash
cd /home/ayu/sim_ws1 && source install/setup.bash
rviz2 -d /opt/ros/humble/share/nav2_bringup/rviz/nav2_default_view.rviz
```

### In RViz — Set Initial Pose & Navigate
1. Click **"2D Pose Estimate"** → click where the robot is on the map, drag arrow for orientation
2. Wait for AMCL particles (green arrows) to converge
3. Click **"Nav2 Goal"** → click where you want the robot to go
4. Robot navigates autonomously!

---

## Useful Debug Commands

### Check TF tree is connected
```bash
ros2 run tf2_ros tf2_echo map base_link
```

### View all active topics
```bash
ros2 topic list
```

### Check if scan data is coming
```bash
ros2 topic echo /scan --once
```

### Monitor robot velocity
```bash
ros2 topic echo /diff_cont/cmd_vel_unstamped --once
```

### Clear costmaps (if robot gets stuck)
```bash
ros2 service call /global_costmap/clear_entirely_global_costmap nav2_msgs/srv/ClearEntireCostmap "{}"
ros2 service call /local_costmap/clear_entirely_local_costmap nav2_msgs/srv/ClearEntireCostmap "{}"
```
