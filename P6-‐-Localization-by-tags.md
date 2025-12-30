In this project we need to locate a robot by april tags.

# Transformations of pose: 
First we need to locate the camera using the tag by PnP. PnP give the rotation matrix and translational matrix, so I build the matrix T_camera_tag and then do the inverse so the useful matrix is T_tag_camera.
Then knowing the pose of each tag in the world by the yaml file we can create the matrix by cos(yaw), sin(yaw). 

The translational vector is calculated by the translational vector - T_world_camera - offset

# 