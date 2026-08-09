

<h1 align="center">[ICLR 2026] TianQuan-S2S</h1>

<p align="center">
  <a href="https://arxiv.org/abs/2504.09940">
    <img src="https://img.shields.io/badge/TianQuan--S2S-arXiv-b31b1b.svg" alt="arXiv">
  </a>
  <a href="https://arxiv.org/pdf/2504.09940">
    <img src="https://img.shields.io/badge/TianQuan--S2S-Paper-d4a017.svg" alt="Paper">
  </a>
  <a href="#code-availability">
    <img src="https://img.shields.io/badge/Code-Contact%20Authors-586069.svg" alt="Code availability">
  </a>
</p>

<p align="center">
  <strong>TianQuan-S2S: A Subseasonal-to-Seasonal Global Weather Model via Incorporating Climatology State</strong>
</p>

<p align="center">
  Guowen Li, Xintong Liu, Yang Liu, Mengxuan Chen, Shilei Cao, Xuehe Wang, Juepeng Zheng, Jinxiao Zhang, Haoyuan Liang, Lixian Zhang, Jiuke Wang, Meng Jin, Hong Cheng, Haohuan Fu
</p>

![TianQuan-S2S framework](fig/framework.png)

## News

- **2026.01:** TianQuan-S2S is accepted by **ICLR 2026**.
- **2025.04:** Paper is released on [arXiv](https://arxiv.org/abs/2504.09940).

## Abstract

Accurate Subseasonal-to-Seasonal (S2S) forecasting is important for agriculture, energy production, emergency management, and other weather-sensitive decisions. TianQuan-S2S integrates initial weather states with climatological mean information through climatology-aware patch embedding and an uncertainty-augmented Transformer. Experiments on the ERA5 reanalysis dataset show that TianQuan-S2S improves deterministic and ensemble S2S forecasting over climatology mean baselines, traditional numerical methods, and recent data-driven models.

## Code Availability

The source code is currently not publicly released. If you need access to the code before the public release, please contact the authors.

## Model Performance

![TianQuan-S2S ACC and RMSE performance](fig/acc_rmse.png)

## Visualization

![TianQuan-S2S visualization details](fig/details.png)

![TianQuan-S2S scatter visualization](fig/scatter.png)

## Citation

```bibtex
@misc{li2025tianquan,
  title={TianQuan-S2S: A Subseasonal-to-Seasonal Global Weather Model via Incorporating Climatology State},
  author={Li, Guowen and Liu, Xintong and Liu, Yang and Chen, Mengxuan and Cao, Shilei and Wang, Xuehe and Zheng, Juepeng and Zhang, Jinxiao and Liang, Haoyuan and Zhang, Lixian and Wang, Jiuke and Jin, Meng and Cheng, Hong and Fu, Haohuan},
  year={2025},
  howpublished={arXiv preprint arXiv:2504.09940},
  url={https://arxiv.org/abs/2504.09940}
}
```
