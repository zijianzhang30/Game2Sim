# Manual tea station · Game2Sim #99 and #105

| Arm | Complete run | Wrong order | Logged states |
| --- | --- | --- | --- |
| ARX R5a | [Win](r5/win.mp4) | [Loss](r5/lose.mp4) | [19 recordings](r5/recordings) |
| Franka Emika Panda | [Win](panda/win.mp4) | [Loss](panda/lose.mp4) | [19 recordings](panda/recordings) |
| AgileX PiPER | [Win](piper/win.mp4) | [Loss](piper/lose.mp4) | [19 recordings](piper/recordings) |

[Simulation code](https://github.com/zijianzhang30/Game2Sim/commit/2a89147a241898c5e94a136e87823d4435b1d878) · [Submission and evaluation instructions](https://github.com/primorLee/Game2Sim/pull/105). The task IDs share the prefix `rust-manual-tea-slots`. Their runner hashes are fe9355e41b (R5a), 2b22acaac8 (Panda) and 8a343731f3 (PiPER).

Each folder includes a win on seeds 400–415 and the other three conditions on 400. Replay files hold 20 Hz samples plus events and the terminal frame. Each sample includes simulated seconds, command, generalized position and velocity, servo targets, contact geometry pairs with normal force, bilateral contacts on portions, batch count and new events. Forward kinematics recovers body and sensor poses. Verify using `shasum -a 256 -c SHA256SUMS` at the root.

Both films for each model and all its stills use recorded seed 400 physics and the native MuJoCo renderer. The inset is a synchronized wrist view. Playback alternates 1× and 5× with a short final hold. There is no audio.

## Independent player trials

One fixed observation set, seed 400, one round per arm and model. All six runs finished with 100 points. The two examples below are tied for best score in their group. They show different arms and different insertion orders.

| Player | Arm | Film | Full state recording |
| --- | --- | --- | --- |
| GPT-6.3 Astra | Panda | [Alpha](models/alpha.mp4) | [Alpha recording](models/alpha-400.jsonl.gz) |
| GPT-6.2 Astra | PiPER | [Beta](models/beta.mp4) | [Beta recording](models/beta-400.jsonl.gz) |

Public tool scripts, player input and per-slot results are in the first robot's `results/models/` on PR #105. The player logs have no privileged reference-plan grasp annotations. The film uses first bilateral contact for the brief camera change.

Original fixture, films, images and simulation data by @zijianzhang30 with AI assistance under [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0). Source models retain their own licenses. The [Bench assets](https://github.com/PhysLadder-Benchmark/PhysLadder-Assets/tree/96936831ea7d782a9c35d5e459920cb9ecc0fde1) supply the ARX R5a (BSD as declared) and CC0 Poly Haven textures Kitchen Wood and Concrete Floor 02. [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie/tree/75baad4273c9baa79bbafd158a96098831a96b3a) supplies the Panda (Apache-2.0) and PiPER (MIT, RosenYin). Source meshes and game files are absent from this data branch.
