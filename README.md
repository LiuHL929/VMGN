# VMGN

This project proposes VMGN, a novel framework for Remote Sensing Visual Question Answering (RS VQA) that enhances the identification and comprehension of small objects in complex remote sensing images via contrast enhancement and a mutual guidance mechanism.

## Dataset

This project utilizes the following datasets for experiments. We are grateful to the creators of these valuable resources for making them publicly available.

### Remote Sensing VQA (RSVQA)

The RSVQA dataset was created by Sylvain Lobry et al. It is available in two resolutions, providing a comprehensive benchmark for VQA tasks in remote sensing.

* **Homepage:** For more detailed information, please visit the [official website](https://rsvqa.sylvainlobry.com/).
* **Download Links:**
    * [Low Resolution (RSVQA-LR)](https://zenodo.org/api/records/6344334/files-archive)
    * [High Resolution (RSVQA-HR)](https://zenodo.org/api/records/6344367/files-archive)

### Remote Sensing Image Visual Question Answering (RSIVQA)

The RSIVQA dataset is another key resource for visual question answering in the remote sensing domain, introduced in the following paper:

* **Reference Paper:** X. Zheng, B. Wang, X. Du and X. Lu, "Mutual Attention Inception Network for Remote Sensing Visual Question Answering," in *IEEE Transactions on Geoscience and Remote Sensing*, vol. 60, pp. 1-14, 2022, Art no. 5606514, doi: [10.1109/TGRS.2021.3079918](https://doi.org/10.1109/TGRS.2021.3079918).
* **Download Link:** The dataset is available for download from the official [GitHub repository](https://github.com/spectralpublic/RSIVQA).

### Acknowledgments

We would like to express our sincere gratitude to **Sylvain Lobry et al.** for creating and sharing the RSVQA dataset. Additionally, we extend our thanks to **Xiangtao Zheng et al.** for their contribution to the field with the RSIVQA dataset. This project would not have been possible without their significant contributions to the remote sensing research community.

## Install

```bash
pip install -r requirements.txt
pip install -e .
