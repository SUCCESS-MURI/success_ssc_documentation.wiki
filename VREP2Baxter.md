**Note:** Code uses python2.

Repository - [https://github.com/SUCCESS-MURI/success_vrep2baxter](https://github.com/SUCCESS-MURI/success_vrep2baxter)

Branch - active

## VREP2Baxter

<img src="https://github.com/SUCCESS-MURI/success_ssc_documentation/raw/master/images/skillagnostic.gif" height="200" />
<img src="https://github.com/SUCCESS-MURI/success_ssc_documentation/raw/master/images/skillspecific.gif" height="200" />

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

After the data (random scenes), we will remove a block at a time from each scene and create a label for the scene. We do this in 2 ways - (1) skill-agnostic and (2) skill-specific (as shown above in the images). The data is labelled using the following command - 

```
source runme_label
```

The contents are as follows - 

```
python2 scripts/label_dataset.py \
--data_dir /data \
--run_id clutter_run1
```

In case the code crashes for any reason we cache the progress so far. The code can be resumed by passing the flag **--cont**. To run the skill-specific version we pass the flag - **--skill**. 

## Recreate and Label Baseline Results

<img src="https://github.com/SUCCESS-MURI/success_ssc_documentation/raw/master/images/baseline.png" width="800" />

Our baseline method uses a model-based search algorithm (PERCH) to find pose of the blocks from the real-world scene and provide a dump like this- 

```
{
  "poses": [
    {
      "location": [
        -0.20949179318982647,
        0.06586909420609273,
        0.1100272683099654
      ],
      "quaternion_xyzw": [
        -0.1702234112709237,
        -0.683668939476646,
        -0.10143278257957404,
        0.7023760830696991
      ],
      "category_id": 0,
      "id": 0,
      "type": "jenga"
    }
  ],
  "num_objects": 1,
  "runtime": 9.84342
}
```

To run it use ```source runme_create_baseline```. The camera index parameter selects the camera angle we want to use for the baseline as it uses a single camera. The data can be downloaded from [Dataset Details](https://github.com/SUCCESS-MURI/success_ssc_documentation/wiki/Dataset-Details). 

## Recreate and Label Real-World Ground Truth Data

To get the labels for the ground truth data we recreate that data in VREP. 

### Recreate Jenga Ground Truth
For Jenga scenes we simply create an abstract representation of the real-world jenga scene as follows- 

```
{
    "representation": [
        [0,1,1],
        [1,0,1],
        [0,1,1],
        [1,1,1].
    ]
}
```

Organize the data as shown in [Dataset Details](https://github.com/SUCCESS-MURI/success_ssc_documentation/wiki/Dataset-Details) and run ```source runme_create_jenga_groundtruth```.

Note the order of the blocks in each layer (from the view in SSCV0.2) - 

<img align="center" src="https://github.com/SUCCESS-MURI/success_ssc_documentation/raw/master/images/verify.png" />


### Recreate Clutter Ground Truth

<img align="center" src="https://github.com/SUCCESS-MURI/success_ssc_documentation/raw/master/images/verify2.png" />

For clutter scenes we use the results from the baseline methods and manually correct them and save them again. For this use the script - ```runme_create_clutter_groundtruth```.

## Prepare Data

To prepare data for the physics intuition code use _runme_prepare_shapestacks** - 

```
python2 scripts/prep_dataset_shapestacks.py \
--data_dir /home/sarthaka/success_ssc_data/data \
--run_id jenga_run1
```

Also generate the predictions label file (label logics are defined in success_vrep2baxter/utilities/commons.py)

```
python2 scripts/label_dataset_shapestacks.py \
--data_dir /home/sarthaka/success_ssc_data/data \
--run_id jenga_run1
```

This will generate something like (jenga_run1_predictions) - 

```
{"env-h=2-s=3-n=2-r=0": 0, "env-h=2-s=3-n=2-r=1": 1, "env-h=2-s=1-n=2-r=0": 0, "env-h=2-s=1-n=2-r=1": 1, "env-h=2-s=0-n=2-r=1": 1, "env-h=2-s=0-n=2-r=0": 0, "env-h=2-s=4-n=2-r=1": 1, "env-h=2-s=4-n=2-r=0": 0, "env-h=2-s=2-n=2-r=1": 1, "env-h=2-s=2-n=2-r=0": 0}
```

## Visualize Predictions


<img src="https://github.com/SUCCESS-MURI/success_ssc_documentation/raw/master/images/vrepvisualization" />

Predictions are obtained by running the test scripts in the [Physics Intuition](https://github.com/SUCCESS-MURI/success_physics_intuition) code. Use the following command to visualize a specific file - 

```
python2 scripts/view_sample.py \
--data_dir /success_ssc_data/dataset \
--run_id clutter_run1 \
--run_identifier l1 \
--scenariofile /home/lab/baxter/ros_ws/baxter_dev/extern/success_physics_intuition/predictions/$1 \
--cameraindex 0 \
--blockindex 3
```

Here $1 is the name of file that is passed to the script as ```source runme_view_sample $1```. **--groundtruth** flag visualizes the ground truth, **--single** flag visualizes a single block prediction based on the passed file and block index. The significance and meaning of l1, clutter_run1, etc is all described in the physics intuition wiki.  
