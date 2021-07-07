# Synthetic Bench Bot Image Generation

## Why
After the 6-week image acquisition process, we realized that the diversity of our dataset could be improved by including synthetically generated “Bench” images. Thus, we created a library of synthetic Bench images that could be used to bolster training and testing under multiple settings (both in field and greenhouse). 

## What
We created a library of synthetic greenhouse images by creating images of empty “bench” or greenhouse tables, of pots without plants, and by using the extracted plant foregrounds. Plant foregrounds were pasted on pots which were then pasted onto the empty bench background. Masks were generated of vegetation at the species level.

## How
_Empty Bench Images_: Empty bench images were created after our initial data collection period and thus had to be created artificially. We used the GNU Image Manipulation Program (GIMP), an open-source point and click graphics editor to manually eliminate pots and vegetation to create an empty bench background. A total of 10 empty background bench images were created and used randomly and with replacement to create results. 

<h1 align="center">Empty Bench Background</h1>
<p align="center">

<img width="800" height="533" src="https://github.com/precision-sustainable-ag/OpenCV_Competition2021/blob/master/Automatic_Annotation/assets/empty%20bench.png">

_Pots_: Empty pot midgrounds were manually created also using GIMP. A total of 20 empty pot images were created by extracting from original color images and removing vegetation from the interior. Empty pots were randomly selected with replacement to create the end synthetic bench image.

<h1 align="center">Empty Pot Midground</h1>
<p align="center">
<img width="300" height="305" src="https://github.com/precision-sustainable-ag/OpenCV_Competition2021/blob/master/Automatic_Annotation/assets/empty_pot_1.png"/> 

<h1 align="center">Plant Foregrounds</h1>
<p align="center">

<img width="300" height="270" src="https://github.com/precision-sustainable-ag/OpenCV_Competition2021/blob/master/Automatic_Annotation/assets/cowpea.png">

<img width="300" height="250" src="https://github.com/precision-sustainable-ag/OpenCV_Competition2021/blob/master/Automatic_Annotation/assets/grass.png">

<img width="300" height="300" src="https://github.com/precision-sustainable-ag/OpenCV_Competition2021/blob/master/Automatic_Annotation/assets/horseweed.png">

<br/><br/>
Synthetic bench images were created by pasting pot midground on bench backgrounds and pasting a single plant foreground on the pot. For each growth stage, a random selection of plant foregrounds was selected. Foregrounds were centered on pots semi-randomly to replicate the differing patterns plant/pot overlap. Either 3 or 6 pot/plant pairs were used to replicate the differing pattern of image capture. Pots were also placed semi-randomly on the bench images.

<h1 align="center">Real Bench Image</h1>
<p align="center">
<img width="800" height="533" src="https://github.com/precision-sustainable-ag/OpenCV_Competition2021/blob/master/Automatic_Annotation/assets/rgb_example.png">

<h1 align="center">Synthetic Bench Image</h1>
<p align="center">
<br/>
<img width="800" height="533" src="https://github.com/precision-sustainable-ag/OpenCV_Competition2021/blob/master/Automatic_Annotation/assets/synthetic_bench_1.png">


## When
The synthetic bench dataset was developed after the 6-week image acquisition period. I slightly faster approach would eliminate the need to artificially create empty bench backgrounds by simply taking images of the bench before placing pots. This same approach could also be done with midgrounds by taking images of empty pots which thus eliminates the minor task of erasing vegetation. Pot midgrounds, however, would still need to be extracted by hand using GIMP. 
