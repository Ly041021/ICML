<div align="center">

<h1>Trust to Teach</h1>
<h3>Intra-IMU Spectral Encoding and Cross-IMU Mutual Learning<br>for Inertial Odometry</h3>

<a href="https://sirl.com.cn/team/yan-li">Yan Li</a><sup>†</sup> &nbsp;·&nbsp;
<a href="https://ly041021.github.io/">Yang Liu</a><sup>†</sup> &nbsp;·&nbsp;
<a href="https://yshu.org/">Yuanchao Shu</a> &nbsp;·&nbsp;
<a href="https://person.zju.edu.cn/en/jmchen">Jiming Chen</a> &nbsp;·&nbsp;
<a href="https://person.zju.edu.cn/LiangLi">Liang Li</a><sup>*</sup>

<strong>Zhejiang University</strong><br>
<sub><sup>†</sup> Equal contribution. &nbsp; <sup>*</sup> Corresponding author.</sub>

<p>
  <a href="#paper"><img src="https://img.shields.io/badge/arXiv-Coming%20soon-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv: Coming soon"></a>
  <a href="#release-status"><img src="https://img.shields.io/badge/Code-Coming%20soon-3165A3?style=flat-square&logo=github&logoColor=white" alt="Code: Coming soon"></a>
  <a href="#release-status"><img src="https://img.shields.io/badge/Demo-Coming%20soon-508267?style=flat-square" alt="Demo: Coming soon"></a>
</p>

<br>
<img src="assets/framework.png" width="100%" alt="ICML framework: shared dual-domain spectral predictors, correlation-aware velocity fusion, and training-only mutual learning.">
<br>
<sub><b>Figure 2.</b> Overview of the ICML framework.</sub>

</div>

## Overview

**ICML** connects intra-IMU spectral encoding with cross-IMU mutual learning. Two synchronized inertial streams provide complementary observations of body motion. During training, each branch learns from its peer; at inference, the framework can use either IMU alone or fuse both predictions.

| Dual-domain spectral experts | Correlation-aware fusion | Directional mutual learning |
| :--- | :--- | :--- |
| Wavelet subbands capture local dynamics, while the full-window Fourier spectrum captures global motion structure. | Predictive variances and error correlation determine componentwise velocity fusion weights. | The same reliability weights guide peer supervision during training, while each branch retains standalone inference. |

The method is evaluated on **RoNIN**, **CoWear**, **GrandTour**, and a **self-collected UAV dataset**, covering wearable, quadruped, and aerial motion.

## Paper

The arXiv link will be added here once the preprint is available.

## Release status

| Resource | Status |
| :--- | :--- |
| Paper and citation | Coming soon |
| Model implementation | Coming soon |
| Installation and dataset preparation | Coming soon |
| Training and evaluation | Coming soon |
| Pretrained checkpoints | Coming soon |
| Demo video | Coming soon |
| License and third-party notices | Coming soon |

## Repository structure

The planned release uses a standard Python package layout. Only the directory structure and paper figure are present for now.

```text
ICML/
├── src/icml/
│   ├── model/            # Spectral encoder and cross-IMU modules
│   ├── preprocessing/    # Inertial data preparation and augmentation
│   ├── configs/          # Model architecture and training defaults
│   ├── __main__.py       # Unified train, evaluate and predict interface
│   ├── data.py           # Prepared-recording and window loading
│   ├── training.py       # Training and checkpoint selection
│   ├── losses.py         # Velocity, uncertainty and mutual supervision
│   ├── evaluation.py     # Inference and trajectory metrics
│   └── checkpoint.py     # Model checkpoint management
├── configs/              # RoNIN, CoWear, GrandTour and UAV profiles
├── scripts/              # Dataset manifest preparation
├── licenses/             # Third-party license notices
├── assets/               # Paper figures
├── pyproject.toml        # Package metadata and dependencies
├── MANIFEST.in           # Source distribution manifest
├── LICENSE              # License for the implementation
├── THIRD_PARTY.md         # Upstream component acknowledgements
└── README.md
```

Python files, configuration files and package metadata shown above are planned release contents. Datasets and generated training outputs will remain in local `data/` and `runs/` directories.

## Citation

BibTeX will be provided with the arXiv identifier.

## License

License information will be provided with the implementation.
