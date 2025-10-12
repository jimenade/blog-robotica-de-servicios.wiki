# Autonomous Navigation of a Localized Vacuum Cleaner Robot

## Abstract  
This report presents the implementation of an autonomous vacuum cleaner robot capable of **localizing itself on a predefined map**, **constructing a navigable grid**, **systematically exploring the environment**, and **executing precise navigation commands**.  
The project is divided into four key phases:  
1. Map registration  
2. Grid generation  
3. Exploration using the Backtracking Spiral Algorithm (BSA)  
4. Robot navigation  

Each stage integrates concepts from **geometric transformations**, **computer vision**, and **robot motion control** to achieve robust autonomous operation.

---

## 1. Map Registration

The objective of this phase is to establish a **mathematical correspondence between real-world coordinates and the pixel coordinates of a map image**.  
This transformation is characterized by four unknown parameters:  
- **Two translational components**: \( t_x \), \( t_y \)  
- **Rotation angle**: \( \alpha \)  
- **Scale factor**: \( s \)  

The z-coordinate is disregarded since the robot operates on a planar surface.

The generic transformation applied is expressed as:

![transformation equation](https://github.com/user-attachments/assets/4ac713da-d1b6-496b-82ad-96f267439b64)

To estimate these parameters, ten pairs of corresponding points were selected manually on the physical map and its digital representation. A larger number of points was deliberately chosen to **minimize measurement errors** through overdetermination.

The transformation parameters were computed using the **least squares method** in a separate script containing all point correspondences. The resulting values are shown below:

![least squares result](https://github.com/user-attachments/assets/7e26b58d-62ed-49ef-bec3-5b14de01ed24)

Where:  
- a = s * cos(alpha) 
- b = s * sin(alpha)
- \( t_x \) and \( t_y \) represent translations in the x and y directions, respectively.

An initial assumption of \( \alpha = \frac{\pi}{2} \) radians was used to simplify the registration process with zero rotation.  
While theoretically sound, practical experimentation revealed that **measurement inaccuracies** required empirical adjustment of the translation parameters.  
Optimal performance was achieved with:

\[
t_x = 680,  t_y = 580
\]

---

## 2. Grid Generation

Once the map has been registered, it is transformed into a **cell-based grid representation**, which serves as the foundation for path planning and exploration.

### 2.1 Map Dilation  
The original map is **dilated** using the OpenCV `dilate()` function. This step introduces a **safety buffer** around obstacles, allowing the robot to be modeled as a point during path planning.

- **Grid cell size:** 25 px  
- **Safety margin:** 13 px (slightly larger than the robot’s physical radius)

### 2.2 Grid Construction  
The number of **rows and columns** in the grid is computed by dividing the map dimensions by the cell size and truncating to integer values.  
A new matrix initialized with zeros represents the grid structure.

Two nested loops are then used to traverse the dilated map. For each cell, the **most frequent pixel value** within its area is assigned as the cell’s value, effectively discretizing the environment.

### 2.3 Robot Localization  
The grid cell corresponding to the robot’s current position is identified and **highlighted in blue**, which facilitates real-time visualization of the robot’s location within the grid.

---

## 3. Exploration Algorithm: BSA

The exploration strategy is based on the **Backtracking Spiral Algorithm (BSA)**, which enables the robot to **systematically cover the entire environment** while retaining the ability to backtrack efficiently when no new cells are available.

### 3.1 Directional Priorities  
The robot prioritizes movement in the following order:  
1. North  
2. East  
3. West  
4. South  

### 3.2 Data Structures  
Two lists are maintained during exploration:  
- **Visited list** – stores cells that have been explored.  
- **Return points list** – stores branching points to which the robot can return when necessary.

### 3.3 Neighbor Validation  
A helper function evaluates whether a candidate neighbor is **valid** for exploration. A valid cell must:  
- Not be an obstacle (e.g., pixel value = 127)  
- Not have been visited previously

### 3.4 Algorithm Procedure  
A **stack** is used to manage the exploration process. The algorithm proceeds as follows:

1. Pop a cell from the stack.  
2. If the cell is already visited and present in the return list, remove it from the return list.  
3. If the cell has not been visited:  
   - Add it to the visited list.  
   - Identify its valid neighbors based on the priority directions.  
   - If multiple neighbors are found and the cell is not already in the return list, add it as a return point.  
   - Push the neighbors onto the stack in **reverse order** to preserve directional priority during the next iteration.  
4. If no valid neighbors exist, the robot selects the **nearest return point** and generates a path to it using a secondary BSA search.

This procedure ensures full coverage of the environment while **minimizing unnecessary movements** through structured backtracking.

---

## 4. Navigation Control

The navigation system translates the planned cell-to-cell movements into **real-world robot commands**, using both **linear** and **angular** control loops.

### 4.1 Direction and Orientation  
The difference between the robot’s current cell and the target cell determines the desired direction.  
The robot then performs rotations in increments of \( \frac{\pi}{2} \) until its orientation aligns with the target.

### 4.2 Feedback Control  
Two independent feedback loops regulate the robot’s motion:  
- **Angular control loop:** Minimizes the orientation error.  
- **Linear control loop:** Reduces the positional error until the target cell is reached.

The **gain values** for both control loops are tuned experimentally to ensure smooth and stable motion.

### 4.3 Trajectory Visualization  
The robot’s trajectory is rendered on the map during navigation, enabling continuous monitoring and verification of movement accuracy.

---

## 5. Conclusion

The proposed system integrates **map registration**, **grid discretization**, **systematic exploration**, and **feedback-based navigation** to enable a vacuum cleaner robot to **autonomously explore and navigate** a known environment.  

Key contributions include:  
- Accurate transformation between world and map coordinates using least squares fitting.  
- Construction of a reliable grid representation with safety margins through image dilation.  
- Implementation of the BSA algorithm for systematic exploration and effective backtracking.  
- Precise control of robot motion using combined linear and angular feedback.

This work demonstrates the viability of combining **computer vision techniques**, **geometric modeling**, and **algorithmic exploration** to develop a robust autonomous mobile robot system suitable for indoor coverage applications.

---
