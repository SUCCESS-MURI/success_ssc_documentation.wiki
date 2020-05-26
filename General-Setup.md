## Create VirtualEnv

For almost all the repositories (besides object detection) I create a virtual environment by the name venv. In each repository you will also find a _requirements.txt_ containing all the python libraries to setup your environment with. 

## Use the Activate Script

All repositories have an _activate.sh_ script to setup the correct environment variables used in the code. I recommend reading it and understanding it before moving forward. To activate just do - 

```
. ./activate.sh
```

## Installing V-REP

For some data-generation code you will need V-REP (now known as [CoppeliaSim](https://www.coppeliarobotics.com/)). Should be pretty straight forward to setup (setting up V-REP to run in headless mode may require some searching. This was helpful a year ago - [link](https://forum.coppeliarobotics.com/viewtopic.php?t=7172).)

## Installing MuJoCo

I use MuJoCo to generate realistic images of the V-REP data. A good place to setup MuJoCo is available here - [link](https://github.com/ogroth/shapestacks/blob/master/mujoco_installation.md). 

### Helpful Links

 - https://github.com/openai/mujoco-py/issues/408
 - https://github.com/openai/mujoco-py/blob/master/examples/body_interaction.py
 - https://github.com/openai/mujoco-py/issues/383
 - https://github.com/openai/mujoco-py/issues/452
 - https://github.com/ogroth/shapestacks/blob/master/mujoco_installation.md
 - https://github.com/openai/mujoco-py/issues/271
 - https://stackoverflow.com/questions/4005975/etree-clone-node

## Setting up Object Detection

This is probably the only repository that uses Anaconda to create it's virtual environment. This is a modified version of Facebook's Mask R-CNN repository. Checkout the install instructions [here](https://github.com/facebookresearch/maskrcnn-benchmark/blob/master/INSTALL.md).