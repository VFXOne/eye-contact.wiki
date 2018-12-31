# How to use it
You can see the available commands by typing ```python eye-contact.py --help``` when in the ```src``` folder. 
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

### Eye contact detection
This simple final step ...
