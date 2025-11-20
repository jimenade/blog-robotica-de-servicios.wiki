In this project we need to do a services robot to move racks in a warehose

## Enlarge the obstacles in the map and transform world coordinates to map coordinates:
For enlarge the obstacles we use the map and dilate function of opencv, i decided the size off the robot is 6 px so there is a security margin, the calculus is the size of the  image/the size of the warehouse and that is 20.126 px/m and if the robot is 0.3m that is 6 px.

For the conversion of coordinates i chose the corners of the warehouse, take the coordinates in px of the map and to a function to convert to world coordinates to image coordinates and viceversa. I see if that is correct drawing a circle in diferent places of the map, corners and the start pose of the robot, and I belived is correct. Also can check that with this code:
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

And it should be:
```pyhton
top-left     -> ( 6.8, 10.31)
top-right    -> ( 6.8, -10.31)
bottom-left  -> (-6.8, 10.31)
bottom-right -> (-6.8, -10.31)
center       -> (≈0, ≈0)
```

## Using OMPL for knowing the path:
I use a ompl function for guessing the most efficient path, also I check if the points of the path are valid points, they are not in an obstacle or in a wall or something similar.
This function initializes the space SE2 (x, y, yaw) in pixels, defines the bounds by the dimensions of the map and configures the planner RRTConnect and executes it

Then I have 2 functions, one for drawing the sub-goals and another for transforming the points given by OMPL in an array and drawing the path using the function WebGUI.showPath

## Following the path:
I firstly transform the path to an array so I can show the path with WebGUI.showPath, then I call a function to follow the path by a proportional controller. This is how it follows the path.
<img width="1150" height="281" alt="imagen" src="https://github.com/user-attachments/assets/806f896a-2201-42da-8247-3bf27b4f2b1c" />
