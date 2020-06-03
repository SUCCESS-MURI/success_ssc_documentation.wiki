Repository - [https://github.com/SUCCESS-MURI/ros_ssc_demotester](https://github.com/SUCCESS-MURI/ros_ssc_demotester)

Branch - Master



## ROS Demo Tester

![na](https://github.com/SUCCESS-MURI/success_ssc_documentation/raw/master/images/od.png)

![na](https://github.com/SUCCESS-MURI/success_ssc_documentation/raw/master/images/pi.png)

This ROS package calls the services **objectdetection** ("/objectdetection/objectdetection/") and **physicsintuition** ("/physicsintuition/physicsintuition/") and visualizes their outputs. The sequence of events is as follows - 

This package can additionally publish following 2 topics to simulate a static kinect feed -

```
/kinect2/qhd/image_color_rect 
/kinect2/qhd/image_depth_rect
``` 

Alternatively you can use the [kinect_bridge](https://github.com/SUCCESS-MURI/iai_kinect2/tree/master/kinect2_bridge).  

## Run

The code requires **objectdetection** and **physicsintuition** services to be available. 


```
roslaunch ros_ssc_objectdetection objectdetection.launch
```

```
roslaunch ros_ssc_physicsintuition physicsintuition.launch
```

```
roslaunch ros_ssc_demotester demotester.launch
```

## Test

You can test the code by using the test mode and specifying the path to the static files (will simulate a kinect feed by publishing on the previously mentioned topics) -

```
<launch>
	<node pkg="ros_ssc_demotester" type="demotester_runner.py" name="demotester">
		<!-- set to 0 if running kinect_bridge -->
		<param name="test" value="0" />
		<param name="test_color_path" value="/home/lab/baxter/baxter_dev/src/ros_ssc_demotester/assets/0000_color.jpg" />
		<param name="test_depth_path" value="/home/lab/baxter/baxter_dev/src/ros_ssc_demotester/assets/0000_depth.png" />
	</node>
</launch>
``` 

or just running - 

```
roslaunch kinect2_bridge kinect2_bridge.launch
```
