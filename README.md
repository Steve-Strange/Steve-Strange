# Ziteng Wang (`Steve-Strange`)

**PhD Researcher @ Beihang University, Beijing**  
*4D Human-Object Interaction · Dexterous Manipulation · Embodied Vision & Sim2Real · Physics Engines & XR Interaction*

[![Homepage](https://img.shields.io/badge/Homepage-steve--strange.github.io-1d4ed8?style=flat-square&logo=googlechrome&logoColor=white)](https://steve-strange.github.io/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-MLGDT-ffd21e?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/MLGDT)
[![Leonida-4D](https://img.shields.io/badge/Project%20Page-Leonida--4D-059669?style=flat-square&logo=githubpages&logoColor=white)](https://steve-strange.github.io/Leonida-4D/)
[![HF Space](https://img.shields.io/badge/Interactive%20Demo-Leonida--4D%20Explorer-6d28d9?style=flat-square&logo=huggingface&logoColor=white)](https://huggingface.co/spaces/MLGDT/Leonida-4D-Explorer)
[![IEEE VR 2024](https://img.shields.io/badge/IEEE%20VR%202024-FanPad-00629b?style=flat-square&logo=ieee&logoColor=white)](https://ieeexplore.ieee.org/abstract/document/10494089)
[![Email](https://img.shields.io/badge/Email-wzt2694630726%40outlook.com-334155?style=flat-square&logo=microsoftoutlook&logoColor=white)](mailto:wzt2694630726@outlook.com)

---

## Featured Research & Open-Source Projects

| Project | Domain | Key Technical Contributions | Links |
| --- | --- | --- | --- |
| [**`Leonida-4D`**](https://github.com/Steve-Strange/Leonida-4D) | 4D HOI · Contact Physics · Sim2Real | Synchronized multi-agent Ego-Exo 4D HOI, pure-native long-horizon tasks, zero-penetration Exact-SDF contact physics & cross-engine SMPL-X/SAPIEN bridge (`19,768` safe frames across `609` sequences, `656` SAPIEN PhysX rollouts). | [Project Page](https://steve-strange.github.io/Leonida-4D/) · [Dataset](https://huggingface.co/datasets/MLGDT/Leonida-4D-SMPLX) · [Space](https://huggingface.co/spaces/MLGDT/Leonida-4D-Explorer) |
| [**`moonmjcf`**](https://github.com/Steve-Strange/moonmjcf) | Physics Engine · MoonBit | Pure-MoonBit MuJoCo MJCF compiler, static schema linter, forward kinematics, analytic Jacobian & CRBA/RNEA rigid-body dynamics kernel (`<1e-12` numerical agreement vs DeepMind MuJoCo 4.2.0). | [Repository](https://github.com/Steve-Strange/moonmjcf) |
| [**`FanPad` (IEEE VR 2024)**](https://github.com/Steve-Strange/FanPad-A-Fan-Layout-Touchpad-Keyboard-for-Text-Entry-in-VR) | VR · HCI | Curved, customizable fan-layout dual-touchpad QWERTY keyboard following natural thumb arcs for efficient text entry in Virtual Reality. | [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/10494089) · [Code](https://github.com/Steve-Strange/FanPad-A-Fan-Layout-Touchpad-Keyboard-for-Text-Entry-in-VR) |
| [**`EgoMyo`**](https://github.com/Steve-Strange/egomyo) | Egocentric · Biosignals | Egocentric myoelectric (sEMG) hand-state understanding, wearable biosignal fusion & interactive real-time demonstrations. | [Repository](https://github.com/Steve-Strange/egomyo) |
| [**`compute-workbench`**](https://github.com/Steve-Strange/compute-workbench) | Systems · GPU Infra | Self-hosted Go + xterm.js browser workspace for persistent multi-host `tmux` sessions, live NVIDIA GPU telemetry & high-speed file transfer. | [Repository](https://github.com/Steve-Strange/compute-workbench) |
| [**`HandTracking-and-MovingObjects-with-mediapipe-in-unity`**](https://github.com/Steve-Strange/HandTracking-and-MovingObjects-with-mediapipe-in-unity) | Hand Tracking · Unity | Real-time bare-hand tracking and interactive 3D object manipulation bridging MediaPipe with Unity. | [Repository](https://github.com/Steve-Strange/HandTracking-and-MovingObjects-with-mediapipe-in-unity) |

> Full publication list (IEEE TVCG, IEEE VR, IJHCI) & BibTeX available at [**steve-strange.github.io**](https://steve-strange.github.io/).

---

## Research Focus & Engineering Stack

- **Embodied Perception & 4D Contact Physics**: Synchronized Ego-Exo multi-view 4D reconstruction, differentiable Exact-SDF (`libigl`) hand-object contact optimization, SMPL-X / MANO retargeting, and Sim2Real generalization.
- **Physics Simulation & Dynamics Kernels**: SAPIEN 3.0.3 (PhysX 240Hz / Vulkan RT), MuJoCo / MJCF rigid-body dynamics (FK, CRBA, RNEA), Isaac Lab, and Blender AgX OCIO relighting pipelines.
- **Human-Robot Collaboration & XR Interaction**: Bare-hand & wearable (sEMG) dexterous interaction, VR text entry & multi-object manipulation, and disassembly task planning.
- **Systems & Core Languages**: Python (`PyTorch`, `Open3D`, `trimesh`, `libigl`), C++20 (`D3D12`, `CUDA`), Go, MoonBit, C# (`Unity` / `OpenXR`), Linux GPU cluster orchestration.
