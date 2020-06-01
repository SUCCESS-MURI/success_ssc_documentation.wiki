Repository - [https://github.com/SUCCESS-MURI/ros_ssc_physicsintuition](https://github.com/SUCCESS-MURI/ros_ssc_physicsintuition)

Branch - Master

## ROS Physics Intuition


![na](https://github.com/SUCCESS-MURI/success_ssc_documentation/raw/master/images/pi.png)

This ROS package hosts a service **physicsintuition** ("/physicsintuition/physicsintuition/").

We can simply observe the service structure - 

```
sensor_msgs/Image[] masks
sensor_msgs/Image[] depths
sensor_msgs/Image[] colors
---
bool success
float32 prediction
float32 uncertainty
```

Input is an array of masks, depth images and color images. Currently for single camera inferences these are single element lists. Output is the prediction value and the uncertainty around that value. 

## Run

```
roslaunch ros_ssc_physicsintuition physicsintuition.launch
```

## Test

For testing refer to the [demo tester](https://github.com/SUCCESS-MURI/ros_ssc_demotester).

## Parameters

The parameters are exposed in the launch files but currently the only relevant ones right now are ```model_path``` and ```gpu```. 

```
<launch>
	<node pkg="ros_ssc_physicsintuition" type="physicsintuition_runner.py" name="physicsintuition">
		<param name="model_path" value="/home/lab/baxter/baxter_dev/src/ros_ssc_physicsintuition/models/alexnet_clutter_single_depth.pkl" />
		<!--TODO: create model path based on the passed params-->
		<param name="datatype" value="clutter" />
		<param name="include_depth" value="1" />
		<param name="modeltype" value="alexnet" />
		<param name="multiview" value="0" />
		<param name="skill" value="0" />
		<param name="gpu" value="1" />
	</node>
</launch>
```

## TODO

### Add Uncertainty Measure
Currently uncertainty value is returned as 0. 

### Add Support for Multiple Views
to be added...

### Add Skill-Specific Assessment
to be added...

### Add Jenga Models
to be added...

### Add Support for other Backbones
to be added...

### Add Inference Around Which Block to Support
to be added...