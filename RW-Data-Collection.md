Repository - [https://github.com/SUCCESS-MURI/success_rwdatacollection](https://github.com/SUCCESS-MURI/success_rwdatacollection)

Branch - manual

## Real-World Data Generation

Here real-world data refers to RGB-D images of scenes taken from various viewpoints. The external setup looks something as follows - 

## Collect Images
There are 2 ways to collect images Use _clickrgb.py_ to collect RGB images by providing the corresponding kinect id (dictionary of kinects defined in the code). This script also crops and adjusts the images internally under relevant functions. Use the force flag to overwrite files during a rerun. 

``` 
   python3 clickrgb.py --kinectid 0 --force
```

To collect RGB-D images use _clickrgbd.py_ instead. We do not perform the cropping here as it is performed in the next sections alongside depth smoothing (no specific reason I just needed the intermediate data for running a baseline that required the whole scene). Although a better way to get accurate depth registered images is to use [kinect2_viewer](https://github.com/SUCCESS-MURI/iai_kinect2/tree/master/kinect2_viewer) manually. I found that it performs better depth registration than the python libfreenect2 wrapper. Either way after obtaining the images, the data is organized as follows - 

![na](https://github.com/SUCCESS-MURI/success_ssc_documentation/raw/master/images/clutter_1.png)

## Annotate Masks
For each scene we manually annotate masks using [RectLabel](https://rectlabel.com/) (mac only). We dump all the annotations and masks for each set (multiple views) of a scene. The data is stored under Masks and turns out as follows - 

![na](https://github.com/SUCCESS-MURI/success_ssc_documentation/raw/master/images/clutter_1_masks_inside.png)

## Cropping + Depth Smoothing
Next we crop the image, normalize the depth images and fill in the holes. I tried using a python based hole-filling library ([link](https://github.com/intelligent-control-lab/Kinect_Smoothing)) but that gave really mediocre results such as - 

In the end I used a separate depth smoothing matlab implementation from [here](https://cs.nyu.edu/~silberman/datasets/nyu_depth_v2.html) and it gave much better results. The script to run it is present in the same repository under _depth-toolbox/cleandataset.m_. You may need to change some path changes in the first few lines. 

To run this section you can use the command mentioned under _runme_crop_jenga_/_runme_crop_clutter_ - 

```
python3 cropdata.py \
--input_path "/data/FINAL_BLOCK_DATASET/Jenga" \
--output_path "/data/FINAL_BLOCK_DATASET/Jenga_Cropped" \
--label_path "/data/FINAL_BLOCK_DATASET/jenga_rwd_labels.json" \
--type jenga
```

This will create a separate directory by the name _Jenga_Cropped_ which would have folders that look like -

![na](https://github.com/SUCCESS-MURI/success_ssc_documentation/raw/master/images/rw4.png)

As you can figure, we need the groundtruth labels file for this section. This is a file created by annotating the groundtruth data but is mainly meant to get the number of objects per scene. This file was manually constructed (my perceived labels). In the code I use the labels file that looks like - 

```
{
    "1":{
      "0":"1",
      "1":"1",
      "2":"0"
    },
    "2":{
      "0":"0",
      "1":"1",
      "2":"0"
    },
    "3":{
      "0":"1",
      "1":"1",
      "2":"0"
    }
}
```

## Format 

Finally we format the data such that it can be consumed by our physics intuition model for making predictions on. 
To run this section you can use the command mentioned under _runme_format_<jenga>_ - 

```
python3 formatdata.py \
--input_dir "/data/FINAL_BLOCK_DATASET/Jenga_Cropped" \
--output_dir "/data/jenga_run5_shapestacks_l1" \
--input_file "/data/FINAL_BLOCK_DATASET/jenga_rwd_labels.json" \
--labelpath "/data/jenga_run5_shapestacks_l1_test.json" \
--predictionpath "/data/jenga_run5_predictions_l1.json"
```

This will create a separate directory by the name _Jenga_Cropped_ which would have folders that look like -

![na](https://github.com/SUCCESS-MURI/success_ssc_documentation/raw/master/images/rw3.png)

The generate prediction file looks like - 

```
{
    "env-h=6-s=8-n=6-r=0": 1,
    "env-h=6-s=8-n=6-r=1": 1,
    "env-h=6-s=8-n=6-r=2": 0,
    "env-h=6-s=8-n=6-r=3": 1,
    "env-h=6-s=8-n=6-r=4": 1,
    "env-h=6-s=8-n=6-r=5": 0,
    "env-h=7-s=5-n=7-r=0": 1,
    ...
}
```

**Note:** The labels file generated - jenga_run5_predictions_l1.json in the final format is replaced by the simulator generated groundtruth label file as explained in [VREP2Baxter](https://github.com/SUCCESS-MURI/success_ssc_documentation/wiki/VREP2Baxter). Here the predictions.json corresponds to my own manual annotations which are no longer used beyond a sanity check. For testing the real-world data against our model we also create the test file format _jenga_run5_shapestacks_l1_test.json_ that contains the list of scenarios we want to test against our model. It should be noted that the scenarios generated in simulation during training are split into train, validation and test (creating 3 such files) but for the real-world evaluation all the scenarios are directly in the test set. 