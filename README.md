# Computer Vision Systems Development

**SDA-AIE-212** · تطوير أنظمة الرؤية الحاسوبية

[Download the course slides (PDF, all 158 slides)](slides/SDA-AIE-212.pdf)

## Labs

| Day | Lab | Synthetic · Colab | Real data · Colab |
| --- | --- | --- | --- |
| [Day 1](day-01/) · Slides 1–47 | Lab 1 | [Image preprocessing and augmentation](day-01/lab-01-input-pipeline.ipynb)<br>[![Open Lab 1 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-01/lab-01-input-pipeline.ipynb) | [Can you still see the scratch?](day-01/lab-01-input-pipeline-real-data.ipynb)<br>[![Open Lab 1 with real data in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-01/lab-01-input-pipeline-real-data.ipynb) |
| [Day 1](day-01/) | Lab 2 | [Fine-tune ResNet-50](day-01/lab-02-fine-tuning.ipynb)<br>[![Open Lab 2 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-01/lab-02-fine-tuning.ipynb) | [Which faulty parts slip through?](day-01/lab-02-fine-tuning-real-data.ipynb)<br>[![Open Lab 2 with real data in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-01/lab-02-fine-tuning-real-data.ipynb) |
| [Day 2](day-02/) · Slides 48–85 | Lab 2B | [Compare ResNet-50 and ViT-B/16](day-02/lab-02b-resnet-vs-vit.ipynb)<br>[![Open Lab 2B in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-02/lab-02b-resnet-vs-vit.ipynb) | [Compare ResNet and ViT](day-02/lab-02b-resnet-vs-vit-real-data.ipynb)<br>[![Open Lab 2B with real data in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-02/lab-02b-resnet-vs-vit-real-data.ipynb) |
| [Day 2](day-02/) | Lab 3 | [Detect defects with YOLO11](day-02/lab-03-defect-detection.ipynb)<br>[![Open Lab 3 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-02/lab-03-defect-detection.ipynb) | [Locate a surface defect](day-02/lab-03-defect-detection-real-data.ipynb)<br>[![Open Lab 3 with real data in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-02/lab-03-defect-detection-real-data.ipynb) |
| [Day 2](day-02/) | Lab 4 | [Segment defects and measure damage](day-02/lab-04-surface-segmentation.ipynb)<br>[![Open Lab 4 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-02/lab-04-surface-segmentation.ipynb) | [Measure the damaged area](day-02/lab-04-surface-segmentation-real-data.ipynb)<br>[![Open Lab 4 with real data in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-02/lab-04-surface-segmentation-real-data.ipynb) |
| [Day 3](day-03/) · Slides 86–123 | Lab 5 | [Audit labels and release dataset v2](day-03/lab-05-label-audit.ipynb)<br>[![Open Lab 5 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-03/lab-05-label-audit.ipynb) | [Find duplicate photos and labels](day-03/lab-05-label-audit-real-data.ipynb)<br>[![Open Lab 5 with real data in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-03/lab-05-label-audit-real-data.ipynb) |
| [Day 3](day-03/) | Lab 6 | [Evaluate detections and compare retraining runs](day-03/lab-06-evaluation.ipynb)<br>[![Open Lab 6 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-03/lab-06-evaluation.ipynb) | [Find out which defects get missed](day-03/lab-06-evaluation-real-data.ipynb)<br>[![Open Lab 6 with real data in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-03/lab-06-evaluation-real-data.ipynb) |
| [Day 4](day-04/) · Slides 124–158 | Lab 7 | [Export, optimise and benchmark edge models](day-04/lab-07-edge-deployment.ipynb)<br>[![Open Lab 7 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-04/lab-07-edge-deployment.ipynb) | [Is a smaller model faster?](day-04/lab-07-edge-deployment-real-data.ipynb)<br>[![Open Lab 7 with real data in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-04/lab-07-edge-deployment-real-data.ipynb) |

Pick either Colab button and choose **Runtime → Run all**. Each lab stands alone.

**Real data** · These short labs use [KolektorSDD2 factory photos](https://www.vicos.si/resources/kolektorsdd2/) from Kolektor Group and ViCoS Lab ([Božič et al., 2021](https://arxiv.org/abs/2104.06064), [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)). Each has 9–10 cells. The first run downloads 853 MB of photos and labels, plus model files where needed. A CPU is enough. A GPU can speed up the neural networks.

**Synthetic data** · The original labs generate date images and walk through the full workflow.

- **Day 1** · Use a CPU for Lab 1 and a GPU for Lab 2 if available.
- **Day 2** · Select a GPU under **Runtime → Change runtime type**. Start with Lab 2B, then move on to boxes and masks.
- **Day 3** · Both labs run on CPU. Lab 5 prepares the label audit. Lab 6 includes predictions from four YOLO11s runs and an optional GPU retraining exercise for Hour 5.
- **Day 4** · Use a CPU for Lab 7. The notebook includes compact model weights and saves your timing and accuracy results in `BENCHMARKS.md`.

Save any reports and model weights you want to keep before disconnecting.

## Capstone project

1. **Create one team copy.** One member opens the [capstone starter](https://github.com/snow10100/sda-aie-212-capstone), clicks **Fork**, chooses their account under **Owner**, names the project and clicks **Create fork**. Share the new page’s URL with the group. This is the **team link**.
2. **Make personal copies.** Everyone else opens the **team link** from step 1. Check that your teammate’s username appears before the project name. Click **Fork**, choose your own account and click **Create fork**.
3. **Submit the team link from step 1.** Check that the team copy contains the finished project and README. Changes in personal copies do not appear there automatically.
