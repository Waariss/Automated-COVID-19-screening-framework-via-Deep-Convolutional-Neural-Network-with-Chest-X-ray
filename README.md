<h1 align="center">COVID-19 screening with chest X-rays</h1>

<p align="center">
  <strong>IEEE InCIT 2022</strong> · <a href="https://ieeexplore.ieee.org/document/10067528">Read the paper on IEEE Xplore</a> · <a href="https://waris-damkham.netlify.app/#publications">All publications</a>
</p>

We evaluated three neural networks on chest X-rays labeled positive or negative for COVID-19. The images came from the public COVID-19 Radiography Database.

## Research materials

- [Jupyter notebook](./Detection%20of%20Covid%20Positive%20Cases%20using%20DL.ipynb) · Code for the image classification experiments
- [Conference paper (PDF)](./2022193715.pdf) · Study design, model comparisons, and Grad-CAM visualizations

## Approach

We trained a modified convolutional neural network (CNN) and compared it with two models adapted from ImageNet using transfer learning (VGG16 and ResNet50). Grad-CAM heatmaps show which regions of an X-ray influenced a prediction.

## Test results

The modified CNN scored highest on all four metrics in [Table V on page 4](./2022193715.pdf).

| Model | Accuracy | Precision | Recall | F1 score |
| :--- | ---: | ---: | ---: | ---: |
| **Modified CNN** | **95.11%** | **91.74%** | **88.73%** | **90.21%** |
| Modified VGG16 | 92.58% | 86.36% | 84.02% | 85.18% |
| Modified ResNet50 | 92.76% | 86.57% | 84.59% | 85.57% |

These scores reflect the study’s test set. The experiment did not evaluate the models in clinical practice.

## Publication

[Automated COVID-19 Screening Framework via Deep Convolutional Neural Network With Chest X-Ray Medical Images](https://ieeexplore.ieee.org/document/10067528)

W. Damkham, T. Thaipisutikul, A. Supratak, J. Kraisangka, P. Mongkolwat, and J.-C. Wang<br>
*2022 6th International Conference on Information Technology (InCIT)*, pp. 96–99.<br>
DOI [10.1109/InCIT56086.2022.10067528](https://doi.org/10.1109/InCIT56086.2022.10067528)
