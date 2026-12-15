# D01 robot models

Choose the hardware revision, robot model and hand that match your robot.
The table links to the standard URDF and MJCF files. Each model directory
also contains [precise collision models](#choose-a-collision-model).
For HA1.2 D01-W, you can open either [USD model in Isaac Sim](#usd-models-for-isaac-sim).

| Hardware | Model | Hand | Directory | URDF | MJCF |
| --- | --- | --- | --- | --- | --- |
| HA1.1 | D01-S | W01 | [ha1.1/d01-s/](ha1.1/d01-s/) | [D01-S-HA1.1-W01.urdf](ha1.1/d01-s/urdf/D01-S-HA1.1-W01.urdf) | — |
| HA1.2 | D01-W | W01 | [ha1.2/d01-w/](ha1.2/d01-w/) | [D01-W-HA1.2-W01.urdf](ha1.2/d01-w/urdf/D01-W-HA1.2-W01.urdf) | [NTH-HA1.xml](ha1.2/d01-w/mjcf/NTH-HA1.xml) |
| HA2.0 | D01-S | W01 | [ha2.0/d01-s-w01/](ha2.0/d01-s-w01/) | [D01S-W01-T5-WF-FTX-01.urdf](ha2.0/d01-s-w01/urdf/D01S-W01-T5-WF-FTX-01.urdf) | [D01S-W01-T5-WF-FTX-01.xml](ha2.0/d01-s-w01/mjcf/D01S-W01-T5-WF-FTX-01.xml) |
| HA2.0 | D01-S | W02 | [ha2.0/d01-s-w02/](ha2.0/d01-s-w02/) | [D01S-W02-T5-WF-FTX-01.urdf](ha2.0/d01-s-w02/urdf/D01S-W02-T5-WF-FTX-01.urdf) | [D01S-W02-T5-WF-FTX-01.xml](ha2.0/d01-s-w02/mjcf/D01S-W02-T5-WF-FTX-01.xml) |
| HA2.0 | D01-W | W01 | [ha2.0/d01-w-w01/](ha2.0/d01-w-w01/) | [D01W-W01-T5-WF-FTX-01.urdf](ha2.0/d01-w-w01/urdf/D01W-W01-T5-WF-FTX-01.urdf) | [D01W-W01-T5-WF-FTX-01.xml](ha2.0/d01-w-w01/mjcf/D01W-W01-T5-WF-FTX-01.xml) |
| HA2.0 | D01-W | W02 | [ha2.0/d01-w-w02/](ha2.0/d01-w-w02/) | [D01W-W02-T5-WF-FTX-01.urdf](ha2.0/d01-w-w02/urdf/D01W-W02-T5-WF-FTX-01.urdf) | [D01W-W02-T5-WF-FTX-01.xml](ha2.0/d01-w-w02/mjcf/D01W-W02-T5-WF-FTX-01.xml) |

## Chassis and joints

- **D01-S** has a fixed chassis with four feet on HA1.1. Its root link is
  `chassis_root_link`. HA2.0 uses a fixed base rooted at `lower_body_base_link`.
- **D01-W** has a mobile chassis. On HA1.2, the four prismatic joints
  `chassis_slider_joint_1` through `chassis_slider_joint_4` each travel from
  0 to 0.06 m. On HA2.0, all four joints are fixed.

## Download the assets

After cloning the repository, run these commands from the repository root.

```bash
git lfs install
git lfs pull
```

Keep [mesh/](mesh/) alongside the hardware directories when copying models.
URDF and MJCF files use the relative path `../../../mesh/` to find shared
meshes. The [visual](mesh/visual/) and [precise collision](mesh/precise-collision/)
directories group meshes by chassis, shared body components and hand model.

## Choose a collision model

Standard URDF and MJCF models reuse visual meshes for contact. To select the
precise version, look for `-precise-collision` before the file extension.
For example, HA2.0 D01-S with W01 has both a
[standard URDF](ha2.0/d01-s-w01/urdf/D01S-W01-T5-WF-FTX-01.urdf) and a
[precise collision URDF](ha2.0/d01-s-w01/urdf/D01S-W01-T5-WF-FTX-01-precise-collision.urdf).

Precise models use dedicated collision meshes and, on D01-W, cylinders for
the wheels. The D01-S feet or fixed base and the W02 hands and adapters
still use their visual meshes for contact.

## HA1.2 D01-W simulation files

### MuJoCo scenes

Open a [scene in MuJoCo](ha1.2/d01-w/mjcf/README.md) to load the robot with
a ground plane. Choose [NTH-HA1-scene.xml](ha1.2/d01-w/mjcf/NTH-HA1-scene.xml)
for standard collisions or
[NTH-HA1-scene-precise-collision.xml](ha1.2/d01-w/mjcf/NTH-HA1-scene-precise-collision.xml)
for precise collisions.

### USD models for Isaac Sim

Open either [USD model](ha1.2/d01-w/usd/README.md) in Isaac Sim. Both files are in
[ha1.2/d01-w/usd/](ha1.2/d01-w/usd/).
Both models use the same 11 textures. Keep the [robot_visuals/](ha1.2/d01-w/usd/robot_visuals/)
directory next to the USDC files so their relative texture paths resolve.

| USD file | Collision geometry |
| --- | --- |
| [D01_NTH_HA1_HighPrecisionCollision.usdc](ha1.2/d01-w/usd/D01_NTH_HA1_HighPrecisionCollision.usdc) | High-precision collisions throughout the robot. |
| [D01_NTH_HA1_SimpleCollision_PreciseHands.usdc](ha1.2/d01-w/usd/D01_NTH_HA1_SimpleCollision_PreciseHands.usdc) | High-precision hand collisions with simplified body, arm, head and chassis collisions. |
