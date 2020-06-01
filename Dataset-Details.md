# Dataset Details


### Runs Key

The data is prefixed by a run index to identify the characteristics -

**run1** (used in IROS) - RGB vrep images and configurations

Skill-Agnostic
 - Jenga (5 - 250, 6- 250, 7 - 250, 8 - 250)
 - Clutter (2 - 250, 3 - 250, 4 - 250, 5 - 250)

Skill-Specific
 - Jenga (5 - 100, 6- 100, 7 - 100, 8 - 100)
 - Clutter (2 - 100, 3 - 100, 4 - 100, 5 - 100)

**run2** (used in IROS) - RGBD mujoco images and configurations (scenes directly generated in MuJoCo)

**run3** (used in IROS) - RGBD mujoco images and noisy configurations (noisy scenes directly generated in MuJoCo)

**run4** (used in IROS) - real world RGB images

**run5** (used in Thesis) - real world RGBD images (different dataset from run4)

**run6** (used in Thesis) - subset of run1 RGB vrep images and configurations 
 - Jenga (5 - 100, 7 - 100)
 - Clutter (2 - 100, 3 - 100, 4 - 100, 5 - 100)

**run7** (used in Thesis) - vrep to RGBD mujoco images (converts run6 to mujoco format) - mini dataset

**run8** (used in Thesis) - vrep to RGBD mujoco images (converts run1 to mujoco format) - complete dataset

All the data is stored in roughly the same format and variations are handled directly by the data loader in the code.