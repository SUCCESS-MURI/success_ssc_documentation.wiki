# Dataset Details


### Runs Key

The data is prefixed by a run index to identify the characteristics -

**run1** - RGB vrep images and configurations

**run2** - RGBD mujoco images and configurations (scenes directly generated in MuJoCo)

**run3** - RGBD mujoco images and noisy configurations (noisy scenes directly generated in MuJoCo)

**run4** - real world RGB images

**run5** - real world RGBD images (different dataset from run4)

**run6** - vrep to RGBD mujoco images (converts run1 to mujoco format)

All the data is stored in roughly the same format and variations are handled directly by the data loader in the code.