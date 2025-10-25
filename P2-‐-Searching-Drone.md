In this project, we are tasked with programming a search drone that records the coordinates where it detects each person, converts those coordinates to the UTM coordinate system, and prints them on the screen. Once the drone returns to its base, it prints the stored coordinates again.

## 1. Coordinate Transformation:

In this case, the drone operates within a local reference system, where the point (0, 0, 0) corresponds to the takeoff platform. The initial positions of the detected individuals are provided relative to this local coordinate frame.
However, to ensure that the rescue team can identify the exact global locations of the people to be rescued, these coordinates are converted into the UTM (Universal Transverse Mercator) coordinate system.

To achieve this, we know both the GPS coordinates of the takeoff platform and those of the rescue area. Using an online tool, we convert these GPS coordinates to UTM and create a coordinate translator that converts the drone’s local coordinates into UTM coordinates. These UTM coordinates can then be easily transformed back to GPS using a similar online service.

## 2. Face Detection:

Face detection is implemented using the Haar Cascade library. One limitation of this algorithm is that it assumes faces are vertically aligned, so to ensure proper recognition of all faces, the algorithm must account for various rotation angles.

Additionally, since face detection is performed in each iteration, a tolerance variable is introduced. This prevents the drone from repeatedly identifying the same person as multiple detections when it is positioned close to the previously detected location. This helps avoid generating a list containing multiple duplicate coordinates for the same individual.

## 3. Movement Phases:

The drone’s movements are divided into three main phases:

* Travel from the platform to the rescue area
* Search sweep within the rescue area
* Return to the platform

Each phase includes a tolerance margin, as it is difficult for the drone to reach an exact position with absolute precision.

## 4. Rescue Area:

Within the rescue area, a series of waypoints are generated across the defined region to ensure that the drone performs a complete and systematic sweep of the entire search zone.

## 5. Battery Simulation:

During each iteration, the drone’s battery level decreases by 0.005%.
When the battery level falls below 20%, the drone automatically returns to the takeoff platform to ensure safe recovery and prevent power loss during the mission.