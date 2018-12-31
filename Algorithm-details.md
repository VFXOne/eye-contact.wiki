# How to use it
You can simply run
```
cd src
python eye-contact.py
```
and it will use your webcam as input.

To see the available commands, type ```python eye-contact.py --help``` when in the ```src``` folder. 
The most useful commands are:

* ```--from_video``` let's you specify the video that will be used as input for the algorithm. By default it is using the webcam.

* ```--record_video``` records the output of the algorithm and store it in the specified file.

* ```--use_dlib_fd``` tells the algorithm to use the [OpenCV's face detector](https://www.learnopencv.com/face-detection-opencv-dlib-and-deep-learning-c-python/) if set to ```false```. Otherwise it'll use [dlib's face detector](http://dlib.net/).

* ```--store_annotated_frames```. Set it to ```true``` if you want the angles computed by the algorithm stored in a file (named *angles_computed.txt*) in the ```src``` folder.

# Pipeline
The algorithm runs in the following steps:

### Detecting the faces
Using either *OpenCV*'s or *dlib*'s library. This step is where the majority of the errors come from.

When testing against the [Columbia Gaze dataset](http://www.cs.columbia.edu/CAVE/databases/columbia_gaze/) for 1,000 images, using *OpenCV*'s face detector did not improve the accuracy as you can see in the [results](https://github.com/VFXOne/eye-contact/tree/master/results) folder. 

### Detecting the eye landmarks
This step uses *dlib*'s library and works pretty well when the faces are correctly detected. 

### Eye image segmentation
The frame is then cropped to only the eye region using the previously detected eye landmarks.

### Gaze estimation
The gaze angles are obtained by feeding 36 features into a Support Vector Regression machine:
* 8 points from the iris edge
* 8 points from the eyelids edge
* the iris center
* a raw estimation of the gaze obtained by substracting the eyeball center (the midpoint between the leftmost and the rightmost eye landmark) by the iris center.

This step outputs the gaze vector consisting of two angles: Theta (vertical) and Phi (horizontal).

### Eye contact detection
This simple final step classifies the gaze vector in two categories: looking at the camera or not. 

The threshold is set to 5°. That means the gaze angles should satisfy

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <img src="https://latex.codecogs.com/gif.latex?\mid&space;\phi&space;\mid&space;<&space;threshold&space;\textbf{&space;and&space;}&space;\mid&space;\theta&space;\mid&space;<&space;threshold" title="\mid \phi \mid < threshold \textbf{ and } \mid \theta \mid < threshold" />