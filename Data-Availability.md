# Data Availability

Due to the nature of this project, multiple sources of data have been used. These datasets are available for download below.

## Collected RGB and Stereovision images
## BenchBot Output Data Structure
```
collected_data
├── week1
│   ├── row1
│   │   ├── stop1
│   │   │   ├── 2021_04_14_10_16_52
│   │   │   │   ├── rgb00.png
│   │   │   │   ├── rgb01.png
│   │   │   │   └── ...
│   │   │   │   	
│   │   │   └── 2021_04_14_10_17_08
│   │   │       ├── depth00.npy
│   │   │       ├── depth01.npy
│   │   │       ├── ...
│   │   │       ├── disp_map0.png
│   │   │       ├── disp_map1.png
│   │   │       ├── ...
│   │   │       ├── rect_left0.png
│   │   │       ├── rect_left1.png
│   │   │       ├── ...
│   │   │       ├── rect_right1.png
│   │   │       ├── rect_right2.png
│   │   │       └── ...
│   │   ├── stop2
│   │   │   ├── 2021_04_14_10_26_41
│   │   │   ├── 2021_04_14_10_27_06
│   │   │   └── ...
│   │   ├── stop3
│   │   │    └── ...
│   │   └── ...
│   └── ...
├── week2
│   ├── row1
│   └── ...
└── ...
```


## Plant cut-outs for synthetic data generation
The synthetic data generation relied on cropped plant images. Based on the semi-unsupervised approach, these samples were cropped out with little human effort. The plant samples are separated into weeks and species to allow control of both growth stage and automatic annotation of the synthetic images. 

## Synthetic datasets for CNN model training
The training of the final CNN model relied on two synthetic datasets (training and validation, respectively). These datasets both relied on the two synthetic image generation methods and were pooled into a combined training dataset for increased variability. The training dataset was used to train the pretrained DeepLabV3+ model. The validation dataset was used to estimate the expected trade-offs between model size, inference time, input resolution and accuracy (pixel accuracy and mIoU). Both synthetic datasets consists of rgb images and corresponding greyscale label images.



| Type | Content | Description | Download link | Size |
|------:|-------:|-------:|:-------:|-----:|
|Images | Plant sample cut-outs | Cropped plant samples used for synthetic data creation | [download](https://vision.eng.au.dk/?download=/data/oakd/2021/plant_cut_outs.zip)| 0.1 GB|
|Synthetic images | Annotated training data | Training dataset used to train the published CNN model | [download](https://vision.eng.au.dk/?download=/data/oakd/2021/train.zip)| 9.3 GB|
|Synthetic images | Annotated validation data | Validation dataset used to compare trained models | [download](https://vision.eng.au.dk/?download=/data/oakd/2021/val.zip)| 8 MB|
|Collected images| RGB and depth image pairs | Unannotated images from the benchbot | [download](https://vision.eng.au.dk/?download=/data/oakd/2021/collected_data.zip)| 105 GB|
|Images| Annotated images | BBox-annotated images with corresponding biomass labels | [download](https://vision.eng.au.dk/?download=/data/oakd/2021/bbox_package.zip)| 2.4 GB|