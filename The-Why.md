The Way page is for those who want to know how the Camera Suite works. Here we will break down the python scripts. 

Currently, there are two main scripts. the cam_rig.py and cam_creater_ui.py. 

The cam_rig.py houses the functions used to build the parts of the rig and sets their attributes. It pulls the user input information from the gui and creates nurbs curves, sets the attributes, and puts them into a parent/ child hierarchy. 

the cam_creater_ui.py creates a maya gui so that the user can enter the desired information to build the camera and rig. 