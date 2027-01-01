# R5 manual tea mixing • evidence for Game2Sim #99

The four views in `scene/` come from the winning run on seed 300. The MuJoCo model used by the policy and the replay is the same. The wrist camera is fixed to link6.

Original fixture, images and simulation data by @zijianzhang30 with AI assistance, under [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0). The ARX R5a manufacturer package declares BSD. [Bench assets](https://github.com/PhysLadder-Benchmark/PhysLadder-Assets/tree/96936831ea7d782a9c35d5e459920cb9ecc0fde1) supply the robot and the two CC0 Poly Haven textures [Kitchen Wood](https://polyhaven.com/a/kitchen_wood) and [Concrete Floor 02](https://polyhaven.com/a/concrete_floor_02). Only rendered views are distributed here. No game assets.

## Evaluation data

Game2Sim task `rust-manual-tea-slots`, simulation commit `b12a86d612dc3455ca041a0b5458e00788f20989`, code hash `d39372ea3b`. The two silent H.264 films show seed 300. The archive has all 16 winning trials (seeds 300–315) plus the other three conditions for seed 300. Verify the files with `shasum -a 256 -c SHA256SUMS`.

Each compressed JSONL row holds time in seconds, MuJoCo qpos and qvel in model order, eight actuator targets, the current command, contacts as geometry pairs with normal force in N, bilateral grips, the output count and new events. The state determines all rigid body and camera poses by forward kinematics. Samples are 50 ms apart or closer on events. The separate PR contains a trace and results row for all 64 trials, full replay instructions and a verification script.
