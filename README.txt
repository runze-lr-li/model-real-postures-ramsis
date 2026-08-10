This folder contains the code and example data to show the method in the paper "Modeling real driving postures on RAMSIS using key body points" submitted in Digital Human Modeling Conference 2026.

The link for the paper is: https://doi.org/10.1007/978-3-032-30159-8_11

Files included in this folder:
dhm_angles.ipynb
coordinate_example.pkl
real_driving posture_example.PNG
posture_modeling_example.PNG


Pipeline of the code (dhm_angles.py):
load the 3D coordiantes of the respective body points
|
|
load the respective time stamps
|
|
select one real driving posture based on the time stamp
|
|
visualize the 3D posure with the skeleton model
|
|
compute the elbow, shoulder and hip angles
