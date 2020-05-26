Repository - [https://github.com/SUCCESS-MURI/success_physics_intuition](https://github.com/SUCCESS-MURI/success_physics_intuition)

Branch - master/active_bayesian

## SUCCESS PHYSICS INTUITION

This repository holds the code for learning physics intuition models and evaluating them on our simulation and real-world dataset ([Dataset Details](https://github.com/SUCCESS-MURI/success_ssc_documentation/wiki/Dataset-Details)). 

## Overview

### Code and Data Structure

The code has 3 main components - 

 - **Data Loader**: Under "_data_provider_" we have defined multiple data loaders. The useful ones are "_ssc_provider.py_" and "_ssc_provider_skill.py_". These take as input the data location and the groundtruth label file, and split the data into training test, process it into the required format and cache results for future runs. 
 - **Training/Evaluation Pipeline**: Under "_intuitive_physics/stability_predictor/_" we have our training pipelines for training (trainer) and testing (tester).
 - **Model Architectures**: Under "_torch_models_" we have our defined model architectures. 

The entry point for the code is _main.py_. Each "_runme_" file corresponds to a specific command to run the code which should be apparent from the name (but can be confusing in some cases - will be made meaningful later). For example, _runme_train_alexnet_jenga_ trains an alexnet model using jenga images. Run it like - 

```
source runme_train_alexnet_jenga
```

The contents of the runme file are explained ahead. 

### Runs Key

The data is prefixed by a run index to identify the characteristics -

**run1** - RGB vrep images and configurations

**run2** - RGBD mujoco images and configurations (scenes directly generated in MuJoCo)

**run3** - RGBD mujoco images and noisy configurations (noisy scenes directly generated in MuJoCo)

**run4** - real world RGB images

**run5** - real world RGBD images (different dataset from run4)

**run6** - vrep to RGBD mujoco images (converts run1 to mujoco format)

All the data is stored in roughly the same format and variations are handled directly by the data loader in the code.

## Running the Code
A sample runfile for training contains the following (example - runme_train_alexnet_jenga)- 

```
CUDA_VISIBLE_DEVICES=1 python3 main.py \
--modeltype alexnet \
--data_dir $SUCCESS_SSC_DATA/dataset \
--model_dir $SUCCESS_SSC_DATA/models \
--run_id jenga_run1 \
--run_identifier l1 \
--prediction_file_name jenga_run1_predictions.json \
--num_epochs 80 \
--num_display_imgs 5 \
--num_data_loader_workers 10 \
--batch_size 32 \
--uniqueid alexnet_jenga
```

Here we can make out some obvious arguments - num_epochs, batch_size and prediction_file_name. 
- It should be noted that the prediction json should be located in $SUCCESS_SSC_DATA/dataset as well alongside the data. 
- The run_id and run_identifier corresponds the name of dataset folder. The folder that is used is named as run_id + "_shapestacks_" + run_identifier. Run identifier refers to whether we want a skill-agnostic model (l1) or a skill-specific model (l2). 
- unique id is used to uniquely identify a run - used on tensorboard as well as dumping results and naming models. 

### Setup Data
The first step would be to setup the data under $SUCCESS_SSC_DATA/dataset. [This](https://github.com/SUCCESS-MURI/success_ssc_datasplit) is a good example of how the files should look like. The train, eval and test files are created automatically by this code and are not required initially. 

### Train/Test Model

The _process_ flag denotes whether we are performing training or testing. If the flag is not provided, default assumption is that we are training. Once the data is in place we can simply construct a command (like many available in the repository) to start the model training or testing. The next section goes over some handy flags.  

Note: for test scripts, the destination of the model to be used needs to provided in the **--transfer_from** parameter flag.

## Different Modes

### Using Multiple Views

To train using the multiview model (takes multiple views of the scene as single input) we can add the flag **--multiview**. For testing we use a parameter flag **--testmode** and need to pass an argument from **[multiview, single, vote]**.

### Using Depth

To instruct the model to load depth data (if available) from the dataset, pass the flag **--include_depth**. To reload the data and remove the cache you can also pass **--force**.

### Using Different Backbone

To change the backbone of the prediction model use the flag **--modeltype**, **[alexnet, resnet, inception]**. 

### Using Skill-Specific Models

To train a skill-specific model use the flag **--skill**. 

## Visualizing Results

### Tensorboard

All images and learning curves are logged in the runs directory. Use the following command to visualize them on tensorflow - 

```
tensorboard --logdir runs
```

### V-REP

Using the test scripts will lead to dumped predictions in the folder "predictions_dump" for each scene. 
To visualize a prediction use the script under VREP2Baxter - 

```
python2 scripts/view_sample.py \
--data_dir /success_ssc_data/dataset \
--run_id tower_run1 \
--run_identifier l1 \
--scenariofile /success_physics_intuition/predictions_dump/$1 \
--cameraindex 0
```
