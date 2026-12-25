# Radial Frequency-Gated Attention (RFGA)

**Spectral attention for histopathological tissue classification**

Radial Frequency-Gated Attention (RFGA) is a lightweight spectral attention mechanism that integrates Fourier-based feature filtering, adaptive channel gating, and residual learning into convolutional neural networks. Its effectiveness is evaluated through PrismHX-Net across four histopathological image classification datasets.


[How RFGA works](#how-rfga-works) · [Experiment notebooks](#experiment-notebooks) · [All figures](Images/)

## Method overview

[![Figure 1. Workflow from tissue patch preparation and data splitting through RFGA, PrismHX-Net training, evaluation and visual interpretation.](Images/fig_01_overall_method.jpg)](Images/fig_01_overall_method.jpg)

*Figure 1. Overview of the workflow for evaluating RFGA in histopathological tissue classification.* Select the figure to view it at full resolution.

## How RFGA works

1. **Spectral filtering.** Each channel is transformed into the Fourier domain once. Three overlapping radial masks are applied, and each filtered result is transformed back into a spatial feature map.
2. **Channel gating.** Each filtered map is averaged over its spatial dimensions. The shared gating network uses these averages to assign a weight to each channel.
3. **Fusion and residual refinement.** The three maps are combined using learned branch weights. The result is refined through squeeze-and-excitation and added to the original input.

![RFGA block showing Fourier filtering, shared gating, branch fusion and the residual connection.](Images/fig_03_RFGA_Block.jpg)

The [RFGA block](Images/fig_03_RFGA_Block.jpg) preserves the input dimensions. Its TensorFlow/Keras implementation can be found in the `RFGAResidual` class in each notebook.

## Evaluation with PrismHX-Net

RFGA was evaluated in [PrismHX-Net](Images/fig_04_PrismHXNet.jpg), a compact six-stage CNN trained separately on four tissue datasets. For 224 × 224 RGB inputs, RFGA was applied after the last three pooling layers, where the feature maps measure 14 × 14, 7 × 7 and 3 × 3.

The three RFGA blocks account for **174,057 parameters (3.53%)** of the full model’s **4.93 million parameters**. The saved profiler outputs report approximately 1.92 GFLOPs per image for the full model.

## Experiment notebooks

Each notebook includes training code, saved evaluation results and visualizations. The scores below were measured on the full test sets using exponential moving average (EMA) weights selected by validation loss. They describe PrismHX-Net with RFGA and do not isolate the effect of adding RFGA.

| Dataset and notebook | Classes | Test images | Accuracy | Macro F1 |
|---|---:|---:|---:|---:|
| [NCT-CRC-HE-100K](Code/NCT-CRC-HE-100K_custom_CNN_with_RFGA.ipynb) | 9 | 10,000 | 99.59% | 0.996 |
| [LC25000](Code/LC25000_custom_CNN_with_RFGA_v1.ipynb) | 5 | 2,500 | 99.16% | 0.992 |
| [Kather-CRC-HE-5K](Code/Kather-CRC-HE-5k_custom_CNN_with_RFGA_v3.ipynb) | 8 | 3,000 | 99.33% | 0.993 |
| [SPIDER-thorax](Code/SPIDER-thorax_custom_CNN_with_RFGA_v2.ipynb) | 14 | 7,831 | 97.50% | 0.974 |

**Interpreting the results.** The experiments used class-stratified image splits of 80% for training, 10% for validation and 10% for testing. The Kather notebook split a collection of 30,000 images without grouping by original patch. Related images may occur across sets. These scores describe patch-level performance and do not establish performance on independent patients or slides.

## Run an experiment

The recorded environment used Python 3.11 and TensorFlow 2.20. From this folder, use a fresh Python environment and run the following commands.

```bash
python -m pip install jupyterlab tensorflow==2.20.0 numpy pandas scikit-learn opencv-python matplotlib seaborn tqdm pillow scipy
python -m jupyterlab
```

1. Obtain the dataset separately and organize the images by tissue class. The notebooks use the immediate parent folder of each image as its label.
2. Open the corresponding notebook and set `data_dir` in **Data Visualization** to the dataset location on your machine.
3. Run the cells in order. To review the recorded experiment without retraining, open the notebook in JupyterLab and inspect its saved outputs.

## Explore the predictions

The [attention maps](Images/fig_13_Attention_Map_with_RFGA.jpg) show how feature responses change across the three RFGA blocks. The [Grad-CAM examples](Images/fig_14_Grad-CAM_with_RFGA.jpg) highlight regions associated with individual predictions. The [figure collection](Images/) also includes training curves, confusion matrices, ROC curves and precision–recall curves.

---
**Project date:** October 2025