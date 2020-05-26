**Note:** Code uses python2.

Repository - [https://github.com/SUCCESS-MURI/success_vrep2baxter](https://github.com/SUCCESS-MURI/success_vrep2baxter)

Branch - active

## Overview
This repository is mainly meant for the following things - 

 - Create block world data - random clutter/jenga scenarios. 
 - Label the created data.
 - Recreate and label groundtruth data.
 - Recreate and labels baseline results on groundtruth data.
 - Prepare data for the physics intuition models.
 - Visualize predictions on data (physics intuition).

First open V-REP and load the scene _"SSCV2.0.ttt"_ under vrep_models.

To start in headless mode use - 
```
xvfb-run --auto-servernum --server-num=1 -s "-screen 0 640x480x24" ./vrep.sh -h /SSCV2.0.ttt
```

## Create Block Data

All the object (block)  dimensions are defined in . For each data creation session one can define a runconfig file such as in [here](https://github.com/SUCCESS-MURI/success_vrep2baxter/tree/master/runconfig) and include the number of samples to be generated, number of objects to be used, camera positions, kind of objects to be sampled and the scenario type to be created. Scenario type generation logic for clutter, jenga and tower are coded internally. A sample runconfig looks like the following - 

```
{
    "obj_type_array": ["block"],
    "case": "jenga",
    "configuration":{
        "type": "jenga",
        "heights":[5,6,7,8],
        "sampling_constant": 250
    },
    "cameras": [
        {"name": "camera_1", "vrep_camera_id": "kinect", "vrep_rgb_camera_id": "kinect_rgb_1", "pose": [0.224, -0.154, 1.002, -3.14, 0.7, -1.57]},
        {"name": "camera_2", "vrep_camera_id": "kinect#0", "vrep_rgb_camera_id": "kinect_rgb_2", "pose": [0.8, -0.554, 1.002, 3.74, 0, 3.14]},
        {"name": "camera_3", "vrep_camera_id": "kinect#1", "vrep_rgb_camera_id": "kinect_rgb_3", "pose": [1.224, -0.154, 1.002, 0, 3.74, -1.57]},
        {"name": "camera_4", "vrep_camera_id": "kinect#2", "vrep_rgb_camera_id": "kinect_rgb_4", "pose": [0.8, 0.554, 1.002, -3.74, 0.0, 0.0]},
        {"name": "camera_5", "vrep_camera_id": "kinect#3", "vrep_rgb_camera_id": "kinect_rgb_5", "pose": [0.024, -0.154, 0.6, -3.14, 1.2, -1.57]},
        {"name": "camera_6", "vrep_camera_id": "kinect#4", "vrep_rgb_camera_id": "kinect_rgb_6", "pose": [0.8, -0.754, 0.6, 4.24, 0, 3.14]},
        {"name": "camera_7", "vrep_camera_id": "kinect#5", "vrep_rgb_camera_id": "kinect_rgb_7", "pose": [1.624, -0.154, 0.6, 0, 4.24, -1.57]},
        {"name": "camera_8", "vrep_camera_id": "kinect#6", "vrep_rgb_camera_id": "kinect_rgb_8", "pose": [0.8, 0.754, 0.6, -4.24, 0.0, 0.0]}
    ]
}
```

This code is run through the following command (defined in run_create) - 

```
python2 scripts/create_dataset.py \
--data_dir /data \
--run_id jenga_run1
```

Your data files will be generated in _/data/jenga_run1_. A sample file with a single object - 

```
{
    "num_objects": 1, 
    "obj_scene": [
        {
            "pose": [
                0.6662400960922241, 
                -0.1215975284576416, 
                0.08797062933444977, 
                1.5707974433898926, 
                -1.4657596349716187, 
                1.5707974433898926
            ], 
            "type": "box1"
        }
    ], 
    "sample_index": 0
}
```

## Label Block Data


## Recreate and Label Ground Truth Data

## Recreate and Label Baseline Results

## Prepare Data

## Visualize Predictions