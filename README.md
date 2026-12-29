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
| [Day 3](day-03/) · Slides 86–123 | [Lab 5 · Audit labels and release dataset v2](day-03/lab-05-label-audit.ipynb) | [![Open Lab 5 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-03/lab-05-label-audit.ipynb) |
| [Day 3](day-03/) | [Lab 6 · Evaluate detections and compare retraining runs](day-03/lab-06-evaluation.ipynb) | [![Open Lab 6 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-03/lab-06-evaluation.ipynb) |
| [Day 4](day-04/) · Slides 124–158 | [Lab 7 · Export, optimise and benchmark edge models](day-04/lab-07-edge-deployment.ipynb) | [![Open Lab 7 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/snow10100/sda-aie-212/blob/main/day-04/lab-07-edge-deployment.ipynb) |

Open a lab in Colab and choose **Runtime → Run all**. Each notebook generates its own synthetic date images. No dataset upload or earlier notebook is required.

- **Day 1** · Use a CPU for Lab 1 and a GPU for Lab 2 if available.
- **Day 2** · Select a GPU under **Runtime → Change runtime type**. Start with Lab 2B, then move on to boxes and masks.
- **Day 3** · Both labs run on CPU. Lab 5 prepares the label audit. Lab 6 includes predictions from four YOLO11s runs and an optional GPU retraining exercise for Hour 5.
- **Day 4** · Use a CPU for Lab 7. The notebook includes compact model weights and saves your timing and accuracy results in `BENCHMARKS.md`.

Save any reports and model weights you want to keep before disconnecting.

## Capstone project

**Submit your team project on GitHub.** The project counts for 100% of the course assessment.

[Open the capstone starter](https://github.com/snow10100/sda-aie-212-capstone) · [Find datasets and models](https://github.com/snow10100/sda-aie-212-capstone/blob/main/RESOURCES.md)

Everyone needs an active GitHub account. [Sign up](https://github.com/signup) and verify your email if needed. A [fork](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/fork-a-repo) is your own copy of a project on GitHub.

1. **Create one team copy.** One member opens the [capstone starter](https://github.com/snow10100/sda-aie-212-capstone), selects **Fork**, chooses their account under **Owner**, names the project and selects **Create fork**. Share the new page with the group. This is the **team link**.
2. **Make personal copies.** Everyone else opens the **team link** from step 1. Check that your teammate’s username appears before the project name. Select **Fork**, choose your own account and select **Create fork**.
3. **Finish the team copy.** Add the project files, fill in the `README.md` template and keep the course name and SDAIA Academy link at the bottom. Use **Commit changes** to save each update with a short description. Changes in personal copies do not appear in the team copy automatically.
4. **Submit the team link from step 1.** Open it in a private browser window first to check that the finished files and instructions are visible.

To bring a personal copy up to date, open it and select [**Sync fork**](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/syncing-a-fork) → **Update branch** if GitHub offers the update. Review any edits in your copy before syncing.
