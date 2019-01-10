If you wish to evaluate the algorithm using another dataset, here's how to do it.

Note: If you plan to evaluate the algorithm using the [MPIIGaze dataset](https://www.mpi-inf.mpg.de/de/abteilungen/computer-vision-and-multimodal-computing/research/gaze-based-human-computer-interaction/appearance-based-gaze-estimation-in-the-wild-mpiigaze) the described method won't work. Because the MPIIGaze dataset only provides cropped eye images and the algorithm requires full face images (if the face detector doesn't detect any face it'll skip the frame).

Second note: The script is using [matplotlib](https://matplotlib.org/users/installing.html) which is assumed to be installed

* First you need a video of the frames you want to use. This repository already includes two scripts to generate a video from the [Columbia Gaze dataset](http://www.cs.columbia.edu/CAVE/databases/columbia_gaze/) and the [MPIIGaze dataset](https://www.mpi-inf.mpg.de/de/abteilungen/computer-vision-and-multimodal-computing/research/gaze-based-human-computer-interaction/appearance-based-gaze-estimation-in-the-wild-mpiigaze) (even though it doesn't work with this method) that you can find [here](https://github.com/VFXOne/eye-contact/wiki/Creating-video-from-MPIIGaze-or-Columbia-Gaze-dataset). These scripts will also generate the ground truth data used for the comparison.

* Then you need to run the demo with the video. Navigate to the ```src``` folder and type
```
python eye-contact.py --from_video custom_video.mp4 --store_annotated_frames true
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Where ```custom_video.mp4``` is the video you want to use to evaluate. It does not need to be a ```.mp4``` file, most of the video format are supported. 

* Once the program has terminated, you will see a file named ```angle_computed.txt``` in the ```src``` folder. This file contains the angle data in the format 
```
<frame number> <phi> <theta>
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; If you are not using one of the provided scripts your ground truth file have to comply with this format!

* Now your ground truth file and the computed angles file should be in the ```src``` folder. You can start the comparison script with
```
python compare_angles.py --computed_file angle_computed.txt --truth_file angle_data.txt
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; You can replace ```angle_data.txt``` by you own ground truth file. 
The script will print the eye contact accuracy and show 4 graphs that you can manipulate and save.

### Optional arguments
You can run the scripts with several optional arguments:

* ```--save_errors``` creates a file and store the errors in the following format if set to ```true```:

> *phi angles:* ```<array of phi angles>```, *phi errors* ```<array of corresponding phi errors>```

> *theta angles:* ```<array of theta angles>```, *theta errors* ```<array of corresponding theta errors>```

> *Associated frame number:* ```<frame number associated with each value>```

* ```--show_max_error``` prints the associated frame number of the images with the highest errors for both Phi and Theta angles. The default value is set to `true`.

* ```--show_min_error``` similar to the previous optional argument but shows the 10 frames with the lowest error.

* ```--show_average_error``` similarly but shows 10 of the average frames for the two angles.