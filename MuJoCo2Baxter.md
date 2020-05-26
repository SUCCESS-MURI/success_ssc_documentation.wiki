Repository - [https://github.com/SUCCESS-MURI/success_mujoco2baxter](https://github.com/SUCCESS-MURI/success_mujoco2baxter)

Branch - master

## MuJoCo2Baxter

![na](https://github.com/SUCCESS-MURI/success_ssc_documentation/raw/master/images/mujoco2baxter.png)


This repository contains code to (1) generate a jenga/clutter dataset in MuJoCo and (2) convert a dataset created in VREP to MuJoCo. This codebase is largely borrowed from [here](https://github.com/ogroth/shapestacks). 

### Create Dataset in MuJoCo

The dataset generation can be divided into 2 parts - 
 - Create the block configurations for a sample scene.
 - Render the scene in MuJoCo.

It should be noted that during the first **creation** step (shapestack_creator), we create block configurations for both - the generated scene, and a scene each for one of the blocks removed. All of these are then **rendered** (shapestack_renderer) individually. 

There are 3 kinds of scripts - 
 - runme_create_dataset_*: This creates random clutter and jenga configurations.
 - runme_render_dataset_*: This renders the created configurations into VREP and records the labels. For a create clutter scene, you should use runme_settle_dataset_* first because we want to provide the render dataset a stable scene. 
 - runme_prepare_dataset_*: This prepares the data for our physics intuition models to consume. 

### Convert Dataset from VREP to MuJoCo

Assuming you have already created the dataset in VREP and just want to render it in MuJoCo, use the script _runme_create_dataset_from_vrep_*. 

```
python3 shapestacks_creator/create_dataset_from_vrep.py \
  --template_path ${M2B_PROJECT}/data/m2b_example/mjcf_template \
  --import_path ${SUCCESS_SSC_DATA}/dataset \
  --export_path ${M2B_DATA}/rerender/clutter_mjcf \
  --unique_colors \
  --datatype clutter_run1
```

Note that there are some hard-coded adjustments made to map the VREP scene to the MuJoCo environment in the _shapestacks_creator/create_scenario.py_ file which is specific to our work and may not extend directly to any other scenario. 


