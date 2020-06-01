Repository - [https://github.com/SUCCESS-MURI/ros_ssc_physicsintuition](https://github.com/SUCCESS-MURI/ros_ssc_physicsintuition)

Branch - Master

## ROS Physics Intuition

This ROS package hosts a service **physicsintuition** ("/physicsintuition/physicsintuition/").

## Parameters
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