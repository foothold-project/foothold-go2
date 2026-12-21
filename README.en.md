<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/foothold-project/foothold-brand/main/assets/logo/v1/foothold-lockup-primary-dark.svg">
    <img src="https://raw.githubusercontent.com/foothold-project/foothold-brand/main/assets/logo/v1/foothold-lockup-primary-light.svg" width="320" alt="FOOTHOLD">
  </picture>
</p>

<h2 align="center">Terrain locomotion learned in simulation, running on a real Go2 X</h2>

<p align="center">Reinforcement-learned terrain locomotion on a real Unitree Go2 X, from Isaac Lab training to an ONNX policy contract on the onboard Jetson.</p>

<p align="center"><a href="README.md">한국어</a> · <b>English</b></p>

<p align="center">
  <b>Hiring demo</b> (no account needed · simulated robots) ·
  <a href="https://demo.foothold-project.dev"><b>Try it</b></a> ·
  <a href="https://foothold-project.vercel.app/hiring-demo#/video"><b>Watch the recordings</b></a> (Korean)
</p>

<p align="center">
  <a href="https://app.foothold-project.dev"><img src="https://img.shields.io/badge/operations%20app-login%20required-4a5566" alt="Operations app (login required)"></a>
  <a href="https://foothold-project.vercel.app"><img src="https://img.shields.io/badge/research%20log-foothold--project.vercel.app-161c26" alt="Research log"></a>
  <a href="https://foothold-project.vercel.app/deliverables.html"><img src="https://img.shields.io/badge/deliverables-final%20deck%20%C2%B7%20reports-4a5566" alt="Deliverables"></a>
  <img src="https://img.shields.io/badge/robot-Unitree%20Go2%20X-4a5566" alt="Robot">
  <img src="https://img.shields.io/badge/sim-Isaac%20Lab%20v2.3.2-76b900" alt="Isaac Lab">
</p>

<p align="center">
  <img src="docs/media/hero4.gif" width="800" alt="Four panels. The real Go2 X with joints jerking from latency when the policy first ran on the Jetson, the same policy walking after the execution timing was fixed, the 2026-11-23 real joint log replayed in simulation, and the real video at the same moment">
</p>
<p align="center"><sub>The left two panels are the same START policy, first deployment and after fixing the execution timing. The right two are the 11/23 real joint log (2.0 to 12.0 s) replayed in simulation next to the real video, time-aligned.</sub></p>

&nbsp;

A person gives the Go2 three commands: forward/backward speed, sideways speed and turn rate. We trained a locomotion policy in Isaac Lab that turns those commands into target angles for twelve joints, packed it as ONNX plus a contract file, and ran it on the Jetson Orin NX inside the Go2 X. This repository holds that contract, the policy bundles, and the way we checked simulation against the real robot.

| | |
|---|---|
| Program | AI Academy cohort 7, demonstration team 02, FOOTHOLD. Excellence Award (President of NIPA) at the final presentation on 2026-12-10 |
| Timeline | Repository started 2026-08-07 · work began 08-20 · MVP midterm 09-30 · deliverables submitted 12-01 · final presentation 12-10 |
| Training | Isaac Lab v2.3.2 · rsl_rl PPO. START started on one RTX 5080 with 3,072 envs; from EX-42 E0 (11/11) it ran on two cards with 3,072 envs each (6,144). AME-2 on a Runpod RTX 4090 with 4,096 envs |
| Robot | Unitree Go2 X · Jetson Orin NX · D435i depth camera |

## Team

| Name | Position | Work |
|---|---|---|
| Oh Heungjae (오흥재), lead | Physical AI Robotics Lead | Team lead · START locomotion training · real Go2 X integration |
| Lim Seokheon (임석헌) | Robot Learning Engineer | AME-2 quadruped port · rough-terrain policy training |
| Oh Hyeonmin (오현민) | Robot Operations Engineer | Robot control, connectivity, and the app/simulation integration |
| Lee Minwoo (이민우) | Autonomous Navigation Engineer | LiDAR-based autonomous navigation (Point-LIO · SLAM · Nav2 · A*) |

