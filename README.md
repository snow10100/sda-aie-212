# Computer Vision Systems Development

**SDA-AIE-212** · تطوير أنظمة الرؤية الحاسوبية

[Download the course slides (PDF, all 158 slides)](slides/SDA-AIE-212.pdf)

## Labs

| Day | Lab | Run |
| --- | --- | --- |
| [Day 1](day-01/) · Slides 1–47 | [Lab 1 · Image preprocessing and augmentation](day-01/lab-01-input-pipeline.ipynb) | [![Open Lab 1 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-01/lab-01-input-pipeline.ipynb) |
| [Day 1](day-01/) | [Lab 2 · Fine-tune ResNet-50](day-01/lab-02-fine-tuning.ipynb) | [![Open Lab 2 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-01/lab-02-fine-tuning.ipynb) |
| [Day 2](day-02/) · Slides 48–85 | [Lab 2B · Compare ResNet-50 and ViT-B/16](day-02/lab-02b-resnet-vs-vit.ipynb) | [![Open Lab 2B in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-02/lab-02b-resnet-vs-vit.ipynb) |
| [Day 2](day-02/) | [Lab 3 · Detect defects with YOLO11](day-02/lab-03-defect-detection.ipynb) | [![Open Lab 3 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-02/lab-03-defect-detection.ipynb) |
| [Day 2](day-02/) | [Lab 4 · Segment defects and measure damage](day-02/lab-04-surface-segmentation.ipynb) | [![Open Lab 4 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-02/lab-04-surface-segmentation.ipynb) |
| [Day 3](day-03/) · Slides 86–123 | Data quality and evaluation | Coming soon |
| [Day 4](day-04/) · Slides 124–158 | Deployment and capstone | Coming soon |

Open a lab in Colab and choose **Runtime → Run all**. A CPU works for Lab 1. For Lab 2 and all Day 2 labs, select a GPU under **Runtime → Change runtime type** if available.

Each lab generates its own synthetic date images. No dataset or previous notebook is required. For Day 2, start with Lab 2B to finish the classifier comparison, then move on to boxes and masks. Save any reports and model weights you want to keep before disconnecting.
