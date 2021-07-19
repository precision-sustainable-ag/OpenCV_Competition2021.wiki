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

## Synthetic datasets for CNN model training
A total of three synthetic datasets were used in this project. Two were used for CNN model training. The third was used for validating the expected trade-offs between model size, inference time, input resolution and accuracy (pixel accuracy and mIoU).

[training_data](https://vision.eng.au.dk/?download=/data/oakd/2021/train.zip)

[validation_data](https://vision.eng.au.dk/?download=/data/oakd/2021/val.zip)