Team structure and roles are in the [team document](https://github.com/foothold-project/foothold-lab/blob/main/deliverables/final/team-roles.md) (Korean).

## Results

| Policy | Release | Simulation | Real robot |
|---|---|---|---|
| START · walk as commanded | START m20900 (original run name Gamp3s2 m250 raw · 20,900 cumulative PPO iterations) | 13 base commands × 3 map modes; even in the worst cell, 63 of 64 robots stay up to the end | Locomotion verified on the Go2 X |
| AME-2 · see the terrain and cross it | m30001 (teacher · 30,001 cumulative iterations) | 12 terrain types × 10 levels, 90.00 % goal reached over 48,000 episodes | The m30001 teacher is simulation-only (the app server's simulated robot walks on it). On the Jetson we installed the student m20000 distilled from this teacher, plus its mapper, and ran depth processing (12/03). We did not get to the START-to-AME-2 handover or real-robot walking tests. For the 12/09 demo AME-2 was switched off, because its bridge kept 60 % of the Jetson cores busy and made the other gaits heavy |

## How the two policies are built

<p align="center">
  <img src="docs/media/start-structure.jpg" width="760" alt="START architecture. A 2 × 60 × 60 depth image goes through a coarse map and U-Net refinement to a 32 × 16 reconstructed map, which enters an estimator (GRU · transformer) with a 10 × 45 proprioception history, passes a latent of 51 and outputs 12 joint targets">
</p>
<p align="center"><sub>START. It reconstructs a height map from depth and feeds it to an estimator with the proprioception history to produce joint targets. The ground-truth map is used only during training. (Figure labels are in Korean.)</sub></p>

<p align="center">
  <img src="docs/media/ame2-structure.jpg" width="760" alt="AME-2 architecture. From a 29 × 13 height map, attention picks a 12 × 10 window to look at; body state 128, global summary 64 and attention 96 are combined to output 12 joint targets">
</p>
<p align="center"><sub>AME-2. Attention chooses where to look in the height map. The command is a goal point [x, y, sin, cos], not a velocity.</sub></p>

In late September our [direction document](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20260929-locomotion-direction.md) compared AME-2, MARG and START. START reconstructs the terrain from depth and proprioception history to step on sparse footholds. AME-2 bundles goal-point traversal of rough terrain, an attention terrain encoding and teacher/student training. On 10/18 we stopped mixing modules from different papers, decided to redesign faithfully to each paper, and made START (locomotion) and HiPAN (navigation) the main line. AME-2's paper training cost was about 60 RTX 4090-days for ANYmal-D and 30 for TRON1, so our hardware could not reach the same iteration count before the deadline. We took it off the main line and Lim Seokheon continued it separately on Runpod.

| | Paper | FOOTHOLD |
|---|---|---|
| START commands on terrain | Forward | 13 base commands combining forward/backward, sideways and turn |
| START training order | Terrain training | Base commands on flat ground first (EX-40 · 41), then the reconstructed map (EX-42 stage 0), then terrain stages |
| START map | Height map reconstructed from depth | Evaluated walking with the ground-truth map, the reconstructed map and the map off. Two ONNX files on the robot as well: map_on and map_off |
| AME-2 robot | Paper experiments on the quadruped ANYmal-D and the biped LimX TRON1; the teacher in the public code is the humanoid (biped) G1 | Ported the public-code teacher to the Go2 (Kp 25 · Kd 0.5 · 50 Hz · 29 × 13 map). Our own v1 to v14 implementation hopped on all four legs on the 12 rough terrains, so we switched to porting the public code |

## The order in which START was built

<p align="center">
  <img src="docs/media/curriculum.en.png" width="820" alt="START curriculum stages. EX-40 (m0 to 6000), EX-41 (to 12000, release m12000), EX-42 stage 0 reconstructed map (to 13000), E0 · E1 · E1F slow walk (to 15500, release 3), E2 terrain (to 20,650, E2b), Gamp3s2 sway fix (to 20,900, release m20900)">
</p>

Where each stage got stuck and what we changed is documented with measurements in the lab lineage notes (Korean): [Lineage 0, why EX-40](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261108-lineage-0-why-ex40.md) · [Lineage 1, EX-40](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261108-lineage-1-ex40.md) · [EX-41 release m12000](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261107-ex41-canon-m12000.md) · [Lineage 4, stage 0](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261108-lineage-4-ex42-stage0.md) · [Lineage 5, slow walk](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261119-lineage-5-ex42-m12000-to-m15500.md) · [Lineage 7, terrain](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261119-lineage-7-ex42-terrain-1119.md) · [Lineage 8, release choice](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261129-lineage-8-canon-gamp3s2-m250.md).

## Simulation against the real robot

We replayed the 2026-11-23 real joint log in simulation and compared seven segments. The right two panels of the GIF at the top come from that log. Four of the pairs:

| Gait statistic | Real | Sim |
|---|---|---|
| Hip side-to-side swing · fast walk | 0.317 rad | 0.285 rad |
| Hip side-to-side swing · diagonal | 0.589 rad | 0.575 rad |
| Foot lift · fast walk | 0.083 m | 0.076 m |
| Stair climbing · body roll | 6.3° | 6.2° |

These are gait statistics; we did not measure per-joint time-series error. The remaining gap is body sway, where the real robot moves 1.0 to 1.7 times as much as the simulation.

On the policy side, test vectors measure the difference between PyTorch and onnxruntime CPU outputs (7.48e-6 at most on the earlier bundle start-m15500, tolerance 1e-4). The Jetson runner and agent hard-code the sha256 of the two release START ONNX files (map_on `b1437db3f03f…` · map_off `d2b1c4ed775d…`) and refuse to load anything that does not match.

<p align="center">
  <img src="docs/media/system.jpg" width="820" alt="System figure: web and phone app, through the app server, to the agent, mode manager and low-level runner on the robot's Jetson, and on to the Go2 body's motors and sensors">
</p>
<p align="center"><sub>Person (web · phone) → app server → Jetson on the robot (agent · mode manager · low-level runner) → Go2 body. Gait computation runs only on the robot. (Figure labels are in Korean.)</sub></p>

## Technical journey

Each decision is written as problem, judgment, result and meaning, with the supporting document at the end. The linked documents are in Korean.

### 1. Dropping fine-tuning from the NVIDIA policy and starting from scratch

- Problem: Our first MVP deployment, foothold-v1, was 1,501 iterations of fine-tuning on top of NVIDIA's Go2 rough checkpoint, and its only command was forward 0.5 to 1.5 m/s. The sideways and turn ranges were zero. v2 changed rewards, commands and terrain in the same rsl_rl setup and passed 88.5 % on eight terrains it had never trained on, but only 8.0 % on stepping stones.
- Judgment: At the end of September we dropped fine-tuning and moved to training from scratch. In October we replaced the habit of chaining parent checkpoints with EX-40, built from m0 in one process with one config.
- Result: EX-40 m6000 kept at least 60 of 64 robots alive in all 26 cells (13 commands on flat and low terrain), and standing was 64/64 in all three map modes.
- Meaning: We had a body that learned a wide command range from the start, and could put maps and terrain on top of it. Sources: [Lineage 0](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261108-lineage-0-why-ex40.md) · [Lineage 1](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261108-lineage-1-ex40.md) · [v2 report](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20260928-v2-mvp-report.md)

### 2. Six days at 0.1 m/s

- Problem: m13250, the checkpoint right before terrain, moved at only 0.11 times the commanded speed when told to walk forward at 0.1 m/s. It was close to standing still.
- Judgment: On 11/13 we decided slow forward walking had to be learned, kept the base-gait stage outside the iteration budget, and reserved 20,000 iterations for terrain. From the same starting point m13250 we rebuilt with one change at a time: a foot slip penalty of −0.15, the slow-command share raised from 0.2 to 0.5, a slow-progress reward, and a small noise environment. The pass check moved from instantaneous speed to a 0.5 s window average.
- Result: It kept climbing and collapsing until v29c, which fixed the perception learning rate at 2.5e-4 for the whole stage; at m750 its tracking ratio reached 0.920 (GT) and 0.916 (PRED). Between 11/11 and 11/16 we created 44 E1 run folders, and m15500, after another 3,500 iterations, became release 3.
- Meaning: It did not resolve while we kept changing settings after each result; it resolved on a run where they were held fixed. In the terrain stages we kept a probe that measured slow forward walking every 50 iterations. Source: [Lineage 5](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261119-lineage-5-ex42-m12000-to-m15500.md), section 3

### 3. Regrouping terrain by behavior

- Problem: When terrain training (E2) started from release 3, runs that included stepping-stone rows saw slow forward walking break around iteration 300, and when we prevented the break, stepping-stone survival did not improve.
- Judgment: On the night of 11/18 we regrouped terrain by behavior instead of by type (E2 gaps · wide beams · balance beam → E3 → E4 → E5 mixed). Over 11/19 we fixed three causes in turn, including the beam mesh.
- Result: Wide beams went from 0 to 32 of 32 robots (L2), and slow forward walking stayed at 0.089 to 0.106 m/s, above the 0.080 alarm line. The three gap terrains and the balance beam were below the pass line even at L1.
- Meaning: Widening terrain can break a gait that already worked, so the base-gait probe ran alongside training the whole time. Source: [Lineage 7](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261119-lineage-7-ex42-terrain-1119.md)

### 4. Choosing the release after looking at all five axes

- Problem: E2b (20,650 cumulative), which had learned terrain, swayed more at low speed.
- Judgment: With E2b as the parent we added an AMP gait-style reward (weight 0.4) and trained 250 iterations to get Gamp3s2 m250, then compared it against candidate s4 on the same hardware with paired seeds. Five axes: low-speed sway, fast walking, terrain, pushes and command switching.
- Result: Low-speed body roll rate rms dropped from 0.312 to 0.249, and it beat s4 in five of seven terrain cells. Box L3 got worse (GT 238 → 175 / 256). On 11/29 we adopted it as the release. Its public name, after the cumulative iteration count, is START m20900.
- Meaning: The release is the reference checkpoint for the next round of fixes, not a policy that passed every target. The cells it lost are in the document too. Source: [Lineage 8](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261129-lineage-8-canon-gamp3s2-m250.md)

<p align="center">
  <img src="docs/media/release-choice.en.png" width="820" alt="Why the release was chosen, and the cell it lost. Low-speed roll-rate RMS from E2b to the adopted run: slow forward 0.312 → 0.249, slow lateral 0.382 → 0.312, slow turn 0.331 → 0.291. Survival of the 3.0-step push (of 768) from s4 to the adopted run: standing 541 → 612, walking 586 → 706. Box L3 end survival (of 256) from E2b to the adopted run: GT 238 → 175, PRED 244 → 183, a loss">
</p>
<p align="center"><sub>The comparison run differs per panel (E2b for low speed and box, s4 for pushes). Source: Lineage 8, tables in sections 2 and 3. Figure source: docs/media/src/release_choice_fig.py</sub></p>

### 5. Rebuilding AME-2 on the public code and taking it to the Jetson

- Problem: Our own v1 to v14, built 9/24 to 10/7, hopped on all four legs when trained on the 12 rough terrains from the start. Falling back to flat ground got goal reach to 85.10 %. There was no mapper, student or depth input yet.
- Judgment: We ported the biped G1 teacher from the authors' public code (ame2_minimal) to the Go2, retrained it on the 12 rough terrains, and split off a student that learns to follow the teacher using a map estimated from sensors.
- Result: Teacher m30001 reached 90.00 % goal reach over 12 terrains × 10 levels. The teacher takes linear velocity and the ground-truth map as input, so it is simulation-only. On 12/03 the student m20000 distilled from it and the mapper were installed on the Jetson together with a C++ runner that hosts AME-2 and a depth/map bridge. The files match the sha pinned in the runner (ame2_ort.cpp), and the action difference between onnxruntime 1.18.1 and 1.23.2 was at most 2.6e-6. The bridge sent about 15 maps per second. The mapper's PyTorch-vs-ONNX check on stairs gave a 0.167 mm height difference, over the 0.1 mm tolerance. We did not run the test that sends commands to the body and walks (stock → START → AME-2 handover, one step, STOP).
- Meaning: Real-robot walking was verified with START only. Source: [AME-2 progress report](https://github.com/foothold-project/foothold-lab/blob/main/docs/research/20261007-ame2-go2-v1-v6.md)

### 6. Fixing the jitter on the execution side, not in the policy

- Problem: On the first real walk the joints jerked (first panel of the GIF at the top). The 11/23 log shows Jetson CPU at 76 % and a worst policy period of 72 ms while START ran alongside the stock gait logger. The target period is 20 ms (50 Hz).
- Judgment: We did not retrain the policy and fixed the Jetson execution side instead. On 11/23 we paused the stock logging while START ran, set MAXN and fixed clocks, moved logging to its own thread with dedicated cores, and decided to rewrite the runner in C++.
- Result: Running the 11/23 START C++ runner for 24 minutes without body commands gave a policy period p99 of 20.1 ms, with one period over 30 ms. On 12/03, adding AME-2 let the depth bridge eat CPU and p99 rose to 44.4 ms; real-time priority, core pinning and one BLAS thread brought it back to 20.1 ms (bridge CPU 241 % → 54 %).
- Meaning: When the real gait looks bad, we measure execution timing before retraining. Source: [Go2 X low-level execution map](https://github.com/foothold-project/foothold-lab/blob/main/web/assets/go2x/lowlevel-map.html), sections 13 and 14

### 7. One contract for simulation, app and robot

- Problem: The training code (PyTorch), the Jetson runner (onnxruntime C++) and the app simulation (Node · browser) could each read the same policy differently.
- Judgment: For every policy we shipped a `contract.json` with input/output names, order, joint order, action scale and PD gains, together with test vectors and sha256, in one bundle with the ONNX.
- Result: Output differences and file shas are compared as numbers, and the runner refuses files whose sha does not match (previous section).
- Meaning: Only the release chosen on the training side reaches the robot.

## What we did not finish, and what comes next

| Not done | What the failure taught us | Next |
|---|---|---|
| AME-2 never walked on the real robot. The student m20000 and mapper ran on the Jetson through depth processing, but the START-to-AME-2 handover and real walking tests remain, and the mapper output check went over tolerance (0.167 mm vs 0.1 mm). The bridge took 60 % of the cores, so it was off for the 12/09 demo | The teacher/student split reached 90.00 % in simulation, and running depth processing on the Jetson showed its core share collides with START locomotion | Connect the START → AME-2 switch in the mode manager and verify on the robot, starting with suspended tests |
| The low-speed gait fix is unfinished. m20900 still sways more at low speed than the earlier m15500, and the tracking ratio for slow sideways +0.1 is 0.460 (PRED · noise on) | The five-axis evaluation showed, run by run, that terrain training disturbs the slow gait | Add a separate stage that protects the low-speed command range during terrain training |
| On box L3 the release is worse than the earlier run (GT 238 → 175 / 256). Two branches trained on more terrain on 12/04 (2,000 iterations) were also worse than the release on the hole cells and were not adopted | Widening terrain can break cells that already worked, so comparisons have to use the release's cells | Gate terrain widening on the release's cell scores |
| On real stair descent m20900 comes down heavier than m15500, as if dragging both hind legs at once (observed on the robot) | A run that scores better in simulation can get worse on a specific real-robot motion | Add stair-descent posture to the simulation evaluation |

## Policy bundle format

Each `release/policies/<name>/` folder in this repository is one policy (same format as the release files).

| File | What |
|---|---|
| `<name>_map_on.onnx` · `<name>_map_off.onnx` | One version uses the reconstructed map, the other proprioception only (START). AME-2 has a single ONNX |
| `contract.json` | Input/output names, order, joint order, action scale, PD gains, model sha |
| `CONTRACT.md` | Condition table listing only what changed from the previous bundle |
| `parity.json` | Maximum PyTorch vs onnxruntime difference |
| `test_vectors_*.json` · `.npz` | 20 flat-ground steps of inputs and expected outputs |
| `SHA256SUMS` | sha256 of every file |

## Get the policies

Release files are in the [policies-1210](https://github.com/foothold-project/foothold-go2/releases/tag/policies-1210) release. After downloading, check them with `sha256sum -c SHA256SUMS.txt`.

| Policy | Files | Where it runs |
|---|---|---|
| START release m20900 (Gamp3s2 m250 raw · 20,900 cumulative PPO iterations) | `start-F-Gamp3s2-m250_map_on.onnx` · `start-F-Gamp3s2-m250_map_off.onnx` · `start-m20500-contract.json` · `start-m20500-Gamp3s2-model_250.pt` | The real Jetson runner and the app server (8830). The sha256 of both ONNX files matches the values pinned in the 8830 server and the Jetson runner (`ort_policy.cpp`) |
| AME-2 teacher m30001 (X7C) | `ame2-m30001.onnx` · `ame2-m30001-contract.json` · `ame2-m30001-teacher-X7C-model_avg.pt` | Simulation only. Matches the sha256 pinned in the app server's simagent |
| AME-2 student m20000 · mapper | `ame2-m20000.onnx` · `ame2-m20000_mapper.onnx` · `ame2-m20000-contract.json` · `ame2-m20000-student-model_19999.pt` · `ame2-m20000-mapper_tu_jit.pt` | Installed on the real Jetson (12/03, matches the sha pinned in the `ame2_ort.cpp` runner). Real walking not yet verified |
| Checksums | `SHA256SUMS.txt` | sha256 of twelve files |

The `m20500` in two START file names (`start-m20500-contract.json` · `start-m20500-Gamp3s2-model_250.pt`) is a legacy artifact ID, not the cumulative iteration count. Those two files are the contract and checkpoint of START m20900 (Gamp3s2 m250 raw · 20,900 cumulative PPO iterations = E2b 20,650 + 250). We kept the file names so that download links and `SHA256SUMS.txt` keep working.

The `release/policies/` folder in this repository holds the earlier checkpoints bundled on 11/19 (`start-m15500` · `ame2-m27001`). The release above is authoritative; the reproduction commands below use this older bundle to show the format.

## Reproduce

Check bundle integrity:

```bash
git clone https://github.com/foothold-project/foothold-go2
cd foothold-go2/release/policies/start-m15500
sha256sum -c --ignore-missing SHA256SUMS
```

Compare ONNX output with the test vectors (same folder):

```bash
pip install onnxruntime numpy
python - <<'PY'
import json, numpy as np, onnxruntime as ort
d = json.load(open("test_vectors_flat20.json"))
s = ort.InferenceSession(next(iter(d["onnx"])), providers=["CPUExecutionProvider"])
dt = {"tensor(float)": np.float32, "tensor(bool)": np.bool_}
worst = 0.0
for x, y in zip(d["inputs"], d["expected"]):
    feed = {k: np.asarray(v, dtype=dt[d["input_types"][k]]).reshape(d["input_shapes"][k]) for k, v in x.items()}
    out = dict(zip([o.name for o in s.get_outputs()], s.run(None, feed)))
    worst = max(worst, float(np.abs(out["action"] - np.asarray(y["action"])).max()))
print(f"max |action diff| = {worst:.2e} (tolerance {d['tolerance']})")
PY
```

Training and evaluation live in [foothold-lab](https://github.com/foothold-project/foothold-lab); the robot runner and control app are in `apps/agent` of [foothold-app](https://github.com/foothold-project/foothold-app). Before sending anything to the robot, go through the low-level gates in section 5a of [AGENTS.md](AGENTS.md) (E-stop, two-person suspended test and so on).

## See also

| Repository | What it does |
|---|---|
| **foothold-go2** (here) | Real-robot transfer contract and policy bundles |
| [foothold-lab](https://github.com/foothold-project/foothold-lab) | Training, experiments, research records |
| [foothold-app](https://github.com/foothold-project/foothold-app) | Control web, control server, Jetson agent |
| [foothold-site](https://github.com/foothold-project/foothold-site) | Public research log site |

- Final presentation (12/10): [deck (html)](https://foothold-project.vercel.app/assets/final-deck-1210/deck.html) · [final report (RL experiment report, PDF)](https://foothold-project.vercel.app/assets/deliverables/final-07-rl-experiment-report.pdf)
- MVP report (rsl_rl baseline): [PDF](https://foothold-project.vercel.app/assets/deliverables/mvp-submission.pdf) · [MVP deck](https://foothold-project.vercel.app/assets/mvp-deck/index.html)

The reports, decks and linked research documents are in Korean.

## Acknowledgements

Thanks to [Isaac Lab](https://github.com/isaac-sim/IsaacLab) and [rsl_rl](https://github.com/leggedrobotics/rsl_rl) (training framework and starting policy), the authors of the START and AME-2 papers (the basis of our locomotion architectures), [Unitree Robotics](https://github.com/unitreerobotics) (the Go2 and its SDK), and the AI Academy cohort 7 staff and mentors.
