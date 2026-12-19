# gz-mujoco (TeamSOBITS fork)

Fork of [gazebosim/gz-mujoco](https://github.com/gazebosim/gz-mujoco) used by
[sobits_sim_worlds](https://github.com/TeamSOBITS/sobits_sim_worlds) to convert its Gazebo worlds and models to MuJoCo
(`sdf2mjcf`, run by `scripts/export_sim_formats.py` and the SimReady / ToxSam importers). Branch `main` = upstream `main`
(up to #123) plus the changes below. The converter itself and its full usage are in [sdformat_mjcf/](sdformat_mjcf/README.md).
Exported MJCF is checked with MuJoCo 3.8 and 3.12.

## Changes on top of upstream (`sdf2mjcf`, SDFormat → MJCF)

- `model://` URIs and `<include>`s resolved from `--model-path` (repeatable).
- glTF / COLLADA meshes converted to textured OBJ (Draco-compressed glTF decoded); non-PNG albedo maps converted to PNG;
  output assets named after their source model and mesh.
- Collision: `--convex-decomposition` splits collision meshes into convex parts with CoACD (`--coacd-threshold`,
  results cached on disk, `--no-cache` to recompute), `--max-hull-vertices N` caps each hull.
- Physics: sliding friction clamped with `--max-friction` (default 1.0); links with plane geometries are static;
  `--plane-as-box` keeps finite planes as thin static boxes.
- `--use-quat` writes rotations as quaternions instead of euler angles.

## Install (as used by sobits_sim_worlds)

```bash
git clone https://github.com/TeamSOBITS/gz-mujoco.git
python3 -m venv ~/venvs/sdf2mjcf --system-site-packages   # python3-sdformat / python3-gz-math from the Gazebo apt repo
~/venvs/sdf2mjcf/bin/pip install -e gz-mujoco/sdformat_mjcf coacd trimesh pycollada pygltflib DracoPy
# sobits_sim_worlds: SDF2MJCF_BIN=~/venvs/sdf2mjcf/bin/sdf2mjcf python3 scripts/export_sim_formats.py ...
```

Cloned into a colcon workspace, add an empty `COLCON_IGNORE` at its root: it is a pip package, not a ROS package.
