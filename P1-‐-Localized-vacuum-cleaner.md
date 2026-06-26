# Autonomous Navigation of a Localized Vacuum Cleaner Robot

## Abstract:  
This report presents the implementation of an autonomous vacuum cleaner robot capable of **localizing itself on a predefined map**, **constructing a navigable grid**, **systematically exploring the environment**, and **executing precise navigation commands**.  
The project is divided into four key phases:  
1. Map registration and coordinate transformation 
2. Grid generation and obstacle inflation  
3. Exploration using a hybrid BSA–BFS strategy 
4. Robot navigation control

The approach combines techniques from **geometric transformations**, **image processing**, **graph search algorithms**, **and control theory** to ensure complete and robust environment coverage.

---

## 1. Map Registration:

The objective of this phase is to establish a **mapping between the robot's real-world coordinates and the pixel coordinates of the environment map**.
This is achieved through a rigid transformation defined by: 
- A translation vector: \( t_x, t_y \)
- A rotation of \(-pi/2\) radians  
- A scale factor: \( s \)  

The transformation is implemented as:
```pyhton
transformation_Matrix = [
    [cos(-π/2), -sin(-π/2), 0, 4.07],
    [sin(-π/2),  cos(-π/2), 0, 5.65],
    [0, 0, 1, 0],
    [0, 0, 0, 1]
]
```
The resulting coordinates are scaled to match the map resolution:
```pyhton
pose2d = robot_pose_2d * scale
```
The values of translation are discovered experimentally:

\[
t_x = 4.07 meters,  t_y = 5.65 meters
\]

---

## 2. Grid Generation:

Once the map has been registered, it is transformed into a **cell-based grid representation**, which serves as the foundation for path planning and exploration.

### 2.1. Environment Discretization:
The continuous map is converted into a **grid of square cells**, with:

* Cell size: 32 pixels
* Map dimensions: 1012 × 1012 pixels

Each cell represents a **navigable or non-navigable region**.

### 2.2. Obstacle Inflation:
To ensure collision-free navigation, obstacles are **expanded using morphological dilation**:
```python
cv2.dilate()
```

A safety margin is applied:

- Safety margin: 5 pixels

This allows the robot to be modeled as a **point during planning**, simplifying the problem.

### 2.3 Free Cell Extraction:
The grid is analyzed to extract the centers of traversable cells:
```python
getFreeCellsCenters()
```
A cell is considered free if it does not contain obstacle pixels:
```python
isCellFree()
```

### 2.4. Visualization: 
Grid lines and cell states are visualized using color coding:

* Free cells → Blue
* Path → Indigo
* Return cells → Orange
* BFS paths → Green
* Robot → Violet

This visualization is key for **debugging and validation**.

---

## 3. Exploration Strategy:
### 3.1. Overview:
The exploration strategy is based on a **hybrid approach combining BSA (Backtracking Spiral Algorithm) and BFS (Breadth-First Search)**.
The robot follows a **systematic directional exploration**, and when it becomes blocked, it uses BFS to reach pending unexplored areas.

### 3.2. Directional Exploration (BSA-like):
  
The robot maintains a current direction:
1. North  
2. East  
3. South  
4. West  

At each step:

1. Try to move forward
2. If forward is blocked → rotate
3. If no valid moves exist → trigger backtracking

This is implemented through:

```python
getFrontCoord()
changeDirection()
```
### 3.3. Return Cell Management:
During exploration, **branching points are stored** as return cells:
```python
getReturnCells()
```
These represent locations where alternative unexplored paths exist.
When the robot gets stuck:
```python
isCellBlocked()
```
It selects the closest return point:
```python
getNearestReturnCell()
```

---

## 4. BFS-Based Backtracking:

### 4.1. Motivation:
When local exploration fails, the robot must **efficiently reconnect with unexplored regions**. This is achieved using BFS.

### 4.2. Graph Construction:
The BFS graph consists of:

* Nodes: free cells + previously visited cells
* Edges: 4-connected neighbors (no diagonals)

```python
getNeighbors()
```

### 4.3. Path Planning:  
The BFS algorithm computes the shortest path:

```python
bfs(start, goal)
```
Path reconstruction is done via:

```python
reconstructPath()
```

### 4.4. Path Integration:  
The resulting path is:

* Added to the global trajectory
* Used to update visited and return cells

```python
go2returnCell()
```
This ensures that **coverage continues without losing global consistency**.

---

## 5. Path Generation:

The overall coverage path is generated in:
```python
buildPath()
```
Algorithm flow:

1. While there exist unexplored cells:
* If blocked → BFS
* Else → move forward or rotate

2. Update:
* path
* free_cell_centers
* return_cells

The result is a path that covers all reachable cells in the map.

---

## 6. Robot Navigation:
### 6.1. Orientation Calculation:
The desired orientation between cells is computed using:
```python
atan2()
getDirectionAngle()
```
### 6.2. Angular Control (PID):
A proportional controller minimizes orientation error:
```python
PID()
```
Key aspects:
* Error normalized in range [−π,π][-π, π][−π,π]
* Ensures smooth rotation

### 6.3. Motion Control:
The robot follows a state machine:

* FORWARD → move toward target cell
* TURN → align orientation

Linear velocity:
```python
HAL.setV()
```
Angular velocity:
```python
HAL.setW()
```
Velocity is proportional to:

* Distance error (linear)
* Angular error (rotational)

### 6.4. Cell Transition:
A cell is considered reached when:
```python
fwd_offset < threshold
```
Then:
* Move to next cell
* Update direction

---

## 7. Conclusion:
This system demonstrates a robust solution for autonomous coverage of structured indoor environments, combining:

* Accurate coordinate transformation
* Grid-based environment abstraction
* Hybrid exploration using BSA and BFS
* Real-time feedback control

The hybrid strategy ensures:
* Complete coverage
* Efficient recovery from dead-ends
* Reduced redundancy compared to pure DFS