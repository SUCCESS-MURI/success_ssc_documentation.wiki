Repository - [https://github.com/SUCCESS-MURI/success_rwdatacollection](https://github.com/SUCCESS-MURI/success_rwdatacollection)

## Real-World Data Generation

Here real-world data refers to RGB-D images of scenes taken from various viewpoints. The external setup looks something as follows - 

## Collect Images
There are 2 ways to collect images Use _clickrgb.py_ to collect RGB images by providing the corresponding kinect id (dictionary of kinects defined in the code). This script also crops and adjusts the images internally under relevant functions. Use the force flag to overwrite files during a rerun. 

``` 
   python3 clickrgb.py --kinectid 0 --force
```

To collect RGB-D images use _clickrgbd.py_ instead. We do not perform the cropping here as it is performed in the next sections alongside depth smoothing (no specific reason I just needed the intermediate data for running a baseline that required the whole scene). Although a better way to get accurate depth registered images is to use [kinect2_viewer](https://github.com/SUCCESS-MURI/iai_kinect2/tree/master/kinect2_viewer) manually. I found that it performs better depth registration than the python libfreenect2 wrapper. Either way after obtaining the images, I organize the data as follows - 

## Annotate Masks

## Cropping + Depth Smoothing



For each scene we manually annotate masks using RectLabel (mac only). The 