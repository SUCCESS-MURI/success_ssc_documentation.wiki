# Dataset Details


### Runs Key

The data is prefixed by a run index to identify the characteristics -

**run1** (used in IROS) - RGB vrep images and configurations

Skill-Agnostic
 - Jenga (5 - 250, 6- 250, 7 - 250, 8 - 250)
 - Clutter-Blocks (2 - 250, 3 - 250, 4 - 250, 5 - 250)

Skill-Specific
 - Jenga (5 - 100, 6- 100, 7 - 100, 8 - 100)
 - Clutter-Blocks (2 - 100, 3 - 100, 4 - 100, 5 - 100)

**run2** (used in IROS) - RGBD mujoco images and configurations (scenes directly generated in MuJoCo)

**run3** (used in IROS) - RGBD mujoco images and noisy configurations (noisy scenes directly generated in MuJoCo)

**run4** (used in IROS) - real world RGB images

**run5** (used in Thesis) - real world RGBD images (different dataset from run4)

**run6** (used in Thesis) - subset of run1 RGB vrep images and configurations for Jenga. New Scenes for Clutter. 
 - Jenga (5 - 100, 7 - 100)
 - Clutter-(Jenga Blocks) (2 - 100, 3 - 100, 4 - 100, 5 - 100)
The Skill-Specific models here have multiple friction values for each scenario. (no shapestacks folders created)

**run7** (used in Thesis) - vrep to RGBD mujoco images (converts run6 to mujoco format) - mini dataset

**run8** (used in Thesis) - run1 RGB vrep images and configurations for Jenga. New Scenes for Clutter. 
 - Jenga (5 - 250, 6 - 250, 7 - 250, 8 - 250)
 - Clutter-(Jenga Blocks) (2 - 250, 3 - 250, 4 - 250, 5 - 250)
The Skill-Specific models here have multiple friction values for each scenario. (no specific folders created)

**run9** (used in Thesis) - vrep to RGBD mujoco images (converts run8 to mujoco format for jenga, uses new ones for clutter) - complete dataset

**run10** - MuJoCo Groundtruth

**run11** - MuJoCo Baseline

**run12** MuJoCo Baseline Original

**run13** MuJoCo Baseline Noisy

**run14** MuJoCo Baseline Noisy Original

**run15** (used in Thesis) - real world RGBD images (different dataset from run4) close up

All the data is stored in roughly the same format and variations are handled directly by the data loader in the code.