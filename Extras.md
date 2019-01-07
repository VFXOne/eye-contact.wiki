You can find two additional scripts, `flib_blue.py` and `face_detection_analysis.py`, in the `/src/extras` folder. These are explained here.

### flib_blue.py
`flib_blue.py` is a script that inverse the blue channel of a video. A problem has been noticed when recording the computation on a Ubuntu 16.04 computer. The image had a strong blue tint. If you find having a similar problem please place this script in the same folder as your recorded video and rename it `computation_recorded.mp4`, then run the script `flip_blue.py` and wait for it to terminate.

### face_detection_analysis.py
`face_detection_analysis.py` let's you run only the face detection part of the algorithmn and show the result. This script was used to manually evaluate the error of the face detector. If you want to use this script, you need to place it in the `src` folder.

When running the script, you have to specify an input video or image using
```
face_detection_analysis.py --input custom_video.mp4
```
Each frame will be displayed one at the time, you can skip to the next frame by pressing any key.