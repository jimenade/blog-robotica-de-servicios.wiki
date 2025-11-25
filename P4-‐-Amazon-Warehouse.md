# Autonomous Warehouse Service Robot Project
This project aims to develop a service robot capable of autonomously transporting racks within a warehouse environment. The implementation is divided into three phases, progressively incorporating obstacle avoidance, path planning, and dynamic motion control.

## Phase 1: Basic Navigation and Path Planning

### Obstacle Enlargement and Coordinate Transformation

To ensure safe navigation, obstacles in the warehouse map are artificially enlarged using OpenCV's dilation function. The enlargement accounts for the physical size of the robot and includes an additional safety margin. In this implementation, the robot is approximated to a diameter of 0.3 m, which corresponds to 6 pixels on the map. The conversion factor is calculated as follows:

$$
\text{Pixels per meter} = \frac{\text{Image size in pixels}}{\text{Warehouse size in meters}} \approx 20.126 \, \text{px/m}
$$


Hence, a robot with a 0.3 m diameter corresponds to approximately 6 pixels.

For accurate navigation, a conversion between world coordinates and map coordinates is implemented. This conversion uses the corners of the warehouse as reference points and allows verification by plotting circles at known positions (e.g., corners and robot start location). A Python function check can validate the conversion:
```pyhton
def check(map_w, map_h):
    tests = [
        ("top-left", 0, 0),
        ("top-right", map_w-1, 0),
        ("bottom-left", 0, map_h-1),
        ("bottom-right", map_w-1, map_h-1),
        ("center", (map_w-1)/2, (map_h-1)/2),
    ]

    for name, u, v in tests:
        wx, wy = pixel2world(u, v, map_w, map_h)
        print(f"{name:12s} pixel=({u:4.0f},{v:4.0f}) -> world=({wx:.6f}, {wy:.6f})")
 
```

The expected results are:
```pyhton
top-left     -> ( 6.8, 10.31)
top-right    -> ( 6.8, -10.31)
bottom-left  -> (-6.8, 10.31)
bottom-right -> (-6.8, -10.31)
center       -> (≈0, ≈0)
```

This confirms the correctness of the coordinate transformation.

### Path Planning with OMPL
The Open Motion Planning Library (OMPL) is employed for generating collision-free paths. The implementation uses a SE(2) state space, representing the robot's position (x, y) and orientation yaw, in pixel coordinates. The planner chosen is RRTConnect, which is suitable for high-dimensional planning in cluttered environments.

A function verifies the validity of the path by ensuring that none of the waypoints intersect obstacles or walls. Additional functions convert the planned path into an array format and visualize it using WebGUI.showPath

### Path Following:
Once a path is obtained, the robot follows it using a PID-based controller. Two separate controllers are implemented:

1. Linear Velocity Controller: Regulates forward motion to maintain smooth movement along the path.

2. Angular Velocity Controller: Adjusts the robot's orientation to accurately follow the path trajectory.

The main execution function integrates planning and control. By calling this function, the robot can autonomously navigate to a rack or return after carrying it.

### Verification

A dedicated checking function validates the correlation between map coordinates and world coordinates. This step ensures that the robot's perceived position corresponds accurately to its real-world location, preventing collisions or navigation errors.

## Phase 2: Planning with Rack Consideration

In this phase, the robot accounts for the dimensions of the rack it is transporting. The modification primarily involves the isStateValid function, which now considers both the robot and the rack size when checking for collisions. Minor adjustments in the main execution function accommodate these changes, ensuring safe path planning and execution during transport.

## Phase 3: Dynamic Motion with Ackermann Kinematics

Phase 3 introduces a dynamic Ackermann-drive model for the robot, reflecting real-world vehicle constraints such as minimum turning radius and non-holonomic motion. The path planning algorithm is updated as follows:

```python
# Ackermann state space
turning_radius = 0.6   
space = ob.ReedsSheppStateSpace(turning_radius)

# Ackermann friendly planner
planner = og.RRTstar(si)
planner.setProblemDefinition(pdef)
planner.setup()
```

The path-following function is modified to accommodate the kinematic constraints of the Ackermann model. PID controllers are recalibrated to ensure smooth and accurate tracking of curved trajectories.

This phase ensures that the robot can efficiently navigate the warehouse with dynamic constraints, allowing realistic motion that can handle tight turns and maneuver around obstacles while transporting racks.

