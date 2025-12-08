# Autonomous Exploration Using Laser-Based Occupancy Mapping and Frontier Selection
This project implements an autonomous exploration system in which a mobile robot incrementally constructs a 2D occupancy grid map using laser range measurements. The robot identifies frontiers—boundaries between known and unknown space—and selects appropriate sub-goals to efficiently explore the environment.

## Occupancy Map Representation:

The mapping system relies on a log-odds occupancy grid, which stores the probability of each cell being occupied. The probabilities are modeled using:

* p_occ=0.7 -> probability that a detected obstacle corresponds to real occupancy

* p_free=0.3 -> probability that an observed free space is actually free

The log-odds formulation allows incremental Bayesian updates. Three maps are maintained:

1. Log-odds map (L_map):
Stores the accumulated evidence of occupancy for each cell.

2. Visited map (visited):
Stores whether each cell has ever been observed by the laser.

3. User map (user_map):
A grayscale visualization of the occupancy grid for display (white = free, black = occupied, gray = unknown).

Initially, all cells in the user map appear gray, representing unknown space.

## Laser Ray Processing and Cell Updates:

For each laser measurement, the algorithm:

* Converts the laser angle and distance to world coordinates.

* Transforms those coordinates to grid indices.

* Computes all intermediate cells along the laser ray using a Bresenham-style algorithm (between_cells()).

* Updates map values:

  * All intermediate cells are marked as free (unless previously known as occupied).

  * The final cell is marked as occupied if the laser detects a real obstacle (finite measurement).

  * If the measurement reaches maximum range or is infinite, the final cell is not marked as occupied.

Updates are only applied if the cell was previously unknown, preventing overwriting of established map information.

The map is updated using two functions:

* update_free(x, y) increases evidence that a cell is free.

* update_occ(x, y) increases evidence that a cell is occupied.

The updated log-odds values are then converted into probabilities and visualized on the GUI.

## Frontier Detection

A frontier is defined as a cell that:

* Has not been visited (visited == 0)

* Is adjacent to at least one visited cell (visited == 1)

These cells represent boundaries between the explored and unexplored regions and thus serve as promising exploration targets.

To avoid unnecessary attempts, the system filters out:

* Previously attempted but inaccessible frontier points

* Frontier points within a minimum radius of the robot

* Frontier cells determined to be close to an obstacle according to the occupancy map

The result is a list of valid frontiers.

## Sub-Goal Selection:

Among all valid frontier cells, the robot selects the nearest frontier relative to its current position. This heuristic prioritizes minimal travel distance while guaranteeing systematic exploration coverage.

If the robot fails to reach a frontier (e.g., due to obstacles), the point is marked as inaccessible and ignored in future iterations.

## Robot Navigation and Motion Control:

The move() function guides the robot to the selected frontier using a reactive controller:

* It continuously updates the map while moving.

* It computes the angle and distance to the target.

* It rotates toward the goal while avoiding obstacles detected in the frontal laser region.

* Once sufficiently close (within a predefined threshold), the robot stops and reports success.

If the robot cannot reach the goal within a time limit, the frontier is classified as inaccessible.

## Exploration Loop:

The main loop of the program performs:

1. Pose and laser acquisition

2. Map update

3. Frontier detection

4. Frontier selection

5. Robot navigation

6. The loop terminates when no accessible frontiers remain, indicating that:

7. The environment has been fully explored.

## Summary:

This project combines probabilistic mapping, laser ray-casting, frontier detection, and reactive motion control into a complete autonomous exploration pipeline. The approach ensures that the robot incrementally constructs an accurate occupancy grid while systematically visiting all reachable areas of the environment.

For picking the subgoal I only Use detection of frontiers and then valid frontiers, the ones that are accesible and the ones that were visited previous, that gives a list and then just pick the nearest from where the robot is.

