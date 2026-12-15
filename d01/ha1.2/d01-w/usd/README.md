# HA1.2 D01-W USD

After [downloading the Git LFS assets](../../../README.md#download-the-assets),
open either USDC file directly in Isaac Sim.

| File | Collision geometry |
| --- | --- |
| [D01_NTH_HA1_HighPrecisionCollision.usdc](D01_NTH_HA1_HighPrecisionCollision.usdc) | High-precision collisions throughout the robot. |
| [D01_NTH_HA1_SimpleCollision_PreciseHands.usdc](D01_NTH_HA1_SimpleCollision_PreciseHands.usdc) | High-precision hand collisions with simplified body, arm, head and chassis collisions. |

Both models include a ground plane and use pairwise filters to exclude selected
self-collisions. They share the same visual geometry and textured materials.

## Textures

Keep [robot_visuals/](robot_visuals/) next to the USDC files. Both models use
relative paths to the 11 textures in this directory for surface detail, roughness,
normals and hand labels. The USDC files embed the robot geometry, joints,
collision shapes and material definitions, so they can be loaded independently
of the STL meshes.
