# Hierarchical RL for Skill Chaining of Agile Humanoid Motions

[![IsaacSim](https://img.shields.io/badge/IsaacSim-4.5.0-silver.svg)](https://docs.omniverse.nvidia.com/isaacsim/latest/overview.html)
[![Isaac Lab](https://img.shields.io/badge/IsaacLab-2.1.0-silver)](https://isaac-sim.github.io/IsaacLab)
[![Python](https://img.shields.io/badge/python-3.10-blue.svg)](https://docs.python.org/3/whatsnew/3.10.html)
[![Linux platform](https://img.shields.io/badge/platform-linux--64-orange.svg)](https://releases.ubuntu.com/20.04/)
[![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white)](https://pre-commit.com/)
[![License](https://img.shields.io/badge/license-MIT-yellow.svg)](https://opensource.org/license/mit)

[[Video]](https://youtu.be/RS_MtKVIAzY)

## Overview

This repository contains the code for the AE8803 proposal **"Hierarchical RL for Skill Chaining of Agile Humanoid
Motions"** by Ajay Tak and Kartik Garg at Georgia Tech.

The project builds on the BeyondMimic motion-tracking stack and extends it with a hierarchical controller: frozen
low-level motion-tracking experts are composed by a high-level switching policy that conditions on terrain and goal
observations. In the proposal setup, the main hierarchical task is humanoid gap traversal with a running expert and a
run-to-jump expert.

This repo still includes the low-level motion-tracking training pipeline used to produce those experts. **You should be
able to train sim-to-real-ready motion tracking policies from retargeted motion data without tuning task-specific
parameters**.

For sim-to-sim and sim-to-real deployment, please refer to
the [motion_tracking_controller](https://github.com/HybridRobotics/motion_tracking_controller).

### Alternative Implementations

- There is an alternative reproduction of BeyondMimic in [mjlab](https://github.com/mujocolab/mjlab), a new Isaac Lab-style manager API powered by MuJoCo-Warp for RL and robotics research. See the implementation [here](https://github.com/mujocolab/mjlab/blob/main/src/mjlab/tasks/tracking/tracking_env_cfg.py).

## Installation

- Install Isaac Lab v2.1.0 by following
  the [installation guide](https://isaac-sim.github.io/IsaacLab/main/source/setup/installation/index.html). We recommend
  using the conda installation as it simplifies calling Python scripts from the terminal.

- Clone this repository separately from the Isaac Lab installation (i.e., outside the `IsaacLab` directory):

```bash
# Option 1: SSH
git clone git@github.com:HybridRobotics/whole_body_tracking.git

# Option 2: HTTPS
git clone https://github.com/HybridRobotics/whole_body_tracking.git
```

- Pull the robot description files from GCS

```bash
# Enter the repository
cd whole_body_tracking
# Rename all occurrences of whole_body_tracking (in files/directories) to your_fancy_extension_name
curl -L -o unitree_description.tar.gz https://storage.googleapis.com/qiayuanl_robot_descriptions/unitree_description.tar.gz && \
tar -xzf unitree_description.tar.gz -C source/whole_body_tracking/whole_body_tracking/assets/ && \
rm unitree_description.tar.gz
```

- Using a Python interpreter that has Isaac Lab installed, install the library

```bash
python -m pip install -e source/whole_body_tracking
```

## Motion Data and Low-Level Policies

### Motion Preprocessing & Registry Setup

In order to manage the large set of motions we used in this work, we leverage the WandB registry to store and load
reference motions automatically.
Note: The reference motion should be retargeted and use generalized coordinates only.

- Gather the reference motion datasets (please follow the original licenses), we use the same convention as .csv of
  Unitree's dataset

    - Unitree-retargeted LAFAN1 Dataset is available
      on [HuggingFace](https://huggingface.co/datasets/lvhaidong/LAFAN1_Retargeting_Dataset)
    - Sidekicks are from [KungfuBot](https://kungfu-bot.github.io/)
    - Christiano Ronaldo celebration is from [ASAP](https://github.com/LeCAR-Lab/ASAP).
    - Balance motions are from [HuB](https://hub-robot.github.io/)


- Log in to your WandB account; access Registry under Core on the left. Create a new registry collection with the name "
  Motions" and artifact type "All Types".


- Convert retargeted motions to include the maximum coordinates information (body pose, body velocity, and body
  acceleration) via forward kinematics,

```bash
python scripts/csv_to_npz.py --input_file {motion_name}.csv --input_fps 30 --output_name {motion_name} --headless
```

This will automatically upload the processed motion file to the WandB registry with output name {motion_name}.

- Test if the WandB registry works properly by replaying the motion in Isaac Sim:

```bash
python scripts/replay_npz.py --registry_name={your-organization}-org/wandb-registry-motions/{motion_name}
```

- Debugging
    - Make sure to export WANDB_ENTITY to your organization name, not your personal username.
    - If /tmp folder is not accessible, modify csv_to_npz.py L319 & L326 to a temporary folder of your choice.

### Low-Level Policy Training

- Train policy by the following command:

```bash
python scripts/rsl_rl/train.py --task=Tracking-Flat-G1-v0 \
--registry_name {your-organization}-org/wandb-registry-motions/{motion_name} \
--headless --logger wandb --log_project_name {project_name} --run_name {run_name}
```

### Low-Level Policy Evaluation

- Play the trained policy by the following command:

```bash
python scripts/rsl_rl/play.py --task=Tracking-Flat-G1-v0 --num_envs=2 --wandb_path={wandb-run-path}
```

The WandB run path can be located in the run overview. It follows the format {your_organization}/{project_name}/ along
with a unique 8-character identifier. Note that run_name is different from run_path.

## Hierarchical Policy

The hierarchical gap-switch policy is exposed through `Tracking-Flat-G1-GapSwitch-Hier-v0`. This task trains a
high-level controller that switches between two frozen low-level experts.

- First train or collect two low-level checkpoints using the motion-tracking pipeline above.
- In the proposal setup, `policy_1` is the running expert and `policy_2` is the run-to-jump expert.
- The hierarchical task expects both low-level checkpoints. For proposal-style experiments, you should also provide
  separate motion files for the two experts.

### Hierarchical Policy Training

Train the high-level switching policy on the gap terrain:

```bash
python scripts/rsl_rl/train.py --task=Tracking-Flat-G1-GapSwitch-Hier-v0 \
--low_level_policy_1_checkpoint /abs/path/to/run_policy/model.pt \
--low_level_policy_2_checkpoint /abs/path/to/run_to_jump_policy/model.pt \
--low_level_policy_1_motion_file /abs/path/to/run_motion.npz \
--low_level_policy_2_motion_file /abs/path/to/run_to_jump_motion.npz \
--headless --logger wandb --log_project_name {project_name} --run_name {run_name}
```

Notes:

- If both frozen experts use the same reference motion, you can provide a shared `--motion_file` or `--registry_name`
  instead of the per-policy motion files.
- `Tracking-Flat-G1-FlatSwitch-Hier-v0` is also available for flat-ground debugging of the same hierarchical switch
  setup.

### Hierarchical Policy Evaluation

Play a trained high-level policy from a local checkpoint:

```bash
python scripts/rsl_rl/play.py --task=Tracking-Flat-G1-GapSwitch-Hier-v0 --num_envs=2 \
--checkpoint /abs/path/to/high_level_policy/model.pt \
--low_level_policy_1_checkpoint /abs/path/to/run_policy/model.pt \
--low_level_policy_2_checkpoint /abs/path/to/run_to_jump_policy/model.pt \
--low_level_policy_1_motion_file /abs/path/to/run_motion.npz \
--low_level_policy_2_motion_file /abs/path/to/run_to_jump_motion.npz
```

You can also load the high-level checkpoint from WandB:

```bash
python scripts/rsl_rl/play.py --task=Tracking-Flat-G1-GapSwitch-Hier-v0 --num_envs=2 \
--wandb_path={your_organization}/{project_name}/{run_id} \
--low_level_policy_1_checkpoint /abs/path/to/run_policy/model.pt \
--low_level_policy_2_checkpoint /abs/path/to/run_to_jump_policy/model.pt \
--low_level_policy_1_motion_file /abs/path/to/run_motion.npz \
--low_level_policy_2_motion_file /abs/path/to/run_to_jump_motion.npz
```

For debugging switch timing in play mode, `scripts/rsl_rl/play.py` also supports
`--manual_switch_after_steps`, `--manual_switch_prob_before`, and `--manual_switch_prob_after`.

## Code Structure

Below is an overview of the code structure for this repository:

- **`source/whole_body_tracking/whole_body_tracking/tasks/tracking/mdp`**
  This directory contains the atomic functions to define the MDP for BeyondMimic. Below is a breakdown of the functions:

    - **`commands.py`**
      Command library to compute relevant variables from the reference motion, current robot state, and error
      computations. This includes pose and velocity error calculation, initial state randomization, and adaptive
      sampling.

    - **`rewards.py`**
      Implements the DeepMimic reward functions and smoothing terms.

    - **`events.py`**
      Implements domain randomization terms.

    - **`observations.py`**
      Implements observation terms for motion tracking and data collection.

    - **`terminations.py`**
      Implements early terminations and timeouts.

- **`source/whole_body_tracking/whole_body_tracking/tasks/tracking/tracking_env_cfg.py`**
  Contains the environment (MDP) hyperparameters configuration for the tracking task.

- **`source/whole_body_tracking/whole_body_tracking/tasks/tracking/config/g1/agents/rsl_rl_ppo_cfg.py`**
  Contains the PPO hyperparameters for the tracking task.

- **`source/whole_body_tracking/whole_body_tracking/robots`**
  Contains robot-specific settings, including armature parameters, joint stiffness/damping calculation, and action scale
  calculation.

- **`scripts`**
  Includes utility scripts for preprocessing motion data, training policies, and evaluating trained policies.

This structure is designed to ensure modularity and ease of navigation for developers expanding the project.

## Citation

If you use this repository, please cite the accompanying proposal:

```bibtex
@misc{tak2026hierarchical,
  title={Hierarchical RL for Skill Chaining of Agile Humanoid Motions},
  author={Tak, Ajay and Garg, Kartik},
  year={2026}
}
```
