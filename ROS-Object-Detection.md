Repository - [https://github.com/SUCCESS-MURI/ros_ssc_objectdetection](https://github.com/SUCCESS-MURI/ros_ssc_objectdetection)

Branch - Master



## ROS Object Detection

![na](https://github.com/SUCCESS-MURI/success_ssc_documentation/raw/master/images/od.png)

This ROS package hosts a service **objectdetection** ("/objectdetection/objectdetection/").

We can simply observe the service structure - 

```
string method
---
bool success
string[] labels
int32[] ids
string msg
sensor_msgs/Image[] masks
sensor_msgs/Image depth
sensor_msgs/Image color
```

Input is a string that chooses the object detection method [thresholding/maskrcnn]. Currently only thresholding is supported (one block per color - 5 colors (labels): red, orange, green, blue, violet). This package subscribes to the following 2 topics to get the kinect feed -

```
/kinect2/qhd/image_color_rect 
/kinect2/qhd/image_depth_rect
``` 

These are broadcasted by [kinect_bridge](https://github.com/SUCCESS-MURI/iai_kinect2/tree/master/kinect2_bridge).  

## Run

```
roslaunch ros_ssc_objectdetection objectdetection.launch
```

## Test

You can test the code by publishing images on the previously mentioned topics or just running - 

```
roslaunch kinect2_bridge kinect2_bridge.launch
```

## Parameters

You can visualize the objects detected by toggling the parameter in the launch file -

```
<launch>
	<node pkg="ros_ssc_objectdetection" type="objectdetection_runner.py" name="objectdetection">
        <param name="visualize" value="0" />
    </node>
</launch>
```

## TODO

### Add Mask RCNN
to be added...
