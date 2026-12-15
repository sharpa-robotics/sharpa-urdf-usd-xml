# HA1.2 D01-W MJCF

Open a scene in MuJoCo to load the corresponding robot and a ground plane.
Use the model file on its own to add the robot to another scene.

| Scene | Model | Collision geometry |
| --- | --- | --- |
| [NTH-HA1-scene.xml](NTH-HA1-scene.xml) | [NTH-HA1.xml](NTH-HA1.xml) | Visual meshes reused for collisions. |
| [NTH-HA1-scene-precise-collision.xml](NTH-HA1-scene-precise-collision.xml) | [NTH-HA1-precise-collision.xml](NTH-HA1-precise-collision.xml) | Dedicated collision meshes and wheel cylinders. |

## Mesh paths

Both models load visual meshes from [../../../mesh/visual/](../../../mesh/visual/).
The precise model also loads meshes from [../../../mesh/precise-collision/](../../../mesh/precise-collision/).
Keep the directory structure intact when copying these files.

## Collision rules

Separate collision geometry handles contact. Contact masks and body-pair
exclusions filter selected internal and adjacent parts. The two models differ
in both collision geometry and filtering, so their contact behavior can differ.
