# Data Availability

Due to the nature of this project, multiple sources of data have been used. These datasets are available for download below. They can be separated into either RGB and stereovision images of real plants, or synthetic datasets for CNN model training.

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

[bbox_package](https://vision.eng.au.dk/?download=/data/oakd/2021/bbox_package.zip)

## Synthetic datasets for CNN model training
A total of three synthetic datasets were used in this project. Two were used for CNN model training. The third was used for validating the expected trade-offs between model size, inference time, input resolution and accuracy (pixel accuracy and mIoU).





| Type | Content | Description | Download link |
|------:|-------:|-------:|:-------:|
|Images | Plant sample cut-outs | Cropped plant samples used for synthetic data creation | [download](https://vision.eng.au.dk/?download=/data/oakd/2021/plant_cut_outs.zip)|
|Synthetic images | Annotated training data | Training dataset used to train the published CNN model | [download](https://vision.eng.au.dk/?download=/data/oakd/2021/train.zip)|
|Synthetic images | Annotated validation data | Validation dataset used to compare trained models | [download](https://vision.eng.au.dk/?download=/data/oakd/2021/val.zip)|
|Collected images| RGB and depth image pairs | Unannotated images from the benchbot | [download](https://vision.eng.au.dk/?download=/data/oakd/2021/collected_data.zip)|
|Collected images| RGB and depth image pairs | Unannotated images from the benchbot | [download](https://vision.eng.au.dk/?download=/data/oakd/2021/collected_data.zip)|