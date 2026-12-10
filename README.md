<p align="center"><img src="banner.svg" width="100%" alt="Islam Emad, Electronics and Communications Engineer"></p>

<p align="center">
<a href="https://islam-8.github.io/portfolio/"><img src="https://img.shields.io/badge/Portfolio-0d2138?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/islam-ismail-18a88b381"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
<a href="https://orcid.org/0009-0002-2829-4912"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID"></a>
<a href="mailto:eesllm@icloud.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

Electronics and Communications engineer from Mansoura, Egypt (B.Sc., Horus University, class of 2026).
I build signal-processing, radio and network systems, and I check each one against a reference model
before I trust it: a golden model for the RTL, closed-form theory for the PHY, independent oracles for the
routing code.

My graduation project, an edge-AI counter-UAS system, received a **Distinction**, was funded by the
ASRT *Bedayti* programme and the Innovators Support Fund, and led to a published review paper and a
conference poster award.

## Selected work

| Project | What it is | Evidence |
|---|---|---|
| **[Counter-UAS System](https://github.com/islam-8/graduation-project)** | Optical-primary drone detection and tracking on a Raspberry Pi 5, with a Flask dashboard and Telegram alerts | 0.888 mAP@50 on a simulated dataset; 139 ms end-to-end loop in HIL/SITL; field trials are future work |
| **[FMCW Radar Processor](https://github.com/islam-8/fmcw-radar-rtl)** | Range-Doppler and CFAR chain in Verilog | Bit-exact with a Python golden model; 81 regression tests |
| **[SRPCE](https://github.com/islam-8/srpce)** | SR-MPLS path computation and TI-LFA backup planner | 1,000+ tests, cross-checked against independent oracles |
| **[PON-OTDR Analyzer](https://github.com/islam-8/pon-otdr-analyzer)** | Fault localisation and acceptance audit for GPON / FTTH links | 100 % recall on 3,042 synthetic events (reproducible benchmark) |
| **[5G/6G PHY Simulator](https://github.com/islam-8/phy-sim)** | Gray-mapped QAM, polar and LDPC coding, massive-MIMO precoding in plain NumPy | 95 tests; coded BER and sum-rate results reproduced by scripts with fixed seeds |
| **[O-RAN Slicing Digital Twin](https://github.com/islam-8/6g_digital_twin)** | Gymnasium environment (3GPP UMa channel, eMBB / URLLC / mMTC slices) and a PPO agent for PRB and power control | Compared with four scheduling baselines on 20 held-out episodes; modelling limits stated in the README |

## Research and recognition

- **Publication:** [Bridging the Granularity Gap: A Systematic Review of Multi-Spectral C-UAS Architectures](https://huje.journals.ekb.eg/article_508720.html), Horus University Journal of Engineering, 2026
- **5th place, Best Poster:** 43rd National Radio Science Conference (NRSC 2026)
- **Conference participation:** 6th International Conference on Communications in Air Defense, presenting the graduation project
- **Funding:** ASRT *Bedayti* graduation-projects programme; Innovators Support Fund (ISF)
- **Competition:** IEEEXtreme 20.0, 24-hour global programming contest
- **Membership:** IEEE Student Member (active through December 2027)

## How I work

- **Every number has a script behind it.** Results come from seeded, re-runnable code, and each README says what was measured, on what, and what was not.
- **Reference first.** I write the golden model, the closed-form check or the oracle before I optimise the thing under test.
- **Limits are part of the result.** Simulated, laboratory and field evidence are labelled as such.

## Toolbox

| Area | Tools |
|---|---|
| Languages | ![C](https://img.shields.io/badge/C-00599C?logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Verilog](https://img.shields.io/badge/Verilog-5C2D91) ![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white) |
| Signal and RF | FFT, CFAR, NLMS, Kalman filtering, fixed-point design, polar / LDPC coding, MIMO precoding |
| Hardware | AVR, ESP32, ESP8266, Raspberry Pi 5, Icarus Verilog, Verilator, Yosys |
| Networks | Segment Routing, IS-IS, FRRouting, containerlab, GPON / OTDR |
| Edge AI and RL | YOLOv8 with INT8 quantisation, Gymnasium, Stable-Baselines3 |

<p align="center"><sub>Mansoura, Egypt · <a href="mailto:eesllm@icloud.com">eesllm@icloud.com</a> · <a href="https://islam-8.github.io/portfolio/">islam-8.github.io/portfolio</a></sub></p>
