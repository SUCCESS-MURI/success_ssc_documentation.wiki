# Demo Tutorial For Quick Setup Verification (Without MuJoCo)

## Setup VREP2Baxter and create a small labelled Tower dataset
Refer and setup - [https://github.com/SUCCESS-MURI/success_physics_intuition](https://github.com/SUCCESS-MURI/success_physics_intuition)

Adjust the activated_venv.sh file according to the location of your data and -

### Create Data
```
python2 scripts/create_dataset.py \
--data_dir /data \
--run_id tower_run1
```

### Label Data
```
python2 scripts/label_dataset.py \
--data_dir /data \
--run_id tower_run1
```

### Prepare Data For Training
```
python2 scripts/prep_dataset_shapestacks.py \
--data_dir /data \
--run_id tower_run1
```

Also generate the predictions label file (label logics are defined in success_vrep2baxter/utilities/commons.py)

```
python2 scripts/label_dataset_shapestacks.py \
--data_dir /data \
--run_id tower_run1
```

This will generate something like (tower_run1_predictions) - 

```
{"env-h=2-s=3-n=2-r=0": 0, "env-h=2-s=3-n=2-r=1": 1, "env-h=2-s=1-n=2-r=0": 0, "env-h=2-s=1-n=2-r=1": 1, "env-h=2-s=0-n=2-r=1": 1, "env-h=2-s=0-n=2-r=0": 0, "env-h=2-s=4-n=2-r=1": 1, "env-h=2-s=4-n=2-r=0": 0, "env-h=2-s=2-n=2-r=1": 1, "env-h=2-s=2-n=2-r=0": 0}
```

If you want to ignore this step download the dataset from [here](https://github.com/SUCCESS-MURI/success_ssc_datasplit). You would only need folders and files prefixed by "tower". 

## Setup Physics Intuition code
Refer and setup - [https://github.com/SUCCESS-MURI/success_physics_intuition](https://github.com/SUCCESS-MURI/success_physics_intuition)

Adjust the activated_venv.sh file according to the location of your data and run - 

```
source runme_train_alexnet_tower
```

The contents of the file are -

```
CUDA_VISIBLE_DEVICES=0 python3 main.py \
--modeltype alexnet \
--data_dir $SUCCESS_SSC_DATA/dataset \
--model_dir $SUCCESS_SSC_DATA/models \
--run_id tower_run1 \
--run_identifier l1 \
--prediction_file_name tower_run1_predictions.json \
--num_epochs 40 \
--num_display_imgs 5 \
--num_data_loader_workers 10 \
--batch_size 32 \
--uniqueid alexnet_tower
```

The prediction file should be in the same data_dir ($SUCCESS_SSC_DATA/dataset). To visualize the results of the evaluation dataset on tensorboard use - 

```
 tensorboard --logdir runs
``` 

To test the model run - 

```
source runme_test_vote_alexnet_tower
```

The contents of the file are - 

```
CUDA_VISIBLE_DEVICES=0 python3 main.py \
--process test \
--testmode single \
--modeltype alexnet \
--data_dir $SUCCESS_SSC_DATA/dataset \
--experiment_dir $SUCCESS_SSC_DATA/experiments \
--run_id tower_run1 \
--run_identifier l1 \
--prediction_file_name tower_run1_predictions.json \
--num_samples 5 \
--num_data_loader_workers 0 \
--batch_size 1 \
--uniqueid alexnet_tower_single \
--transfer_from $SUCCESS_SSC_DATA/final_models/alexnet_tower_single.pkl
```
This will lead to dumped predictions in the folder "predictions_dump" for each scene. 
To visualize a prediction use the script under VREP2Baxter - 

```
python2 scripts/view_sample.py \
--data_dir /success_ssc_data/dataset \
--run_id tower_run1 \
--run_identifier l1 \
--scenariofile /success_physics_intuition/predictions_dump/$1 \
--cameraindex 0
```

