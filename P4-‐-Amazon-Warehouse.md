In this project we need to do a services robot to move racks in a warehose

## Enlarge the obstacles in the map and transform world coordinates to map coordinates:
For enlarge the obstacles we use the map and dilate function of opencv, i decided the size off the robot is 6 px so there is a security margin, the calculus is the size of the  image / the size of the warehouse and that is 20.126 px/m and if the robot is 0.3m that is 6 px.

For the conversion of coordinates i chose the corners of the warehouse, take the coordinates in px of the map and to a transformation matrix with the coordinates. I see if that is correct drawing a circle in diferent places of the map, corners and the start pose of the robot, and o belived is correct.

## Using OMPL for knowing the path:
I use a ompl function for guessing the most efficient path, also I check if ythe points of the path are valid points, they are not in an obstacle or in a wall or something similar.
Then I have 2 functions, one for drawing the sub-goals and another for transforming the points given by OMPL in an array and drawing the path using the function WebGUI.showPath