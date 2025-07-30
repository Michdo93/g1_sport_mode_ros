# G1 Sport Mode ROS Driver

A ROS2 package that enables control of the Unitree G1 humanoid robot through standard ROS `cmd_vel` commands, replacing the need for a remote controller.

## Overview

This package provides a bridge between ROS2 navigation commands and the Unitree G1's sport mode API. It subscribes to `geometry_msgs/Twist` messages on the `/cmd_vel` topic and translates them into Unitree API requests for robot locomotion control.

## Features

- **Standard ROS Interface**: Uses the widely-adopted `cmd_vel` topic for robot control
- **Sport Mode Integration**: Directly interfaces with Unitree G1's sport mode API
- **Real-time Control**: Low-latency translation of movement commands
- **Full Mobility**: Supports forward/backward, strafing, and rotation movements
- **Navigation Compatible**: Works with ROS2 navigation stacks and teleop tools

## Node Details

### g1_sport_mode_driver

**Subscribed Topics:**
- `/cmd_vel` (`geometry_msgs/Twist`) - Velocity commands for robot movement

**Published Topics:**
- `/sport_mode/request` (`unitree_api/Request`) - Unitree API requests for sport mode control

**Command Mapping:**
- `linear.x` → `vx` (forward/backward velocity)
- `linear.y` → `vy` (left/right strafe velocity)  
- `angular.z` → `vyaw` (yaw rotation velocity)

## Dependencies

- `rclcpp` - ROS2 C++ client library
- `geometry_msgs` - Standard ROS geometry messages
- `unitree_api` - Unitree robot API messages

## Building

```bash
# From your ROS2 workspace root
colcon build --packages-select g1_sport_mode_ros

# Source the workspace
source install/setup.bash
```

## Usage

### 1. Start the driver node

```bash
ros2 run g1_sport_mode_ros g1_sport_mode_driver
```

### 2. Control the robot

**Option A: Keyboard teleop**
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

**Option B: Custom velocity commands**
```bash
ros2 topic pub /cmd_vel geometry_msgs/Twist "{linear: {x: 0.5, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
```

**Option C: Navigation stack**
Use with any ROS2 navigation stack that publishes to `/cmd_vel`

## API Details

The node uses Unitree API ID `1004` for sport mode control with JSON-formatted parameters:

```json
{
    "vx": 0.5,    // Forward velocity (m/s)
    "vy": 0.0,    // Strafe velocity (m/s)
    "vyaw": 0.0   // Yaw velocity (rad/s)
}
```

## Safety Notes

- Ensure the robot is in a safe environment before testing
- Start with small velocity values for initial testing
- The robot should be in sport mode for this driver to work effectively
- Always have a way to emergency stop the robot

## Troubleshooting

1. **No response from robot**: 
   - Verify the robot is in sport mode
   - Check that `unitree_api` messages are being published correctly

2. **Build errors**:
   - Ensure all dependencies are installed
   - Verify `unitree_api` package is built and sourced

3. **Connection issues**:
   - Check network connectivity to the robot
   - Verify Unitree API is accessible

## Integration Examples

This driver enables the G1 to work seamlessly with:

- **ROS2 Navigation Stack**: For autonomous navigation
- **MoveIt2**: For coordinated motion planning  
- **Behavior Trees**: For complex behavior orchestration
- **SLAM**: For simultaneous localization and mapping while moving
- **Custom Controllers**: Any application that publishes Twist messages

## License

TODO: Add appropriate license information

## Contributing

Contributions are welcome! Please submit pull requests or issues through the appropriate channels.
